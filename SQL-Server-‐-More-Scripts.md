### Find Unused Databases in SQL Server:
- https://www.mssqltips.com/sqlservertip/6876/how-to-find-unused-databases-in-sql-server/

### Ola Hallengren’s free database maintenance scripts
- https://ola.hallengren.com/

### SQL Server database backup history and no backups:
- https://www.mssqltips.com/sqlservertip/1601/script-to-retrieve-sql-server-database-backup-history-and-no-backups/

### Create CPU stress
```sql
declare @i int = 0;

while @i < 1000000000 
begin
	SELECT /* Test for Performance */
		SUM(CONVERT(BIGINT, o1.object_id) + CONVERT(BIGINT, o2.object_id) + CONVERT(BIGINT, o3.object_id) + CONVERT(BIGINT, o4.object_id))
	FROM sys.objects o1
	CROSS JOIN sys.objects o2
	CROSS JOIN sys.objects o3
	CROSS JOIN sys.objects o4
	
	-- Wait 5 sec
	WAITFOR DELAY '00:00:05';
	set @i = @i +1;
end
```

### Populate a table using while loop
```sql
create table demo123(id int, text varchar(100));

declare @i int = 1;

while @i < 100
begin
	INSERT INTO demo123 VALUES(@i, 'This is line no. ' + cast(@i AS varchar));
	-- WAITFOR DELAY '00:00:10';
	set @i = @i +1;
end
GO

select * from demo123;
```

### Databases Size
- https://database.guide/6-ways-to-check-the-size-of-a-database-in-sql-server-using-t-sql/

### Databases Details (The Blumin query)
```sql
SELECT
  server_name = CONVERT(sysname, SERVERPROPERTY('ServerName'))
, db.name AS database_name, db.recovery_model_desc
, database_size_mb = (SELECT SUM(size) FROM sys.master_files AS mf WHERE mf.database_id = db.database_id) / 128
, MAX(CASE WHEN type = 'D' THEN backup_start_date END) AS last_full_backup_start_date
, MAX(CASE WHEN type = 'I' THEN backup_start_date END) AS last_diff_backup_start_date
, MAX(CASE WHEN type = 'L' THEN backup_start_date END) AS last_log_backup_start_date
, MIN(bs.software_vendor_id) AS min_backup_software_vendor
, MAX(bs.software_vendor_id) AS max_backup_software_vendor
, MAX(bs.description) AS sample_backup_description
FROM sys.databases AS db
LEFT JOIN msdb..backupset AS bs ON bs.database_name = db.name
WHERE db.database_id > 4 AND db.state = 0 AND DATABASEPROPERTYEX(db.[name], 'Updateability') = 'READ_WRITE' AND db.name NOT IN ('SSISDB', 'ReportServerTempDB')
GROUP BY db.name, db.recovery_model_desc, db.database_id
;
```

### Datafiles size per Database
```sql
SELECT 
    db.name AS                                   [Database Name], 
    mf.name AS                                   [Logical Name], 
    mf.type_desc AS                              [File Type], 
    mf.physical_name AS                          [Path], 
    CAST((CAST(mf.Size AS BIGINT) * 8) / 1024.0 AS BIGINT) AS    [Initial Size (MB)], 
    'By '+IIF(
            mf.is_percent_growth = 1, CAST(mf.growth AS VARCHAR(10))+'%', CONVERT(VARCHAR(30), CAST(
        (mf.growth * 8
        ) / 1024.0 AS DECIMAL(18, 1)))+' MB') AS [Autogrowth], 
    IIF(mf.max_size = 0, 'No growth is allowed', IIF(mf.max_size = -1, 'Unlimited', CAST(
        (
                CAST(mf.max_size AS BIGINT) * 8
        ) / 1024 AS VARCHAR(30))+' MB')) AS      [MaximumSize]
FROM 
     sys.master_files AS mf
     INNER JOIN sys.databases AS db ON
            db.database_id = mf.database_id
ORDER BY 5 desc;
```

### Table size
```sql
EXEC sp_spaceused N'dbo.DevErrorLog';
```

