* ElasticSearch를 K8S에 설치할 때 Helm을 사용하면 편리하지만 설치되는 노드수가 많아서 메모리와 cpu가 많이 필요하다.  
* Docker를 이용하여 ElasticSearch를 설치하면 컨테이너 하나로 설치가 되므로, 해당 컨테이너를 POD로 생성할 수 있을 것 같다.  
* [ElasticSearch 설치](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-elasticsearch.html)  
* [Kibana 설치](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-kibana.html)
  
https://expertbeacon.com/deploying-elasticsearch-on-kubernetes-with-helm-the-complete-guide/  
  
https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-elasticsearch.html  
  
![es k8s](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/k8s/es_k8s.JPG)  
  
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: 
  name: esTest 
spec: 
  replicas: 1 
  selector: 
    matchLabels: 
      app: esTest 
  template: 
    metadata: 
      labels: 
        app: esTest 
    spec: 
      containers: 
      - name: esTest 
        image: elasticsearch:7.1.1 
        ports:
        - containerPort: 9200
          protocol: TCP
        - containerPort: 9300
          protocol: TCP
        env: 
        - name: discovery.type 
          value: "single-node"
```