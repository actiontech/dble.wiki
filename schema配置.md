<h1>schema.xml配置</h1>
<h2>整体XML结构</h2>

+ schema
  - table
+ dataNode
+ dataHost
  - writeHost
      + readHost

<h2>配置选项</h2>

+ dataHost

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|name|节点名称|否|&emsp;|1在代码中作为dataHost的唯一标识，不允许重复|
|maxCon|最大连接数|否|&emsp;|1会在发送mysql报文的时候被加到相应的位置上去<br>2并且在定时清理或创建空闲连接的时候会被使用来判断是否还需要新建连接
|minCon|空闲时保有最小连接数|否|&emsp;|1在服务的启动时会根据dataNodeIdleCheckPeriod的时间周期注册的定时任务中会根据这<br>个配置的值来创建或者是删除连接<br>当空闲连接大于这个值，那么就会删除，如果空闲连接小于这个值并小于maxCon，那么就会创建连接到补齐这个数|
|balance|负载均衡模式|否|0不做均衡<br>1读随机分发到空闲写或者读库<br>2所有读操作随机分配<br>3 读随机的分发到对应读库|在进行读负载均衡的时候会根据这个配置进行switch根据配置的具体信息进行判定可选节点内容<br>0：直接返回当前激活的写库<br>1：在除当前激活写节点之外随机选择一个<br>2：所有可用节点随便选一个<br>3：只在可用读库随机选择一个|
|switchType|读取切换类型|否|-1 表示不自动切换<br>1 默认值，自动切换<br>2 基于MySQL主从同步的状态决定是否切换<br>3 基于 MySQL galary cluster 的切换机制|1switchType !=2在读负载均衡就不会进行读库延迟检测<br>2switchType=-1 在初始化DBpool的时候只会初始化第一个读库<br>3switchType=2 且心跳语句为show slave status的时候处理心跳返回信息将会处理从库的状态<br>4 switchType 且心跳语句为show status like 'wsrep%'处理心跳信息的时候将会对于返回的结果进行详细判断，见heartbeat|
|slaveThreshold|读库延迟控制，延迟超过指定时间之后不进行读取|否|默认-1 无延迟|1在进行读取负载均衡的时候会根据最近一次的心跳状态以及读库和主库的延迟进行判断，如果延迟超过slaveThreshold配置，则认为此节点不适合进行读取<br>2 此配置会影响到进行读负载均衡的时候延迟检测的开启，如果slaveThreshold=-1或者switchType !=2那么就不会进行读库延迟检测|
|tempReadHostAvailable|写库宕机之后读库是否可以提供服务|否|默认0否|1如果在进入读均衡分配的时候发现写库挂掉，就会通过配置进行判断，如果配置为1那么就会在依然存在读库中实现请求下发|

|heartbeat|心跳语句|否|空|1会在Mycat服务启动时设置的心跳任务里面被使用到，用于进行mysql实例状态的判断<br>2同时如果heartbeat满足以下两种情况<br>show slave status如果Seconds_Behind_Master返回的状态有延迟，那么会被记入mysql实例的主从延迟中，影响读请求的路由分发，延迟超限只读主库<br>show status like 'wsrep%'返回状态会根据galera集群的配置信息wsrep_cluster_status=Primary、wsrep_connected=ON、wsrep_ready=ON进行判断，如果状态不正确，心跳结果就视为失败|
|writeHost|写节点，见下writeHost|是|空|具体的物理节点配置|

+ writeHost

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|host|写节点名称|否|空|节点名称作为标识|
|url|写节点地址ip:port|否|空|被分成IP和PORT用于连接数据库|
|user|写节点用户|否|空|用于连接数据库|
|password|写节点用户密码|否|空|用于连接数据库|
|usingDecrypt|是否启用加密password以形式type:host:user:password配置的时候|否|0|usingDecrypt如果是1那么在初始化的时候会根据RSA算法进行对于password的解密并认为解密之后的数据内容为type:host:user:password解密的公钥是常量|
|weight|写节点权重|否|0|在之前所有的进行负载随机选择的内部实现调用，在真正实现随机的过程中会查看所有节点的权重是否相等，如果不相等，那么就会采用权重随机的方法进行随机获取|
|readHost|对应读写分离读节点配置信息，详见readHost|是|空|用来关联读写节点关系|

 + readHost 
 
| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|host|只读节点名称|否|空|节点名称作为标识|
|url|只读节点连接ip:port|否|空|被分成IP和PORT用于连接数据库|
|user|只读节点用户|否|空|用于连接数据库|
|password|只读节点密码|否|空|	用于连接数据库|
|usingDecrypt|只读节点是否启用加密password以形式type:host:user:password配置的时候|否|0|	usingDecrypt如果是1那么在初始化的时候会根据RSA算法进行对于password的解密并认为解密之后的数据内容为type:host:user:password解密的公钥是常量|
|weight|只读节点权重（随机选择的时候使用）|否|默认0|在之前所有的进行负载随机选择的内部实现调用，在真正实现随机的过程中会查看所有节点的权重是否相等，如果不相等，那么就会采用权重随机的方法进行随机获取|

+ dataNode

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|name|数据节点名称|否|空|作为数据节点的标识以及键|
|database|dataNode对应的存在于mysql物理实例中的schema，可以配置多个使用,$-分割|否|空|	所使用的详细数据库节点<br>1在重载配置时进行比较的项目<br>2在获取已存在数据库连接时用到<br>3 在创建需要的数据库连接时使用到|
|dataHost|dataNode对应的数据库实例,可以配置多个使用,$-分割|否|空|1用于关联对应的Host节点<br>2在dataNode依照Host排序的时候进行划分的依据|

+ schema

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|name|schema名称|否|&emsp;|	schema的唯一标识，不允许重复|
|dataNode|涉及的数据点|否|缺省无，最多一个|无配置则只加载xml中的table子节点<br>配置后，对应的在实际schema下存在的，并且不在配置内的table被视为single node table|
|sqlMaxLimit|最大返回结果集限制|否|-1|在SQL执行之前会根据这个添加限制，如果SQL中已有限制则无效|
|table|详见table配置选项|是|&emsp;|每个表格的详细配置信息|

 + table

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|name|表格名称|否|空|表格信息的主要标识，可以配置多个使用’,’分割|
|primaryKey|表格主键|否|空|1在判断是否需要添加返回信息条数限制有使用到，如果判断信息包含主键就不需要限制<br>2结果集缓存判断，如果查询条件包含主键不需要缓存结果集（单表主键查询）<br>3用于简单判断insert语句是否合理<br>4用户从缓存池中获取缓存信息|
|autoIncrement|主键是否自增|否|false|1在插入数据库信息前都会用此配置来进行判断，不同的结果走不同的方法|
|needAddLimit|是否需要加返回结果集限制|否|true|与schemas 中的对应配置效果相同，但是覆盖schemas 中配置|
|type|表格类型|否|默认default global|1在是否需要缓存的时候判断使用，全局表不进行缓存<br>2在是否需要对于结果集做限制的时候进行使用，如果是全局表，且在表中没有注明不需要限制返回结果，默认需要限制<br>3判断全局表不支持multi table related update<br>4 参与路由的计算,如果查询全是全局表只计算一遍路由,在分库表找路由的时候跳过等|
|dataNode|表格涉及的数据节点|否|空|1如果使用distribute函数会对于所有的dataNode重新按照dataHost排序<br>2使用简便的配置方法dn$1-90相当于dn1....dn90<br>3参与配置重载的compair<br>4参与各种路由运算|
|rule|表格使用的分片规则|否|空|1在初始化的时候将会在一个map中以rulename_table的形式进行存储<br>2用来进行路由的时候调用对应的方法|
|ruleRequired|是否有绑定具体的rule|否|默认false|1，在每次如果要进行分片分表的规则检查的时候调用，如果是false不需要进行存在规则检查|
|childTable|关联子表信息，详见childTable选项|是|空|路由是通过父子关系进行ER关联|
 + childTable

