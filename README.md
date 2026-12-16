# Kubernetes Cheat Sheet

![Kubernetes command field guide](docs/banner.svg)

[![Commands](https://img.shields.io/badge/kubectl-106_commands-2756ad)](commands.md)
[![Labs](https://img.shields.io/badge/labs-3-087362)](#practice)
[![PDF](https://img.shields.io/badge/PDF-2_pages-2756ad)](docs/kubernetes.pdf)
[![License](https://img.shields.io/badge/license-MIT-087362)](LICENSE)

**[Command index](commands.md)** · **[Download PDF](https://github.com/KomHeim/Kubernetes-cheat-sheet/raw/refs/heads/main/docs/kubernetes.pdf)** · **[Download searchable HTML](https://github.com/KomHeim/Kubernetes-cheat-sheet/raw/refs/heads/main/docs/index.html)**

Save the HTML file and open it in your browser to search by symptom, filter by topic and copy individual commands. It works offline.

Find the right `kubectl` command by symptom. Each section shows what to check next.

[Context](#context) · [Pods](#pods) · [Logs](#logs) · [Networking](#networking) · [Rollouts](#rollouts) · [Resources](#resources) · [Storage](#storage) · [RBAC](#rbac) · [YAML](#yaml) · [Output](#output)

[Study guides](#study-guides) · [KCNA](#kcna) · [KCSA](#kcsa) · [CKNE](#ckne)

## Practice

| Track | Command reference | Troubleshooting lab |
| --- | --- | --- |
| CKA | [Scheduling and cluster health](commands.md#cka) | [A Pod stuck in Pending](practice.md#scheduling) |
| CKAD | [Workloads and probes](commands.md#ckad) | [A Service with no backends](lab.md) |
| CKS | [Permissions and workload security](commands.md#cks) | [Missing log access](practice.md#log-access) |

Use these as study exercises in a disposable local cluster. The tracks cover selected skills from each area.

## Start with the symptom

| What you see | First check | Look for |
| --- | --- | --- |
| No resources found | [Context](#context) | Wrong cluster, namespace or label filter |
| Pod stuck in `Pending` | [Pod events](#pods) | FailedScheduling, unbound claim or image pull |
| `ImagePullBackOff` | [Pod events](#pods) | Exact image name, registry response and pull credentials |
| `CrashLoopBackOff` | [Previous logs](#logs) | Last exit reason and final lines before restart |
| `Running` but `0/1` ready | [Pod conditions](#pods) | Failed readiness probe or a readiness gate |
| Service times out | [EndpointSlices](#networking) | Matching labels, ready addresses and target port |
| Deployment stalls | [Rollout status](#rollouts) | New ReplicaSet, unavailable Pods and events |
| `OOMKilled` | [Memory](#resources) | Container limit and node pressure |
| PVC stays `Pending` | [Storage](#storage) | Provisioning events and volume binding mode |
| `Forbidden` | [RBAC](#rbac) | Identity, verb, resource and namespace |

## Context

Examples use Bash. Set the variables to your own resource names. The examples assume a Deployment and Service called `web` and Pods labelled `app=web`.

```bash
kubectl config current-context
kubectl config get-contexts
kubectl get namespaces
kubectl get pods -A -o wide

ns=default
app=web
kubectl -n "$ns" get pods -l "app=$app"
```

Set these from the Pod list. The container name can differ from the Pod name.

```bash
pod=web-7d9f6b8c5c-x2j4q
kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.containers[*].name}{"\n"}'
container=nginx
```

| Shortcut | Meaning | Example |
| --- | --- | --- |
| `-n` | One namespace | `kubectl get po -n default` |
| `-A` | All namespaces | `kubectl get deploy -A` |
| `-l` | Label selector | `kubectl get po -l 'tier in (api,worker)'` |
| `-w` | Watch changes until Ctrl+C | `kubectl get po -w` |
| `-o wide` | Extra columns | `kubectl get nodes -o wide` |

## Pods

```bash
kubectl -n "$ns" get deploy,rs,po -o wide
kubectl -n "$ns" describe pod "$pod"
kubectl -n "$ns" get events --sort-by=.metadata.creationTimestamp
kubectl -n "$ns" get pods --field-selector=status.phase=Pending
```

Read **Events** for scheduling and pull errors. Read **Last State** for a terminated container.
A Pod can be running while one container repeatedly restarts. The phase filter above only matches the Pod phase.

## Logs

```bash
# Last ten minutes from one container
kubectl -n "$ns" logs "$pod" -c "$container" --since=10m --timestamps

# Previous instance of that container in this Pod
kubectl -n "$ns" logs "$pod" -c "$container" --previous

# Follow one container
kubectl -n "$ns" logs -f "$pod" -c "$container" --tail=50

# Compare replicas and keep the source on each line
kubectl -n "$ns" logs -l "app=$app" --all-containers=true --prefix --tail=30
```

If the Pod was replaced, check your central log store for the old Pod name. Redact sensitive values before sharing output.

## Networking

Follow the request from **Service port → target port → ready Pod IP**.

```bash
kubectl -n "$ns" get svc "$app" -o wide
kubectl -n "$ns" describe svc "$app"
kubectl -n "$ns" get pods --show-labels -o wide
kubectl -n "$ns" get endpointslices -l "kubernetes.io/service-name=$app" -o yaml
kubectl -n "$ns" get networkpolicy,ingress
```

1. **No addresses?** Check the selector against Pod labels in the same namespace. A Service without a selector needs separately managed endpoints.
2. **Addresses present?** Check `conditions.ready` and compare the endpoint port with the port the application listens on.
3. **Still timing out?** Test from the affected client. Check DNS, client egress and server ingress.

For an HTTP Service exposing port 80, open a local tunnel and visit [localhost:8080](http://127.0.0.1:8080). Stop it with Ctrl+C.

```bash
kubectl -n "$ns" port-forward "svc/$app" 8080:80
```

This reaches a selected Pod through the API server. It bypasses the normal Service IP path.

## Rollouts

```bash
kubectl -n "$ns" rollout status "deployment/$app" --timeout=90s
kubectl -n "$ns" rollout history "deployment/$app"
kubectl -n "$ns" describe deployment "$app"
kubectl -n "$ns" get rs --sort-by=.metadata.creationTimestamp
```

A timeout stops the local wait. The controller can still be rolling out the change.

<details>
<summary>Change a Deployment · writes to the cluster</summary>

Choose one action. Check the context and any GitOps or autoscaling controller first.

| Intent | Command |
| --- | --- |
| Restart Pods under the configured strategy | `kubectl -n "$ns" rollout restart "deployment/$app"` |
| Set the replica count | `kubectl -n "$ns" scale "deployment/$app" --replicas=3` |
| Restore a retained Pod template revision | `kubectl -n "$ns" rollout undo "deployment/$app" --to-revision=2` |

Check rollout status again. Rolling back a Pod template does not restore an external database or the contents of a ConfigMap.

</details>

## Resources

```bash
kubectl top nodes
kubectl -n "$ns" top pod "$pod" --containers
kubectl -n "$ns" describe pod "$pod"
kubectl -n "$ns" get resourcequota,limitrange
kubectl -n "$ns" get hpa
```

- **Requests** inform scheduling. A Pod can stay Pending even when current CPU usage is low.
- **Limits** constrain usage. CPU can be throttled and a container exceeding its memory limit can be killed.
- **top** requires the resource metrics API. A recent sample can miss a memory spike before a restart.

## Storage

```bash
kubectl -n "$ns" get pvc
kubectl get storageclass
kubectl get pv
claim=data
kubectl -n "$ns" describe pvc "$claim"
```

With `WaitForFirstConsumer`, binding can wait for a Pod that uses the claim. Check the consuming Pod's scheduling events before changing storage.

## RBAC

Check the current identity and test the exact operation that failed.

```bash
kubectl auth whoami
kubectl -n "$ns" auth can-i list pods
kubectl -n "$ns" auth can-i get pods --subresource=log
kubectl -n "$ns" auth can-i patch deployments.apps
kubectl -n "$ns" get rolebindings
```

Listing Pods and reading their logs are separate permissions. If listing works and logs return `Forbidden`, check `get` on `pods/log`.

## YAML

Generate a starter manifest locally. The first command writes a local file, so choose an unused filename.

```bash
kubectl -n "$ns" create deployment demo --image=nginx:stable-alpine --dry-run=client -o yaml > demo.yaml
kubectl explain deployment.spec.template.spec.containers
kubectl -n "$ns" apply --dry-run=server -f demo.yaml
kubectl -n "$ns" diff -f demo.yaml
```

`diff` returns **0** for no changes, **1** for differences and **>1** for errors. Review the diff before applying.

**Write to the cluster** with `kubectl -n "$ns" apply -f demo.yaml` only when ready.

## Output

```bash
# Pod placement and IPs
kubectl -n "$ns" get po -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP'

# One row per Deployment with all container images
kubectl -n "$ns" get deploy -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.template.spec.containers[*].image}{"\n"}{end}'

# Find available resource names and short forms
kubectl api-resources --namespaced=true
```

## Study guides

[KCNA](#kcna) · [KCSA](#kcsa) · [CKNE](#ckne) · [CNCF exam curricula](https://github.com/cncf/curriculum)

### KCNA

**Kubernetes and Cloud Native Associate**

Trace a Deployment from the API server to a running container. Identify the controller that maintains replicas, the scheduler that chooses a node and the kubelet that starts the workload through the container runtime.

[CNCF exam guide](https://www.cncf.io/training/certification/kcna/) · [Learn Kubernetes basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [Cluster components](https://kubernetes.io/docs/concepts/overview/components/) · [Cloud native glossary](https://glossary.cncf.io/)

**Lab** · [Explain why a Pod stays Pending](practice.md#scheduling)

<details>
<summary>Why can a replacement Pod appear after a Pod is deleted?</summary>

A ReplicaSet compares the desired replica count with the Pods it manages. If the count falls short, it requests a new Pod. The replacement gets a new identity.

</details>

### KCSA

**Kubernetes and Cloud Security Associate**

Separate identity, permissions and admission checks. Trace a request from a service account to a RoleBinding, then compare the Baseline and Restricted Pod Security Standards.

[CNCF exam guide](https://www.cncf.io/training/certification/kcsa/) · [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) · [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [Security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)

**Lab** · [Diagnose missing log access](practice.md#log-access)

<details>
<summary>Why can a reader list Pods but get Forbidden when requesting logs?</summary>

The API checks access to pods/log separately. Check the get verb on that subresource in the target namespace before changing any roles.

</details>

### CKNE

**Certified Kubernetes Network Engineer**

Trace a request from a client Pod through DNS and a Service to a ready backend. Check the Service selector, EndpointSlice addresses and target port. Then inspect client egress and server ingress policies.

[CNCF exam guide](https://www.cncf.io/training/certification/ckne/) · [Debug DNS resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/) · [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

**Lab** · [Repair a Service with no backends](lab.md)

<details>
<summary>Why can port-forward work while an in-cluster request times out?</summary>

The tunnel reaches a selected Pod through the API server. Test from the affected client to exercise cluster DNS, the Service IP and the network policies on the actual path.

</details>

[Back to top](#kubernetes-cheat-sheet) · [kubectl reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) · [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) · [Log options](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
