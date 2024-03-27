* Argocd 설치  
```terminal
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* Argocd 삭제
```terminal
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* POD 상태
```terminal
kubectl describe pod argocd-server-b8bd4f4b5-hq6dn -n argocd
```

* POD 내부 Shell
```terminal
kubectl exec -it argocd-server-56f7986dff-znzwc -n argocd -- bash
```