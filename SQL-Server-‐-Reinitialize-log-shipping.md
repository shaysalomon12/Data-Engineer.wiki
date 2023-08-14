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
https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/remove-a-secondary-database-from-a-log-shipping-configuration-sql-server?view=sql-server-ver15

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

primary_database: **cetgroups3**
backup_directory: **\\\bsql\Log_Shipping\cetgroups3**
backup_share: **\\\bsql\Log_Shipping\cetgroups3**
backup_retention_period: **7200**

**Database Properties - cetgroups3**
![Picture1.png](/.attachments/Picture1-28744ab0-6f9f-4e21-bc85-75c0e033eb8a.png)

**Transaction Log Backup Settings**
![Picture2.png](/.attachments/Picture2-78ae90fc-3cab-4c91-871c-72ee6910ec90.png)

**Secondary Database Settings - Copy Files**
![Picture3.png](/.attachments/Picture3-4f4e8a0d-bc05-4a46-9839-0bf3c46a01c4.png)

**Secondary Database Settings - Restore Transaction Log**
![Picture4.png](/.attachments/Picture4-8834cf6a-be1e-4aa6-80d7-2994cf54246f.png)

**When done with configuration settings click "ok" and wait for the process to finish:**
<IMG  src="https://www.mssqltips.com/tipimages2/2301_image10.jpg"  alt="save log shipping configuration"/>

For a more detailed steps see here:
https://www.mssqltips.com/sqlservertip/2301/step-by-step-sql-server-log-shipping/
