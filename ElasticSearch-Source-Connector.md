* ElasticSearch 의 indices를 kafka topic에 적재한다.  
* index 마다 토픽 1개가 생성되며 index 내의 document들이 topic에 적재된다.  
  
* index를 생성하고, pk 역할을 할 수 있는 es_timestamp 필드를 생성한다.  
* 생성한 index에 document를 추가한다.  
![index생성 및 document추가](https://raw.githubusercontent.com/jupark33/Spring/master/kafka/9_es_src_cntr_%ED%86%A0%ED%94%BD%EC%A0%81%EC%9E%AC%EC%84%B1%EA%B3%B5%ED%95%9C_%EC%9D%B8%EB%8D%B1%EC%8A%A4%EC%83%9D%EC%84%B1%EB%B0%A9%EB%B2%95.jpg)  
  
* ElasticSearch Source Connector를 생성한다.  
* kafka topic에 ElasticSearch의 index내 document들이 적재된 것을 볼 수 있다.  
![index생성 및 document추가](https://raw.githubusercontent.com/jupark33/Spring/master/kafka/10_es_src_cntr_%ED%86%A0%ED%94%BD%EC%A0%81%EC%9E%AC%EC%84%B1%EA%B3%B5.jpg)  