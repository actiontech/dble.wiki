<h1>server.xml 配置</h1>

<h2>整体XML结构</h2>

+ system 
  - properties
+ user1
+ user2

<h2>配置选项</h2>

 + property  
 
<table class="confluenceTable">
   <tbody>
      <tr>
         <td colspan="1" class="confluenceTd"><strong>范围</strong></td>
         <td class="confluenceTd">
            <p><strong>配置名称</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>配置内容</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>可选项/默认值</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>详细作用原理或应用</strong></p>
         </td>
      </tr>
      <tr>
         <td rowspan="3" style="text-align: center;" class="confluenceTd">后端连接socket 配置</td>
         <td class="confluenceTd">
            <p>backSocketSoRcvbuf &nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>后端套接字接收缓冲区大小</p>
         </td>
         <td class="confluenceTd">
            <p>1024*1024*4，单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>在创建后端管道的时候作为buffer大小使用</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>backSocketSoSndbuf &nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>后端套接字发送缓冲区大小</p>
         </td>
         <td class="confluenceTd">
            <p>1024*1024，单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>在创建后端管道的时候作为buffer大小使用</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>backSocketNoDelay</p>
         </td>
         <td class="confluenceTd">
            <p>后端Nagle算法是否禁用</p>
         </td>
         <td class="confluenceTd">
            <p>1-是0-否，默认1&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>在创建后端管道的时候禁用延迟加载</p>
         </td>
      </tr>
      <tr>
         <td rowspan="3" style="text-align: center;" class="confluenceTd">前端连接socket 配置</td>
         <td class="confluenceTd">
            <p>frontSocketSoRcvbuf &nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>前端套接字接受缓冲区大小</p>
         </td>
         <td class="confluenceTd">
            <p>1024*1024，单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>在读取网络传输信息的时候作为每次缓冲的大小使用</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>frontSocketSoSndbuf &nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>前端套接字发送缓冲区大小</p>
         </td>
         <td class="confluenceTd">
            <p>1024*1024*4，单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>在创建前端管道的时候作为buffer大小使用</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>frontSocketNoDelay&nbsp;&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>前端Nagle算法是否禁用</p>
         </td>
         <td class="confluenceTd">
            <p>1-是0-否,默认1&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>在创建前端管道的时候禁用延迟加载</p>
         </td>
      </tr>
      <tr>
         <td rowspan="7" style="text-align: center;" class="confluenceTd">
            堆外内存管理
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            &nbsp;
         </td>
         <td class="confluenceTd">
            <p>bufferPoolChunkSize</p>
         </td>
         <td class="confluenceTd">内存池中分配的最小粒度</td>
         <td class="confluenceTd">
            <p>默认4096,单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>内存池中分配的最小粒度，需要的大小除以此粒度，向上取整</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>bufferPoolPageNumber</p>
         </td>
         <td class="confluenceTd">
            <p>预分配内存池页数量</p>
         </td>
         <td class="confluenceTd">
            <p>默认20×java虚拟机可使用核数</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化的时候通过和bufferPoolPageSize的相乘确定缓冲池最后的大小</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>bufferPoolPageSize</p>
         </td>
         <td class="confluenceTd">
            <p>预分配内存池页大小</p>
         </td>
         <td class="confluenceTd">
            <p>默认512*1024*4,单位字节</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化的时候通过和bufferPoolPageNumbe的相乘确定缓冲池最后的大小,</p>
            <p><strong>注意：虚拟机参数MaxDirectMemorySize需要大于bufferPoolPageNumber*bufferPoolPageSize，否则会触发OOM</strong></p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>useOffHeapForMerge</p>
         </td>
         <td class="confluenceTd">
            <p>处理跨分配结果合并是不是采用Direct Memory</p>
         </td>
         <td class="confluenceTd">
            <p>默认1</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化服务的时候会根据此配置初始化一个内存管理对象，并检查剩余内存的大小</p>
            <p>并在执行中影响内存请求时请求到的内存的管理方式，在合并多节点返回数据使用</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">memoryPageSize</td>
         <td colspan="1" class="confluenceTd">
            <p>每页内存的大小</p>
         </td>
         <td colspan="1" class="confluenceTd">
            <p>默认1m（写法带单位）</p>
         </td>
         <td colspan="1" class="confluenceTd">
            <p>影响在程序中申请内存的最小单位，在多节点结果合并使用</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">spillsFileBufferSize</td>
         <td colspan="1" class="confluenceTd">
            <p>写磁盘缓存大小</p>
         </td>
         <td colspan="1" class="confluenceTd">
            <p>默认 2K（写法带单位）</p>
         </td>
         <td colspan="1" class="confluenceTd">
            <p>在合并结果集内存不够用的时候通过写磁盘来进行缓冲，</p>
            <p>这个时候spillsFileBufferSize就是写磁盘流buffer的大小</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">dataNodeSortedTempDir</td>
         <td colspan="1" class="confluenceTd">写磁盘目录</td>
         <td colspan="1" class="confluenceTd">默认相对路径/sortDirs</td>
         <td colspan="1" class="confluenceTd">在合并结果集内存不够用的时候写磁盘</td>
      </tr>
      <tr>
         <td rowspan="5" style="text-align: center;" class="confluenceTd">
            <p>&nbsp;&nbsp;&nbsp;SQL</p>
            <p>统计管理</p>
         </td>
         <td class="confluenceTd">
            <p>bufferUsagePercent</p>
         </td>
         <td class="confluenceTd">
            <p>是否清理大结果集阈值</p>
         </td>
         <td class="confluenceTd">
            <p>默认80, 单位百分号</p>
         </td>
         <td class="confluenceTd">
            <p>在清理结果集的时候只有缓冲池使用率超过这一指标的时候才会调用到清理</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>useSqlStat</p>
         </td>
         <td class="confluenceTd">
            <p>是否启用SQL统计</p>
         </td>
         <td class="confluenceTd">
            <p>1-是0-否,默认1</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>1在服务初始化的时候如果开启SQL统计将会启动一个定时任务每5秒</p>
            <p>一次，清空SQL统计的数据</p>
            <p>2在查询结果统计归类的时候会根据这个配置影响是否派发</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>clearBigSqLResultSetMapMs</p>
         </td>
         <td class="confluenceTd">
            <p>定期大结果清理时间</p>
         </td>
         <td class="confluenceTd">
            <p>默认10*60*1000，单位毫秒</p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化的时候注册定时任务，并根据bufferpool使用率来清理缓存的结果集</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">sqlRecordCount</td>
         <td colspan="1" class="confluenceTd">慢查询记录阈值</td>
         <td colspan="1" class="confluenceTd">默认10</td>
         <td colspan="1" class="confluenceTd">大于次阈值的将会在内存不足时被定时清理</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">maxResultSet</td>
         <td colspan="1" class="confluenceTd">大结果集阈值</td>
         <td colspan="1" class="confluenceTd">默认512*1024 ，单位字节</td>
         <td colspan="1" class="confluenceTd">实现暂时有bug</td>
      </tr>
      <tr>
         <td rowspan="12" class="confluenceTd">
            系统服务基本参数<br><br><br><br><br><br><br><br>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>bindIp</p>
         </td>
         <td class="confluenceTd">
            <p>服务IP</p>
         </td>
         <td class="confluenceTd">
            <p>默认 "0.0.0.0"</p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化的时候作为侦听的IP</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>serverPort</p>
         </td>
         <td class="confluenceTd">
            <p>服务端口</p>
         </td>
         <td class="confluenceTd">
            <p>默认8066</p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化的时候作为服务侦听的</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>managerPort</p>
         </td>
         <td class="confluenceTd">
            <p>控制端口</p>
         </td>
         <td class="confluenceTd">
            <p>默认9066</p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化的时候作为控制侦听的</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>lowerCaseTableNames</p>
         </td>
         <td class="confluenceTd">
            <p>大小写敏感</p>
         </td>
         <td class="confluenceTd">
            <p>true 不敏感</p>
            <p>false敏感</p>
         </td>
         <td class="confluenceTd">
            <p>在代码里面所有涉及表明判断的时候使用到，如果开启true，</p>
            <p>大小写不敏感在代码判定的时候都会转化成小写进行判定</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>processors</p>
         </td>
         <td class="confluenceTd">
            <p>NIO核数量</p>
         </td>
         <td class="confluenceTd">
            <p>默认 java虚拟机可用核数</p>
         </td>
         <td class="confluenceTd">
            <p>NIO核数量</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>fakeMySQLVersion</p>
         </td>
         <td class="confluenceTd">
            <p>mycat模拟mysql版本号</p>
         </td>
         <td class="confluenceTd">
            <p>默认--（编译版本）</p>
         </td>
         <td class="confluenceTd">
            <p>模拟成正常的MySql版本在进行前端协议交互的时候能够使用到</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>processorExecutor&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>业务线程池数量</p>
         </td>
         <td class="confluenceTd">
            <p>默认 单核4 否则2倍核数</p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>sequnceHandlerType</p>
         </td>
         <td class="confluenceTd">
            <p>全局序列（主键）处理器的方式</p>
         </td>
         <td class="confluenceTd">
            <p>默认0</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化的时候根据这个配置选择不同的序列生成器进行加载</p>
            <p><s>0，通过静态配置文件sequence_conf.properties来设置全局sequence的取值范围</s></p>
            <p>1，mysql方式， sequence信息存储在数据库中&nbsp;</p>
            <p>2，时间戳方式， 依赖sequence_time_conf.properties</p>
            <p>3，ZK分布式主键生成</p>
            <p>4，ZK全局主键生成</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>mycatNodeId<span style="color: rgb(0,51,102);">&nbsp;</span></s><span style="color: rgb(0,51,102);"> serverNodeId</span></p>
         </td>
         <td class="confluenceTd">
            <p>服务编号</p>
         </td>
         <td class="confluenceTd">
            <p>默认1</p>
         </td>
         <td class="confluenceTd">
            <p>在分布式事务的时候构造 XATXID，</p>
            <p>其形式为$ServerName$.<span style="color: rgb(0,51,102);">serverNodeId</span>.xid</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">serverBacklog</td>
         <td colspan="1" class="confluenceTd">前端tcp连接 backlog</td>
         <td colspan="1" class="confluenceTd">默认2048</td>
         <td colspan="1" class="confluenceTd">前端tcp连接 backlog</td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>useHandshakeV10</p>
         </td>
         <td class="confluenceTd">
            <p>是否使用HandshakeV10</p>
         </td>
         <td class="confluenceTd">
            <p>1:是 , 0:否&nbsp;默认</p>
         </td>
         <td class="confluenceTd">
            <p>在前端的连接握手信息会根据这个配置有不同的变化(2.17.09.0将废弃)</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">showBinlogStatusTimeout</td>
         <td colspan="1" class="confluenceTd">拉取一致性binlog线的超时时间</td>
         <td colspan="1" class="confluenceTd">默认60000，单位毫秒</td>
         <td colspan="1" class="confluenceTd">拉取一致性binlog线的超时时间</td>
      </tr>
      <tr>
         <td rowspan="3" class="confluenceTd">
            &nbsp;功能性配置&nbsp;&nbsp;<br>&nbsp;<br>
            <p>&nbsp;</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>useCompression</p>
         </td>
         <td class="confluenceTd">
            <p>是否启用数据压缩</p>
         </td>
         <td class="confluenceTd">
            <p>默认 0否</p>
         </td>
         <td class="confluenceTd">
            <p>使用mysql压缩协议</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>usingAIO</p>
         </td>
         <td class="confluenceTd">
            <p>是否启用AIO</p>
         </td>
         <td class="confluenceTd">
            <p>默认0</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化服务的时候将会作为判断启用AIO或是NIO的依据</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>useZKSwitch</p>
         </td>
         <td class="confluenceTd">
            <p>是否启用useZKSwitch转换</p>
         </td>
         <td class="confluenceTd">
            <p>默认 true</p>
         </td>
         <td class="confluenceTd">
            <p>在MyCatServer初始化的时候会通过这个参数以及myid.properties</p>
            <p>中的loadZK的配置，如果两个配置都是true就会初始化一个进程间互斥锁</p>
            <p>之后会把初始化的dataHost信息写入到zk里面去存入到dnindex.properties里面</p>
            <p>&nbsp;</p>
         </td>
      </tr>
      <tr>
         <td rowspan="3" class="confluenceTd">
            &nbsp;连接缺省值&nbsp;&nbsp;&nbsp;
            <p>&nbsp;</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>charset</p>
         </td>
         <td class="confluenceTd">
            <p>字符集</p>
         </td>
         <td class="confluenceTd">
            <p>utf-8</p>
         </td>
         <td class="confluenceTd">
            <p>应用于所有字符集相关的部分，包括前端连接和后端连接</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>maxPacketSize</p>
         </td>
         <td class="confluenceTd">
            <p>包大小限制</p>
         </td>
         <td class="confluenceTd">
            <p>默认 16 * 1024 * 1024</p>
         </td>
         <td class="confluenceTd">
            <p>前后端管道建立的时候用作参数使用</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>txIsolation</p>
         </td>
         <td class="confluenceTd">
            <p>隔离级别</p>
         </td>
         <td class="confluenceTd">
            <p>默认 3</p>
         </td>
         <td class="confluenceTd">
            <p>执行具体SQL的时候会比较前后端连接，</p>
            <p>如果不一致将会执行session级别的事务set</p>
         </td>
      </tr>
      <tr>
         <td rowspan="4" class="confluenceTd">一致性检查</td>
         <td class="confluenceTd">
            <p>checkTableConsistency</p>
         </td>
         <td class="confluenceTd">
            <p>表格一致性检查</p>
         </td>
         <td class="confluenceTd">
            <p>默认0</p>
         </td>
         <td class="confluenceTd">
            <p>如果值为1，那么在服务初始化的时候会启动一个定时任务，在</p>
            <p>定时任务会检查DB是不是存在，表格是不是存在，表结构是否一致</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>checkTableConsistencyPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>表格一致性检查周期</p>
         </td>
         <td class="confluenceTd">
            <p>默认30分钟</p>
         </td>
         <td class="confluenceTd">
            <p>上一个配置的定时任务的周期</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>useGlobleTableCheck</p>
         </td>
         <td class="confluenceTd">
            <p>全局表一致性检测是否开启</p>
         </td>
         <td class="confluenceTd">
            <p>默认1开启</p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化时候会根据这个开启全局表一致性检查，周期为</p>
            <p>glableTableCheckPeriod</p>
            <p>会去查看记录数量以及内部列是否一致</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>glableTableCheckPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>全局表一致性检查周期</p>
         </td>
         <td class="confluenceTd">
            <p>默认一天一次</p>
         </td>
         <td class="confluenceTd">
            <p>上一个定时任务的周期</p>
         </td>
      </tr>
      <tr>
         <td rowspan="2" style="text-align: center;" class="confluenceTd">心跳任务周期</td>
         <td class="confluenceTd">
            <p>dataNodeIdleCheckPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>后端空闲连接心跳周期</p>
         </td>
         <td class="confluenceTd">
            <p>默认5*60*1000</p>
         </td>
         <td class="confluenceTd">
            <p>后端空闲连接心跳检查，超时关闭，调整容量</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>dataNodeHeartbeatPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>数据节点心跳任务周期</p>
         </td>
         <td class="confluenceTd">
            <p>10*1000 ms</p>
         </td>
         <td class="confluenceTd">
            <p>根据这个周期在服务初始化的时候注册心跳任务</p>
         </td>
      </tr>
      <tr>
         <td rowspan="3" style="text-align: center;" class="confluenceTd">processor内部前后端连接检查<br>&nbsp;</td>
         <td class="confluenceTd">
            <p>sqlExecuteTimeout</p>
         </td>
         <td class="confluenceTd">
            <p>后端连接执行超时时间</p>
         </td>
         <td class="confluenceTd">
            <p>默认 300S</p>
         </td>
         <td class="confluenceTd">
            <p>如果超过这个时间没有完毕，就直接关闭连接</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>idleTimeout</p>
         </td>
         <td class="confluenceTd">
            <p>（前端）连接无响应超时时间</p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;默认 30 * 60 * 1000</p>
         </td>
         <td class="confluenceTd">
            <p>在定时的数据节点遍历中会通过这个时间来判定连接是不是该收回</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>processorCheckPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>定时任务检查周期</p>
         </td>
         <td class="confluenceTd">
            <p>1000</p>
         </td>
         <td class="confluenceTd">
            <p>初始化的时候根据此配置设置后端连接检查的间隔时间</p>
         </td>
      </tr>
      <tr>
         <td rowspan="4" style="text-align: center;" class="confluenceTd">普通事务日志相关</td>
         <td class="confluenceTd">
            <p>recordTxn</p>
         </td>
         <td class="confluenceTd">
            <p>事务log记录</p>
         </td>
         <td class="confluenceTd">
            <p>默认0</p>
         </td>
         <td class="confluenceTd">
            <p>在初始化服务的时候会注册一个类，其作用就是将事务的log写到一个指定的文件中</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>transactionLogBaseDir</p>
         </td>
         <td class="confluenceTd">
            <p>事务log目录</p>
         </td>
         <td class="confluenceTd">
            <p>默认当前路径/txlogs</p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>transactionLogBaseName</p>
         </td>
         <td class="confluenceTd">
            <p>事务log文件名称</p>
         </td>
         <td class="confluenceTd">
            <p>默认server-tx</p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">transactionRatateSize</td>
         <td colspan="1" class="confluenceTd">事务单个文件大小</td>
         <td colspan="1" class="confluenceTd">默认16，单位M</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td rowspan="4" style="text-align: center;" class="confluenceTd">
            XA 事务
            <p>&nbsp;</p>
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>xaRecoveryLogBaseDir</p>
         </td>
         <td class="confluenceTd">
            <p>xa的tm日志路径</p>
         </td>
         <td class="confluenceTd">
            <p>相对路径/tmlogs/<span style="color: rgb(0,128,0);">&nbsp;</span></p>
         </td>
         <td class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">xaRecoveryLogBaseName</td>
         <td colspan="1" class="confluenceTd">xa的tm日志名称</td>
         <td colspan="1" class="confluenceTd">tmlog</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>xaSessionCheckPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>XA定时任务执行周期</p>
         </td>
         <td class="confluenceTd">
            <p>默认1000， 单位ms</p>
         </td>
         <td class="confluenceTd">
            <p>在server开始的时候会注册一个定时任务以此参数为执行周期</p>
            <p>（注：定时任务必定会被注册）</p>
            <p>如果有尝试多次没有成功提交的session在之后的定时任务会被重复提交</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>xaLogCleanPeriod</p>
         </td>
         <td class="confluenceTd">
            <p>定时XAlog清除周期</p>
         </td>
         <td class="confluenceTd">
            <p>默认1000， 单位ms</p>
         </td>
         <td class="confluenceTd">
            <p>在server开始的时候会根据这个周期注册一个定时任务</p>
            <p>（注：定时任务必定会被注册）</p>
            <p>定时清XA log</p>
         </td>
      </tr>
      <tr>