### Batch copy between 2 tables in chuncks
```sql
Source table: [USSQL].[common].[dbo].[DevErrorLog] - (remote database)
Target table: [common].[dbo].[DevErrorLog_demo]    - (local database)  

select * from common.dbo.DevErrorLog_demo;

-- Batch INSERT
DECLARE 
	@Counter INT,
	@ID INT,
	@SQL NVARCHAR(MAX),
	@STEP INT

SET @ID=1
SET @STEP=10

-- Truncate table common.dbo.DevErrorLog_demo
truncate table common.dbo.DevErrorLog_demo;

WHILE (@ID <= 100)

BEGIN 
	
	-- Enable identity column insert
	SET IDENTITY_INSERT DevErrorLog_demo ON;

	-- Dynamic SQL to copy data between tables
	SET @SQL = 'insert into DevErrorLog_demo (
					[errorID],
					[exception],
					[errorCode],
					[errorGuid],
					[serverName],
					[clientIP],
					[domainName],
					[url],
					[timestamp],
					[isCetErrorPageDisplayed])
				select * from [USSQL].[common].[dbo].[DevErrorLog] where errorID between ' + CAST(@ID AS VARCHAR) + ' and  ' + CAST((@ID+@STEP-1) AS VARCHAR)
	
	PRINT @SQL;
	EXEC sys.[sp_executesql] @SQL
		
    SET @ID  = @ID+@STEP
	
END
```

### Populate demo table using while loop
```sql
create table demo123 (id int, text varchar(100));

DECLARE 
	@Counter INT,
	@ID INT,
	@SQL NVARCHAR(MAX),
	@STEP INT

SET @ID=100001
BEGIN TRAN
WHILE (@ID <= 200001)
	
	BEGIN 
	  insert into demo123 (id, text) values (@ID, 'This is line no ' + CAST(@ID AS VARCHAR))
	  SET @ID  = @ID+1
	END
COMMIT 


select count(*) from demo123;
select top 10 * from demo123;
``` 

### Disks used and free space
```sql
SELECT distinct(volume_mount_point) as 'Disk', 
  format(total_bytes/1048576, 'N') as 'Size (MB)', 
  format(available_bytes/1048576, 'N') as 'Free (MB)',
  format((select ((available_bytes/1048576* 1.0)/(total_bytes/1048576* 1.0) *100)), 'N') as 'Free %'
FROM sys.master_files AS f CROSS APPLY 
  sys.dm_os_volume_stats(f.database_id, f.file_id)
group by volume_mount_point, total_bytes/1048576, 
  available_bytes/1048576 order by 1;
```

### Blocking sessions
```sql
SELECT session_id, wait_duration_ms, wait_type, blocking_session_id 
FROM sys.dm_os_waiting_tasks 
WHERE blocking_session_id <> 0
GO
```

### Jobs
```sql
-- Currently running jobs - script 1
SELECT
	ja.job_id,
	ja.session_id,
	j.name AS job_name,
	ja.start_execution_date,      
	ISNULL(last_executed_step_id,0)+1 AS current_executed_step_id,
	Js.step_name,
	DATEDIFF(MINUTE, ja.start_execution_date, GETDATE()) AS Duration_min
FROM msdb.dbo.sysjobactivity ja 
LEFT JOIN msdb.dbo.sysjobhistory jh ON ja.job_history_id = jh.instance_id
JOIN msdb.dbo.sysjobs j ON ja.job_id = j.job_id
JOIN msdb.dbo.sysjobsteps js
	ON ja.job_id = js.job_id
	AND ISNULL(ja.last_executed_step_id,0)+1 = js.step_id
WHERE
	ja.session_id = (
	SELECT TOP 1 session_id FROM msdb.dbo.syssessions ORDER BY agent_start_date DESC
	)
-- AND j.name = @Job_Name
AND start_execution_date is not null
AND stop_execution_date is null;

-- Currently running jobs - script 2
 WITH
    CTE_Sysession (AgentStartDate)
    AS 
    (
        SELECT MAX(AGENT_START_DATE) AS AgentStartDate FROM MSDB.DBO.SYSSESSIONS
    )   
SELECT sjob.name AS JobName
        ,CASE 
            WHEN SJOB.enabled = 1 THEN 'Enabled'
            WHEN sjob.enabled = 0 THEN 'Disabled'
            END AS JobEnabled
        ,sjob.description AS JobDescription
        ,CASE 
            WHEN ACT.start_execution_date IS NOT NULL AND ACT.stop_execution_date IS NULL  THEN 'Running'
            WHEN ACT.start_execution_date IS NOT NULL AND ACT.stop_execution_date IS NOT NULL AND HIST.run_status = 1 THEN 'Stopped'
            WHEN HIST.run_status = 0 THEN 'Failed'
            WHEN HIST.run_status = 3 THEN 'Canceled'
        END AS JobActivity
        ,DATEDIFF(MINUTE,act.start_execution_date, GETDATE()) DurationMin
        ,hist.run_date AS JobRunDate
        ,run_DURATION/10000 AS Hours
        ,(run_DURATION%10000)/100 AS Minutes 
        ,(run_DURATION%10000)%100 AS Seconds
        ,hist.run_time AS JobRunTime 
        ,hist.run_duration AS JobRunDuration
        ,'tulsql11\dba' AS JobServer
        ,act.start_execution_date AS JobStartDate
        ,act.last_executed_step_id AS JobLastExecutedStep
        ,act.last_executed_step_date AS JobExecutedStepDate
        ,act.stop_execution_date AS JobStopDate
        ,act.next_scheduled_run_date AS JobNextRunDate
        ,sjob.date_created AS JobCreated
        ,sjob.date_modified AS JobModified      
            FROM MSDB.DBO.syssessions AS SYS1
        INNER JOIN CTE_Sysession AS SYS2 ON SYS2.AgentStartDate = SYS1.agent_start_date
        JOIN  msdb.dbo.sysjobactivity act ON act.session_id = SYS1.session_id
        JOIN msdb.dbo.sysjobs sjob ON sjob.job_id = act.job_id
        LEFT JOIN  msdb.dbo.sysjobhistory hist ON hist.job_id = act.job_id AND hist.instance_id = act.job_history_id
        WHERE ACT.start_execution_date IS NOT NULL AND ACT.stop_execution_date IS NULL
        ORDER BY ACT.start_execution_date DESC
;
```

