<h1>rule.xml文件配置</h1>
<h2>配置选项</h2>

+ function

| 配置名称 | 配置内容 | 可设多值 |可选项/默认值|
| :------:| :------: | :------: | :------: |
| name | 函数的名称 | 否 | &emsp;|
| class | 拆分算法 | 否 | Enum,NumberRange,Hash,StringHash,Date,PatternRange|
|property|根据具体的function代码示例的属性进行配置参数|是|&emsp;|
  

+ tableRule

| 配置名称 | 配置内容 | 可设多值 |
| :------:| :------: | :------: |
|name|规则名称|否| &emsp;|
|rule|规则详情|否| &emsp;|
+ rule

| 配置名称 | 配置内容 | 可设多值 |可选项/默认值|
| :------:| :------: | :------: | :------: | 
|columns|拆分列名|否|&emsp;|
|algorithm|执行的function名字|否|只能是function声明过的元素|

###  拆分算法描述：  
#### 1.Enum: 枚举算法  
可配置属性：  
mapFile：配置文件名，必选项。需要建立对应的文件。  
文件内容以“key=value"的形式按行书写。  
算法不检查配置文件的错误（比如key冲突），需要自行保证      
defaultNode：即不在枚举范围内的拆分值的默认节点。可选项，默认为-1，即发现不在枚举范围内的拆分值则报错。  
type：枚举值类型，可选项。0表示数字类型，1表示字符串类型，默认为0.  

#### 2.NumberRange: 范围算法   
可配置属性：  
mapFile：配置文件名，必选项。需要建立对应的文件。  
文件内容以“key1-key2=value"的形式按行书写。   
算法不检查配置文件的错误（比如key冲突,交叉覆盖），需要自行保证   
defaultNode：即不在枚举范围内的拆分值的默认节点。可选项，默认为-1，即发现不在枚举范围内的拆分值则报错。  

#### 3.Hash: hash 算法   
可配置属性：  
partitionCount：分区的个数  
partitionLength：单个分区的连续值的长度   
非均匀拆分partitionCount(2,1), partitionLength(256,512) 
```  
|<———————1024———————————————————>|  
|<—256—->|<—-256—>|<———-512—————>|  
```  
均匀拆分partitionCount(2), partitionLength(512)  
```  
|<———————1024————————————————>|  
|<———-512————->|<———-512————->|  
```  
连续值降低为1，退化为求模partitionCount(8), partitionLength(1)  

```  
|<——————————————————8——————————————————————————>|  
|<—1—>|<—1—>|<—1—>|<—1—>|<—1—>|<—1—>|<—1—>|<—1—>|   
``` 


#### 4.StringHash:   
字符串类型hash拆分算法，先计算string的hash值，用得到的hash值按照hash 算法进行Hash拆分。可以对String进行部分长度截取提高性能。  
可配置属性：  
partitionCount：分区的个数  
partitionLength：单个分区的连续值的长度  
hashSlice： start:end 表示截取的开始与结束值   

#### 5.Date:
按天拆分算法    
可配置属性：  
dateFormat：必选项，日期格式，比如：yyyy-MM-dd  
sBeginDate：必选项，开始拆分日期  
sEndDate：可选项，结束拆分日期，不设置则默认为 sBeginDate+ (node size)
\*sPartionDay-1   
sPartionDay：必选项，每个分区连续的天数  
defaultNode：可选项，超出范围的值默认进入的分区，不设为-1    

这里有四种情况，各自行为如下：  

+ 设置了sEndDate和defaultNode: 待拆分值 <sBeginDate ,路由到 defaultNode; 待拆分值>sEndDate ,对整个period求模后计算路由节点。  
+ 设置了sEndDate, 没设置defaultNode:待拆分值 <sBeginDate 报错; 待拆分值>sEndDate ,对整个period求模后计算路由节点。  
+ 设置了defaultNode，没设置sEndDate: 待拆分值<sBeginDate路由到defaultNode ;待拆分值>sBeginDate + period-1 将会报错 (期望是路由到defaultNode,但现在无法控制)  
+ sEndDate 和defaultNode 都没设置: 待拆分值 <sBeginDate 报错;待拆分值>sEndDate + period-1 将会报错
     


注意：整个period范围为 (node size)*sPartionDay，超过此值的日期从第0结点重新

#### 6.PatternRange: 
对待拆分值求模后按照配置拆分。  
可配置属性：
mapFile：配置文件名，必选项。需要建立对应的文件。  
文件内容以“key1 - key2 =value"的形式按行书写。  
算法不检查配置文件的错误（比如key冲突），需要自行保证0~patternValue-1值均在配置文件中，而且是连续递增的        
defaultNode：即不在枚举范围内的拆分值（比如非数字类型）的默认节点。可选项，默认为-1，即发现不在枚举范围内的拆分值则报错。  
patternValue：模长度.  

