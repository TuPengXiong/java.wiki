# 数据日志分析canal
* my.cnf
```
[mysqld]
port=3306
bind-address=0.0.0.0
log-bin=mysql-bin #添加这一行就ok  
binlog-format=ROW #选择row模式  
server_id=1 #配置mysql replaction需要定义，不能和canal的slaveId重复 

```
* mysql 权限
```
SHOW VARIABLES LIKE 'binlog_format';  

CREATE USER canal IDENTIFIED BY 'canal';    
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'canal'@'%';  
FLUSH PRIVILEGES; 
```
* canal 
```
canal.deployer-1.0.24.tar.gz
```