### Run job AZURE_DEV_ETL on remote Instance using Linked Server BIDEV16
```sql
DECLARE 
	@linked_srv	varchar(20)	= '[BIDEV16]',
	@job_name	varchar(50) = N'AZURE_DEV_ETL',
	@cmd		varchar(1000);

-- Execute the job via Linked Server USSQL
set @cmd = 'exec ' + @linked_srv + '.msdb.dbo.sp_start_job @job_name = '+ @job_name;
print (@cmd)
exec (@cmd);
```

### List currently running jobs on remote instance USSQL
```sql
set @cmd =  'SELECT ' +
                'job.name, ' +
                'job.job_id, ' + 
                'job.originating_server, ' +
                'activity.run_requested_date, ' + 
                'DATEDIFF( SECOND, activity.run_requested_date, GETDATE() ) as Elapsed  ' +
            'FROM  ' +
            '    ' + @linked_srv + '.msdb.dbo.sysjobs_view job ' +
            'JOIN ' +
            '    ' + @linked_srv + '.msdb.dbo.sysjobactivity activity ' +
            'ON  ' +
            '    job.job_id = activity.job_id ' +
            'JOIN ' +
            '    ' + @linked_srv + '.msdb.dbo.syssessions sess ' +
            'ON ' +
            '    sess.session_id = activity.session_id ' +
            'JOIN ' +
            '( ' +
            '    SELECT ' +
            '        MAX( agent_start_date ) AS max_agent_start_date ' +
            '    FROM ' +
            '        ' + @linked_srv + '.msdb.dbo.syssessions ' +
            ') sess_max ' +
            'ON ' +
            '    sess.agent_start_date = sess_max.max_agent_start_date ' +
            'WHERE  ' +
            '    run_requested_date IS NOT NULL AND stop_execution_date IS NULL ';

print (@cmd)
exec (@cmd);
```

