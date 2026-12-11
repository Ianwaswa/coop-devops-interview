# payment-service

Payment servicee, running on port 8080 in `development` ns

## Deploy

```bash
kubectl apply -f payment-service.yaml
kubectl -n development rollout status deploy/payment-service
```

## Check

```bash
kubectl -n development get pods
kubectl -n development get endpoints payment-service
kubectl -n development run tmp --rm -it --image=busybox --restart=Never -- wget -qO- -S http://payment-service:8080
```

## Remove

```bash
kubectl delete -f payment-service.yaml
```