# Command index

[Symptom guide](README.md) · [Print edition](docs/kubernetes.pdf)

Replace the sample values in Bash. Commands assume a recent kubectl and the required API permissions. Metrics need a metrics provider.

```bash
ns=default app=web pod=web-example container=nginx node=worker-1 claim=data job=check
```

## Context

| Task | Command |
| --- | --- |
| Confirm the target cluster | `kubectl config current-context` |
| List contexts and default namespaces | `kubectl config get-contexts` |
| List namespaces | `kubectl get namespaces` |
| Check client and server versions | `kubectl version` |
| Locate the control plane | `kubectl cluster-info` |
| List supported API versions | `kubectl api-versions` |
| Look up short names | `kubectl api-resources` |
| Find cluster-scoped resources | `kubectl api-resources --namespaced=false` |
| List resources supporting watch | `kubectl api-resources --verbs=watch` |
| Check the API server readiness endpoint | `kubectl get --raw='/readyz?verbose'` |

## Pods

| Task | Command |
| --- | --- |
| Find a missing Pod across namespaces | `kubectl get pods -A -o wide` |
| Match the application label | `kubectl -n "$ns" get pods -l "app=$app"` |
| Inspect readiness and restart events · ImagePullBackOff | `kubectl -n "$ns" describe pod "$pod"` |
| Find Pending Pods | `kubectl -n "$ns" get pods --field-selector=status.phase=Pending` |
| Find failed Pods | `kubectl -n "$ns" get pods --field-selector=status.phase=Failed` |
| Find Pods without an app label | `kubectl -n "$ns" get pods -l '!app'` |
| Watch Pod transitions | `kubectl -n "$ns" get pods -w` |
| Follow warning events | `kubectl -n "$ns" events --types=Warning --watch` |
| Isolate events for one Pod | `kubectl -n "$ns" events --for "pod/$pod"` |
| Show container names | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.containers[*].name}{"\n"}'` |
| List init containers | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.initContainers[*].name}{"\n"}'` |
| Check the last termination reason · OOMKilled | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}{"\n"}'` |
| Wait for readiness | `kubectl -n "$ns" wait --for=condition=Ready "pod/$pod" --timeout=60s` |
| Find the owning controller | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.metadata.ownerReferences[*].name}{"\n"}'` |

## Logs

| Task | Command |
| --- | --- |
| Read the previous instance · CrashLoopBackOff | `kubectl -n "$ns" logs "$pod" -c "$container" --previous` |
| Follow the last 50 lines | `kubectl -n "$ns" logs -f "$pod" -c "$container" --tail=50` |
| Correlate timestamps | `kubectl -n "$ns" logs "$pod" -c "$container" --since=10m --timestamps` |
| Compare replicas | `kubectl -n "$ns" logs -l "app=$app" --all-containers=true --prefix --tail=30` |
| Read a Job log | `kubectl -n "$ns" logs "job/$job"` |
| List recent events by creation time | `kubectl -n "$ns" get events --sort-by=.metadata.creationTimestamp` |

## Networking

| Task | Command |
| --- | --- |
| Check the Service selector · timeout | `kubectl -n "$ns" get svc "$app" -o wide` |
| Check the target port | `kubectl -n "$ns" describe svc "$app"` |
| Compare labels and Pod IPs | `kubectl -n "$ns" get pods --show-labels -o wide` |
| Inspect EndpointSlice readiness · no backends | `kubectl -n "$ns" get endpointslices -l "kubernetes.io/service-name=$app" -o yaml` |
| List ingress routes | `kubectl -n "$ns" get ingress -o wide` |
| Find available ingress classes | `kubectl get ingressclass` |
| Review traffic isolation | `kubectl -n "$ns" describe networkpolicy` |
| Locate the cluster DNS Service | `kubectl -n kube-system get svc kube-dns` |
| Check DNS backends | `kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns` |
| Open a local tunnel · stop with Ctrl+C | `kubectl -n "$ns" port-forward "svc/$app" 8080:80` |

## Rollouts

| Task | Command |
| --- | --- |
| Wait for deployment completion | `kubectl -n "$ns" rollout status "deployment/$app" --timeout=90s` |
| Review retained revisions | `kubectl -n "$ns" rollout history "deployment/$app"` |
| Investigate stalled progress | `kubectl -n "$ns" describe deployment "$app"` |
| Order ReplicaSets by age | `kubectl -n "$ns" get rs --sort-by=.metadata.creationTimestamp` |
| Compare desired and ready replicas | `kubectl -n "$ns" get deploy,rs,po -o wide` |
| Inspect disruption budgets | `kubectl -n "$ns" get pdb` |
| List autoscalers | `kubectl -n "$ns" get hpa` |
| Check a StatefulSet rollout | `kubectl -n "$ns" rollout status "statefulset/$app" --timeout=60s` |
| Find DaemonSets with missing replicas | `kubectl get daemonsets -A` |

## Storage

| Task | Command |
| --- | --- |
| List claims | `kubectl -n "$ns" get pvc` |
| Check provisioning events | `kubectl -n "$ns" describe pvc "$claim"` |
| Check reclaim policies | `kubectl get pv` |
| Inspect volume binding modes | `kubectl get storageclass` |
| Find installed CSI drivers | `kubectl get csidrivers` |
| Inspect volume attachments | `kubectl get volumeattachments` |
| List claims mounted by a Pod | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.volumes[*].persistentVolumeClaim.claimName}{"\n"}'` |

