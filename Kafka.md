## Example: LinkedIn Data Architecture

This image shows data architecture of LinkedIn Company which uses Kafka as communication mechanism:

![LinkedIn Data Architecture](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/LinkedIn%20Data%20Architecture.PNG)

## Producer - Consumer - Topic

**Producer**: Application which sends messages to Kafka system.  
**Consumer**: Application which receives messages from Kafka system.  
**Topic**: Message are categorized in Topic. Producer will send messages to a Topic and Consumer will receive them from the same topic.  

![Kafka Messaging system](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Kafka%20messaging%20system.PNG)

## Messages in a Topic

![Messages stored in a Topic](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Offset.PNG)

Topic will store messages with following characteristics:
* append-only (ie: cannot insert into the queue)
* order by time (ie: message are sorted)
* immutable (ie: Message cannot be updated after sent)

In the picture, the message 3 contains incorrect information. Producer must send message 6 as corrective information. It cannot update message 3 with correct information.

### Message information

The message has some information:
* Timestamp  
* ID: Message ID used by consumer for specified the offset  
* Data: message content in binary data.  

![Message](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Message.PNG)

## Broker - Zookeeper

**Broker**: Kafka server which consumer and producer connect for sending and receiving messages.
**Zookeeper**: Server for managing brokers for scalability.

![Apache Kafka System](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Apache%20Kafka%20system.PNG)

![Messaging System](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/wiki_images/Kafka/Messaging%20System.PNG)

## Topic Partition

A topic can be split into partitions. Each partition is handled by a broker (A broker can handle multiple partitions). Messages sent to this topic will be distributed in the partitions.

![Partition](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Partition.PNG)

How messages are distributed into Partions is discussed later.

![Topic with multiple Partitions](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Producer%20-%20Topic%20with%20multiple%20Partitions.PNG)

Each broker manages a partition.

## Topic Replication

Topic can be configured to be replicated in multiple Brokers. This increases the availability.

![Topic Replication](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Producer%20-%20Topic%20with%20Replicate.PNG)

# Producer

![Producer Internals](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Producer%20Internal.PNG)

```java

// Connection information
Properties props = new Properties();
props.put(“bootstrap.servers”, “BROKER-1:9092, BROKER-2:9093”);
props.put(“key.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);
props.put(“value.serializer”, “org.apache.kafka.common.serialization.StringSerializer”);

// Create an Producer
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
### Partitioning Strategy

This image shows how messages are distributed into partitions:

![Partitioning Strategy](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/angular2/Kafka/Producer%20Paritioning%20Strategy.PNG)

By default (if not specify), Round Robin is applied.
If producer specifies the partition to send the message, that partition is used.
If message key is specified, partitioner will parse the key to specify which partition to send the message. (The partitioner can be customed or a default is used)



## Consumer - Consumer Group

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
}
finally {
  myConsumer.close();
}
```