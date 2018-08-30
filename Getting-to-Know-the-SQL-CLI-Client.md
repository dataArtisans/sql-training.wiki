# Tables

You can list the available tables of the CLI client by running

```bash
Flink SQL> SHOW TABLES;
AreaCnts_sink
TaxiRides
TenMinPsgCnts_sink
```

The training setup features a built-in streaming table `TaxiRides`.

To inspect the schema of the table run

```bash
Flink SQL> DESCRIBE TaxiRides;
root
 |-- rideId: Long
 |-- taxiId: Long
 |-- driverId: Long
 |-- isStart: Boolean
 |-- lon: Float
 |-- lat: Float
 |-- rowTime: TimeIndicatorTypeInfo(rowtime)
 |-- psgCnt: Integer
`````

# Functions

# Views


