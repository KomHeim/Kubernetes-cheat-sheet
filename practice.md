# Troubleshooting drills

Use a disposable local cluster with the default scheduler and RBAC, an administrator context and Bash. The RBAC drill requires permission to impersonate the lab service account. Run each block separately. Stop on setup errors.

```bash
kubectl config current-context
```

Create a fresh namespace. Keep the same shell for both drills. If creation fails, stop and choose another name.

```bash
ns="practice-$RANDOM-$RANDOM"
kubectl create namespace "$ns"
```

## Scheduling

The image is valid, yet no node accepts the Pod. Find the constraint without editing any nodes.

```bash
kubectl -n "$ns" create deployment site --image=nginx:stable-alpine
kubectl -n "$ns" patch deployment site --type=merge -p '{"spec":{"template":{"spec":{"nodeSelector":{"lab.example.com/pool":"missing"}}}}}'
kubectl -n "$ns" get pods -l app=site -o wide
kubectl -n "$ns" describe pods -l app=site
kubectl get nodes -L lab.example.com/pool
```

A previous replica may still be running. Find the Pending replica and read its FailedScheduling event. Which value would a node need?

<details>
<summary>Repair and verify</summary>

No node in a fresh cluster has the requested pool label. Remove only that requirement from the Pod template.

```bash
kubectl -n "$ns" patch deployment site --type=json -p '[{"op":"remove","path":"/spec/template/spec/nodeSelector/lab.example.com~1pool"}]'
kubectl -n "$ns" rollout status deployment/site --timeout=90s
kubectl -n "$ns" get pods -l app=site -o wide
```

The slash inside the label key is escaped as `~1` in JSON Pointer. Expect a ready replica with a node name. If the image pull fails, inspect the new events separately.

</details>

## Log access

A reader can list Pods but receives Forbidden when reading logs. Predict the two answers before running the permission checks.

```bash
kubectl -n "$ns" create serviceaccount reader
kubectl -n "$ns" create role reader --verb=get,list --resource=pods
kubectl -n "$ns" create rolebinding reader --role=reader --serviceaccount="$ns:reader"
sa="system:serviceaccount:$ns:reader"
kubectl -n "$ns" auth can-i list pods --as="$sa"
kubectl -n "$ns" auth can-i get pods --subresource=log --as="$sa"
```

Expect **yes**, then **no**. The second command exits nonzero. If both succeed, check for broader grants in the cluster.

<details>
<summary>Grant only the missing permission</summary>

```bash
kubectl -n "$ns" create role logs --verb=get --resource=pods/log
kubectl -n "$ns" create rolebinding logs --role=logs --serviceaccount="$ns:reader"
kubectl -n "$ns" auth can-i get pods --subresource=log --as="$sa"
kubectl -n "$ns" auth can-i delete pods --as="$sa"
```

Expect **yes**, then **no**. This grants access to logs throughout the lab namespace. No Pod deletion is attempted.

</details>

## Cleanup

Check the namespace name before deleting all lab resources.

```bash
echo "$ns"
```

```bash
kubectl delete namespace "${ns:?Missing lab namespace}"
```

[Back to the symptom guide](README.md)
