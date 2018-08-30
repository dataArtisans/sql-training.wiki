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

* [Query](Reference-Solution-Write-10-Minute-Counts-to-Kafka)

# Writing to Elasticsearch

* Compute the number of departing rides per area and write the results to Elasticsearch.
* Table `AreaCnts_sink` is a sink table that references an Elasticsearch index.

```
Flink SQL> DESCRIBE AreaCnts_sink;
root
 |-- areaId: Integer
 |-- cnt: Long
```

## Check Elasticsearch index

* Elasticsearch offers a REST API
* The index is automatically created once the query runs.

* Available indicies: [http://localhost:9200/_cat/indices?v](http://localhost:9200/_cat/indices?v)
* Details of `area-cnt` index: [http://localhost:9200/area-cnt](http://localhost:9200/area-cnt)
* Statistics of `area-cnt` index: [http://localhost:9200/area-cnt/_stats](http://localhost:9200/area-cnt/_stats)
* Peeking into the `area-cnt` index: [http://localhost:9200/area-cnt/_search](http://localhost:9200/area-cnt/_search)

* Area Count of Madison Square Garden (AreaId `49791`): [http://localhost:9200/area-cnt/_search?q=areaId:49791](http://localhost:9200/area-cnt/_search?q=areaId:49791)

## Reference Solution

* [Query](Reference-Solution-Write-Area-Counts-to-Elasticsearch)