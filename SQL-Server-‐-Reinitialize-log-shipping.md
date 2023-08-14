# 1. Removing Current Log Shipping Configuration

## **On the Primary Server (USSQL)**
This will generate the commands to run on the primary server:


``` sql
select STEP1='USE master;' + CHAR(13) +
             'EXEC master.dbo.sp_delete_log_shipping_primary_secondary'    + char(13) +
             ' @primary_database = N'   + '''' + a.primary_database + '''' + char(13) +
             ',@secondary_server = N'   + '''' + '<secondary_server_ip>' + ''''  + char(13) +
             ',@secondary_database = N' + '''' + a.primary_database + '''' + char(13)
      ,STEP2='USE master;' + CHAR(13) +
             'EXEC master.dbo.sp_delete_log_shipping_primary_database @database= N' 
              + '''' + a.primary_database + '''' + char(13) 
,* 
from msdb.dbo.log_shipping_primary_databases a
where primary_database = '<database_name>';
```

Or use this link
- https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/remove-a-secondary-database-from-a-log-shipping-configuration-sql-server?view=sql-server-ver15

For example, to reinitialize Log Shipping for cetgroups3:

Verify cetgroups3 settings:
``` sql
select * from msdb.dbo.log_shipping_primary_databases;
```

``` sql
select STEP1='USE master;' + CHAR(13) +
             'EXEC master.dbo.sp_delete_log_shipping_primary_secondary'    + char(13) +
             ' @primary_database = N'   + '''' + a.primary_database + '''' + char(13) +
             ',@secondary_server = N'   + '''' + 'bsql' + ''''  + char(13) +
             ',@secondary_database = N' + '''' + a.primary_database + '''' + char(13)
      ,STEP2='USE master;' + CHAR(13) +
             'EXEC master.dbo.sp_delete_log_shipping_primary_database @database= N' 
              + '''' + a.primary_database + '''' + char(13) 
,* 
from msdb.dbo.log_shipping_primary_databases a
where primary_database = 'cetgroups3';
```

We will get:

``` sql
-- STEP1:
USE master;
GO
EXEC master.dbo.sp_delete_log_shipping_primary_secondary
 @primary_database = N'cetgroups3'
,@secondary_server = N'bsql'
,@secondary_database = N'cetgroups3';
GO

-- STEP2:
USE master;
GO
EXEC master.dbo.sp_delete_log_shipping_primary_database @database= N'cetgroups3';
GO
```


Verify cetgroups3 was removed from settings:
``` sql
select * from msdb.dbo.log_shipping_primary_databases;
```

## **On the Secondary Server (BSQL):**

Verify existing settings for cetgroups3 and remove it:
``` sql
USE master; 
GO

select * from msdb.dbo.log_shipping_secondary_databases;
exec sp_delete_log_shipping_secondary_database @secondary_database = N'cetgroups3';
GO
```

Verify cetgroups3 settings are removed:
``` sql
select * from msdb.dbo.log_shipping_secondary_databases;
```


# 2. Setting New Log Shipping Configuration

Once all Log Shipping settings for the database are removed, it's time to configure a new Log Shipping.

## **On the Primary Server (USSQL)**
Connect to Primary Server, expand databases, right click the database we want to configure for Log Shipping and choose properties.
Go to "Transaction Log Shipping" and start configuring Log Shipping:

* primary_database: `cetgroups3`
* backup_directory: `\\bsql\Log_Shipping\cetgroups3`
* backup_share: `\\bsql\Log_Shipping\cetgroups3`
* backup_retention_period: **7200**

**Database Properties - cetgroups3**

![Picture1](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/65c1b0a0-5412-4a12-b839-5173cd6c2414)


**Transaction Log Backup Settings**

![Picture2](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/76d6b2dd-de3e-4306-81c8-244b64c80e96)

**Secondary Database Settings - Copy Files**

![Picture3](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/6aca763c-bc93-4a51-ace7-cc375c708a73)

**Secondary Database Settings - Restore Transaction Log**

![Picture4](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/42ebbb25-34df-4022-bbad-76795b5f260f)

**When done with configuration settings click "ok" and wait for the process to finish:**

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/d11eef64-8788-43d7-8ab6-85bd2c26b2bf)

For a more detailed steps see here:
- https://www.mssqltips.com/sqlservertip/2301/step-by-step-sql-server-log-shipping/
