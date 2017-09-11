# [hbase](http://hbase.apache.org/)
* 下载版本
```
hbase-1.2.6-bin.tar.gz
tar -zvxf hbase-1.2.6-bin.tar.gz
```

## 单机运行
```
--版本
./hbase-1.2.6/bin/hbase version
--开启
./hbase-1.2.6/bin/start-hbase.sh
--命令行
./hbase-1.2.6/bin/hbase shell
```

## 伪集群
* 配置zookeeper 非必须（默认使用hbase管理的zookeeper）,配置自己的zookeeper  
   修改 hbase-1.2.6/conf/hbase-env.sh文件
```
export HBASE_MANAGES_ZK=false
```
* 
```
<configuration>
 <property>  
  
    <name>hbase.rootdir</name>  
  
    <value>hdfs://master:9099/hbase</value>  
  
    <description>The directory shared byRegionServers.  
  
    </description>  
  
  </property>  
  
  <property>  
  
    <name>hbase.cluster.distributed</name>  
  
    <value>true</value>  
  
  </property>  

    <property>  
  
      <name>hbase.zookeeper.property.clientPort</name>  
  
      <value>2181</value>  
  
    </property>  
  
    <property>  
  
      <name>hbase.zookeeper.quorum</name>  
  
      <value>haier002,haier003,haier004</value>  
  
    <property>  
  
      <name>hbase.zookeeper.property.dataDir</name>  
  
      <value>/opt/zookeeper-3.4.5/dataDir</value>  
  
    </property>  
   
</configuration>
```
