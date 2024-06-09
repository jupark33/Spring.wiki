* elasticSearch docker 설치  
```console
docker run -d -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name esTest elasticsearch:7.1.1
```
* kibana docker 설치  
```console
docker run -d --link esTest:elasticsearch -p 5601:5601 --name kibana docker.elastic.co/kibana/kibana:7.1.1
```
* springboot를 이용한 elasticsearch에 document 추가  
[ElasticSearch에 Document 추가](https://github.com/jupark33/esClient.git)