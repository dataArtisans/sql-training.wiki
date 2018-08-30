```sql
INSERT INTO TenMinPsgCnts_sink 
SELECT 
  TUMBLE_START(rowTime, INTERVAL '10' MINUTE) AS cntStart, 
  TUMBLE_END(rowTime, INTERVAL '10' MINUTE) AS cntEnd,
  COUNT(*) AS cnt 
FROM TaxiRides 
GROUP BY TUMBLE(rowTime, INTERVAL '10' MINUTE);
```