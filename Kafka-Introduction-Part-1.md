### **History of Kafka**

_Kafka was originally developed at LinkedIn and later open sourced in 2011 since then it has evolved and established itself as a very popular tool for building real-time data pipeline._

### **What is Kafka ?**

Kafka is a distributed streaming platform used to handle real-time data. 

Stream is nothing but a continuous flow of data or continuous stream of messages.

It is similar to messaging system. Messaging system contains following components.
1. Producer :- Producers are client applications they send some messages
2. Message Broker :- Brokers receive message from Broker and they store these messages.
3. Consumer :- Consumers read these messages and perform required operation.

 ![Sample-Messaging-System](https://github.com/katagimanjunath/kafka-tutorial/blob/main/message-broker.png)

This Messaging system looks simple but in the large organization there will be many source systems and multiple destination systems and when source and destination systems keep getting bigger and bigger we can not manage the data pipeline because some part of data pipeline keep breaking everyday.

![Data-Pipeline](https://github.com/katagimanjunath/kafka-tutorial/blob/main/Data-Pipeline.PNG)

To solve this issue, LinkedIn has developed highly scalable and fault tolerant messaging system called Kafka.

![Kafka-Digram](https://github.com/katagimanjunath/kafka-tutorial/blob/main/kafka-daigram.PNG) 

![Kafka-Official](https://github.com/katagimanjunath/kafka-tutorial/blob/main/kafka-official.PNG)

Producers will send messages to Kafka cluster and Kafka clusters are nothing but bunch brokers running in a group of computers or machines. Kafka clusters take message from producers and they store it. consumers read message from Kafka clusters and process it and they do whatever they want. consumers may send messages to downstream applications or modify the message and send them back to Kafka cluster for someone else to read the modified message.

### **Summary**

* _Kafka is a distributed streaming platform._
* _It can be used as enterprise messaging system._
* _It can be used for stream processing._
* _It also provides connectors to import and export bulk data from databases and other systems._
 