<td rowspan="6" style="text-align: center;" class="confluenceTd">内部参数，需整理（暂时可忽略）</td>
         <td colspan="1" class="confluenceTd">clusterHeartbeatPass</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">clusterHeartbeatUser</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">mappedFileSize</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">joinQueueSize</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td class="confluenceTd">mergeQueueSize</td>
         <td class="confluenceTd">&nbsp;</td>
         <td class="confluenceTd">&nbsp;</td>
         <td class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td colspan="1" class="confluenceTd">orderByQueueSize</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
         <td colspan="1" class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td rowspan="3" style="text-align: center;" class="confluenceTd">使用Nest Loop优化</td>
         <td class="confluenceTd">useJoinStrategy</td>
         <td class="confluenceTd">是否使用nest loop 优化</td>
         <td class="confluenceTd">默认不使用</td>
         <td class="confluenceTd">&nbsp;</td>
      </tr>
      <tr>
         <td class="confluenceTd">nestLoopConnSize</td>
         <td class="confluenceTd">临时表阈值</td>
         <td class="confluenceTd">默认4</td>
         <td rowspan="2" class="confluenceTd"><br>若临时表行数大于这两个值乘积，则报告错误</td>
      </tr>
      <tr>
         <td class="confluenceTd">nestLoopRowsSize</td>
         <td class="confluenceTd">临时表阈值</td>
         <td class="confluenceTd">默认2000</td>
      </tr>
      <tr>
         <td rowspan="7" style="text-align: center;" class="confluenceTd">废弃配置<br><br><br><br><br><br><br><br><br><br><br><br><br></td>
         <td class="confluenceTd">
            <p><s>processorBufferPoolType</s></p>
         </td>
         <td class="confluenceTd">
            <p>缓冲池类型</p>
         </td>
         <td class="confluenceTd">
            <p><s>默认 0</s></p>
         </td>
         <td class="confluenceTd">
            <p>在服务初始化的时候根据这个值确定缓冲池的类型</p>
            <p>0，直接缓冲块</p>
            <p>1，6个队列缓冲</p>
            <p>(实际1未完成，删除)</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>useStreamOutput</s></p>
         </td>
         <td class="confluenceTd">
            <p>启用结果集流输出，不经过合并模块</p>
         </td>
         <td class="confluenceTd">
            <p>默认 0</p>
         </td>
         <td class="confluenceTd">
            <p>有bug，无应用场景，废弃</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>systemReserveMemorySize</s></p>
         </td>
         <td class="confluenceTd">
            <p>系统预留内存</p>
         </td>
         <td class="confluenceTd">
            <p>384M</p>
         </td>
         <td class="confluenceTd">
            <p>在启用useOffHeapForMerge配置的时候如果系统剩余的内存小于这个配置</p>
            <p>，MyCat服务将不会启动（仅在配置useOffHeapForMerge的时候有效）</p>
            <p><strong>暂时废弃，待重审</strong></p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>sqlInterceptor</s></p>
         </td>
         <td class="confluenceTd">
            <p>SQL拦截器</p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;默认 io.mycat.server.interceptor.</p>
            <p>impl.DefaultSqlInterceptor</p>
         </td>
         <td class="confluenceTd">
            <p>拦截SQL，进行统计等处理，默认实现极影响性能，废弃</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>catletClassCheckSeconds</s></p>
         </td>
         <td class="confluenceTd">
            <p>类加载重载检查时间</p>
         </td>
         <td class="confluenceTd">
            <p>60</p>
         </td>
         <td class="confluenceTd">
            <p>Catlet 类加载器（废弃）</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>sqlInterceptorFile</s></p>
         </td>
         <td class="confluenceTd">
            <p>SQL解析器sqllogs</p>
         </td>
         <td class="confluenceTd">
            <p>默认 ./logs/sql.txt</p>
         </td>
         <td class="confluenceTd">
            <p>在每个SQL解析的之前都会通过写文件进行记录（废弃）</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><s>defaultSqlParser</s></p>
         </td>
         <td class="confluenceTd">
            <p>默认SQL解析器</p>
         </td>
         <td class="confluenceTd">
            <p>默认druidparser</p>
         </td>
         <td class="confluenceTd">
            <p>解析器不支持其他，废弃</p>
         </td>
      </tr>
   </tbody>
