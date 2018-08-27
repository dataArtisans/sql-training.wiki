```sql
SELECT
  areaId,
  peopleCnt
FROM
  (SELECT
    areaId,
    SUM(psgCnt) OVER w AS peopleCnt
  FROM
    (SELECT toAreaId(lon, lat) AS areaId, rowTime FROM TaxiRides WHERE isStart)
  WINDOW w AS (PARTITION BY areaId ORDER BY rowTime RANGE BETWEEN INTERVAL '10' MINUTE PRECEDING AND CURRENT ROW))
WHERE cnt > 10;
```