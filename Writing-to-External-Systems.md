Flink SQL and the SQL CLI client support the `INSERT INTO` clause to write the result of a `SELECT` query into a table. The Table must have been previously registered as a _sink table_. The training environment provides two sink tables, `TenMinPsgCnts_sink` and `AreaCnts_sink`, which are described in more details [here](../Getting-to-Know-the-SQL-CLI-Client#sink-tables).

# Writing to Kafka

For this exercise, please compute every 10 minutes the number of passengers that started a taxi ride within the last 10 minutes and write the result to the `TenMinPsgCnts_sink` table to Kafka.

The schema of the query result must exactly match with the schema of the result table. The schema of the `TenMinPsgCnts_sink` table is shown below.

```
Flink SQL> DESCRIBE TenMinPsgCnts_sink
root
 |-- cntStart: Timestamp
 |-- cntEnd: Timestamp
 |-- cnt: Long
```

You can run the following command (from the folder with the `docker-compose.yml` file) to print what was a query writes to the Kafka sink topic.

```bash
docker-compose exec sql-client /opt/kafka-client/bin/kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic TenMinPsgCnts --from-beginning
```

The result is encoded as JSON and should look as follows.

```bash
{"cntStart":1356998400000,"cntEnd":1356999000000,"cnt":2864}
{"cntStart":1356999000000,"cntEnd":1356999600000,"cnt":6884}
{"cntStart":1356999600000,"cntEnd":1357000200000,"cnt":9391}
{"cntStart":1357000200000,"cntEnd":1357000800000,"cnt":10158}
{"cntStart":1357000800000,"cntEnd":1357001400000,"cnt":10702}
{"cntStart":1357001400000,"cntEnd":1357002000000,"cnt":10817}
{"cntStart":1357002000000,"cntEnd":1357002600000,"cnt":10958}
{"cntStart":1357002600000,"cntEnd":1357003200000,"cnt":10946}

```

<details>
<summary>Click to see the solution.</summary>

----
```sql
INSERT INTO TenMinPsgCnts_sink 
SELECT 
  TUMBLE_START(rowTime, INTERVAL '10' MINUTE) AS cntStart, 
  TUMBLE_END(rowTime, INTERVAL '10' MINUTE) AS cntEnd,
  COUNT(*) AS cnt 
FROM TaxiRides 
GROUP BY TUMBLE(rowTime, INTERVAL '10' MINUTE);
```

----
</details>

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