</table>

+ privileges

<table class="confluenceTable">
   <tbody>
      <tr>
         <td class="confluenceTd">
            <p><strong>配置名称</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>配置内容</strong></p>
         </td>
         <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
         <td class="confluenceTd">
            <p><strong>可选项/默认值</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>详细作用原理或应用</strong></p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>check</p>
         </td>
         <td class="confluenceTd">
            <p>是否需要检查</p>
         </td>
         <td colspan="1" class="confluenceTd">否</td>
         <td class="confluenceTd">
            <p>空</p>
         </td>
         <td class="confluenceTd">
            <p>如果在进行DML解析并进行用户权限检查的时候这个值是空或者是否的话默认拥有权限</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><strong>schema</strong></p>
         </td>
         <td class="confluenceTd">
            <p>用户的schema节点权限情况</p>
         </td>
         <td colspan="1" class="confluenceTd">是</td>
         <td class="confluenceTd">
            <p>空</p>
         </td>
         <td class="confluenceTd">
            <p>如果没有配置，默认拥有所有权限</p>
         </td>
      </tr>
   </tbody>
</table>

+ user.privileges.schema

<table class="confluenceTable">
   <tbody>
      <tr>
         <td class="confluenceTd">
            <p><strong>配置名称</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>配置内容</strong></p>
         </td>
         <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
         <td class="confluenceTd">
            <p><strong>可选项/默认值</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>详细作用原理或应用</strong></p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>name</p>
         </td>
         <td class="confluenceTd">
            <p>schema名称</p>
         </td>
         <td colspan="1" class="confluenceTd">否</td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>在校验权限的时候根据这个名称作为key值从内存里面获取权限配置的信息</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>dml</p>
         </td>
         <td class="confluenceTd">
            <p>dml权限</p>
         </td>
         <td colspan="1" class="confluenceTd">否</td>
         <td class="confluenceTd">
            <p>0000</p>
         </td>
         <td class="confluenceTd">
            <p>在权限判断的时候会用来进行权限判断，如果下属表设置了单独权限，会覆盖此权限</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p><strong>table</strong></p>
         </td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
         <td colspan="1" class="confluenceTd">是</td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>如果没有配置，则table继承schema的权限</p>
         </td>
      </tr>
   </tbody>
