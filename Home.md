# dble 中文技术文档
## 本文档不再更新，新版文档请在[dble中文文档](https://github.com/actiontech/dble-docs-cn)对应分支下查看,本文档保留至4月30日。

## 目录
+ dble 简介与整体架构
  - [dble简介](#dble简介)
  - [dble由来](#dble由来)
  - [dble内部架构](#内部架构)
+ [dble对MyCat做的改进](https://github.com/actiontech/dble/wiki/dble对MyCat做的增强)
+ [dble快速入门](https://github.com/actiontech/dble/wiki/dble快速入门)
  - [关于dble](https://github.com/actiontech/dble/wiki/dble快速入门#关于dble)
  - [关于本指南](https://github.com/actiontech/dble/wiki/dble快速入门#关于本指南)
  - [安装准备](https://github.com/actiontech/dble/wiki/dble快速入门#安装准备)
  - [下载并安装](https://github.com/actiontech/dble/wiki/dble快速入门#下载并安装)
  - [初始化配置](https://github.com/actiontech/dble/wiki/dble快速入门#dble的初始化配置)
  - [启动并连接](https://github.com/actiontech/dble/wiki/dble快速入门#启动并连接)
+ dble 运维文档
  - [运维配置](https://github.com/actiontech/dble/wiki/运维配置)  

+ dble 用户文档  
  - [Client/Server协议支持度](https://github.com/actiontech/dble/wiki/Client-Server-Protocol)
  - [SQL语法支持文档](https://github.com/actiontech/dble/wiki/SQL语法支持)
      + [DDL](https://github.com/actiontech/dble/wiki/SQL语法支持#ddl)
      + [DML](https://github.com/actiontech/dble/wiki/SQL语法支持#dml)
      + [DAL](https://github.com/actiontech/dble/wiki/语法支持#dal)
  - [SQL不支持列表](https://github.com/actiontech/dble/wiki/SQL不支持列表) 
  - [事务](https://github.com/actiontech/dble/wiki/事务) 
  - [注解的使用](https://github.com/actiontech/dble/wiki/注解的使用)
  - [存储过程开发及限制说明](https://github.com/actiontech/dble/wiki/存储过程)
  - [dble连接Demo](https://github.com/actiontech/dble/wiki/dble连接Demo)

## dble简介
dble是[上海爱可生信息技术股份有限公司](http://www.actionsky.com/)基于mysql的高可扩展性的分布式中间件，存在以下几个优势特性：

+ **数据水平拆分** 随着业务的发展，您可以使用dble来替换原始的单个MySQL实例。

+ **兼容Mysql** 与MySQL协议兼容，在大多数情况下，您可以用它替换MySQL来为你的应用程序提供新的存储，而无需更改任何代码。

+ **高可用性** dble服务器可以用作集群，业务不会受到单节点故障的影响。

+ **SQL支持** 支持SQL 92标准和MySQL方言。我们支持复杂的SQL查询，如group by，order by，distinct，join，union，sub-query等等。

+ **复杂查询优化** 优化复杂查询，包括但不限于全局表连接分片表，ER关系表，子查询，简化选择项等。

+ **分布式事务支持** 使用两阶段提交的分布式事务。您可以为了性能选择普通模式或者为了数据安全采用XA模式。当然，XA模式依赖于MySQL-5.7的XA Transaction，MySQL节点的高可用性和数据的可靠性。

## dble由来
 
 + dble 是基于开源项目MyCat的，在此对于MyCat的贡献者们致以由衷的感谢。
 + 对我们来说，专注于MySQL是一个更好的选择。 所以我们取消了对其他数据库的支持，对兼容性，复杂查询和分布式事务的行为进行了深入的改进/优化。 当然，还修复了一些bugs。详情可见[dble对MyCat做的改进](https://github.com/actiontech/dble/wiki/dble对MyCat做的增强)
 
## dble内部架构
![](https://github.com/actiontech/dble/raw/master/docs/architecture.PNG)