### Tables size with rows (for current database)
```sql
select * from (
SELECT
s.Name AS SchemaName,
t.Name AS TableName,
p.rows AS RowCounts,
CAST(ROUND((SUM(a.used_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Used_MB,
CAST(ROUND((SUM(a.total_pages) - SUM(a.used_pages)) / 128.00, 2) AS NUMERIC(36, 2)) AS Unused_MB,
CAST(ROUND((SUM(a.total_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Total_MB
FROM sys.tables t
INNER JOIN sys.indexes i ON t.OBJECT_ID = i.object_id
INNER JOIN sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
INNER JOIN sys.allocation_units a ON p.partition_id = a.container_id
INNER JOIN sys.schemas s ON t.schema_id = s.schema_id
GROUP BY t.Name, s.Name, p.Rows
) a order by Total_MB desc;
```
### List size for ALL tables from ALL databases
```sql
select upper (@@SERVERNAME)
GO

USE [master];
GO

SET NOCOUNT ON
IF OBJECT_ID(N'tempdb..#AllTables') IS NOT NULL
BEGIN
DROP TABLE #AllTables
END
GO

CREATE TABLE #AllTables (DbName varchar(30),SchemaName varchar(30), TableName varchar(max), RowCounts NUMERIC, Used_MB NUMERIC, Unused_MB NUMERIC, Total_MB NUMERIC)
GO

sp_msforeachdb 'USE [?]; 
INSERT INTO #AllTables (DbName, SchemaName, TableName, RowCounts, Used_MB, Unused_MB, Total_MB)
SELECT
	''?'' as DbName,
	s.Name AS SchemaName,
	t.Name AS TableName,
	p.rows AS RowCounts,
	CAST(ROUND((SUM(a.used_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Used_MB,
	CAST(ROUND((SUM(a.total_pages) - SUM(a.used_pages)) / 128.00, 2) AS NUMERIC(36, 2)) AS Unused_MB,
	CAST(ROUND((SUM(a.total_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Total_MB
FROM sys.tables t
	INNER JOIN sys.indexes i ON t.OBJECT_ID = i.object_id
	INNER JOIN sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
	INNER JOIN sys.allocation_units a ON p.partition_id = a.container_id
	INNER JOIN sys.schemas s ON t.schema_id = s.schema_id
WHERE t.Name not like ''%#%''
GROUP BY t.Name, s.Name, p.Rows' ;

SET NOCOUNT OFF
SELECT TOP 50 * FROM #AllTables ORDER BY Total_MB desc;
```

### Backups
```sql
SELECT 
   CONVERT(CHAR(100), SERVERPROPERTY('Servername')) AS Server, 
   msdb.dbo.backupset.database_name, 
   msdb.dbo.backupset.backup_start_date,
   msdb.dbo.backupset.backup_finish_date, 
   msdb.dbo.backupset.expiration_date, 
   CASE msdb..backupset.type 
      WHEN 'D' THEN 'Full'
	  WHEN 'I' THEN 'Differential'
      WHEN 'L' THEN 'Log' 
	  ELSE msdb..backupset.type
   END AS backup_type, 
   msdb.dbo.backupset.backup_size, 
   msdb.dbo.backupmediafamily.logical_device_name, 
   msdb.dbo.backupmediafamily.physical_device_name, 
   msdb.dbo.backupset.name AS backupset_name, 
   msdb.dbo.backupset.description 
FROM 
   msdb.dbo.backupmediafamily 
   INNER JOIN msdb.dbo.backupset ON msdb.dbo.backupmediafamily.media_set_id = msdb.dbo.backupset.media_set_id 
WHERE 
   (CONVERT(datetime, msdb.dbo.backupset.backup_start_date, 102) >= GETDATE() - 7) 
   -- AND msdb.dbo.backupset.database_name = 'Sharvit'
   AND msdb.dbo.backupmediafamily.physical_device_name like '%SqlBackup%'
   AND msdb..backupset.type = 'D'
ORDER BY 
   msdb.dbo.backupset.database_name
   -- msdb.dbo.backupset.backup_finish_date desc;
```

### Top Queries from [dbo].[usp_TrackWhatsRunningNow]
```sql
-- Get start_id and end_id from:
select min(id), max(id)
from dba.dbo.LongRunningQueries 
where monitortime > '2022-12-21 00:00:00.000' --> the scope of monitoring
order by 1;

select
    statement_text,
    sum(cast(duration_msecs as bigint))/1000 as sum_duration_secs,
    avg(cast(duration_msecs as bigint))/1000 as avg_duration_secs,
    count(*) as count
from dba.dbo.LongRunningQueries 
where id between  <start_id> and <end_id>
group by statement_text
order by 2 desc;
```

### Find lsn
```sql
select @@SERVERNAME
GO

SELECT
    database_name
   ,type = ( CASE type
            when 'D' then 'FULL DB BACKUP'
            when 'I' then 'DIFFERENTIAL Backup'
            when 'L' then 'Log Backup'
            END)
   ,checkpoint_lsn
   ,database_backup_lsn
   ,differential_base_lsn
   ,backup_start_date
FROM msdb.dbo.backupset
where database_name = 'cetgroups3'
order by 6 desc;
```

### Step By Step SQL Server Log Shipping:
- https://www.mssqltips.com/sqlservertip/2301/step-by-step-sql-server-log-shipping/

