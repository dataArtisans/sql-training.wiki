In this session you will learn to how to write different kinds of queries on data streams.

# Time-based Queries

The following exercises aggregate data based on the time when events have occurred. The queries consume an _append-only_ stream and produce an _append-only_ stream. Updates or deletions are not necessary.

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

* Number of arriving and departing rides per area and 5 minutes [Reference Solution](Reference-Solution:-Ride-Count-per-5-Minutes)
* Compute length of all rides. 
[Reference Solution](Reference-Solution:-Ride-Duration)

# Materializing Queries

* Departing rides per area and hour of day [Reference Solution](Reference-Solution:-Ride-Count-per-Hour-of-Day)

# Combining Time-based and Materializing Queries

* Average ride length per hour [Reference Solution](Reference-Solution:-Average-Ride-Duration)

# Bonus

* Areas from which at least 10 people left in the last 10 minutes [Reference Solution](Reference-Solution:-Areas-with-Leaving-People)