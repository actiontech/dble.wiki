# 管理端命令（for 2.17.09.0 版）  
## 1 select命令   
### 1.1 select @@SESSION.AUTO\_INCREMENT
结果：定值，永远返回1  
描述：无实际意义，仅为了支持驱动连接管理端时下发的上下文

### 1.2 select @@SESSION.TX\_READ\_ONLY
结果：定值，永远返回0  
描述：无实际意义，仅为了支持驱动连接管理端时下发的上下文

### 1.3 select @@max_allowed_packet
结果：定值，永远返回1048576  
描述：无实际意义，仅为了支持驱动连接管理端时下发的上下文

# 2 set命令 
set xxx
结果：永远返回OK
描述：无实际意义，仅为了支持驱动连接管理端时下发的上下文  

# 3 show命令
## 3.1 show @@backend  
描述：当前处理线程的活动后端链接信息，可与show @@session结合使用。  
结果集举例：  
```  
mysql> show @@backend;
+------------+------+---------+--------------+------+----------------+--------+---------+----------------+--------+----------+------------+------------+----------------------+----------------------+-----------------------+--------------------+------------+---------------+----------------+
| processor  | ID   | MYSQLID | HOST         | PORT | LOACL_TCP_PORT | NET_IN | NET_OUT | ACTIVE_TIME(S) | CLOSED | BORROWED | SEND_QUEUE | SCHEMA     | CHARACTER_SET_CLIENT | COLLATION_CONNECTION | CHARACTER_SET_RESULTS | TX_ISOLATION_LEVEL | AUTOCOMMIT | SYS_VARIABLES | USER_VARIABLES |
+------------+------+---------+--------------+------+----------------+--------+---------+----------------+--------+----------+------------+------------+----------------------+----------------------+-----------------------+--------------------+------------+---------------+----------------+
| Processor0 |   4  |   11094 | 10.18x.2x.63 | 3320 |          54734 |    600 |     171 |            166 | false  | false    |          0 | ares_test  | utf8                 | utf8_general_ci      | utf8                  | -1		  | true       |               |                |
| Processor1 |    1 |   11077 | 10.18x.2x.63 | 3320 |          54701 |    865 |     236 |            166 | false  | false    |          0 | mycat_test | utf8	              | utf8_general_ci      | utf8                  | -1		  | true       |               |                |
| Processor2 |    2 |   11080 | 10.18x.2x.63 | 3320 |          54704 |    336 |     101 |            166 | false  | false    |          0 | nosharding | utf8	              | utf8_general_ci      | utf8                  | -1		  | true       |               |                |
| Processor3 |    3 |   11079 | 10.18x.2x.63 | 3320 |          54703 |    336 |     101 |            166 | false  | false    |          0 | nosharding | utf8	              | utf8_general_ci      | utf8                  | -1 		  | true       |               |                |
+------------+------+---------+--------------+------+----------------+--------+---------+----------------+--------+----------+------------+------------+----------------------+----------------------+-----------------------+--------------------+------------+---------------+----------------+
4 rows in set (0.00 sec)
```  
结果列描述：  
processor: processor名称  
ID:连接ID  
MYSQLID:mysql线程id(对应节点上的show processlist 里的ID)  
HOST:主机名  
PORT:端口  
LOACL_TCP_PORT:tcp连接的本地端口  
NET\_IN:接收流量大小  
NET\_OUT:发送流量大小  
ACTIVE\_TIME(S):连接建立时间（单位秒）  
CLOSED:是否被关闭  
BORROWED:是否正在使用  
SEND_QUEUE:发送缓冲队列大小  
SCHEMA:schema上下文  
CHARACTER\_SET\_CLIENT:字符集信息    
COLLATION\_CONNECTION:字符集信息    
CHARACTER\_SET\_RESULTS :字符集信息       
TX\_ISOLATION\_LEVEL:隔离级别（新建未使用过的连接为-1，表示未初始化）  
AUTOCOMMIT:是否自动提交  
SYS\_VARIABLES：系统变量  
USER\_VARIABLES：用户变量  
## 3.2 show @@backend.old  
描述：reload @@config_all 之后待回收的活动的后端链接信息  
结果格式：同show @@backend
## 3.3 show @@command  
描述：processor对各个类型的数据包的分类统计信息  
结果集举例：  
```  mysql> show @@command;
+------------+---------+-------+--------------+--------------+------------+------+------+------+-------+
| PROCESSOR  | INIT_DB | QUERY | STMT_PREPARE | STMT_EXECUTE | STMT_CLOSE | PING | KILL | QUIT | OTHER |
+------------+---------+-------+--------------+--------------+------------+------+------+------+-------+
| Processor0 |       0 |     0 |            0 |            0 |          0 |    0 |    0 |    0 |     0 |
| Processor1 |       0 |     0 |            0 |            0 |          0 |    0 |    0 |    0 |     0 |
| Processor2 |       0 |     6 |            0 |            0 |          0 |    0 |    0 |    0 |     0 |
| Processor3 |       0 |     4 |            0 |            0 |          0 |    0 |    0 |    0 |     0 |
+------------+---------+-------+--------------+--------------+------------+------+------+------+-------+
4 rows in set (0.00 sec)
```  
结果列描述 ：  
PROCESSOR:processor名称  
INIT\_DB:  COM\_INIT\_DB  
QUERY: COM\_QUERY  
STMT\_PREPARE: COM\_STMT\_PREPARE  
STMT\_EXECUTE: COM\_STMT\_EXECUTE  
STMT\_CLOSE: COM\_STMT\_CLOSE  
PING: COM\_PING  
KILL: COM\_PROCESS\_KILL  
QUIT: COM\_QUIT  
OTHER: 其余
## 3.4 show @@connection 命令
### 3.4.1 show @@connection  
描述：当前活动session的前端链接信息  
结果集举例：  
```  
mysql> show @@connection;
+------------+------+-----------------+------+------------+------+--------+----------------------+----------------------+-----------------------+--------+---------+---------------+-------------+------------+--------------------+------------+---------------+----------------+
| PROCESSOR  | ID   | HOST            | PORT | LOCAL_PORT | USER | SCHEMA | CHARACTER_SET_CLIENT | COLLATION_CONNECTION | CHARACTER_SET_RESULTS | NET_IN | NET_OUT | ALIVE_TIME(S) | RECV_BUFFER | SEND_QUEUE | TX_ISOLATION_LEVEL | AUTOCOMMIT | SYS_VARIABLES | USER_VARIABLES |
+------------+------+-----------------+------+------------+------+--------+----------------------+----------------------+-----------------------+--------+---------+---------------+-------------+------------+--------------------+------------+---------------+----------------+
| Processor2 |    1 | 0:0:0:0:0:0:0:1 | 9066 |      54761 | man  | NULL   | utf8                 | utf8_general_ci      | utf8                  |    237 |   23967 |           813 |        4096 |          0 |                    |		|               |                |
+------------+------+-----------------+------+------------+------+--------+----------------------+----------------------+-----------------------+--------+---------+---------------+-------------+------------+--------------------+------------+---------------+----------------+
1 row in set (0.11 sec)
```  
结果列描述 ：  
PROCESSOR:PROCESSOR名称  
ID: session ID  
HOST: 客户端host  
PORT: 本地端口(流量或者管理)  
LOCAL\_PORT: 客户端端口  
USER: 用户  
SCHEMA: 所在的schema  
CHARACTER\_SET\_CLIENT:字符集信息    
COLLATION\_CONNECTION:字符集信息    
CHARACTER\_SET\_RESULTS :字符集信息       
NET\_IN: 接收流量  
NET\_OUT: 发送流量  
ALIVE\_TIME(S):连接建立时长  
RECV\_BUFFER: 接收缓冲区大小(字节)  
SEND\_QUEUE: 发送缓冲区队列大小  
TX\_ISOLATION_LEVEL: 隔离级别  
AUTOCOMMIT:略  
SYS\_VARIABLES：系统变量  
USER\_VARIABLES：用户变量  
### 3.4.2 show @@connection.sql  
描述：当前活动session的前端的SQL信息  
结果集举例：  
```  
mysql> show @@connection.sql;
+------+-----------------+------+--------+---------------------+--------------+-----------------------+
| ID   | HOST            | USER | SCHEMA | START_TIME          | EXECUTE_TIME | SQL                   |
+------+-----------------+------+--------+---------------------+--------------+-----------------------+
|    1 | 0:0:0:0:0:0:0:1 | man  | NULL   | 2017/10/17 17:00:58 |          139 | show @@connection.sql |
+------+-----------------+------+--------+---------------------+--------------+-----------------------+
1 row in set (0.13 sec)  
```  
结果列描述:  
ID: session ID  
HOST: 客户端host  
USER: 用户  
SCHEMA: 所在的schema  
START\_TIME:上次接收请求时间戳  
EXECUTE\_TIME:响应时间或者未完成SQL持续时间  
SQL：略
## 3.5 show @@cache  
描述：展示cache信息  
结果集举例： 
```   
mysql> show @@cache;
+-----------------+-------+------+--------+------+------+-------------+----------+
| CACHE           | MAX   | CUR  | ACCESS | HIT  | PUT  | LAST_ACCESS | LAST_PUT |
+-----------------+-------+------+--------+------+------+-------------+----------+
| ER_SQL2PARENTID |  1000 |    0 |      0 |    0 |    0 |             | 	 |
| SQLRouteCache   | 10000 |    0 |      0 |    0 |    0 |             | 	 |
+-----------------+-------+------+--------+------+------+-------------+----------+
2 rows in set (0.09 sec)  
```   
结果列描述:  
CACHE:cache名  
MAX:最大容量  
CUR:当前容量  
ACCESS:缓存查询次数  
HIT:命中次数  
PUT:加入缓存计数器  
LAST\_ACCESS:上一次查询时间戳(格式为yyyy/mm/dd hh:mm:ss)  
LAST\_INPUT:上一次加入缓存时间戳(格式为yyyy/mm/dd hh:mm:ss)
## 3.6 show @@database   
描述：展示配置的schema名字  
结果集举例：略  
结果列描述：略
## 3.7 show @@datanode [ where schema = 配置的schema_name]  
描述：展示配置的所有datanode信息  
结果集举例：
```  
mysql> show @@datanode;
+------+----------------+-------+--------+------+------+---------+---------------+
| NAME | DATHOST        | INDEX | ACTIVE | IDLE | SIZE | EXECUTE | RECOVERY_TIME |
+------+----------------+-------+--------+------+------+---------+---------------+
| dn1  | dh1/dble_test  |     0 |      0 |    0 | 1000 |      34 |            -1 |
| dn2  | dh2/dble_test  |     0 |      0 |    0 | 1000 |      34 |            -1 |
| dn3  | dh1/dble2_test |     0 |      0 |    0 | 1000 |      26 |            -1 |
| dn4  | dh2/dble2_test |     0 |      0 |    0 | 1000 |      26 |            -1 |
| dn5  | dh1/nosharding |     0 |      0 |    0 | 1000 |       9 |            -1 |
+------+----------------+-------+--------+------+------+---------+---------------+
5 rows in set (0.09 sec)

```    
结果列描述：  
NAME:名称  
DATHOST:hostName/实际schema  
INDEX:写节点的index  
ACTIVE:当前活动的后端连接数量  
IDLE:当前空闲的后端连接数量(空闲容量维护疑似bug)  
SIZE:maxCon容量  
EXECUTE:有过活动的后端连接数量统计  
RECOVERY\_TIME:恢复心跳还需要秒数(stop @@heartbeat 中设置)
## 3.8 show @@datasource命令
### 3.8.1 show @@datasource [where datenode = datanode_name]  
描述：展示配置的所有datanode 及所对应的datasource信息  
结果集举例： 
```   
mysql> show @@datasource;
+--------+--------------+------+------+--------+------+------+---------+-----------+------------+
| NAME   | HOST         | PORT | W/R  | ACTIVE | IDLE | SIZE | EXECUTE | READ_LOAD | WRITE_LOAD |
+--------+--------------+------+------+--------+------+------+---------+-----------+------------+
| hostM1 | 10.18x.2x.63 | 3320 | W    |      0 |    0 | 1000 |      69 | 0	   |          0 |
| hostM2 | 10.18x.2x.64 | 3320 | W    |      0 |    0 | 1000 |      60 | 0	   |          0 |
+--------+--------------+------+------+--------+------+------+---------+-----------+------------+
2 rows in set (0.05 sec)
```  
结果列描述    
NAME:dataSource名称  
HOST:host名  
PORT:端口  
W/R:读写结点标识  
ACTIVE:当前活动的后端连接数量,按照dataSource统计  
IDLE:当前空闲的后端连接数量,按照dataSource统计(空闲容量维护疑似bug)  
SIZE:maxCon容量  
EXECUTE: 有过活动的后端连接数量统计,按照dataSource统计  
READ\_LOAD: 读负载 (请求次数)  
WRITE\_LOAD: 写负载 (请求次数)  
### 3.8.2 show @@datasource.synstatus  
描述：展示当前各datasource的同步信息  
前提条件:switch_type 配置了2并且heartbeat 配置了 show slave status  
结果集举例：
```  

mysql> show @@datasource.synstatus;
+--------+--------------+------+--------------+-------------+-------------+-----------------------+------------------+-------------------+----------------+---------------+---------------+
| NAME   | HOST         | PORT | MASTER_HOST  | MASTER_PORT | MASTER_USER | SECONDS_BEHIND_MASTER | SLAVE_IO_RUNNING | SLAVE_SQL_RUNNING | SLAVE_IO_STATE | CONNECT_RETRY | LAST_IO_ERROR |
+--------+--------------+------+--------------+-------------+-------------+-----------------------+------------------+-------------------+----------------+---------------+---------------+
| hostM1 | 10.18x.2x.63 | 3320 | 10.18x.2x.61 |        3320 | qrep        |                  NULL | No               | No                |                |            60 |               |
| hostM2 | 10.18x.2x.64 | 3320 | 10.18x.2x.62 |        3320 | qrep        |                  NULL | No               | No                |                |            60 |               |
+--------+--------------+------+--------------+-------------+-------------+-----------------------+------------------+-------------------+----------------+---------------+---------------+
2 row in set (0.00 sec)


```    
结果列描述：  
NAME:datahost名称  
HOST:主机名/ip  
PORT:端口  
其余列含义参见show slave status   
### 3.8.3 show @@datasource.syndetail where name=hostName;  
描述：展示24小时内各datasource的历次同步信息  
结果集举例：  
```  

mysql> show @@datasource.syndetail WHERE name =hostM2;
+--------+--------------+------+--------------+-------------+-------------+---------------------+-----------------------+
| NAME   | HOST         | PORT | MASTER_HOST  | MASTER_PORT | MASTER_USER | TIME                | SECONDS_BEHIND_MASTER |
+--------+--------------+------+--------------+-------------+-------------+---------------------+-----------------------+
| hostM2 | 10.18x.2x.64 | 3320 | 10.18x.2x.62 |        3320 | qrep        | 2017-10-17 18:31:27 |                    -1 |
| hostM2 | 10.18x.2x.64 | 3320 | 10.18x.2x.62 |        3320 | qrep        | 2017-10-17 18:31:57 |                    -1 |
| hostM2 | 10.18x.2x.64 | 3320 | 10.18x.2x.62 |        3320 | qrep        | 2017-10-17 18:32:27 |                    -1 |
| hostM2 | 10.18x.2x.64 | 3320 | 10.18x.2x.62 |        3320 | qrep        | 2017-10-17 18:32:57 |                    -1 |
+--------+--------------+------+--------------+-------------+-------------+---------------------+-----------------------+
4 row in set (0.05 sec)

```  
结果列描述:  
NAME:datahost名称  
HOST:主机名/ip  
PORT:端口  
其余列含义参见show slave status   
### 3.8.4 show @@datasource.cluster  
描述：展示当前cluser信息，  
前提条件:switch_type 配置了3 并且show status like 'wsrep%'  
TODO:待补充  
## 3.9 show @@directmemory 命令
### 3.9.1show @@directmemory=1；  
描述：计算逻辑比较混乱，待内存部分梳理完毕再重新定义  
结果集举例：  
```  
mysql> show @@directmemory=1;
+----------------------+--------------------+-------------------------+-----------------+------------------------+
| MDIRECT_MEMORY_MAXED | DIRECT_MEMORY_USED | DIRECT_MEMORY_AVAILABLE | SAFETY_FRACTION | DIRECT_MEMORY_RESERVED |
+----------------------+--------------------+-------------------------+-----------------+------------------------+
| 1755MB               | 8KB                | 1228MB                  | 0.7        	| 430MB                  |
+----------------------+--------------------+-------------------------+-----------------+------------------------+
1 row in set (0.03 sec)
```  
结果列描述 :（比较混乱，待内存部分梳理完毕再重新定义）  
MDIRECT\_MEMORY\_MAXED:通过-XX:MaxDirectMemorySize=2048m设置的值  
DIRECT\_MEMORY\_USED:已经使用DirectMemory内存(包括网络packet处理和合并时候使用的 )  
DIRECT\_MEMORY\_AVAILABLE：仍然可用的DirectMemory；MaxDirectMemorySize\*0.7-DIRECT\_MEMORY\_USED  
SAFETY\_FRACTION:启用 OffHeapForMerge 展示为0.7，否则为1  
DIRECT\_MEMORY\_RESERVED:启用 OffHeapForMerge ，展示为(1-SAFETY\_FRACTION)\*(MaxDirectMemorySize-2\*bufferpool大小)，否则0 。  
注：bufferpool大小=bufferPoolPageSize（不配置默认为2m）\*bufferPoolPageNumber（不配置默认为系统cpu核数*20）
### 3.9.2show @@directmemory=2；  
描述：directmemory内存的具体使用情况。  
结果集举例：  
```  
mysql> show @@directmemory=2;
+-----------+-------------------+----------+
| THREAD_ID | MEM_USE_TYPE      |   SIZE   |
+-----------+-------------------+----------+
| 32        | NetWorkBufferPool | 0        |
| 1         | NetWorkBufferPool | 0        |
| 33        | NetWorkBufferPool | 0        |
| 35        | NetWorkBufferPool | 0        |
| 19        | NetWorkBufferPool | 0        |
| 20        | NetWorkBufferPool | 0        |
| 21        | NetWorkBufferPool | 0        |
| 22        | NetWorkBufferPool | 0        |
| 23        | NetWorkBufferPool | 228KB    |
| 24        | NetWorkBufferPool | 4KB      |
| 26        | NetWorkBufferPool | 0        |
| 27        | NetWorkBufferPool | 0        |
| 28        | NetWorkBufferPool | 4KB      |
| 29        | NetWorkBufferPool | 0        |
| 30        | NetWorkBufferPool | 0        |
| 31        | NetWorkBufferPool | 0        |
+-----------+-------------------+----------+
16 rows in set (0.00 sec)
```  
结果列描述：  
THREAD_ID：线程ID  
MEM\_USE\_TYPE:MergeMemoryPool/NetWorkBufferPool  
SIZE:大小
## 3.10 show @@help  
描述：展示帮助信息  
结果：略
## 3.11 show @@heartbeat
### 3.11.1 show @@heartbeat  
描述：展示datasource的heartbeat信息  
结果集举例：  
```  
mysql> show @@heartbeat;
+--------+--------------+------+---------+-------+--------+---------+--------------+------------------+-------+
| NAME   | HOST         | PORT | RS_CODE | RETRY | STATUS | TIMEOUT | EXECUTE_TIME | LAST_ACTIVE_TIME | STOP  |
+--------+--------------+------+---------+-------+--------+---------+--------------+------------------+-------+
| hostM1 | 10.18x.2x.63 | 3320 |       1 |     0 | idle   |       0 | 8,8,8        | NULL             | false |
| hostM2 | 10.18x.2x.64 | 3320 |       1 |     0 | idle   |       0 | 9,9,9        | NULL             | false |
+--------+--------------+------+---------+-------+--------+---------+--------------+------------------+-------+
2 rows in set (0.07 sec)
```  
结果列描述：  
NAME:dataHost名称  
HOST:主机名/IP  
PORT:端口  
RS\_CODE:状态码 0:初始化,1:OK,-1:ERROR,-2:TIMEOUT  
RETRY:重试错误次数  
STATUS:checking/idle  
TIMEOUT:心跳超时阈值(始终为0，bug?)  
EXECUTE\_TIME:最近3个时段的平均响应时间，默认1，10，30分钟  
LAST\_ACTIVE\_TIME:上次收到心跳回复时间戳  
STOP:是否stop,和stop命令相关
### 3.11.2 show @@heartbeat.detail  where name=hostname;  
描述：展示指定datasource的heartbeat的详细信息，前提条件:至少发生过一次心跳语句（与dataNodeHeartbeatPeriod相关）。  
结果集举例:  
```  
mysql> show @@heartbeat.detail  where name='hostM1';
+--------+--------------+------+---------------------+--------------+
| NAME   | HOST         | PORT | TIME                | EXECUTE_TIME |
+--------+--------------+------+---------------------+--------------+
| hostM1 | 10.18x.2x.63 | 3320 | 2017-10-17 17:31:58 | 7            |
| hostM1 | 10.18x.2x.63 | 3320 | 2017-10-17 17:32:59 | 9            |
+--------+--------------+------+---------------------+--------------+
2 row in set (0.00 sec)
```  
结果列描述:  
NAME:dataHost名称  
HOST:主机名/IP  
PORT:端口  
TIME:收到心跳时间戳  
EXECUTE\_TIME:心跳执行耗时(毫秒) 
## 3.12 show @@processor  
描述：展示server的processor信息  
结果集举例：  
```  
mysql> show @@processor ;
+------------+--------+---------+-------------+---------+---------+--------------+--------------+------------+----------+----------+----------+
| NAME       | NET_IN | NET_OUT | REACT_COUNT | R_QUEUE | W_QUEUE | FREE_BUFFER  | TOTAL_BUFFER | BU_PERCENT | BU_WARNS | FC_COUNT | BC_COUNT |
+------------+--------+---------+-------------+---------+---------+--------------+--------------+------------+----------+----------+----------+
| Processor0 |   6834 |    2749 |           0 |       0 |       0 | 687194767360 | 687194767360 |          0 |        0 |        0 |        0 |
| Processor1 |   7221 |    2862 |           0 |       0 |       0 | 687194767360 | 687194767360 |          0 |        0 |        0 |        0 |
| Processor2 |   6830 |   31141 |           0 |       0 |       0 | 687194767360 | 687194767360 |          0 |        0 |        1 |        0 |
| Processor3 |   6375 |    2681 |           0 |       0 |       0 | 687194767360 | 687194767360 |          0 |        0 |        0 |        0 |
+------------+--------+---------+-------------+---------+---------+--------------+--------------+------------+----------+----------+----------+
4 rows in set (0.06 sec)
```  
结果列描述：  
NAME:名称  
NET\_IN:接收流量  
NET\_OUT:发送流量  
REACT\_COUNT:固定值0  
R\_QUEUE:固定值0  
W\_QUEUE:写队列大小  
FREE\_BUFFER:BufferPool free大小  
TOTAL\_BUFFER:BufferPool 总大小  
BU\_PERCENT:BufferPool使用率百分比  
BU\_WARNS:固定值0  
FC\_COUNT:前端连接数量  
BC\_COUNT:后端连接数量
## 3.13 show @@session  
描述：展示当前活动前端session的后端连接信息（较有用）  
结果集举例：  
```  
mysql>  show @@session ;
+---------+----------+----------------------------------------------------------+
| SESSION | DN_COUNT | DN_LIST                                                  |
+---------+----------+----------------------------------------------------------+
| 2       | 2        | MySQLConnection [id=59, lastTime=1508233042917 [,... ]   |
+---------+----------+----------------------------------------------------------+
1 row in set (0.00 sec)
```  
结果列描述：  
SESSION: 前端session id  
DN\_COUNT: 后端链接个数：  
DN\_LIST:后端连接的详情  
例如：  
MySQLConnection [id=59, lastTime=1508233042917, user=xxxx
, schema=dble\_test, old schema=dble\_test, borrowed=true, fromSlaveDB=false, thre
adId=23201,character\_set\_client=utf8,character\_set\_results=utf8,collation\_connec
tion=utf8\_general\_ci, txIsolation=3, autocommit=false, attachment=dn2{select * f
rom sharding\_two\_node LIMIT 100}.0, respHandler=com.actiontech.dble.backend.mysq
l.nio.handler.MultiNodeQueryHandler@181db802, host=10.18x.2x.64, port=3320, stat
usSync=com.actiontech.dble.backend.mysql.nio.MySQLConnection$StatusSync@d7da548,
 writeQueue=0, modifiedSQLExecuted=false]
