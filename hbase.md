# [hbase](http://hbase.apache.org/)
* 下载版本
```
hbase-1.2.6-bin.tar.gz
tar -zvxf hbase-1.2.6-bin.tar.gz
```
* 依赖hadoop 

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
* 配置zookeeper 非必须（默认使用hbase管理的zookeeper）,
```
配置自己的zookeeper  修改 hbase-1.2.6/conf/hbase-env.sh文件
export HBASE_MANAGES_ZK=false
```
* 修改 hbase-1.2.6/conf/hbase-site.xml
```
<configuration>
	<property>
		<name>hbase.rootdir</name>
		<value>hdfs://192.168.145.129:9000/hbase</value>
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
		<value>192.168.145.129</value>
	</property>
        <property>
           <name>hbase.master.info.port</name>
           <value>60010</value>
        </property>
</configuration>

```
* 开启服务
```
./hbase-1.2.6/bin/start-hbase.sh
```

## localhost:60010 hbase管理页面 访问不了错误
```
关闭hdfs的安全模式
hadoop dfsadmin -safemode leave 

重新启动hbase
```

## 列簇
[图表](https://image.lovesher.com/58caefd2486cfd27ecc15f1e3b8739c7)
[解析](https://image.lovesher.com/627070e6055e5d104edb83edbac43a57)
