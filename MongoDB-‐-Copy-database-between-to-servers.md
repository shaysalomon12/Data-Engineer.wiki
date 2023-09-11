Connect to target server running MongoDB and ryn the following command:

```bash
mongodump  \
        --host <source_hostname> \
        -u <source_username>     \
        -p'<source_password>'    \
        --authenticationDatabase=admin \
        --db <database_name>     \
        --archive |              \
mongorestore \
        -u <target_username>     \     
        -p'<target_password>'    \
        --authenticationDatabase=admin \ 
        --host localhost         \
        --archive
```