</table>

+ user.privileges.schema.table

<table class="confluenceTable">
   <tbody>
      <tr>
         <td class="confluenceTd">
            <p><strong>配置名称</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>配置内容</strong></p>
         </td>
         <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
         <td class="confluenceTd">
            <p><strong>可选项/默认值</strong></p>
         </td>
         <td class="confluenceTd">
            <p><strong>详细作用原理或应用</strong></p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>name</p>
         </td>
         <td class="confluenceTd">
            <p>表格名称</p>
         </td>
         <td colspan="1" class="confluenceTd">否</td>
         <td class="confluenceTd">
            <p>&nbsp;</p>
         </td>
         <td class="confluenceTd">
            <p>在权限判断的时候作为key值</p>
         </td>
      </tr>
      <tr>
         <td class="confluenceTd">
            <p>dml</p>
         </td>
         <td class="confluenceTd">
            <p>dml权限</p>
         </td>
         <td colspan="1" class="confluenceTd">否</td>
         <td class="confluenceTd">
            <p>0000</p>
         </td>
         <td class="confluenceTd">
            <p>在权限判断的时候会用来进行权限判断</p>
            <p>INSERT UPDATE SELECT DELETE的形式进行配置超过0的配置就是允许</p>
            <p>如果位数小于4位那么就被认为是前几位</p>
            <p>并且如果小于4位并操作超出的动作，譬如操作deleted但是配置的是001那么就会报错</p>
         </td>
      </tr>
   </tbody>
