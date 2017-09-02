Find duplicate records:
```
select count(*) from (SELECT MIN(ctid) as ctid, trade_date, company_id
        FROM historical_data
        GROUP BY company_id, trade_date HAVING COUNT(*) > 1) a;
```
Delete duplicate records:
```
delete from historical_data where ctid in (SELECT MIN(ctid) as ctid
        FROM historical_data
        GROUP BY company_id, trade_date HAVING COUNT(*) > 1);
```