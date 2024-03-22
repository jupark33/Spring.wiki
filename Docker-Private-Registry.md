## Docker Private Registry  

* 이미지 다운로드  
```console
docker pull registry   
```
  
* 실행  
```console
docker run -d --name registry --restart=always \  
-p 5050:5000 \  
-v D:/various_home/registry:/var/lib/registry \  
--network cicd  \  
registry:latest 
```

* http ( .docker/daemon.json )  
```json
{  
  "builder": { "gc": { "defaultKeepStorage": "20GB", "enabled": true } },  
  "experimental": false,  
  "features": { "buildkit": true }  
  "insecure-registries": ["host.docker.internal:5050"]  
}  
```
  
* 저장된 이미지 리스트 확인  
```console
curl localhost:5050/v2/_catalog	
```  
