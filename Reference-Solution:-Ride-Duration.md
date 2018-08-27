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