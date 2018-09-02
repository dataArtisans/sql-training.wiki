In this session you will learn to how to write different kinds of queries on data streams.

# Time-based Queries

The following exercises process data based on the time when events have occurred. The queries consume an _append-only_ stream and produce an _append-only_ stream. Updates or deletions are not necessary.

## Windowed Ride Count

For continuously determining the city's taxi traffic situation, count the number of arriving and departing rides per area in a window of 5 minutes.

Please note that we are only interested in events that start or end in New York City.

Because we are not interested in areas with little activity, return only counts that include more than 5 events.

The output should look similar to:

```
                     area                         t                       cnt
                     46298     2013-01-01 00:05:00.0                         6
                     49282     2013-01-01 00:05:00.0                         6
                     45881     2013-01-01 00:05:00.0                         8
                     51781     2013-01-01 00:05:00.0                         8
                     49551     2013-01-01 00:05:00.0                         9
                     71191     2013-01-01 00:05:00.0                         6
                     47550     2013-01-01 00:10:00.0                         6
                     47789     2013-01-01 00:10:00.0                         6
                     54285     2013-01-01 00:10:00.0                        10
                     47288     2013-01-01 00:10:00.0                         6
                     51781     2013-01-01 00:10:00.0                        20
                     45548     2013-01-01 00:10:00.0                        16
                     46039     2013-01-01 00:10:00.0                        10
                     49300     2013-01-01 00:10:00.0                         7
                     51047     2013-01-01 00:10:00.0                        12
                     54035     2013-01-01 00:10:00.0                         6
                     47044     2013-01-01 00:10:00.0                         6
                     50041     2013-01-01 00:10:00.0                         6
                     53043     2013-01-01 00:10:00.0                         8
                     55537     2013-01-01 00:10:00.0                         6
                     46298     2013-01-01 00:10:00.0                        16
                     53546     2013-01-01 00:10:00.0                         6
```

The `t` column represents the end of every 5-minute window.

<details>
<summary>Click to see the solution.</summary>

```sql
SELECT
  toAreaId(lon, lat) AS area,
  TUMBLE_END(rowTime, INTERVAL '5' MINUTE) AS t,
  COUNT(*) AS cnt
FROM TaxiRides
WHERE isInNYC(lon, lat)
GROUP BY
  toAreaId(lon, lat),
  TUMBLE(rowTime, INTERVAL '5' MINUTE)
HAVING COUNT(*) > 5;
```

The query filters out events that do not start in New York City. It uses a tumbling window of 5 minutes on the `rowTime` time attribute. The result is grouped by the area id and the tumbling window. For every group, we return the area id, the end boundary of the window, and the aggregated count. We only return counts that are greater than 5.
</details>

## Compute the Ride Duration

In this exercise we want to compute the duration of taxi rides. For every ride, return the ride duration between start and end event in minutes. This means that we need join start event and end event based on the ride id.

Please note that we are only interested in events that start or end in New York City.

Because we don't want to wait forever for taxi rides that might have ended outside of New York City, allow for discarding start events with no end events from Flink's state. You can do this by declaring a time-windowed join that only matches events that arrive within 2 hours after a start event has arrived.

Use the provided `timeDiff` function to return the difference of two timestamps in milliseconds.

The output should look similar to:

```
                   rideId               durationMin
                        65                         0
                        77                         1
                        70                         1
                        94                         1
                        53                         2
                       117                         1
                       120                         1
                       207                         0
                         9                         2
                       362                         0
                       319                         0
                        15                         3
                        35                         3
                        43                         3
                        47                         3
                        50                         3
                       115                         2
```

<details>
<summary>Click to see the solution.</summary>

```sql
SELECT
  s.rideId,
  timeDiff(s.rowTime, e.rowTime) / 60000 AS durationMin
FROM
  (SELECT * FROM TaxiRides WHERE isStart AND isInNYC(lon, lat)) s,
  (SELECT * FROM TaxiRides WHERE NOT isStart AND isInNYC(lon, lat)) e
WHERE
  s.rideId = e.rideId AND
  e.rowTime BETWEEN s.rowTime AND s.rowTime + INTERVAL '2' HOUR;
```

This query performs a time-windowed join between two subqueries. The first subquery `s` returns the start events within New York City. The second subquery `e` returns the end events within New York City.

Both tables are joined on the `rideId` column. Additionally, the `WHERE` clause specifies time constraints between an end event and a start event. This ensures to only join two taxi rides if the end event arrives within 2 hours after the start event.

The resulting `durationMin` column contains the duration between both timestamps in minutes.
</details>

# Materializing Queries

The following exercises process data by continuously updating their results. Queries produce updates and/or deletions.

## Ride Count per Area and Hour of Day

In this exercise we want to count the total number of rides per area for every hour of a day.

Because we are interested in getting results as early as possible and might want to update results at a later point in time, use a materializing query. We could use a time-based query for this task, however, we would need to wait until an hour has passed in event-time for the first results.

