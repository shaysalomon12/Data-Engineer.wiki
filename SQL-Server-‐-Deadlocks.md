#### 1. Starting from SQL Server 2012, we have a default system event session named 'system_health'. 
From SSMS nagivate to: <br>
**Management > Extended Events > Sessions > sytem_health**

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/12571875-82ea-4817-9911-1cfb4c8581b0)

#### 2. Double click on ‘package0.event_file’ to view Target Data collected by extended event. <br> 
You shall get a screen as below:

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/679ec411-fc21-4f42-8368-a503a6178f49)

Now, click filter from ‘Extended Events’ menu, or by directly clicking the filters button.<br>
Choose ‘name’ as field, and provide value equal to 'xml_deadlock_report' under value and then Press Apply.<br>
We can also, apply filter on date & time.

#### 3. Once filters applied, we should see only deadlock report items on Target Data window. Now, select any xml_deadlock_report line item, and double click on value field inside Details tab. 

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/9f12c8b3-0084-4e71-839f-ee605f4f4797)

This will open deadlock report in xml format in another window.

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/61e5507f-dade-4198-ab4e-a92ff97bd503)


#### 4. alternatively, you can run the script below to get deadlocks:  

```sql
CREATE TABLE #errorlog (
            LogDate DATETIME 
            , ProcessInfo VARCHAR(100)
            , [Text] VARCHAR(MAX)
            );
DECLARE @tag VARCHAR (MAX) , @path VARCHAR(MAX);
INSERT INTO #errorlog EXEC sp_readerrorlog;
SELECT @tag = text
FROM #errorlog 
WHERE [Text] LIKE 'Logging%MSSQL\Log%';

DROP TABLE #errorlog;

SET @path = SUBSTRING(@tag, 38, CHARINDEX('MSSQL\Log', @tag) - 29);

SELECT 
  CONVERT(xml, event_data).query('/event/data/value/child::*') AS DeadlockReport,
  CONVERT(xml, event_data).value('(event[@name="xml_deadlock_report"]/@timestamp)[1]', 'datetime') 
  AS Execution_Time
FROM sys.fn_xe_file_target_read_file(@path + '\system_health*.xel', NULL, NULL, NULL)
WHERE OBJECT_NAME like 'xml_deadlock_report'
order by 2 desc
;
```

**Output**

![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/5649b2ed-04e8-4e54-958c-389fce9f62a2)

To create a Deadlock Graph - Click on any of the XMLs under the DeadlockReport column. It will open in a new SSMS tab.

#### 5. Save the newly opened *.xml window as *.xdl (Deadlock File).

#### 6. Open the file using "SQL Sentry Plan Explorer" (Open Session -> Select xdl file):
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/50676020-b304-43e3-ad3c-c57a7a15005b)

#### 7. To view the order of events and objects lock requests between the sessions click the play icon at the bottom-left corner of "SQL Sentry Plan Explorer":
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/371ae5e5-f581-4e52-a350-8d58aae874ac)

#### 8. You can also view a detailed properties for each event in the Deadlock Graph by clicking it:
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/213a01a7-5acf-4455-83b9-a3fd741fc259)

For more details look in the link below. <br>
At the bottom of the page you can find a short presentation explaining how to analyze **Deadlock Graph** using "SQL Sentry Plan Explorer": <br>
https://ajaydwivedi.com/errors/analyzing-deadlock-issues/

### 9. How to read the Deadlock Graph
https://www.sqlshack.com/understanding-the-xml-description-of-the-deadlock-graph-in-sql-server/