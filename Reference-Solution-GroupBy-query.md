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