### Active process
```sql
SELECT *,
    DB_NAME(dbid) as DBName, 
	status
FROM
    sys.sysprocesses
WHERE 1 = 1
	AND status NOT IN ('sleeping', 'suspended')
	AND dbid > 4
	-- AND DB_NAME(dbid) IN (N'Cetentities',N'cetgroups3',N'Common',N'Lms')
;
```

### Find stored procedures by name in all databases
- https://dba.stackexchange.com/questions/130399/script-to-find-the-list-of-stored-procedures-in-all-databases
```sql
CREATE TABLE #SPs (db_name varchar(100), name varchar(100), object_id int);
EXEC sp_msforeachdb 'USE [?]; INSERT INTO #SPs select ''?'', name, object_id from sys.procedures'

SELECT * FROM #SPs where name like '%<name_of_stored_procedure>%' order by 1;
```

### Find stored procedures by text in all databases
```sql
DROP TABLE #SPs
GO

CREATE TABLE #SPs (db_name varchar(100), object_name varchar(100), object_description varchar(100), text nvarchar(max));
EXEC sp_msforeachdb 'USE [?]; 
						INSERT INTO #SPs select ''?'', s.name +''.'' + o.name as object_name, o.type_desc, m.definition
														from sys.sql_modules m
														inner join sys.objects o on m.object_id = o.object_id
														inner join sys.schemas s on s.schema_id = o.schema_id
														order by o.name
														';
GO

SELECT * FROM #SPs where text like '%cmdshell%' or text like '%Database Mail%' order by 1;
GO
```

### BCP (bulk copy program)
- Exporting table [common].[dbo].[Thumbnailing_SourceImages] to a csv file:
```cmd
C:\> BCP [common].[dbo].[Thumbnailing_SourceImages] out G:\SqlBackup\Offline_Databases\Thumbnailing_SourceImages.csv -S TESTINGSQL -U naya5 -P 9451P9Qt%&h! -c -b1000 -t, -r \n
```

### List all failed jobs
```sql
SELECT  
        h.server,
        j.[name] as job_name,  
        s.step_name,  
        MSDB.dbo.agent_datetime(h.run_date,h.run_time) as start_datetime,
        h.message
FROM    msdb.dbo.sysjobhistory h  
        INNER JOIN msdb.dbo.sysjobs j ON h.job_id = j.job_id  
        INNER JOIN msdb.dbo.sysjobsteps s ON j.job_id = s.job_id AND h.step_id = s.step_id  
WHERE    h.run_status = 0 -- Failure  
         AND MSDB.dbo.agent_datetime(h.run_date,h.run_time) >= GETDATE()-7
ORDER BY h.instance_id DESC;
```

### Most Active Databases by Tables access
```sql
select @@SERVERNAME;

WITH DB_SIZE as
	(
	SELECT 
		db.name														AS DB_Name, 
		SUM(CAST((CAST(mf.Size AS BIGINT) * 8) / 1024.0 AS BIGINT)) AS Total_Size_MB
	FROM 
		 sys.master_files AS mf
		 INNER JOIN sys.databases AS db ON db.database_id = mf.database_id
	WHERE 
	 	db_id(db.name) > 4
	GROUP BY db.name
	)
SELECT 
	db.name as DB_Name, 
	ds.Total_Size_MB,
	sum(iu.user_seeks) + sum(iu.user_scans) + sum(iu.user_lookups) + sum(iu.user_updates) as Activity_Counter
FROM
	sys.databases db 
	LEFT JOIN sys.dm_db_index_usage_stats iu ON DB_NAME(iu.database_id) = db.name
	LEFT JOIN DB_SIZE ds ON ds.DB_Name = db.name
WHERE db_id(db.name) > 4
GROUP BY db.name,  ds.Total_Size_MB
ORDER BY 3 desc
;

- For Databases in Azure:
select @@SERVERNAME;

WITH DB_SIZE as
	(
	SELECT 
		db_name()											AS DB_Name, 
		SUM(CAST(CAST(mf.Size AS BIGINT) / 128 AS BIGINT))	AS Total_Size_MB
	FROM 
		 sys.database_files AS mf
	)
SELECT 
	db.name as DB_Name, 
	ds.Total_Size_MB,
	sum(iu.user_seeks) + sum(iu.user_scans) + sum(iu.user_lookups) + sum(iu.user_updates) as Activity_Counter
FROM
	sys.databases db 
	LEFT JOIN sys.dm_db_index_usage_stats iu ON DB_NAME(iu.database_id) = db.name
	LEFT JOIN DB_SIZE ds ON ds.DB_Name = db.name
WHERE db_id(db.name) > 4
GROUP BY db.name,  ds.Total_Size_MB
ORDER BY 3 desc
;
```

