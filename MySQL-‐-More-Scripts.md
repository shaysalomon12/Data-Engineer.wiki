### Locking information (MySQL 8)
```sql
SELECT
  r.trx_id waiting_trx_id,
  trx.trx_started,
  lw.wait_started,
  lw.wait_age_secs wait_in_sec,
  trx.trx_wait_started,
  trx.trx_operation_state,
  r.trx_mysql_thread_id waiting_thread,
  r.trx_query waiting_query,
  b.trx_id blocking_trx_id,
  b.trx_mysql_thread_id blocking_thread,
  esc.sql_text blocking_sql_text,
  trx.trx_state,
  trx.trx_wait_started,
  b.trx_rows_locked rows_locked,
  b.trx_isolation_level,
  dl.object_schema locked_object_schema,
  dl.object_name locked_object_name,
  dl.partition_name locked_partition_name,
  dl.SUBPARTITION_NAME locked_subpartition_name,
  dl.index_name locke_index_name,
  dl.lock_type,
  dl.lock_mode,
  dl.lock_status
FROM       performance_schema.data_lock_waits w
INNER JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_engine_transaction_id
INNER JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_engine_transaction_id
LEFT JOIN performance_schema.events_statements_current esc ON esc.thread_id = w.blocking_thread_id
LEFT JOIN information_schema.innodb_trx trx ON trx.trx_id = r.trx_id
LEFT JOIN performance_schema.data_locks dl ON dl.ENGINE_TRANSACTION_ID = r.trx_id AND dl.LOCK_STATUS = 'waiting'
LEFT JOIN sys.innodb_lock_waits lw ON lw.waiting_trx_id = r.trx_id
;

```

### Deadlocks:

Set global parameter innodb_print_all_deadlocks=1

Deadlock information will be written to MySQL error log

### An InnoDB Deadlock Example
- https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-example.html

### Authenticating MySQL 8.0 (Enterprise) Against Active Directory
- [https://blog.pythian.com/authenticating-mysql-8-0-enterprise-active-directory/](https://eur03.safelinks.protection.outlook.com/?url=https%3A%2F%2Fblog.pythian.com%2Fauthenticating-mysql-8-0-enterprise-active-directory%2F&data=05%7C01%7CNaya5%40cet.ac.il%7C16ea5d4a87ad4f580cfc08dba7128f3a%7C89549929c3f447168ef40b2d475c2d50%7C0%7C0%7C638287470390497016%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=ag95b1e3md73HRRQI2YLBsnrFk8ChEyH%2FoXjzRxvIqs%3D&reserved=0)
- https://runops.wordpress.com/2015/03/19/how-to-setup-active-directory-authentication-in-mysql-running-on-linux/

