### Starting with MySQL 8:
- Table locks:

```sql
SELECT
  r.trx_id waiting_trx_id,
  r.trx_mysql_thread_id waiting_thread,
  r.trx_query waiting_query,
  b.trx_id blocking_trx_id,
  b.trx_mysql_thread_id blocking_thread,
  b.trx_query blocking_query,
  esc.sql_text blocking_sql_text,
  b.trx_rows_locked rows_locked,
  b.trx_isolation_level
FROM       performance_schema.data_lock_waits w
INNER JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_engine_transaction_id
INNER JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_engine_transaction_id
LEFT JOIN performance_schema.events_statements_current esc ON esc.thread_id = w.blocking_thread_id;
```

- Deadlocks:

Set global parameter innodb_print_all_deadlocks=1
Deadlock information will be written to MySQL error log
