# Writing to Kafka

* Compute number of passengers that left by taxi every 10 minutes and write the results to Kafka
* Table `TenMinPsgCnts_sink` is a sink table that represents a Kafka topic

```
Flink SQL> DESCRIBE TenMinPsgCnts_sink
root
 |-- cntStart: Timestamp
 |-- cntEnd: Timestamp
 |-- cnt: Long
```

## Read from Kafka Sink Topic

Start script to read from the Kafka sink topic.

```bash
docker-compose exec sql-client /opt/kafka-client/bin/kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic TenMinPsgCnts --from-beginning
```

## Reference Solution

[QUERY]()