| 配置名称 | 配置内容&示例 | 多节点 |可选项/默认值|详细作用原理或应用|
| :------:| :------: | :------: | :------: | :------ |
|name|表格名称|否|空|子表名称|
|joinKey|和父表进行查询时候join使用的字段|否|空|1存放到对应表的bean的joinKey属性，<br>2在调用到方法genLocateRootParentSQL的时候会被使用到，在初始化的时候已经会被调用并<br>把相关的结果返回给属性locateRTableKeySql<br>3在parserChildTable这个方法中会应用到对应的信息，作为SQL的条件拼接在一个方法statementParse中会被调用|
|parentKey|父表中join使用的对应字段|否|空|在和父表进行join查询的时候用以拼接到SQL|
|primaryKey|表格主键|否|空|1在判断是否需要添加返回信息条数限制有使用到，如果判断信息包含主键就不需要限制<br>2结果集缓存判断，如果查询条件包含主键不需要缓存结果集（单表主键查询）<br>3用于简单判断insert语句是否合理<br>4用户从缓存池中获取缓存信息|
|autoIncrement|主键是否自增|否|false|1在插入数据库信息前都会用此配置来进行判断，不同的结果走不同的方法|
|needAddLimit|是否需要加返回结果集限制|否|	默认true|与schemas 中的对应配置效果相同，但是覆盖schemas 中配置|
|childTable|可以出现嵌套模式的父子表|是|空|作为这个子表的子表存在的表格配置信息|

<h2>配置实例</h2>

<pre>&lt;?xml version="1.0"?>
&lt;!DOCTYPE dble:schema SYSTEM "schema.dtd">
&lt;dble:schema xmlns:dble="http://dble.cloud/">

    &lt;schema name="TESTDB">
        &lt;!-- auto sharding by id (long) -->
        &lt;table name="travelrecord" dataNode="dn1,dn2" rule="sharding-by-hash2"/>

        &lt;!-- global table is auto cloned to all defined data nodes ,so can join
            with any table whose sharding node is in the same data node -->
        &lt;table name="company" primaryKey="ID" type="global" dataNode="dn1,dn2,dn3,dn4"/>
        &lt;table name="goods" primaryKey="ID" type="global" dataNode="dn1,dn2"/>
        &lt;!-- random sharding using mod sharind rule -->
        &lt;table name="hotnews" primaryKey="ID" autoIncrement="true" dataNode="dn1,dn2,dn3,dn4"
               rule="sharding-by-mod"/>
        &lt;table name="customer" primaryKey="ID" dataNode="dn1,dn2"
               rule="sharding-by-mod">
            &lt;childTable name="orders" primaryKey="ID" joinKey="customer_id"
                        parentKey="id">
                &lt;childTable name="order_items" joinKey="order_id"
                            parentKey="id"/>
            &lt;/childTable>
            &lt;childTable name="customer_addr" primaryKey="ID" joinKey="customer_id"
                        parentKey="id"/>
        &lt;/table>
    &lt;/schema>
    &lt;!-- &lt;dataNode name="dn1$0-743" dataHost="localhost1" database="db$0-743"
        /> -->
    &lt;dataNode name="dn1" dataHost="localhost1" database="db1"/>
    &lt;dataNode name="dn2" dataHost="localhost1" database="db2"/>
    &lt;dataNode name="dn3" dataHost="localhost1" database="db3"/>
    &lt;dataNode name="dn4" dataHost="localhost1" database="db4"/>
    &lt;dataHost name="localhost1" maxCon="1000" minCon="10" balance="0"
              writeType="0" switchType="1" slaveThreshold="100">
        &lt;heartbeat>select user()</heartbeat>
        &lt;!-- can have multi write hosts -->
        &lt;writeHost host="hostM1" url="localhost:3306" user="root"
                   password="123456">
            &lt;!-- can have multi read hosts -->
            &lt;readHost host="hostS2" url="192.168.1.200:3306" user="root" password="xxx"/>
        &lt;/writeHost>
        &lt;writeHost host="hostS1" url="localhost:3316" user="root"
                   password="123456"/>
        &lt;!-- &lt;writeHost host="hostM2" url="localhost:3316" user="root" password="123456"/> -->
    &lt;/dataHost>
&lt;/dble:schema></pre>
