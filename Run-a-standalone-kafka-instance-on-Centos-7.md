# Installation

```
# install java
yum install java -y
 
# install zookeeper 
# https://stackoverflow.com/questions/41611275/how-to-install-zookeeper-as-service-on-centos-7
yum install https://archive.cloudera.com/cdh5/one-click-install/redhat/7/x86_64/cloudera-cdh-5-0.x86_64.rpm
  
yum install zookeeper -y
  
/bin/zookeeper-server start
  
# install kafka
wget http://apache.cs.utah.edu/kafka/0.10.2.1/kafka_2.12-0.10.2.1.tgz
  
tar -xvz kafka_2.12-0.10.2.1.tgz
  
mv kafka_2.12-0.10.2.1 /opt
  
cd /opt/kafka_2.12-0.10.2.1
  
./bin/kafka-server-start.sh -daemon ./config/server.properties
```

# Message producing and consuming examples
```
# in console 1
cd /opt/kafka_2.12-0.10.2.1
  
# create a topic
./bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
  
# list topics
./bin/kafka-topics.sh --list --zookeeper localhost:2181
  
# produce messages using the existing topic, test
./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
  
  
# in console 2
cd /opt/kafka_2.12-0.10.2.1
  
# cosnumer the message of the topic, test
./bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic test --from-beginning
```