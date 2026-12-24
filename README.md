# Lab 15 Git : Introduction à Kubernetes — Pods, Deployments et Services

Dépôt : `https://github.com/lahsainiyassine/lab15-git`

Définition et validation des manifests Kubernetes (`pod-nginx.yaml`, `deployment-nginx.yaml` avec 3 réplicas et `matchLabels`, `service-nginx.yaml`), commandes `kubectl` de déploiement, mise à l'échelle et auto-réparation.

## Commandes principales

```bash
kubectl apply --dry-run=client -f k8s/pod-nginx.yaml
kubectl apply -f k8s/deployment-nginx.yaml
kubectl scale deployment deployment-nginx --replicas=5
```

## Captures d'écran d'exécution

<img width="1920" height="1020" alt="01-kubectl-dry-run-validation" src="https://github.com/user-attachments/assets/f3db5502-86b7-4139-ad72-89f2d52efce6" />
<img width="1920" height="1020" alt="03-scaling-et-auto-reparation" src="https://github.com/user-attachments/assets/567e0413-875a-4d58-aeb6-1902d2805797" />
<img width="1920" height="1020" alt="02-manifests-pod-et-deployment" src="https://github.com/user-attachments/assets/26ea2577-2402-47a4-b4f1-4900bf29328b" />