<h2>配置举例</h2>

例如:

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
<!DOCTYPE dble:rule SYSTEM "rule.dtd">
<dble:rule xmlns:dble="http://dble.cloud/">
    <tableRule name="sharding-by-enum">
        <rule>
            <columns>id</columns>
            <algorithm>enum</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-range">
        <rule>
            <columns>id</columns>
            <algorithm>rangeLong</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-hash">
        <rule>
            <columns>id</columns>
            <algorithm>hashLong</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-hash2">
        <rule>
            <columns>id</columns>
            <algorithm>hashLong2</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-hash3">
        <rule>
            <columns>id</columns>
            <algorithm>hashLong3</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-mod">
        <rule>
            <columns>id</columns>
            <algorithm>hashmod</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-hash-str">
        <rule>
            <columns>id</columns>
            <algorithm>hashString</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-date">
        <rule>
            <columns>calldate</columns>
            <algorithm>partbydate</algorithm>
        </rule>
    </tableRule>

    <tableRule name="sharding-by-pattern">
        <rule>
            <columns>id</columns>
            <algorithm>pattern</algorithm>
        </rule>
    </tableRule>


    <!-- enum partition -->
    <function name="enum"
              class="Enum">
        <property name="mapFile">partition-hash-int.txt</property>
        <property name="defaultNode">0</property><!--the default is -1,means unexpected value will report error-->
        <property name="type">0</property><!--0 means key is a number, 1 means key is a string-->
    </function>

    <!-- number range partition -->
    <function name="rangeLong"
              class="NumberRange">
        <property name="mapFile">autopartition-long.txt</property>
        <property name="defaultNode">0</property><!--he default is -1,means unexpected value will report error-->
    </function>

    <!-- Hash partition,when partitionLength=1, it is a mod partition-->
    <!--MAX(sum(count*length[i]) must not more then 2880-->
    <function name="hashLong" class="Hash">
        <property name="partitionCount">8</property>
        <property name="partitionLength">128</property>
        <!-- <property name="partitionCount">2,3</property>
        <property name="partitionLength">4,5</property>-->
    </function>

    <!-- Hash partition,when partitionLength=1, it is a mod partition-->
    <!--MAX(sum(count*length[i]) must not more then 2880-->
    <function name="hashLong2" class="Hash">
        <property name="partitionCount">2</property>
        <property name="partitionLength">512</property>
        <!-- <property name="partitionCount">2,3</property>
        <property name="partitionLength">4,5</property>-->
    </function>

    <!-- Hash partition,when partitionLength=1, it is a mod partition-->
    <!--MAX(sum(count*length[i]) must not more then 2880-->
    <function name="hashLong3" class="Hash">
        <property name="partitionCount">2,1</property>
        <property name="partitionLength">256,512</property>
        <!-- <property name="partitionCount">2,3</property>
        <property name="partitionLength">4,5</property>-->
    </function>

    <!-- eg:  mod 4 -->
    <function name="hashmod" class="Hash">
        <property name="partitionCount">4</property>
        <property name="partitionLength">1</property>
    </function>

    <!-- Hash partition for string-->
    <function name="hashString" class="StringHash">
        <property name="partitionCount">8</property>
        <property name="partitionLength">128</property>
        <property name="hashSlice">0:2</property>
        <!--<property name="hashSlice">-4:0</property> -->
    </function>

    <!-- date partition -->
    <!-- 4 case:
    1.set sEndDate and defaultNode: input <sBeginDate ,router to defaultNode; input>sEndDate ,mod the period
    2.set sEndDate, but no defaultNode:input <sBeginDate report error; input>sEndDate ,mod the period
    3.set defaultNode without sEndDate: input <sBeginDate router to defaultNode;input>sBeginDate + (node size)*sPartionDay-1 will report error(expected is defaultNode,but can't control now)
    4.sEndDate and defaultNode are all not set: input <sBeginDate report error;input>sBeginDate + (node size)*sPartionDay-1 will report error
     -->
    <function name="partbydate"
              class="Date">
        <property name="dateFormat">yyyy-MM-dd</property>
        <property name="sBeginDate">2015-01-01</property>
        <property name="sEndDate">2015-01-31
        </property> <!--if not set sEndDate,then in fact ,the sEndDate = sBeginDate+ (node size)*sPartionDay-1 -->
        <property name="sPartionDay">10</property>
        <property name="defaultNode">0</property><!--the default is -1-->
    </function>

    <!-- pattern partition -->
    <!--mapFile must contains all value of 0~patternValue-1,key and value must be Continuous increase-->
    <function name="pattern"
              class="PatternRange">
        <property name="mapFile">partition-pattern.txt</property>
        <property name="patternValue">1024</property>
        <property name="defaultNode">0</property><!--contains string which is not number,router to default node-->
    </function>


</dble:rule>

```