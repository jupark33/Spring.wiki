* 컨테이너 설명  
```console
docker describe gitlab
```

* 컨테이너 중지
```console
docker stop dkfhelkf
```

* 컨테이너 삭제  
```console
docker rm dkfhelkf
```

* Argocd 설치  
```console
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* Argocd 삭제
```console
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* POD 상태
```console
kubectl describe pod argocd-server-b8bd4f4b5-hq6dn -n argocd
```

* POD 내부 Shell
```console
kubectl exec -it argocd-server-56f7986dff-znzwc -n argocd -- bash
```
  
* docker 컨테이너 로그  
```console
docker logs -f --tail 30 [cotainer명]
```

* 특정 네트워크에 소속된 컨테이너 확인
```console
docker network inspect cp_default
```