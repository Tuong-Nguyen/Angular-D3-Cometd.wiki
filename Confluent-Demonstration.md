Confluent is a platform which bases on Kafka and add more functionalities on it.

This is similar to [Kafka Demonstration](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/wiki/Kafka---Demonstration)

## Start the server

* Zookeeper  

`./bin/zookeeper-server-start ./etc/kafka/zookeeper.properties`  

* Kafka  

`./bin/kafka-server-start ./etc/kafka/server.properties`  

* Schema  

`./bin/schema-registry-start ./etc/schema-registry/schema-registry.properties`  

* Rest Proxy  

`./bin/kafka-rest-start ./etc/kafka-rest/kafka-rest.properties`  

## Send and Receive data

* Producer  

`bin/kafka-console-producer --broker-list localhost:9092 --topic my_topic`  

* Consumer  

`bin/kafka-console-consume --bootstrap-server localhost:9092 --topic my_topic --from-beginning --zookeeper localhost:2181`  

