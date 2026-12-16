# Lab: the Pod is ready, but the Service has no backends

Find the mismatch, change one label in the Service selector and verify the result.
Use Bash, kubectl and a disposable local cluster such as kind with a working network plugin.
The cluster must be able to pull the nginx and BusyBox images.

### 1. Set up an isolated namespace

Check the context first. Run the remaining blocks in the same shell.

```bash
kubectl config current-context
```

```bash
ns="svc-lab-$RANDOM-$RANDOM"
kubectl create namespace "$ns"
```

Stop if creation fails. Only use a namespace you just created.

```bash
kubectl -n "$ns" create deployment web --image=nginx:stable-alpine
kubectl -n "$ns" rollout status deployment/web --timeout=90s
kubectl -n "$ns" expose deployment web --port=80 --target-port=80 --selector=app=website
```

Wait for the rollout to succeed. If it times out, check Pod events before continuing.

### 2. Trace the request

```bash
kubectl -n "$ns" get pods --show-labels
kubectl -n "$ns" get svc web -o wide
kubectl -n "$ns" get endpointslices -l kubernetes.io/service-name=web
kubectl -n "$ns" get pods -l app=website
```

Look at the Pod's **LABELS**, the Service's **SELECTOR** and the slice's **ENDPOINTS**.
Which Pods match the selector? Would changing the container port change that list?

<details>
<summary>Show the diagnosis and repair</summary>

The Deployment created Pods with `app=web`. The Service selects `app=website`, so it has no matching Pods.
Keep the Deployment as it is and update the Service.

```bash
kubectl -n "$ns" patch service web --type=merge -p '{"spec":{"selector":{"app":"web"}}}'
kubectl -n "$ns" get endpointslices -l kubernetes.io/service-name=web -w
```

Press Ctrl+C once a Pod IP appears. Test the Service from a temporary client in the same namespace.

```bash
kubectl -n "$ns" run client --image=busybox:1.36 --restart=Never --rm -i --command -- wget -qO- -T 5 http://web
```

Expect HTML containing **Welcome to nginx!**. The client uses cluster DNS and the Service address.
A successful port-forward alone would only tell you that a selected Pod responds through the tunnel.

</details>

### 3. Clean up

This deletes every resource in the lab namespace. Check the printed name first.

```bash
echo "$ns"
```

```bash
kubectl delete namespace "${ns:?Lab namespace is unset}"
```

[Back to the cheat sheet](README.md) · [Kubernetes guide to debugging Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