### Azure Backup Center
- https://learn.microsoft.com/en-us/azure/backup/restore-sql-database-azure-vm
- Choose Vaults Subscription == CET AE

### Run Integrity Check for all Databases
```sql
DECLARE @name VARCHAR(50) -- database name 

DECLARE db_cursor CURSOR FOR 
	SELECT name
	FROM sys.databases 
	WHERE database_id > 4

OPEN db_cursor  
FETCH NEXT FROM db_cursor INTO @name  

WHILE @@FETCH_STATUS = 0  
BEGIN  
	PRINT ('Now checking database ' + @name);
	DBCC CHECKDB (@name);      
END 

CLOSE db_cursor  
DEALLOCATE db_cursor 
```

### Convert recovery_model SIMPLE to Full
```sql
select 'ALTER DATABASE [' + db.name + '] SET RECOVERY FULL WITH NO_WAIT;' AS command
FROM sys.databases AS db
WHERE db.database_id > 4 
AND db.state = 0 
AND db.recovery_model_desc = 'SIMPLE';
```

### Data Masking function
- http://techbrat.blogspot.com/2012/12/scrambled.html

### Restore System Databases (master, msdb, model)
- Fined the exact SQL Server version and Service PAck:
- https://www.mssqltips.com/sqlservertip/2571/restoring-sql-server-system-databases-msdb-and-model/

- Restore master, msdb, model:
https://codingsight.com/sql-server-restore-system-databases/

### Restore Users Databases to point-in-timestamp
- Using SSMS
- https://campus.barracuda.com/product/backup/doc/15892599/how-to-restore-a-microsoft-sql-database-to-a-point-in-time/
- Using commands
- https://www.sentryone.com/blog/how-to-point-in-time-recovery-sql-server-database

### sp_whoisactive
- https://www.sqlshack.com/monitoring-activities-using-sp_whoisactive-in-sql-server/

### List connected sessions
```sql
select
	host_name,
	status,
	count(*) as count 
from sys.dm_exec_sessions 
where host_name is not null
group by host_name, status
order by 1;
```

### List indexes for a table
```sql
SP_HELPINDEX 'tablename'
```

### When and How to Shrink Your Database
- https://www.madeiradata.com/post/when-and-how-to-shrink-your-database
- https://www.sqlskills.com/blogs/paul/why-you-should-not-shrink-your-data-files/

### Script to shrink datafiles:
- https://github.com/MadeiraData/MadeiraToolbox/blob/41cc4e55cf9d687e25372148fcb88e916b2a5b29/Utility%20Scripts/Shrink_Database_File_in_Specified_Increments.sql
- https://eitanblumin.com/2020/04/07/troubleshooting-long-running-shrink-operations/

### Developer database permissions
- https://davidwimbush.wordpress.com/2016/01/06/developer-database-permissions/
- https://www.sqlservercentral.com/blogs/define-sql-server-database-permissions-for-development-team

### Script to Drop All Orphaned SQL Server Database Users
- https://www.mssqltips.com/sqlservertip/3439/script-to-drop-all-orphaned-sql-server-database-users/

### How to move SQL database files (MDF and LDF) to another location
- https://www.sqlshack.com/move-sql-database-files-mdf-ldf-another-location/
- https://www.mssqltips.com/sqlservertip/1774/move-sql-server-transaction-log-files-to-a-different-location-via-tsql-and-ssms/

