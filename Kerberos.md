## Connecting to HDFS in a Kerberized Cluster
- There are 2 methods:
1. When you have keytab file. Do a kinit using a principal who has access to hadoop. Assuming a principal name "hdp/<server_name>@REALM.COM".
```bash
$ kinit -kt <hdp.keytab file> hdp/<server_name>@REALM.COM
```

2. Use principal "hdp@REALM.COM" and password
```bash
$ kinit hdp@REALM.COM
Enater Password: ******
```

## Creating keytab file
```bash
$ ktutil
In the shell of ktutil write:
> addent -password -p <principal name> -k 1 -e <encryption algorithm, max AD support: “rc4-hmac”>
> wkt <keytab file location>
> quit
```

## Get credentials for principal from keytab
```bash
$ klist -kt <key tab file>
```

## Example for connection:
Run all three command on hive server and secure agent server to verify the connectivity. 
 
1)  Use klist to display the keytab file entries. For example, a correctly-created  keytab file should look something like this:
 
```
Syntax : klist -e -k -t <keytab-file>
Example : 
[root@linux ~]# klist -e -k -t /root/kerb/hdfs.keytab
Keytab name: FILE:/root/kerb/hdfs.keytab
KVNO Timestamp         Principal
---- ----------------- --------------------------------------------------------
1 03/10/17 17:01:32 [NAME@XYZ.COM](mailto:NAME@XYZ.COM) (arcfour-hmac)
```
 
2) Check if it is possible to use kinit using the principal name and keytab, to ensure that the keytab file could be used to establish a Kerberos connection as follows:
``` 
Syntax : kinit -V -k -t <keytab-file> <Principal account-name>​
 
Example: 
[root@linux ~]# kinit -V -k -t /root/kerb/hdfs.keytab [NAME@XYZ.COM](mailto:NAME@XYZ.COM)
Using default cache: /tmp/krb5cc_0
Using principal: [NAME@XYZ.COM](mailto:NAME@XYZ.COM)
Using keytab: /root/kerb/hdfs.keytab
Authenticated to Kerberos v5
``` 
3) Run this command to see if we are able to connect using the JDBC URL.
``` 
Syntax: beeline -u <JDBC_Url>
 
Example : beeline -u jdbc:hive2://localhost:10000/default
```