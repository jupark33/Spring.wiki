* 도커 이미지가 버전업 되면 k8s에 배포하기 위해 deployment.yaml 수정이 필요  
* 이 때 sed 명령어를 사용하면 되나 비효율적  
* configmap 을 수정하는 것도 비효율적  
* helm chart 를 사용하면 효율적으로 관리 가능  
