- Connecting to HDFS in a Kerberized Cluster
There are 2 methods:
1. Do a kinit using a principal who has access to hadoop. Assuming a principal name "hdp@REALM.COM".
```bash
$ kinit -k -t <hdp.keytab file> hdp@REALM.COM -> if you are using a keytab to login
```