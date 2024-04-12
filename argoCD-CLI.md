* argoCD install
```console
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl get po -n argocd

// 외부 노출 NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}' 	
// 파드 내부 진입 
kubectl exec -it argocd-server-56f7986dff-znzwc -n argocd -- bash
// argocd 로그인
argocd login ip:port
```

* argoCD install
```console
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.9.9/manifests/install.yaml
```

* argoCD Uninstall
```console
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* admin pwd
```console
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" ;echo
```

* argocd pod 상태  
```console
kubectl get pods -n argocd
```

* argoCD 웹 접속 주소 
```console
kubectl describe svc argocd-server -n argocd
```

* argoCD 서버 컨테이너 내부 진입, argocd 로그인  
```console
kubectl exec -it argocd-server-difjkleknofw-kjfdd -n argocd -- bash
argocd login x.x.x.x:8080
```

* create namespace
```console
kubectl create namespace echo
```

* sample app 배포, (argoCD 서버 컨테이너 내부 진입, argocd 로그인 후)
```console
argocd app create sample-app --repo https://github.com/argoproj/argocd-example-apps.git --path guestbook --dest-server https://kubernetes.default.svc --dest-namespace default
argocd app sync sample-app
```

* sample app 접속
```console
kubectl get service -n default
kubectl port-forward svc/guestbook-ui 9090:80
```
![sample app 접속 화면](https://raw.githubusercontent.com/jupark33/Spring/master/k8s/3.guestbook%EC%A0%91%EC%86%8D.jpg)  

* create application
```console
argocd app create echo --repo http://host.docker.internal:9080/gitops/echo.git --path echo --dest-server https://kubernetes.default.svc --dest-namespace echo
```