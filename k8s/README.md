## 1. Start Local Cluster
bash
minikube start --driver=docker
kubectl apply -f k8s/
kubectl get pods
kubectl get services
minikube service notice-board-service
kubectl get pods
kubectl delete pod <pod-name>
kubectl delete pod notice-board-deployment-8644dc888b-jn29b
kubectl get pods
kubectl scale deployment notice-board-deployment --replicas=4
kubectl get pods