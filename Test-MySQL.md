## Status
``` bash
sudo systemctl stop mysql
```

Allow Zabbix to execute the command `systemctl start mysql` without password:

``` bash
visudo
```


![Pasted image 20250501104403](https://github.com/user-attachments/assets/4a458796-d7c1-4daf-8575-9a63cf501f9f)


---
## Aborted connections per second

``` bash
sudo nano generate_failed_connections.sh
```

``` bash
#!/bin/bash
# Infinite loop to run failed MySQL login attempts
while true; do
  mysql -u wronguser -pwrongpass -h 127.0.0.1 -e "SELECT 1;" 2>/dev/null
done
```

``` bash
sudo ./generate_failed_connections.sh
```

![[Pasted image 20250501112052.png]]

``` bash
#!/bin/bash
# Infinite loop to run failed MySQL login attempts
while true; do
  mysql -u wronguser -pwrongpass -h 127.0.0.1 -e "SELECT 1;" 2>/dev/null
done
```

---
## Slow queries per second

``` bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf    
```

``` bash
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 1
log_queries_not_using_indexes = 1
```

![Pasted image 20250505143309](https://github.com/user-attachments/assets/386d2302-3af9-448c-8341-aba5e4794ca5)


Restart MySQL and login as root:
``` bash
sudo systemctl restart mysql

mysql -u root -p
```

Prepare the user and database for test:
``` sql
CREATE USER 'test'@'localhost' IDENTIFIED BY 'Pa$$w0rd';
GRANT SELECT, INSERT, CREATE, DROP ON test_slow.* TO 'test'@'localhost';
FLUSH PRIVILEGES;

CREATE DATABASE IF NOT EXISTS test_slow;
USE test_slow;

CREATE TABLE IF NOT EXISTS dummy (
  id INT PRIMARY KEY AUTO_INCREMENT,
  data TEXT
);

INSERT INTO dummy (data) SELECT REPEAT('x', 1000) FROM information_schema.tables LIMIT 10000;

exit
```

Create the script file:
``` bash
sudo nano generate_slow_queries.sh
```

Paste this script: 
``` bash
#!/bin/bash
# Loop creating slow queries
while true; do
  mysql -u test -p'Pa$$w0rd' -e "USE test_slow; SELECT COUNT(*) FROM dummy WHERE data LIKE '%x%';" 2>/dev/null
done
```

Run the script:
``` bash
sudo ./generate_slow_queries.sh
```