MySQLConnection [id=58, lastTime=1508233042917, user=qrep, schema=dble_test, old
 schema=dble_test, borrowed=true, fromSlaveDB=false, threadId=11112,character\_se
t\_client=utf8,character\_set\_results=utf8,collation\_connection=utf8\_general\_ci, t
xIsolation=3, autocommit=false, attachment=dn1{select * from sharding\_two\_node L
IMIT 100}.0, respHandler=com.actiontech.dble.backend.mysql.nio.handler.MultiNode
QueryHandler@181db802, host=10.18x.2x.63, port=3320, statusSync=com.actiontech.d
ble.backend.mysql.nio.MySQLConnection$StatusSync@5882b3d, writeQueue=0, modified
SQLExecuted=false] 
含义:  
id:标识符  
lastTime：上次读写时间戳  
user:后端连接对应的用户  
schema:后端连接对应的schema  
old_schema:上次连接被使用时的schema  
borrowed:被使用  
fromSlaveDB:是否是从数据库  
threadId:对应后端连接在数据库内的线程id（show processlist）  
charset系列:字符集  
txIsolation:隔离级别  
autocommit:自动提交  
attachment:路由结果集  
respHandler:收到回复时处理的handler类  
host:host ip  
port:端口号  
statusSync:同步上下文的类  
writeQueue:写队列  
modifiedSQLExecuted:是否是增删改
## 3.14 show @@server  
描述：dble的当前信息  
结果集举例：  
```  
mysql> show @@server;
+------------+-------------+--------------+------------+---------------------+---------------+---------+--------+
| UPTIME     | USED_MEMORY | TOTAL_MEMORY | MAX_MEMORY | RELOAD_TIME         | ROLLBACK_TIME | CHARSET | STATUS |
+------------+-------------+--------------+------------+---------------------+---------------+---------+--------+
| 1h 4m 47s  |    17414592 |     87031808 | 1840250880 | 2017/10/17 16:42:09 |          -1   | utf8    | ON     |
+------------+-------------+--------------+------------+---------------------+---------------+---------+--------+
1 row in set (0.05 sec)
```  
结果列描述：  
UPTIME:服务已经启动时间  
USED\_MEMORY:已使用堆内存  
TOTAL\_MEMORY:总共的堆内存  
MAX\_MEMORY:最大可用堆内存  
RELOAD\_TIME:上次config加载时间  
ROLLBACK\_TIME:上次config的rollback时间  
CHARSET:字符集  
STATUS:在线状态
## 3.15 show @@sql  
实际只对查询做了统计，复杂查询引入后，只统计了简单查询
### 3.15.1 show @@sql [true]  
描述：展示用户近期执行完的50条sql语句(多余的每5秒清理一次).带参数true，表示查询结束后清空已经缓存的结果  
结果集举例：  
```  
mysql> show @@sql;
+------+------+---------------------+--------------+-------------------------------------------+
| ID   | USER | START_TIME          | EXECUTE_TIME | SQL                                       |
+------+------+---------------------+--------------+-------------------------------------------+
|    1 | root | 2017/10/17 17:37:22 |          381 | select * from sharding_two_node LIMIT 100 |
+------+------+---------------------+--------------+-------------------------------------------+
1 row in set (0.02 sec)
```  
结果列描述:  
ID:行号  
USER: 用户  
START\_TIME:上次接收请求时间戳   
EXECUTE\_TIME:响应时间  
SQL：略
### 3.15.2 show @@sql.slow [true]  
描述：展示执行时间超过给定阈值(默认100毫秒，可通过reload修改)的sql(默认10条，可以通过设置系统参数sqlRecordCount修改，多余的每5秒清理一次）.带参数true，表示查询结束后清空已经缓存的结果  
结果集举例：  
```  
mysql> show @@sql.slow;
+------+---------------------+--------------+-------------------------------------------+
| USER | START_TIME          | EXECUTE_TIME | SQL                                       |
+------+---------------------+--------------+-------------------------------------------+
| root | 2017/10/17 17:37:22 |          381 | select * from sharding_two_node LIMIT 100 |
+------+---------------------+--------------+-------------------------------------------+
1 row in set (0.07 sec)
```  
结果列描述：  
USER: 用户  
START\_TIME:上次接收请求时间戳  
EXECUTE\_TIME:响应时间  
SQL：略
### 3.15.3 show @@sql.sum[.user] [true]  
描述：展示用户的sql执行情况,是否带.user结果是一样的.带参数true，表示查询结束后清空已经缓存的结果  
结果集举例： 
```  
mysql> show @@sql.sum;
+------+------+------+------+------+------+--------+---------+--------------+--------------+---------------------+
| ID   | USER | R    | W    | R%   | MAX  | NET_IN | NET_OUT | TIME_COUNT   | TTL_COUNT    | LAST_TIME           |
+------+------+------+------+------+------+--------+---------+--------------+--------------+---------------------+
|    1 | root |    1 |    0 | 1.00 | 1    |     41 |     840 | [0, 0, 1, 0] | [0, 0, 1, 0] | 2017/10/17 17:37:23 |
+------+------+------+------+------+------+--------+---------+--------------+--------------+---------------------+
1 row in set (0.26 sec)

```   
结果列描述:  
ID:行号  
USER:用户  
R:读的次数  
W:写的次数，恒为零(因为未实现统计)  
R%:因为W为0，此值恒为100%  
MAX:最大并发数  
NET\_IN:网络流入量  
NET\_OUT:网络流出量  
TIME\_COUNT:query在四个时间区间的个数分布，四个区间分别是前一天22-06 夜间,06-13 上午,13-18下午,18-22 晚间  
TTL\_COUNT:query耗时在四个时间级别内的个数分布，四个区间分别是10毫秒内,10 - 200毫秒内,1秒内,超过 1秒  
LAST\_TIME:上次SQL执行时间戳
### 3.15.4 show @@sql.sum.table [true]  
描述：展示各个表的读写情况  
结果集举例：  
```  
mysql> show @@sql.sum.table;
+------+-------------------+------+------+------+-----------+-----------+---------------------+
| ID   | TABLE             | R    | W    | R%   | RELATABLE | RELACOUNT | LAST_TIME           |
+------+-------------------+------+------+------+-----------+-----------+---------------------+
|    1 | sharding_two_node |    1 |    0 | 1.00 | NULL      | NULL      | 2017/10/17 17:37:23 |
+------+-------------------+------+------+------+-----------+-----------+---------------------+
1 row in set (0.06 sec)
```  
结果列描述:  
ID:行号  
TABLE:表名(注:解析器实现很简单,可能有bug)  
R:读的次数  
W:写的次数，恒为零(因为未实现统计)  
R%:因为W为0，此值恒为100%  
RELATABLE:关联表的名称(目前拆分表关联查询都使用查询计划树,此值为NULL)  
RELACOUNT:关联表的个数(目前拆分表关联查询都使用查询计划树,此值为NULL)  
LAST\_TIME:上次SQL执行时间戳
### 3.15.5 show @@sql.high [true]  
描述：展示各个用户的高频sql(容量1024，超过会被定期清理，清理周期5秒).带参数true，表示查询结束后清空已经缓存的结果  
结果集举例：  
```  
mysql> show @@sql.high;
+------+------+-----------+----------+----------+----------+--------------+---------------------+-----------------------------------------+
| ID   | USER | FREQUENCY | AVG_TIME | MAX_TIME | MIN_TIME | EXECUTE_TIME | LAST_TIME           | SQL                                     |
+------+------+-----------+----------+----------+----------+--------------+---------------------+-----------------------------------------+
|    1 | root |         1 |      381 |      381 |      381 |          381 | 2017/10/17 17:37:23 | SELECT * FROM sharding_two_node LIMIT ? |
+------+------+-----------+----------+----------+----------+--------------+---------------------+-----------------------------------------+
1 row in set (0.06 sec)
```  
 结果列描述  
ID:行号  
USER:用户  
FREQUENCY:sql曾被执行次数  
AVG\_TIME:平均执行耗时  
MAX\_TIME:最大执行耗时  
MIN\_TIME:最小执行耗时  
EXECUTE\_TIME:最近一次执行耗时  
LAST\_TIME:最近一次执行时间戳 
SQL:略
### 3.15.6 show @@sql.lagre [true]  
描述：展示各个用户的结果集超过10000行的sql(容量为10,多的会被定时清理，清理周期5秒).带参数true，表示查询结束后清空已经缓存的结果  
结果集举例：  
```  
mysql> show @@sql.large;
+------+-------+---------------------+--------------+-----------------------------------------+
| USER | ROWS  | START_TIME          | EXECUTE_TIME | SQL                                     |
+------+-------+---------------------+--------------+-----------------------------------------+
| root | 20000 |2017/10/17 17:37:23  | 381          | SELECT * FROM sharding_two_node LIMIT ? |
+------+-------+---------------------+--------------+-----------------------------------------+
1 row in set (0.06 sec)
```  
结果列描述:  
USER: 用户  
ROWS: 该查询的行数  
START\_TIME:上次接收请求时间戳
EXECUTE\_TIME:响应时间  
SQL：略
### 3.15.7 show @@sql.condition  
描述：查询条件统计，需要配合reload @@query_cf 使用，前者设置了table&column后，运行此语句后展示sql查询条件统计信息.（最多100000条，超出后不再统计）  
比如select * from sharding_two_node where id =0; 和select * from sharding_two_node where id =1;  
结果集举例：  
```  
mysql>  show @@sql.condition;
+------+---------------------------------+-------+-------+
| ID   | KEY                             | VALUE | COUNT |
+------+---------------------------------+-------+-------+
|    2 | sharding_two_node.id            | 0     |     1 |
|    3 | sharding_two_node.id            | 1     |     2 |
|    2 | sharding_two_node.id.valuekey   | size  |     2 |
|    3 | sharding_two_node.id.valuecount | total |     3 |
+------+---------------------------------+-------+-------+
4 rows in set (0.05 sec)
```  
结果列描述:  
ID:行号  
KEY:schema.table 最后两行为schema.table.valuekey 和 schema.table.valuecount  
VALUE:对应key的value值  
COUNT:查询的次数
### 3.15.8 show @@sql.resultset  
描述：展示结果集大小超过某个阈值(默认512K，可以通过maxResultSet配置，最好为bufferPoolPageSize整数倍) 的sql，结果集统计信息  
结果集举例：  
```  
mysql>  show @@sql.resultset;
+------+------+-----------+---------------------------------+----------------+
| ID   | USER | FREQUENCY | SQL                             | RESULTSET_SIZE |
+------+------+-----------+---------------------------------+----------------+
|    1 | root |         1 | SELECT * FROM sharding_two_node | 1048576        |
+------+------+-----------+---------------------------------+----------------+
1 row in set (0.05 sec)
```  
结果列描述：  
ID:行号  
USER: 用户  
FREQUENCY:sql曾被执行次数  
SQL: 略  
RESULTSET\_SIZE:结果集的大小  
注：当前有bug
## 3.16 show @@syslog limit = lineNum  
show @@syslog limit = lineNum  
描述: 按时间从新到旧展示dble.log内容。  
结果：略
## 3.17 show @@sysparam  
描述：展示sysconfig参数配置  
结果：略
## 3.18 show @@threadpool  
描述：展示当前线程池信息    
   
结果集举例：  
```  
mysql> show @@threadpool;
+----------------------+-----------+--------------+-----------------+----------------+------------+
| NAME                 | POOL_SIZE | ACTIVE_COUNT | TASK_QUEUE_SIZE | COMPLETED_TASK | TOTAL_TASK |
+----------------------+-----------+--------------+-----------------+----------------+------------+
| Timer                |         1 |            0 |               0 |          22596 |      22596 |
| BusinessExecutor     |         8 |            1 |               0 |            216 |        217 |
| complexQueryExecutor |         0 |            0 |               0 |              0 |          0 |
+----------------------+-----------+--------------+-----------------+----------------+------------+
3 rows in set (0.03 sec)
```  
结果列描述：  
NAME:线程池名称  
POOL\_SIZE:线程池大小  
ACTIVE\_COUNT:活动数量  
TASK\_QUEUE\_SIZE:队列中的数量  
COMPLETED\_TASK:已完成的任务数量  
TOTAL\_TASK:总共任务数量   
## 3.19 show @@time 命令
### 3.19.1 show @@time.current  
结果：略  
描述：展示系统当前时间
### 3.19.2 show @@time.startup  
结果：略  
描述：展示系统启动时间
## 3.20 show @@version  
描述：展示dble版本  
结果：略
## 3.21 show @@white   
描述：展示配置的白名单信息  
结果集举例：  
```  
mysql> show @@white;
+-----------------+---------------+
| IP              | USER          |
+-----------------+---------------+
| 0:0:0:0:0:0:0:1 | root,man,man2 |
| 127.0.0.1       | root          |
+-----------------+---------------+
2 rows in set (0.02 sec)
```  
结果列描述：略
 
## 3.22 show @@binlog.status  
描述：对server下所有节点拉一条一致性的binlog线。  
结果举例：  
```  
mysql> show @@binlog.status;
+-------------------+------------------+----------+--------------+------------------+----------------------------------------------+
| Url               | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set                            |
+-------------------+------------------+----------+--------------+------------------+----------------------------------------------+
| 10.18x.2x.63:3320 | mysql-bin.000024 | 14128    |              |                  | 7ad71aab-de94-11e5-9488-3a935460da28:1-67646 |
| 10.18x.2x.64:3320 | mysql-bin.000049 | 604440   |              |                  | ba8f8b5c-debf-11e5-a87b-26b8a61f9012:1-91    |
+-------------------+------------------+----------+--------------+------------------+----------------------------------------------+
2 rows in set (0.11 sec)
```  
mysql> show @@binlog.status;  
 结果列描述：  
Url:下属节点的连接Url值  
其余列：等同于在对应结点上执行show master status的结果。
## 3.23 其他冗余命令  
show database  
等同于show @@database  

show datanode  
等同于show @@datanode  
   
show datanode where schema = xxx  
等同于show @@datanode where schema = xxx  
   
show datasource  
等同于show @@datasource  
   
show datasource where datanode = xxx  
等同于show @@datasource where datanode = xxx  
   
show datasource.synstatus  
等同于show @@datasource.synstatus  
   
show datasource.syndetail  
等同于show @@datasource.syndetail  
   
show datasource.cluster  
等同于show @@datasource.cluster  
   
show directmemory = 1 / 2  
等同于show @@directmemory = 1 / 2
 

# 4 switch命令(慎用)
格式: switch @@datasource keys|keys:value  
描述：切换datahost的当前活动节点（写节点）  
keys:datahost名字列表，可以是多个，用逗号隔开的key  
key:可以直接是datahost，也可以是datahost$0-n （如datahost$0-2实际会输出datahost[0],datahost[1],datahost[2]，疑似BUG）  
value:可以为空，入空，则切换到下一个写节点；否则应当是个整数i，切换到第i个节点   
结果：返回OK，未作异常处理，慎用   

# 5 kill命令  
格式：kill @@connection connet_list  
描述：关闭前端链接  
connet_list 为 前段连接id值的列表，用逗号隔开。ID可以通过show  @@connection 获取  
结果：返回OK  

# 6 offline命令  
格式: offline  
描述：设置dble处于离线状态, 之后外部对dble的ping命令，select user，心跳都会返回错误。  
问题：其他查询未处理，合理性需要考量  
结果：OK  

# 7 online命令  
格式: online  
描述：设置dble处于在线状态，与offline相反  
结果：OK  

# 8 stop @@heartbeat命令(慎用)  
格式:stop @@heartbeat keys:value  
描述：设置datahost名为key的host停止heartbeat n秒  
keys:datahost名字列表，可以是多个，用逗号隔开的key  
key:可以直接是datahost，也可以是datahost$0-n （如datahost$0-2实际会输出datahost[0],datahost[1],datahost[2]，疑似BUG）  
value:应当是个整数，单位毫秒  
结果：返回OK，未作异常处理，慎用  


# 9 reload命令
## 9.1 reload @@config
结果：OK 或者ERROR  
描述：重新加载数据源配置并自检，涉及rule.xml .schema.xml,server.xml 内容, 但不包含dataHosts 和dataNodes，自检失败将返回ERROR 
## 9.2 reload @@config_all
结果：OK 或者ERROR 
描述：重新加载所有配置并自检，涉及rule.xml .schema.xml,server.xml 内容，会重新加载配置dataHosts 和dataNodes，如果新的数据源无法正常连接则会失败。 
## 9.3 reload @@sqlslow [= n]
描述：设定用户分析统计的slow sql时间阈值到n 毫秒； 
如果语句中没有=或者格式不正确，则会设置为0.  
结果：OK  
## 9.4 reload @@query_cf= tablename&column_name|null
描述：重设@@sql.condition到table_name和column_name ,若格式不正确或者设为null，则设置为空。需要配合show @@sql.condition使用。  
结果：OK  
## 9.5 reload @@user_stat
结果：OK  
描述：清空 show @@sql 系列统计结果集  
 
#10 rollback命令
## 10.1 rollback @@config
结果：OK或者ERROR  
描述：针对reload @@config 或者reload @@config_all 操作，回滚为原有配置信息,注意可能与配置文件不同，是内存级别的修改。  

  
# 11 file命令
## 11.1 file @@list
描述：列出conf目录下文件  
结果：单列，其中每行格式为： 行号:文件名    time:上次更改时间(yyyy-MM-dd HH:mm）
## 11.2 file @@show filename
描述：展示配置文件conf/filename的内容
结果：单列，其中每行为conf/filename的每行内容
## 11.3 file @@upload fileName content
描述：加载content写到文件fileName中  
fileName前后必须以空格隔开，xml文件会做校验。  
结果：单行单列，返回加载是否成功  


# 12 log命令
log @@ file =  logname limit = rowLimit key = keyWord regex = regexStr  
描述：展示logs下文件logname的信息。  
格式错误导致参数列表为空，展示所有文件的信息。  
logname：不指定默认为dble.log  
rowLimit：以|或者逗号为分隔符，不指定默认为0:10000  
keyWord :筛选日志中包含key,如果需要筛选的key中包含空格，允许使用'key word'形式  
regexStr :筛选符合正则表达式的结果  
结果：单列，按行展示logs下文件logname的信息。
