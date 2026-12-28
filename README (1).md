# Nginx Autoscaling on Kubernetes (HPA)

Nginx deployment that scales automatically on CPU usage, using a Horizontal Pod Autoscaler and Metrics Server.

## Setup
- Cluster: 1 master node and 1 worker node (VMware)
- Metrics Server v0.7.2

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.7.2/components.yaml
kubectl edit deployment -n kube-system metrics-server
```

Add `--kubelet-insecure-tls` under the container `args` (lab use only).

## Deploy
Run from the folder that has these files:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

## Load test
```bash
kubectl run load-generator --image=busybox:1.28 --restart=Never -- sh -c 'while true; do wget -q -O- http://mynginx; done'
kubectl get hpa -w
```

Stop the load:

```bash
kubectl delete pod load-generator
```

## Result
Pods scaled from 1 to 8 under load, then back to 1 after the load was removed.

## Issue faced
HPA showed `<unknown>` because the container had no CPU request.

Fix:

```bash
kubectl set resources deployment mynginx --requests=cpu=100m
```

## Screenshots
![8 pods](scale-up.png)
![HPA events](events.png)
![Node metrics](top-nodes.png)
![Scale down](scale-down.png)

## Reference
Lab notes: https://github.com/singhnirbhai/kubernetes-tasks