## CKA

A Pod stays Pending. Compare requests with allocatable capacity, then check taints, affinity and volume binding. Metrics show usage, while the scheduler accounts for requests.

| Task | Command |
| --- | --- |
| Identify unhealthy nodes | `kubectl get nodes -o wide` |
| Inspect node pressure and allocatable resources | `kubectl describe node "$node"` |
| Check scheduling taints | `kubectl get node "$node" -o jsonpath='{.spec.taints}{"\n"}'` |
| List Pods on a node | `kubectl get pods -A --field-selector="spec.nodeName=$node"` |
| Check system components | `kubectl -n kube-system get pods -o wide` |
| Review warning events cluster-wide | `kubectl events -A --types=Warning` |
| Rank nodes by CPU | `kubectl top nodes --sort-by=cpu` |
| Rank Pods by memory | `kubectl top pods -A --sort-by=memory` |
| Inspect container pressure · OOMKilled | `kubectl -n "$ns" top pod "$pod" --containers` |
| Check quota consumption | `kubectl -n "$ns" describe resourcequota` |
| Find default resource limits | `kubectl -n "$ns" describe limitrange` |
| Find node heartbeat leases | `kubectl -n kube-node-lease get leases` |
| Review cluster API availability | `kubectl get apiservices` |
| Inspect supported affinity rules | `kubectl explain pod.spec.affinity` |
| Look up topology spread constraints | `kubectl explain pod.spec.topologySpreadConstraints` |

## CKAD

Draft manifests with client dry runs. Add a readiness probe, validate the file on the server and review the diff before applying. Use an existing demo.yaml for the last two commands.

| Task | Command |
| --- | --- |
| Generate Deployment YAML | `kubectl -n "$ns" create deployment demo --image=nginx:stable-alpine --dry-run=client -o yaml` |
| Draft a one-shot Pod | `kubectl -n "$ns" run ping --image=busybox:1.36 --restart=Never --dry-run=client -o yaml --command -- echo ok` |
| Draft a ConfigMap | `kubectl -n "$ns" create configmap settings --from-literal=MODE=test --dry-run=client -o yaml` |
| Draft a Job | `kubectl -n "$ns" create job check --image=busybox:1.36 --dry-run=client -o yaml -- date` |
| Draft a scheduled Job | `kubectl -n "$ns" create cronjob clock --image=busybox:1.36 --schedule='*/5 * * * *' --dry-run=client -o yaml -- date` |
| Draft a ClusterIP Service | `kubectl -n "$ns" create service clusterip web --tcp=80:8080 --dry-run=client -o yaml` |
| Find suspended schedules | `kubectl -n "$ns" get cronjobs` |
| Inspect Job completions | `kubectl -n "$ns" get jobs` |
| Investigate Job retries | `kubectl -n "$ns" describe job "$job"` |
| Wait for a Job to complete | `kubectl -n "$ns" wait --for=condition=complete "job/$job" --timeout=60s` |
| List ConfigMap names | `kubectl -n "$ns" get configmaps -o name` |
| Look up probe thresholds | `kubectl explain pod.spec.containers.readinessProbe` |
| Review startup probe fields | `kubectl explain pod.spec.containers.startupProbe` |
| Inspect lifecycle hooks | `kubectl explain pod.spec.containers.lifecycle` |
| Look up rolling update options | `kubectl explain deployment.spec.strategy.rollingUpdate` |
| Validate a local manifest on the server | `kubectl -n "$ns" apply --dry-run=server -f demo.yaml` |
| Preview changes to a manifest | `kubectl -n "$ns" diff -f demo.yaml` |

## CKS

Start with the exact denied operation. Compare the workload identity with your own, then check bindings and Pod security settings. An omitted setting can inherit a default.

| Task | Command |
| --- | --- |
| Confirm your current identity | `kubectl auth whoami` |
| Check Pod list access · Forbidden | `kubectl -n "$ns" auth can-i list pods` |
| Check log access · Forbidden | `kubectl -n "$ns" auth can-i get pods --subresource=log` |
| Check Deployment patch permission | `kubectl -n "$ns" auth can-i patch deployments.apps` |
| List effective namespace permissions | `kubectl -n "$ns" auth can-i --list` |
| Review namespace bindings | `kubectl -n "$ns" get rolebindings -o wide` |
| Review namespace roles | `kubectl -n "$ns" describe roles` |
| Identify the Pod service account | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.serviceAccountName}{"\n"}'` |
| List service accounts | `kubectl -n "$ns" get serviceaccounts` |
| Check Pod Security Admission labels | `kubectl get namespace "$ns" --show-labels` |
| Review Pod security settings | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.securityContext}{"\n"}'` |
| Review per-container security settings | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.spec.containers[*].securityContext}{"\n"}'` |
| Compare running image IDs | `kubectl -n "$ns" get pod "$pod" -o jsonpath='{.status.containerStatuses[*].imageID}{"\n"}'` |
| Inspect resource isolation policy | `kubectl -n "$ns" get networkpolicy -o yaml` |
| Look up seccomp profile options | `kubectl explain pod.spec.securityContext.seccompProfile` |
| Inspect supported Linux capability fields | `kubectl explain pod.spec.containers.securityContext.capabilities` |
| List validating admission policies | `kubectl get validatingadmissionpolicies` |
| Review policy bindings | `kubectl get validatingadmissionpolicybindings` |
