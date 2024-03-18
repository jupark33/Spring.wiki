![](https://raw.githubusercontent.com/jupark33/Spring/master/k8s/SpringBoot%20cicd.png)

Ci 과정 종료 결과 슬랙 알림  
Argocd 과정 종료 결과 슬랙 알림  
Argocd 는 3분 마다 GitLab repository 의 변화를 polling 하는데 이를 없애려면 Argocd https 주소로 webhook 되도록 access token 으로 연결  
