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