Please note that we are only interested in events that start or end in New York City.

Use the provided `toAreaId` to convert coordinates to an area id. Use the built-in `CEIL` function to round timestamps to the next full hour.

Because we are not interested in areas with little activity, return only counts that include more than 60 events.

The output should look similar to:

```
                     area                         t                       cnt
                     45548     2013-01-01 01:00:00.0                       102
                     52543     2013-01-01 01:00:00.0                        71
                     51540     2013-01-01 01:00:00.0                        64
                     51780     2013-01-01 01:00:00.0                        69
                     50801     2013-01-01 01:00:00.0                       103
                     49551     2013-01-01 01:00:00.0                        92
                     46298     2013-01-01 01:00:00.0                        69
                     53283     2013-01-01 01:00:00.0                        66
                     48808     2013-01-01 01:00:00.0                        72
                     47293     2013-01-01 01:00:00.0                        68
                     50044     2013-01-01 01:00:00.0                        65
```

<details>
<summary>Click to see the solution.</summary>

```sql
SELECT
  toAreaId(lon, lat) AS area,
  CEIL(rowTime TO HOUR) AS t,
  COUNT(*) AS cnt
FROM TaxiRides
WHERE isInNYC(lon, lat)
GROUP BY
  toAreaId(lon, lat),
  CEIL(rowTime TO HOUR)
HAVING COUNT(*) > 60;
```

The query is a typical `SELECT FROM GROUP BY` query without any time operations. After filtering by rides in New York City, the result is grouped by area id and hour of the day (computed by the `CEIL(timestamp TO HOUR)` function). By using the `HAVING` clause, we only return counts that are greater than 60.

</details>

# Combining Time-based and Materializing Queries

The following exercises process data by continuously updating their results with input from time-based operations. Queries produce updates and/or deletions.

## Average Ride Duration per Area

This exercise extends the query used in the previous _Compute the Ride Duration_ exercise and is also similar to the _Ride Count per Area and Hour of Day_ exercise. Use the computed ride duration between start and end event by calculating the average ride duration per area in New York City. 

Again, you can join start event and end event based on the ride id and declare a time-windowed join that only matches events that arrive within 2 hours after a start event has arrived. Compute the duration average per area in minutes with the aid of the `toAreaId` and `timeDiff` function.

The output should look similar to:
```
                     area            avgDurationMin
                     54791                         0
                     50053                         1
                     46307                         1
                     56566                         2
                     58283                         1
                     48301                         0
                     51285                         2
                     71191                         0
                     54541                         0
                     44318                         3
                     55284                         3
                     43574                         3
                     53042                         3
                     58528                         3
                     51052                         2
                     55044                         2
```

<details>
<summary>Click to see the solution.</summary>

```sql
SELECT
  toAreaId(s.lon, s.lat) AS area,
  AVG(timeDiff(s.rowTime, e.rowTime) / 60000) AS avgDurationMin
FROM
  (SELECT * FROM TaxiRides WHERE isStart AND isInNYC(lon, lat)) s,
  (SELECT * FROM TaxiRides WHERE NOT isStart AND isInNYC(lon, lat)) e
WHERE
  s.rideId = e.rideId AND
  e.rowTime BETWEEN s.rowTime AND s.rowTime + INTERVAL '2' HOUR
GROUP BY
  toAreaId(s.lon, s.lat);
```

This query performs a time-windowed join between two subqueries. The first subquery `s` returns the start events within New York City. The second subquery `e` returns the end events within New York City.

Both tables are joined on the `rideId` column. Additionally, the `WHERE` clause specifies time constraints between an end event and a start event. This ensures to only join two taxi rides if the end event arrives within 2 hours after the start event.

Joined records are grouped by area id. A result updating average is calculated for all durations in an area.

</details>

# Bonus: Areas with Leaving People

In this exercise we want to return the areas where more than 10 people left in the last 10 minutes. Compute the area id and people count for each area.

Because the query should return a new row with an updated count whenever a new start event arrives, use a SQL `OVER` window (also known as SQL window functions).   

<details>
<summary>Click to see the solution.</summary>

```sql
SELECT
  areaId,
  peopleCnt
FROM
  (
    SELECT
      areaId,
      SUM(psgCnt) OVER w AS peopleCnt
    FROM
      (SELECT toAreaId(lon, lat) AS areaId, rowTime, psgCnt FROM TaxiRides WHERE isStart)
    WINDOW w AS (
      PARTITION BY areaId
      ORDER BY rowTime RANGE BETWEEN INTERVAL '10' MINUTE PRECEDING AND CURRENT ROW
    )
  )
WHERE peopleCnt > 10;
```

TODO

The subquery returns all start events with a converted area id. For every area id, the query computesaround the current row

</details>

* Areas from which at least 10 people left in the last 10 minutes [Reference Solution](Reference-Solution:-Areas-with-Leaving-People)