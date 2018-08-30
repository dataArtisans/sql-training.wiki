```sql
INSERT INTO AreaCnts_sink
SELECT
  toAreaId(lon, lat) AS areaId,
  COUNT(*) AS cnt
FROM TaxiRides
GROUP BY toAreaId(lon, lat);
```