### SQL Server uptime
```sql
use master
go
select sqlserver_start_time as  [SQL Server Instance Uptime] from sys.dm_os_sys_info
;
```
### Backup Check
````sql
select * from
	(
		-- Databases with full backup over 7 Days old 
		SELECT 
		   CONVERT(CHAR(100), SERVERPROPERTY('Servername')) AS Server, 
		   msdb.dbo.backupset.database_name, 
		   CASE msdb..backupset.type 
			  WHEN 'D' THEN 'Database' 
			  WHEN 'L' THEN 'Log' 
			  WHEN 'I' THEN 'Differential' 
		   END AS [backup type],
		   MAX(msdb.dbo.backupset.backup_finish_date) AS [Last Backup Date], 
		   DATEDIFF(DD, MAX(msdb.dbo.backupset.backup_finish_date), GETDATE()) AS [Backup Age (Days)] 
		FROM 
		   msdb.dbo.backupset 
		WHERE 
		   msdb.dbo.backupset.type = 'D'  
		   and msdb.dbo.backupset.database_name not in ('tempdb', 'SmartControl','SmartControlAgent')
		   and msdb.dbo.backupset.database_name in (select name from sys.databases where state = 0 and is_in_standby=0 and is_read_only=0)
		GROUP BY 
		   msdb.dbo.backupset.database_name, msdb..backupset.type
		HAVING 
		   (MAX(msdb.dbo.backupset.backup_finish_date) < DATEADD(DD, -7, GETDATE()))  

		UNION

		-- Databases with Differential backup over 1 Days old 
		SELECT 
		   CONVERT(CHAR(100), SERVERPROPERTY('Servername')) AS Server, 
		   msdb.dbo.backupset.database_name, 
		   CASE msdb..backupset.type 
			  WHEN 'D' THEN 'Database' 
			  WHEN 'L' THEN 'Log' 
			  WHEN 'I' THEN 'Differential' 
		   END AS [backup type],
		   MAX(msdb.dbo.backupset.backup_finish_date) AS [Last Backup Date], 
		   DATEDIFF(DD, MAX(msdb.dbo.backupset.backup_finish_date), GETDATE()) AS [Backup Age (Days)] 
		FROM 
		   msdb.dbo.backupset 
		WHERE 
		   msdb.dbo.backupset.type = 'I'  
		   and msdb.dbo.backupset.database_name not in ('tempdb', 'SmartControl','SmartControlAgent')
		   and msdb.dbo.backupset.database_name in (select name from sys.databases where state = 0 and is_in_standby=0 and is_read_only=0)
		GROUP BY 
		   msdb.dbo.backupset.database_name, msdb..backupset.type
		HAVING 
		   (MAX(msdb.dbo.backupset.backup_finish_date) < DATEADD(DD, -1, GETDATE()))  

		UNION  

		-- Databases without any backup history 
		SELECT      
		   CONVERT(CHAR(100), SERVERPROPERTY('Servername')) AS Server,  
		   master.sys.sysdatabases.NAME AS database_name,  
		   NULL AS [backup type],
		   NULL AS [Last Backup Date],  
		   9999 AS [Backup Age (Days)]  
		FROM 
		   master.sys.sysdatabases 
		   LEFT JOIN msdb.dbo.backupset ON master.sys.sysdatabases.name = msdb.dbo.backupset.database_name 
		WHERE 
		   msdb.dbo.backupset.database_name IS NULL 
		   AND master.sys.sysdatabases.name not in ('tempdb', 'SmartControl','SmartControlAgent')
		   AND master.sys.sysdatabases.name in (select name from sys.databases where state = 0 and is_in_standby=0 and is_read_only=0)
) a;
````

### Install SQL Server Command Line Tools SQLCMD and BCP on RHEL 8.1
- https://www.mssqltips.com/sqlservertip/7036/install-sqlcmd-bcp-sql-server-redhat-linux/

### Trace SQL Server database errors and exceptions with SQL Profiler
- https://nimblegecko.com/how-to-trace-sql-server-database-errors-and-exceptions-with-sql-profiler/

### Scrambling VARCHAR / Text Data in SQL Server
- http://techbrat.blogspot.com/2012/12/scrambled.html

### Change Server Collation Settings
- https://jotelulu.com/en-gb/support/tutorials/how-to-change-your-sql-collation-settings/
- https://www.mssqltips.com/sqlservertip/3519/changing-sql-server-collation-after-installation/

