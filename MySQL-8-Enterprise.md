**MySQL 8 Enterprise on Centos 7**
* http://shrenikp.blogspot.com/2018/10/mysql-8012-enterprise-edition.html

Download MySQL Software from: 
* https://edelivery.oracle.com -> Product Pack: "MySQL Enterprise Edition"
* https://support.oracle.com - > Patches and Updates

Installing MySQL on Linux Using RPM Packages from Oracle:
* https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/linux-installation-rpm.html

**MySQL 8 Enterprise on Centos 8**
1. Download MySQL media from: 
* https://edelivery.oracle.com -> Product Pack: "MySQL Enterprise Edition", files for RHEL/CENTOS 8 mysql-commercial-*.el8.x86_64.rpm:
- V1034862-01.zip   - 1gb
- V1034870-01.zip   - 0.5gb

2. Login to Linux as root (or sudo user), upload and unzip files:
``` bash
$ unzip V1034862-01.zip
$ unzip V1034870-01.zip
$ tar –xvzf mysql-commercial-8.0.33-1.1.el8.x86_64.repo.tar.gz
```

3. Stop Firewall:
``` bash
$ sudo firewall –cmd --state
$ sudo systemctl stop firewalld
$ sudo systemctl disable firewalld
```

4. Disable SELinux
``` bash
$ sudo setenforce 0
$ vi /etc/selinux/config
Cahnge:
SELINUX=permissive
```


5. Run yum localinstall: 
``` bash
$ sudo yum localinstall mysql-commercial-*.rpm
```

6. Start mysql as a service: 
``` bash
$ sudo systemctl start mysqld.service
$ sudo systemctl enable mysqld.service
```
 
7. Grep the temporary root password created:
``` bash
$ sudo grep 'temporary password' /var/log/mysqld.log
```

8. Login with the temporary password: 
``` bash
$ mysql -u root -p
```

9. Change mysql root user password and secure database server installation:
``` bash
$ sudo mysql_secure_installation
```
Or:
``` sql
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'dzB@2a3RAdmin!';
```
And add other account:
``` sql
mysql> CREATE USER 'dba'@'%' IDENTIFIED WITH mysql_native_password BY 'dzB@2a3RAdmin!';
mysql> GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%' WITH GRANT OPTION;
```

10. Test your settings:
``` bash
$ mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 13
Server version: 8.0.26 MySQL Community Server - GPL

Copyright (c) 2000, 2021, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> SELECT VERSION();
+-----------+
| VERSION() |
+-----------+
| 8.0.26    |
+-----------+
1 row in set (0.00 sec)

mysql> quit
Bye
```

**MySQL 8 Master-Master Replication**
* https://www.alessandronuccio.it/2021/01/08/mysql-8-master-master-replication/

**MySQL 8 InnoDB Cluster**
* Install and deploy MySQL 8 InnoDB Cluster with 3 nodes under CentOS 8 and MySQL Router for HA
* https://ahelpme.com/software/mysql/install-and-deploy-mysql-8-innodb-cluster-with-3-nodes-under-centos-8-and-mysql-router-for-ha/




