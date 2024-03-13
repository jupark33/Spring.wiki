호스트 : 맥북  
gitlab-ce : docker 컨테이너  
gitlab-runner : docker 컨테이너  
private repository : docker 컨테이너  
k3s : msa  
  
gitlab-ce 에 gitlab-runner 연동  

* spring boot app를 gitlab에 push  
* gitlab-runner로 docker image 빌드  
* private repositoru에 push  
* deployment.yaml 업데이트  
* argocd이 자동 감지하여 k3s에 pod 배포  

