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

[Reference Solution]()