</table>

<h2>配置实例<h2>

例如： 

``` 

<?xml version="1.0" encoding="UTF-8"?>
<!-- - - Licensed under the Apache License, Version 2.0 (the "License"); 
	- you may not use this file except in compliance with the License. - You 
	may obtain a copy of the License at - - http://www.apache.org/licenses/LICENSE-2.0 
	- - Unless required by applicable law or agreed to in writing, software - 
	distributed under the License is distributed on an "AS IS" BASIS, - WITHOUT 
	WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. - See the 
	License for the specific language governing permissions and - limitations 
	under the License. -->
<!DOCTYPE dble:server SYSTEM "server.dtd">
<dble:server xmlns:dble="http://dble.cloud/">
    <system>
        <!-- base config -->
        <!--<property name="bindIp">0.0.0.0</property>-->
        <!-- property name="serverPort">8066</property> -->
        <!--<property name="managerPort">9066</property> -->
        <!-- true is not case sensitive ,false is case sensitive -->
        <property name="lowerCaseTableNames">true</property>
        <!-- <property name="processors">1</property>-->
        <!--<property name="processorExecutor">32</property> -->
        <!--<property name="fakeMySQLVersion">5.6.20</property>-->
        <property name="sequnceHandlerType">2</property>
        <!-- serverBacklog size,default 2048-->
        <property name="serverBacklog">2048</property>
        <!--<property name="serverNodeId">1</property>-->
        <!--<property name="showBinlogStatusTimeout">60000</property>-->

        <!--option-->
        <!--<property name="useCompression">1</property>-->
        <!--<property name="usingAIO">0</property>-->
        <!--<property name="useZKSwitch">true</property>-->

        <!--connection -->
        <!--<property name="charset">utf-8</property>-->
        <!--<property name="maxPacketSize">16777216</property>-->
        <!--<property name="txIsolation">3</property>-->

        <!--consistency-->
        <!-- check the consistency of table structure between nodes,default not -->
        <property name="checkTableConsistency">0</property>
        <!-- check periodt, he default period is 60000 milliseconds -->
        <property name="checkTableConsistencyPeriod">60000</property>
        <!-- 1 check the consistency of global table, 0 is not -->
        <property name="useGlobleTableCheck">0</property>
        <property name="glableTableCheckPeriod">86400000</property>

        <!-- heartbeat check period -->
        <property name="dataNodeIdleCheckPeriod">300000</property>
        <property name="dataNodeHeartbeatPeriod">10000</property>

        <!-- processor check conn-->
        <property name="processorCheckPeriod">1000</property><!-- unit millisecond -->
        <property name="sqlExecuteTimeout">300</property><!-- unit second -->
        <property name="idleTimeout">1800000</property><!-- unit millisecond -->

        <!-- transaction log -->
        <!-- 1 enable record the transaction log, 0 disable -->
        <property name="recordTxn">0</property>
        <!--<property name="transactionLogBaseDir">/txlogs</property>-->
        <!--<property name="transactionLogBaseName">server-tx</property>-->
        <!--<property name="transactionRatateSize">16</property>&lt;!&ndash; unit M &ndash;&gt;-->

        <!-- XA transaction -->
        <!-- use XA transaction ,if the mysql service crash,the unfinished XA commit/rollback will retry for several times
       it is the check period for ,default is 1000 milliseconds-->
        <property name="xaSessionCheckPeriod">1000</property>
        <!-- use XA transaction ,the finished XA log will removed. the default period is 1000 milliseconds-->
        <property name="xaLogCleanPeriod">1000</property>
        <!-- XA Recovery Log path -->
        <!--<property name="XARecoveryLogBaseDir">/tmlogs/</property>-->
        <!-- XA Recovery Log name -->
        <!--<property name="XARecoveryLogBaseName">tmlog</property>-->

        <!-- true is use JoinStrategy, default false-->
        <property name="useJoinStrategy">true</property>
        <property name="nestLoopConnSize">4</property>
        <property name="nestLoopRowsSize">2000</property>

        <!-- off Heap unit:bytes-->
        <property name="bufferPoolChunkSize ">4096</property>
        <property name="bufferPoolPageNumber ">512</property>
        <property name="bufferPoolPageSize ">2097152</property>
        <!-- off heap for merge/order/group/limit  1:enable,0:disable-->
        <property name="useOffHeapForMerge">1</property>
        <!--<property name="memoryPageSize">1m</property>-->
        <!--<property name="spillsFileBufferSize">2K</property>-->
        <!--<property name="dataNodeSortedTempDir">/sortDirs</property>-->

        <!-- sql statistics-->
        <!-- 1 means use SQL statistics, 0 means not -->
        <property name="useSqlStat">0</property>
        <!--<property name="bufferUsagePercent">80</property>-->
        <!--<property name="clearBigSqLResultSetMapMs">600000</property>-->
        <!--<property name="sqlRecordCount">10</property>-->
        <!--<property name="maxResultSet">524288</property>-->

        <!-- backSocket unit:bytes-->
        <!--<property name="backSocketSoRcvbuf ">4194304</property>-->
        <!--<property name="backSocketSoSndbuf">1048576</property>-->
        <!--<property name="backSocketNoDelay ">1</property>-->

        <!-- frontSocket-->
        <!--<property name="frontSocketSoRcvbuf ">1048576</property>-->
        <!--<property name="frontSocketSoSndbuf">4194304</property>-->
        <!--<property name="frontSocketNoDelay ">1</property>-->


    </system>

    <!-- firewall config -->
    <!--
    <firewall>
    <whitehost>
          <host host="127.0.0.1" user="root"/>
          <host host="0:0:0:0:0:0:0:1" user="root"/>
       </whitehost>
       <blacklist check="true">
       <property name="selelctAllow">false</property>
       </blacklist>
    </firewall>
    -->
    <user name="man1">
        <property name="password">654321</property>
        <property name="manager">true</property>
        <!-- manager user can't set schema-->
    </user>

    <user name="root">
        <property name="password">123456</property>
        <property name="schemas">TESTDB</property>

        <!-- table's DML privileges  INSERT/UPDATE/SELECT/DELETE -->
        <!--
        <privileges check="false">
            <schema name="TESTDB" dml="0110" >
                <table name="tb01" dml="0000"></table>
                <table name="tb02" dml="1111"></table>
            </schema>
        </privileges>
         -->
    </user>

    <user name="user">
        <property name="password">user</property>
        <property name="schemas">TESTDB</property>
        <property name="readOnly">true</property>
    </user>

</dble:server>


```