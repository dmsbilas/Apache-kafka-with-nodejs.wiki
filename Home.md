Welcome to the Apache-kafka-with-nodejs wiki!

For running Kafka and Zookeeper inside docker container, run following command: ### docker-compose up

To create a topic inside Kafka use following command: ### sudo docker exec -it kafka /opt/bitnami/kafka/bin/kafka-topics.sh --create --topic your-test-topic --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1



