LinkedIn System

![LinkedIn Data Architecture](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/LinkedIn%20Data%20Architecture.PNG)

Producer - Consumer - Topic.
![Kafka Messaging system](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Kafka%20messaging%20system.PNG)

![Message](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Message.PNG)
Broker - Zookeeper

![Apache Kafka System](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Apache%20Kafka%20system.PNG)

![Messaging System](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Messaging%20System.PNG)

Topic - Partition - Replication

Offset

+ append-only
+ order by time
+ immutable

Producer

```java
Properties props = new Properties();
props.put(“bootstrap.servers”, “BROKER-1:9092, BROKER-2:9093”);
props.put(“key.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);
props.put(“value.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);

public class KafkaProducerApp {
public static void main(String[] args){
Properties props = new Properties();
props.put(“bootstrap.servers”, “BROKER-1:9092, BROKER-2:9093”);
props.put(“key.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);
props.put(“value.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);
KafkaProducer myProducer = new KafkaProducer(props);
}
}
```
Consumer - Consumer Group

```java
Properties props = new Properties();
props.put(“bootstrap.servers”, “BROKER-1:9092, BROKER-2:9093”);
props.put(“key.deserializer”, “org.apache.kafka.common.serialization.StringDeserializer”);
props.put(“value.deserializer”, “org.apache.kafka.common.serialization.StringDeserializer”);

public class KafkaConsumerApp {
public static void main(String[] args){
Properties props = new Properties();
props.put(“bootstrap.servers”, “BROKER-1:9092, BROKER-2:9093”);
props.put(“key.deserializer”, “org.apache.kafka.common.serialization.StringDeserializer”);
props.put(“value.deserializer”, “org.apache.kafka.common.serialization.StringDeserializer”);
KafkaConsumer myConsumer = new KafkaConsumer(props);
}
}


// Set the topic subscription or partition assignments:
myConsumer.subscribe(topics);
myConsumer.assign(partitions);
try {
while (true) {
ConsumerRecords<String, String> records = myConsumer.poll(100);
// Your processing logic goes here...
}
finally {
myConsumer.close();
}
}
```