###  Activity Monitor
```sql
WITH profiled_sessions as (
	SELECT DISTINCT session_id profiled_session_id from sys.dm_exec_query_profiles
)
SELECT 
   [Session ID]    = s.session_id, 
   [User Process]  = CONVERT(CHAR(1), s.is_user_process),
   [Login]         = s.login_name,   
   [Database]      = CASE WHEN s.database_id=0 THEN N'' ELSE ISNULL(db_name(s.database_id),N'') END,
   [Task State]    = ISNULL(t.task_state, N''), 
   [Command]       = ISNULL(r.command, N''), 
   [Application]   = ISNULL(s.program_name, N''), 
   [Wait Time (ms)]     = ISNULL(w.wait_duration_ms, 0),
   [Wait Type]     = ISNULL(w.wait_type, N''),
   [Wait Resource] = ISNULL(w.resource_description, N''), 
   [Blocked By]    = ISNULL(CONVERT (varchar, w.blocking_session_id), ''),
   [Head Blocker]  = 
        CASE 
            -- session has an active request, is blocked, but is blocking others or session is idle but has an open tran and is blocking others
            WHEN r2.session_id IS NOT NULL AND (r.blocking_session_id = 0 OR r.session_id IS NULL) THEN '1' 
            -- session is either not blocking someone, or is blocking someone but is blocked by another party
            ELSE ''
        END, 
   [Total CPU (ms)] = s.cpu_time, 
   [Total Physical I/O (MB)]   = (s.reads + s.writes) * 8 / 1024, 
   [Memory Use (KB)]  = s.memory_usage * (8192 / 1024), 
   [Open Transactions] = ISNULL(r.open_transaction_count,0), 
   [Login Time]    = s.login_time, 
   [Last Request Start Time] = s.last_request_start_time,
   [Host Name]     = ISNULL(s.host_name, N''),
   [Net Address]   = ISNULL(c.client_net_address, N''), 
   [Execution Context ID] = ISNULL(t.exec_context_id, 0),
   [Request ID] = ISNULL(r.request_id, 0),
   [Workload Group] = ISNULL(g.name, N''),
   [Profiled Session Id] = profiled_session_id
FROM sys.dm_exec_sessions s LEFT OUTER JOIN sys.dm_exec_connections c ON (s.session_id = c.session_id)
LEFT OUTER JOIN sys.dm_exec_requests r ON (s.session_id = r.session_id)
LEFT OUTER JOIN sys.dm_os_tasks t ON (r.session_id = t.session_id AND r.request_id = t.request_id)
OUTER APPLY
(
    -- In some cases (e.g. parallel queries, also waiting for a worker), one thread can be flagged as 
    -- waiting for several different threads.  This will cause that thread to show up in multiple rows 
    -- in our grid, which we don't want.
    SELECT TOP 1 * 
    FROM sys.dm_os_waiting_tasks wt
    WHERE wt.waiting_task_address = t.task_address
    ORDER BY wt.wait_duration_ms desc
) w
LEFT OUTER JOIN sys.dm_exec_requests r2 ON (s.session_id = r2.blocking_session_id)
LEFT OUTER JOIN sys.dm_resource_governor_workload_groups g ON (g.group_id = s.group_id)
LEFT OUTER JOIN profiled_sessions ON profiled_session_id = s.session_id
ORDER BY s.session_id;
```

### Move to a new SMTP Server
```sql
-- Get details for all mail accounts
SELECT [sysmail_server].[account_id]
		,[sysmail_account].[name] AS [Account Name]
      ,[servertype]
      ,[servername] AS [SMTP Server Address]
      ,[Port]
     
  FROM [msdb].[dbo].[sysmail_server]
  INNER JOIN [msdb].[dbo].[sysmail_account]
  ON [sysmail_server].[account_id]=[sysmail_account].[account_id]
;
```

```sql
-- Make the updates
DECLARE
	@account_id int,
	@name varchar(200),
	@servertype varchar(100),
	@servername varchar(100) = '<SMTP_Server_name_or_IP>',
	@port int = <Port_number>,
	@cur CURSOR;
BEGIN

	SET @cur = CURSOR FOR 
		SELECT [sysmail_server].[account_id]
		       ,[sysmail_account].[name] AS [Account Name]
     	        FROM [msdb].[dbo].[sysmail_server]
		INNER JOIN [msdb].[dbo].[sysmail_account]
		  ON [sysmail_server].[account_id]=[sysmail_account].[account_id]

	OPEN @cur FETCH NEXT FROM @cur INTO @account_id, @name

	WHILE @@FETCH_STATUS = 0
		
	BEGIN
	
		EXECUTE msdb.dbo.sysmail_update_account_sp
			@account_name = @name
			,@description = 'Mail account for administrative e-mail.'
			,@mailserver_name = @servername
			,@mailserver_type = 'SMTP'
			,@port = @port
		
		PRINT ('Modified account ' + @name)

		FETCH NEXT FROM @cur INTO @account_id, @name

	END

	CLOSE @cur;
	DEALLOCATE @cur;
END
GO
```