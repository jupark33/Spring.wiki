* Kafka CLI  
```console
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic es_messages --from-beginning
kafka-console-consumer --bootstrap-server localhost:9092 --topic es_voice --from-beginning
 
kafka-console-consumer --bootstrap-server localhost:9092 --topic es_messages --max-messages 1 > file.out
```