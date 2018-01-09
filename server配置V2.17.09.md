<h1>server.xml 配置</h1>

<h2>整体XML结构</h2>

+ system 
  - properties
+ user1
+ user2

<h2>配置选项</h2>

 + property  
<table>
            <tbody>
            <tr>
                <td colspan="1" class="confluenceTd"><strong>范围</strong></td>
                <td class="confluenceTd"><br>
                    <p><strong>配置名称</strong></p><br></td>
                <td class="confluenceTd"><br>
                    <p><strong>配置内容</strong></p><br></td>
                <td class="confluenceTd"><br>
                    <p><strong>默认值/单位</strong></p><br></td>
                <td class="confluenceTd"><br>
                    <p><strong>详细作用原理或应用</strong></p><br></td>
                <td class="confluenceTd"><br>
                    <p><strong>配置范围</strong></p><br></td>
                <td class="confluenceTd"><br>
                    <p><strong>实例/全局属性</strong></p><br></td>
            </tr>
            <tr>
                <td rowspan="3" style="text-align: center;" class="confluenceTd">后端连接socket 配置</td>
                <td class="confluenceTd"><br>
                    <p>backSocketSoRcvbuf &nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端套接字接收缓冲区大小</p><br></td>
                <td class="confluenceTd"><br>
                <p>1024<em>1024</em>4，单位字节</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在创建后端管道的时候作为buffer大小使用</p><br></td>
                <td class="confluenceTd"><br>
                    正整数<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>backSocketSoSndbuf &nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端套接字发送缓冲区大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1024<em>1024，单位字节</em></p><em><br> </em></td>
                <td class="confluenceTd"><br>
                    <p>在创建后端管道的时候作为buffer大小使用</p><br></td>
                <td class="confluenceTd"><br>
                    正整数<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>backSocketNoDelay</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端Nagle算法是否禁用</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1/单位无</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在创建后端管道的时候禁用延迟加载，会影响网络包的情况
                        详见<a href="https://docs.oracle.com/javase/7/docs/api/java/net/StandardSocketOptions.html#TCP_NODELAY">相关资料</a>
                    </p><br></td>
                <td class="confluenceTd"><br>
                    1-是,0-否<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="3" style="text-align: center;" class="confluenceTd">前端连接socket 配置</td>
                <td class="confluenceTd"><br>
                    <p>frontSocketSoRcvbuf &nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>前端套接字接受缓冲区大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p>10241X1024，单位字节</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在读取网络传输信息的时候作为每次缓冲的大小使用</p><br></td>
                <td class="confluenceTd"><br>
                    正整数<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>frontSocketSoSndbuf &nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>前端套接字发送缓冲区大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1024<em>1024</em>4，单位字节</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在创建前端管道的时候作为buffer大小使用</p><br></td>
                <td class="confluenceTd"><br>
                    正整数<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>frontSocketNoDelay&nbsp;&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>前端Nagle算法是否禁用</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1-是0-否,默认1&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在创建前端管道的时候禁用延迟加载
                        <a href="https://docs.oracle.com/javase/7/docs/api/java/net/StandardSocketOptions.html#TCP_NODELAY">相关资料</a>
                    </p><br></td>
                <td class="confluenceTd"><br>
                    1-是,0-否<br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="7" style="text-align: center;" class="confluenceTd"><br> 堆外内存管理<br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br> &nbsp;<br></td>
                <td class="confluenceTd"><br>
                    <p>bufferPoolChunkSize</p><br></td>
                <td class="confluenceTd">内存池中分配的最小粒度</td>
                <td class="confluenceTd"><br>
                    <p>默认4096,单位字节</p><br></td>
                <td class="confluenceTd"><br>
                    <p>内存池中分配的最小粒度，需要的大小除以此粒度，向上取整</p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>bufferPoolPageNumber</p><br></td>
                <td class="confluenceTd"><br>
                    <p>预分配内存池页数量</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认20×java虚拟机可使用核数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化的时候通过和bufferPoolPageSize的相乘确定缓冲池最后的大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>bufferPoolPageSize</p><br></td>
                <td class="confluenceTd"><br>
                    <p>预分配内存池页大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认512<em>1024</em>4,单位字节</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化的时候通过和bufferPoolPageNumbe的相乘确定缓冲池最后的大小,</p><br>
                    <p>
                        <strong>注意：虚拟机参数MaxDirectMemorySize需要大于bufferPoolPageNumber<em>bufferPoolPageSize，否则会触发OOM</em></strong>
                    </p><em><br> </em></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>useOffHeapForMerge</p><br></td>
                <td class="confluenceTd"><br>
                    <p>处理跨分配结果合并是不是采用Direct Memory</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化服务的时候会根据此配置初始化一个内存管理对象，并检查剩余内存的大小</p><br>
                    <p>并在执行中影响内存请求时请求到的内存的管理方式，在合并多节点返回数据使用</p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">memoryPageSize</td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>每页内存的大小</p><br></td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>默认1m（写法带单位）</p><br></td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>影响在程序中申请内存的最小单位，在多节点结果合并使用</p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">spillsFileBufferSize</td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>写磁盘缓存大小</p><br></td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>默认 2K（写法带单位）</p><br></td>
                <td colspan="1" class="confluenceTd"><br>
                    <p>在合并结果集内存不够用的时候通过写磁盘来进行缓冲，</p><br>
                    <p>这个时候spillsFileBufferSize就是写磁盘流buffer的大小</p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">dataNodeSortedTempDir</td>
                <td colspan="1" class="confluenceTd">写磁盘目录</td>
                <td colspan="1" class="confluenceTd">默认相对路径/sortDirs</td>
                <td colspan="1" class="confluenceTd">在合并结果集内存不够用的时候写磁盘</td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p></p><br></td>
            </tr>
            <tr>
                <td rowspan="5" style="text-align: center;" class="confluenceTd"><br>
                    <p>&nbsp;&nbsp;&nbsp;SQL</p><br>
                    <p>统计管理</p><br></td>
                <td class="confluenceTd"><br>
                    <p>bufferUsagePercent</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否清理大结果集阈值</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认80, 单位百分号</p><br></td>
                <td class="confluenceTd"><br>
                    <p>定时任务resultSetMapClear使用，周期clearBigSqLResultSetMapMs，定时清理统计的结果集，当定时任务执行时发现结果集统计超过阀值，触发清理结果集的行为</p><br></td>
                <td class="confluenceTd"><br>
                    <p>0-100</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>useSqlStat</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否启用SQL统计</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1/单位无</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>启用之后会对于下发的查询进行SQL的统计，分别按照用户、表格、查询条件进行存放在内存中</p>
                    <p>并且开启之后会随之开启recycleSqlStat定时任务以固定5秒一次的周期回收SQL统计的结果</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1-是0-否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>clearBigSqLResultSetMapMs</p><br></td>
                <td class="confluenceTd"><br>
                    <p>定期大结果清理时间</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认600*1000，单位毫秒</p><em><br> </em></td>
                <td class="confluenceTd"><br>
                    <p>定时任务resultSetMapClear的执行周期，定时清理记录的查询结果集</p><br>
                    <p></p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">sqlRecordCount</td>
                <td colspan="1" class="confluenceTd">慢查询记录阈值</td>
                <td colspan="1" class="confluenceTd">默认10,单位条</td>
                <td colspan="1" class="confluenceTd">在定时任务recycleSqlStat中会进行sql记录的清理,当发现记录的慢查询SQL数量超过阀值时，会仅保留阀值数量个元素</td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">maxResultSet</td>
                <td colspan="1" class="confluenceTd">大结果集阈值</td>
                <td colspan="1" class="confluenceTd">默认512×1024 ，单位字节</td>
                <td colspan="1" class="confluenceTd">当查询的结果集超过这个阀值时，查询的SQL和查询结果集的大小才会被记录到结果集统计里面</td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="12" class="confluenceTd"><br> 系统服务基本参数<br><br><br><br><br><br><br><br><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>bindIp</p><br></td>
                <td class="confluenceTd"><br>
                    <p>服务IP</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 "0.0.0.0"</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在服务初始化的时候作为侦听的IP</p><br></td>
                <td class="confluenceTd"><br>
                    <p>有效IP地址，如非特殊情况默认即可</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>serverPort</p><br></td>
                <td class="confluenceTd"><br>
                    <p>服务端口</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认8066</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在服务初始化的时候作为服务侦听的端口</p><br></td>
                <td class="confluenceTd"><br>
                    <p>机器空闲端口</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>managerPort</p><br></td>
                <td class="confluenceTd"><br>
                    <p>控制端口</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认9066</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在服务初始化的时候作为控制侦听的</p><br></td>
                <td class="confluenceTd"><br>
                    <p>机器空闲端口</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>lowerCaseTableNames</p><br></td>
                <td class="confluenceTd"><br>
                    <p>大小写敏感</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认true 不敏感</p></td>
                <td class="confluenceTd"><br>
                    <p>在代码里面所有涉及表明判断的时候使用到，如果开启true，</p><br>
                    <p>大小写不敏感在代码判定的时候都会转化成小写进行判定</p><br></td>
                <td class="confluenceTd"><br>
                    <p>true 不敏感</p><br>
                    <p>false敏感</p></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>processors</p><br></td>
                <td class="confluenceTd"><br>
                    <p>NIO处理器的数量(进行IO吞吐的线程数)</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 java虚拟机可用核数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>NIO核数量</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>fakeMySQLVersion</p><br></td>
                <td class="confluenceTd"><br>
                    <p>mycat模拟mysql版本号</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认--（编译版本）</p><br></td>
                <td class="confluenceTd"><br>
                    <p>模拟成正常的MySql版本在进行前端协议交互的时候能够使用到</p><br></td>
                <td class="confluenceTd"><br>
                    <p>需要模拟的MYSQL版本号</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>processorExecutor&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>业务线程池数量(进行具体业务处理的线程池大小)</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 单核4 否则2倍核数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>sequnceHandlerType</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局序列（主键）处理器的方式</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认0</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化的时候根据这个配置选择不同的序列生成器进行加载</p><br>
                    <p><s>0，通过静态配置文件sequence_conf.properties来设置全局sequence的取值范围</s></p><br>
                    <p>1，mysql方式， sequence信息存储在数据库中&nbsp;</p><br>
                    <p>2，时间戳方式， 依赖sequence_time_conf.properties</p><br>
                    <p>3，ZK分布式主键生成</p><br>
                    <p>4，ZK全局主键生成</p><br></td>
                <td class="confluenceTd"><br>
                    <p>0，1，2，3，4</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>mycatNodeId<span style="color: rgb(0,51,102);">&nbsp;</span></s><span
                            style="color: rgb(0,51,102);"> serverNodeId</span></p><br></td>
                <td class="confluenceTd"><br>
                    <p>服务编号</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在分布式事务的时候构造 XATXID，</p><br>
                    <p>其形式为$ServerName$.<span style="color: rgb(0,51,102);">serverNodeId</span>.xid</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">serverBacklog</td>
                <td colspan="1" class="confluenceTd">前端tcp连接 backlog</td>
                <td colspan="1" class="confluenceTd">默认2048</td>
                <td colspan="1" class="confluenceTd">前端tcp连接 backlog</td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">showBinlogStatusTimeout</td>
                <td colspan="1" class="confluenceTd">拉取一致性binlog线的超时时间</td>
                <td colspan="1" class="confluenceTd">默认60000，单位毫秒</td>
                <td colspan="1" class="confluenceTd">拉取一致性binlog线的超时时间</td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td rowspan="3" class="confluenceTd"><br> &nbsp;功能性配置&nbsp;&nbsp;<br>&nbsp;<br><br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>useCompression</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否启用数据压缩</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 0否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>使用mysql压缩协议</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1 - 是 0 - 否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>usingAIO</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否启用AIO</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认0</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化服务的时候将会作为判断启用AIO或是NIO的依据</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1 - 是 0 - 否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>useZKSwitch</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否启用useZKSwitch转换</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 true</p><br></td>
                <td class="confluenceTd"><br>
                    <p>是否使用ZK记录节点切换的结果，当且仅当myid.properties中的ZK配置有效时才启用，会将本地文件状态下的dnindex.properties信息保存到ZK的对应路径中使用</p><br></td>
                <td class="confluenceTd"><br>
                    <p>true 是 false否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td rowspan="3" class="confluenceTd"><br> &nbsp;连接缺省值&nbsp;&nbsp;&nbsp;<br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>charset</p><br></td>
                <td class="confluenceTd"><br>
                    <p>字符集</p><br></td>
                <td class="confluenceTd"><br>
                    <p>utf-8</p><br></td>
                <td class="confluenceTd"><br>
                    <p>应用于所有字符集相关的部分，包括前端连接和后端连接</p><br></td>
                <td class="confluenceTd"><br>
                    <p>有效字符集</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>maxPacketSize</p><br></td>
                <td class="confluenceTd"><br>
                    <p>包大小限制</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 16 <em> 1024 </em> 1024</p><br></td>
                <td class="confluenceTd"><br>
                    <p>前后端管道建立的时候用作参数使用</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>txIsolation</p><br></td>
                <td class="confluenceTd"><br>
                    <p>隔离级别</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 3</p><br></td>
                <td class="confluenceTd"><br>
                    <p>执行具体SQL的时候会比较前后端连接，</p><br>
                    <p>如果不一致将会执行session级别的事务set</p><br></td>
                <td class="confluenceTd"><br>
                    <p> 1 - READ_UNCOMMITTED,2-READ_COMMITTED, 3-REPEATED_READ, 4-SERIALIZABLE</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局</p><br></td>
            </tr>
            <tr>
                <td rowspan="4" class="confluenceTd">一致性检查</td>
                <td class="confluenceTd"><br>
                    <p>checkTableConsistency</p><br></td>
                <td class="confluenceTd"><br>
                    <p>表格一致性检查</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认0</p><br></td>
                <td class="confluenceTd"><br>
                    <p>如果值为1，那么在服务初始化的时候会启动一个定时任务，在</p><br>
                    <p>定时任务会检查DB是不是存在，表格是不是存在，表结构是否一致</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1-是,0-f否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <<td class="confluenceTd"><br>
                <p>checkTableConsistencyPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>表格一致性检查周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认30*60*1000,单位毫秒</p><br></td>
                <td class="confluenceTd"><br>
                    <p>表格一致性检查周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>useGlobleTableCheck</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局表一致性检测是否开启</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1开启</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在服务初始化时候会根据这个开启全局表一致性检查globalTableConsistencyCheck，周期为</p><br>
                    <p>glableTableCheckPeriod</p><br>
                    <p>会去查看记录数量以及内部列是否一致</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1 -开启 0- 不开启</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>glableTableCheckPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>全局表一致性检查周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认24 * 60 * 60 * 1000，单位毫秒</p><br></td>
                <td class="confluenceTd"><br>
                    <p>上一个定时任务的周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="2" style="text-align: center;" class="confluenceTd">心跳任务周期</td>
                <td class="confluenceTd"><br>
                    <p>dataNodeIdleCheckPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端空闲连接心跳周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认5X60X1000，单位毫秒</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端空闲连接心跳检查，超时关闭，调整容量</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>dataNodeHeartbeatPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>数据节点心跳任务周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认10X1000，单位毫秒</em></p><em><br> </em></td>
                <td class="confluenceTd"><br>
                    <p>根据这个周期在服务初始化的时候注册心跳任务</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="3" style="text-align: center;" class="confluenceTd">processor内部前后端连接检查<br>&nbsp;</td>
                <td class="confluenceTd"><br>
                    <p>sqlExecuteTimeout</p><br></td>
                <td class="confluenceTd"><br>
                    <p>后端连接执行超时时间</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 300S</p><br></td>
                <td class="confluenceTd"><br>
                    <p>如果超过这个时间没有完毕，就直接关闭连接</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>idleTimeout</p><br></td>
                <td class="confluenceTd"><br>
                    <p>（前端）连接无响应超时时间</p><br></td>
                <td class="confluenceTd"><br>
                    <p>&nbsp;默认 30 60 * 1000</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在定时的数据节点遍历中会通过这个时间来判定连接是不是该收回</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>processorCheckPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>定时任务检查周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1000</p><br></td>
                <td class="confluenceTd"><br>
                    <p>初始化的时候根据此配置设置后端连接检查的间隔时间</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="4" style="text-align: center;" class="confluenceTd">普通事务日志相关</td>
                <td class="confluenceTd"><br>
                    <p>recordTxn</p><br></td>
                <td class="confluenceTd"><br>
                    <p>事务log记录</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认0</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在初始化服务的时候会注册一个类，其作用就是将事务的log写到一个指定的文件中</p><br></td>
                <td class="confluenceTd"><br>
                    <p>1-是，0-否</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>transactionLogBaseDir</p><br></td>
                <td class="confluenceTd"><br>
                    <p>事务log目录</p><br></td>
                <td class="confluenceTd"><br>
                    <p>当开启日志log记录时，记录文件会被存放在对应目录下</p><br></td>
                <td class="confluenceTd"><br>
                    <p>拥有适当权限的绝对路径</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>transactionLogBaseName</p><br></td>
                <td class="confluenceTd"><br>
                    <p>事务log文件名称</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认server-tx</p><br></td>
                <td class="confluenceTd"><br>
                    <p>符合运行系统文件的命名规范</p><br></td>
                <td class="confluenceTd"><br>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">transactionRatateSize</td>
                <td colspan="1" class="confluenceTd">事务单个文件大小</td>
                <td colspan="1" class="confluenceTd">默认16，单位M</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="4" style="text-align: center;" class="confluenceTd"><br> XA 事务<br>
                    <p>&nbsp;</p><br>
                    <p>&nbsp;</p><br></td>
                <td class="confluenceTd"><br>
                    <p>xaRecoveryLogBaseDir</p><br></td>
                <td class="confluenceTd"><br>
                    <p>xa的tm日志路径</p><br></td>
                <td class="confluenceTd"><br>
                    <p>相对路径/tmlogs/<span style="color: rgb(0,128,0);">&nbsp;</span></p><br></td>
                <td class="confluenceTd">此日志涉及到XA事务状态的记录，并且在Dble意外重启之后需要从里面获取重启之前的xa事务状态，切勿自行修改</td>
                <td class="confluenceTd"><br>
                    <p>拥有适当权限的绝对路径</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">xaRecoveryLogBaseName</td>
                <td colspan="1" class="confluenceTd">xa的tm日志名称</td>
                <td colspan="1" class="confluenceTd">tmlog</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td class="confluenceTd"><br>
                    <p>符合运行系统文件的命名规范</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>xaSessionCheckPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>XA定时任务执行周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1000， 单位毫秒</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在server开始的时候会注册一个定时任务以此参数为执行周期</p><br>
                    <p>（注：定时任务必定会被注册）</p><br>
                    <p>如果有尝试多次没有成功提交的session在之后的定时任务会被重复提交</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p>xaLogCleanPeriod</p><br></td>
                <td class="confluenceTd"><br>
                    <p>定时XAlog清除周期</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认1000， 单位毫秒</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在server开始的时候会根据这个周期注册一个定时任务</p><br>
                    <p>（注：定时任务必定会被注册）</p><br>
                    <p>定时清XA log，主要是将已经回滚和提交成功的部分从记录中删除</p><br></td>
                <td class="confluenceTd"><br>
                    <p>正整数</p><br></td>
                <td class="confluenceTd"><br>
                    <p>实例</p><br></td>
            </tr>
            <tr>
                <td rowspan="6" style="text-align: center;" class="confluenceTd">内部参数，需整理（暂时可忽略）</td>
                <td colspan="1" class="confluenceTd">clusterHeartbeatPass</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">clusterHeartbeatUser</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">mappedFileSize</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">joinQueueSize</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td class="confluenceTd">mergeQueueSize</td>
                <td class="confluenceTd">&nbsp;</td>
                <td class="confluenceTd">&nbsp;</td>
                <td class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">orderByQueueSize</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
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
                <td colspan="1" class="confluenceTd">true 开启 false 不开启</td>
                <td colspan="1" class="confluenceTd">实例</td>
            </tr>
            <tr>
                <td class="confluenceTd">nestLoopConnSize</td>
                <td class="confluenceTd">临时表阈值</td>
                <td class="confluenceTd">默认4</td>
                <td rowspan="2" class="confluenceTd"><br>若临时表行数大于这两个值乘积，则报告错误</td>
                <td rowspan="2" class="confluenceTd"><br>正整数</td>
                <td rowspan="2" class="confluenceTd"><br>实例&nbsp;&nbsp;&nbsp;</td>
            </tr>
            <tr>
                <td class="confluenceTd">nestLoopRowsSize</td>
                <td class="confluenceTd">临时表阈值</td>
                <td class="confluenceTd">默认2000</td>
            </tr>
            <tr>
                <td rowspan="7" style="text-align: center;" class="confluenceTd">
                    废弃配置<br><br><br><br><br><br><br><br><br><br><br><br><br></td>
                <td class="confluenceTd"><br>
                    <p><s>processorBufferPoolType</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>缓冲池类型</p><br></td>
                <td class="confluenceTd"><br>
                    <p><s>默认 0</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>在服务初始化的时候根据这个值确定缓冲池的类型</p><br>
                    <p>0，直接缓冲块</p><br>
                    <p>1，6个队列缓冲</p><br>
                    <p>(实际1未完成，删除)</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>useStreamOutput</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>启用结果集流输出，不经过合并模块</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 0</p><br></td>
                <td class="confluenceTd"><br>
                    <p>有bug，无应用场景，废弃</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>systemReserveMemorySize</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>系统预留内存</p><br></td>
                <td class="confluenceTd"><br>
                    <p>384M</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在启用useOffHeapForMerge配置的时候如果系统剩余的内存小于这个配置</p><br>
                    <p>，MyCat服务将不会启动（仅在配置useOffHeapForMerge的时候有效）</p><br>
                    <p><strong>暂时废弃，待重审</strong></p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>sqlInterceptor</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>SQL拦截器</p><br></td>
                <td class="confluenceTd"><br>
                    <p>&nbsp;默认 io.mycat.server.interceptor.</p><br>
                    <p>impl.DefaultSqlInterceptor</p><br></td>
                <td class="confluenceTd"><br>
                    <p>拦截SQL，进行统计等处理，默认实现极影响性能，废弃</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>catletClassCheckSeconds</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>类加载重载检查时间</p><br></td>
                <td class="confluenceTd"><br>
                    <p>60</p><br></td>
                <td class="confluenceTd"><br>
                    <p>Catlet 类加载器（废弃）</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>sqlInterceptorFile</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>SQL解析器sqllogs</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认 ./logs/sql.txt</p><br></td>
                <td class="confluenceTd"><br>
                    <p>在每个SQL解析的之前都会通过写文件进行记录（废弃）</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            <tr>
                <td class="confluenceTd"><br>
                    <p><s>defaultSqlParser</s></p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认SQL解析器</p><br></td>
                <td class="confluenceTd"><br>
                    <p>默认druidparser</p><br></td>
                <td class="confluenceTd"><br>
                    <p>解析器不支持其他，废弃</p><br></td>
                <td class="confluenceTd"></td>
                <td class="confluenceTd"></td>
            </tr>
            </tbody>
        </table>

 + user(用户配置)
   <table class="confluenceTable">
               <tbody>
               <tr>
                   <td class="confluenceTd"><p><strong>配置名称</strong></p></td>
                   <td class="confluenceTd"><p><strong>配置内容</strong></p></td>
                   <td colspan="1" class="confluenceTd"><strong>是否能配多个元素</strong></td>
                   <td class="confluenceTd"><p><strong>可选项/默认值</strong></p></td>
                   <td class="confluenceTd"><p><strong>详细作用原理或应用</strong></p></td>
                   <td class="confluenceTd"><p><strong>全局/实例属性</strong></p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>name</p></td>
                   <td class="confluenceTd"><p>用户名</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>符合mysql用户名规范的字符串</p></td>
                   <td class="confluenceTd"><p>用户唯一标识，用于登录校验</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>password</p></td>
                   <td class="confluenceTd"><p>密码</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>&nbsp;</p></td>
                   <td class="confluenceTd"><p>用户密码校验</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>benchmark</p></td>
                   <td class="confluenceTd"><p>负载限制</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>&nbsp;</p></td>
                   <td class="confluenceTd"><p>用户的连接数限制,会在用户验证登录的时候进行校验</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>readOnly</p></td>
                   <td class="confluenceTd"><p>用户只读标志</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>&nbsp;</p></td>
                   <td class="confluenceTd"><p>在执行SQL的时候进行判断，如果是readonly不执行查询以外的SQL</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>schemas</p></td>
                   <td class="confluenceTd"><p>用户对应使用的schema.xml中的方案</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>&nbsp;</p></td>
                   <td class="confluenceTd"><p>用户有权限的schemas 列表，通过,进行分割(db1,db2,db3)</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>usingDecrypt</p></td>
                   <td class="confluenceTd"><p>是否启用加密</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>默认 0否</p></td>
                   <td class="confluenceTd"><p>在解析文件的时候如果发现这个是1就会采用对于password的解密，这个时候password就被视为密文</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               <tr>
                   <td class="confluenceTd"><p>privileges</p></td>
                   <td class="confluenceTd"><p>权限</p></td>
                   <td colspan="1" class="confluenceTd">否</td>
                   <td class="confluenceTd"><p>&nbsp;</p></td>
                   <td class="confluenceTd"><p>详情见user.privileges</p></td>
                   <td class="confluenceTd"><p>实例</p></td>
               </tr>
               </tbody>
           </table>
 + user.privileges（用户权限）
    <table class="confluenceTable">
                <tbody>
                <tr>
                    <td class="confluenceTd"><br>
                        <p><strong>配置名称</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>配置内容</strong></p><br></td>
                    <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
                    <td class="confluenceTd"><br>
                        <p><strong>可选项/默认值</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>详细作用原理或应用</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>全局/实例</strong></p><br></td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p>check</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>是否需要检查</p><br></td>
                    <td colspan="1" class="confluenceTd">否</td>
                    <td class="confluenceTd"><br>
                        <p>默认否 true-是 false-否</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>如果在进行DML解析并进行用户权限检查的时候,配置为是会严格检查权限情况，配置为否则不会检查</p><br></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p><strong>schema</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p>用户的schema节点权限情况</p><br></td>
                    <td colspan="1" class="confluenceTd">是</td>
                    <td class="confluenceTd"><br>
                        <p>空</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>配置为空的情况下默认拥有所有有效schema的权限</p><br></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                </tbody>
            </table>
 + user.privileges.schema
    <table class="confluenceTable">
                <tbody>
                <tr>
                    <td class="confluenceTd"><br>
                        <p><strong>配置名称</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>配置内容</strong></p><br></td>
                    <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
                    <td class="confluenceTd"><br>
                        <p><strong>可选项/默认值</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>详细作用原理或应用</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>全局/实例</strong></p><br></td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p>name</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>schema名称</p><br></td>
                    <td colspan="1" class="confluenceTd">否</td>
                    <td class="confluenceTd"><br>
                        <p>&nbsp;</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>用以标识对应schema</p><br></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p>dml</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>dml权限</p><br></td>
                    <td colspan="1" class="confluenceTd">否</td>
                    <td class="confluenceTd"><br>
                        <p>0000</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>权限判断，每一位分别表示INSERT UPDATE SELECT DELETE四种权限</p><br>
                        <p>1- 拥有权限 0-没有权限 例如拥有所有权限为1111</p></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p><strong>table</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p>&nbsp;</p><br></td>
                    <td colspan="1" class="confluenceTd">是</td>
                    <td class="confluenceTd"><br>
                        <p>&nbsp;</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>如果没有配置，则table继承schema的权限</p><br></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                </tbody>
            </table>

  + user.privileges.schema.table
    <table class="confluenceTable">
                <tbody>
                <tr>
                    <td class="confluenceTd"><br>
                        <p><strong>配置名称</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>配置内容</strong></p><br></td>
                    <td colspan="1" class="confluenceTd"><strong>多节点</strong></td>
                    <td class="confluenceTd"><br>
                        <p><strong>可选项/默认值</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>详细作用原理或应用</strong></p><br></td>
                    <td class="confluenceTd"><br>
                        <p><strong>全局/实例</strong></p><br></td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p>name</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>表格名称</p><br></td>
                    <td colspan="1" class="confluenceTd">否</td>
                    <td class="confluenceTd"><br>
                        <p>&nbsp;</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>在权限判断的时候作为key值</p><br></td>
                    <td colspan="1" class="confluenceTd">实例</td>
                </tr>
                <tr>
                    <td class="confluenceTd"><br>
                        <p>dml</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>dml权限</p><br></td>
                    <td colspan="1" class="confluenceTd">否</td>
                    <td class="confluenceTd"><br>
                        <p>0000</p><br></td>
                    <td class="confluenceTd"><br>
                        <p>权限判断，每一位分别表示INSERT UPDATE SELECT DELETE四种权限</p><br>
                        <p>1- 拥有权限 0-没有权限 例如拥有所有权限为1111</p></td>
                    <td colspan="1" class="confluenceTd">实例</td>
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