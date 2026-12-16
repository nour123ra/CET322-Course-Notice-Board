## 1. Start Local Cluster & Deploy

```bash
minikube start --driver=docker
kubectl apply -f k8s/
kubectl get pods
kubectl get services
```

## 2. Expose Application

```bash
kubectl port-forward service/notice-board-service 8080:5000
```

## 3. Self-Healing & Data Persistence Test (Stage 4)

```bash
kubectl delete pods -l app=notice-board
kubectl get pods
```

## 4. Horizontal Scaling

```bash
kubectl scale deployment notice-board-deployment --replicas=4
kubectl get pods
```