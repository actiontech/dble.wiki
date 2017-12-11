<h1 id = "DDL">DDL</h1>
注：在分布式数据库中，DDL里定义的约束只能在单个数据节点上生效，跨节点无法保证。  
以下内容中标有<del>删除线</del>的表示相对于mysql server，不支持或者未经严格测试的语法部分。 

注2:事务中的DDL不保证事务被隐式提交


## 1）CREATE TABLE Syntax
<pre>CREATE <del>[TEMPORARY]</del> TABLE [IF NOT EXISTS] tbl_name
    (create_definition,...)
    [table_options]
    [partition_options]
    <del>[IGNORE | REPLACE]
    [AS] query_expression
    { LIKE old_tbl_name | (LIKE old_tbl_name) }</del>
 
create_definition:
    col_name column_definition
 
column_definition:
    data_type [NOT NULL | NULL] [DEFAULT default_value]
      [AUTO_INCREMENT] [UNIQUE [KEY] | [PRIMARY] KEY]
      [COMMENT 'string']
      <del>[COLUMN_FORMAT {FIXED|DYNAMIC|DEFAULT}]
      [STORAGE {DISK|MEMORY|DEFAULT}]
      [reference_definition]
      | data_type [GENERATED ALWAYS] AS (expression)
      [VIRTUAL | STORED] [UNIQUE [KEY]] [COMMENT comment]
      [NOT NULL | NULL] [[PRIMARY] KEY]</del>
 
data_type:
    BIT[(length)]
  | TINYINT[(length)] [UNSIGNED] [ZEROFILL]
  | SMALLINT[(length)] [UNSIGNED] [ZEROFILL]
  | MEDIUMINT[(length)] [UNSIGNED] [ZEROFILL]
  | INT[(length)] [UNSIGNED] [ZEROFILL]
  | INTEGER[(length)] [UNSIGNED] [ZEROFILL]
  | BIGINT[(length)] [UNSIGNED] [ZEROFILL]
  | REAL[(length,decimals)] [UNSIGNED] [ZEROFILL]
  | DOUBLE[(length,decimals)] [UNSIGNED] [ZEROFILL]
  | FLOAT[(length,decimals)] [UNSIGNED] [ZEROFILL]
  | DECIMAL[(length[,decimals])] [UNSIGNED] [ZEROFILL]
  | NUMERIC[(length[,decimals])] [UNSIGNED] [ZEROFILL]
  | DATE
  | TIME[(fsp)]
  | TIMESTAMP[(fsp)]
  | DATETIME[(fsp)]
  | YEAR
  | CHAR[(length)]
    <del>[CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | VARCHAR(length)
     <del>[CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | BINARY[(length)]
  | VARBINARY(length)
  | TINYBLOB
  | BLOB
  | MEDIUMBLOB
  | LONGBLOB
  | TINYTEXT
    <del>[BINARY][CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | TEXT
     <del>[BINARY][CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | MEDIUMTEXT
      <del>[BINARY][CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | LONGTEXT
       <del>[BINARY][CHARACTER SET charset_name] [COLLATE collation_name]</del>
  | ENUM(value1,value2,value3,...)
       <del>[BINARY][CHARACTER SET charset_name] [COLLATE collation_name]</del>
  <del>| SET(value1,value2,value3,...)
      [CHARACTER SET charset_name] [COLLATE collation_name]
  | JSON
  | spatial_type</del>
 
table_options:
    table_option [[,] table_option] ...
 
table_option:
    ENGINE [=] engine_name
  <del>| AUTO_INCREMENT [=] value</del>
  <del>| AVG_ROW_LENGTH [=] value</del>
  <del>| COMPRESSION [=] {'ZLIB'|'LZ4'|'NONE'}</del>
  <del>| {DATA|INDEX} DIRECTORY [=] 'absolute path to directory'</del>
  <del>| STATS_AUTO_RECALC [=] {DEFAULT|0|1}</del>
  <del>| STATS_PERSISTENT [=] {DEFAULT|0|1}</del>
  <del>| STATS_SAMPLE_PAGES [=] value</del>
  <del>| TABLESPACE tablespace_name [STORAGE {DISK|MEMORY|DEFAULT}]</del>
  <del>| UNION [=] (tbl_name[,tbl_name]...)</del>
  | [DEFAULT] CHARACTER SET [=] charset_name
  | CHECKSUM [=] {0 | 1}
  | [DEFAULT] COLLATE [=] collation_name
  | COMMENT [=] 'string'
  | CONNECTION [=] 'connect_string'
  | DELAY_KEY_WRITE [=] {0 | 1}
  | INSERT_METHOD [=] { NO | FIRST | LAST }
  | KEY_BLOCK_SIZE [=] value
  | MAX_ROWS [=] value
  | MIN_ROWS [=] value
  | PACK_KEYS [=] {0 | 1 | DEFAULT}
  | PASSWORD [=] 'string'
  | ROW_FORMAT [=] {DEFAULT|DYNAMIC|FIXED|COMPRESSED|REDUNDANT|COMPACT}

partition_options:
      {[LINEAR] HASH(expr)
       | PARTITION BY [linear] KEY (column_list)
       | RANGE{(expr) | COLUMNS(column_list)}
       | LIST{(expr) | COLUMNS(column_list)}
       }
     <del>[PARTITIONS num]
     [SUBPARTITION BY
        { [LINEAR] HASH(expr)
        | [LINEAR] KEY [ALGORITHM={1|2}] (column_list) }
      [SUBPARTITIONS num]
     ]</del>
     [(partition_definition [, partition_definition] ...)]
</pre>   
例：
<pre>create table if not exists test(
id bigint primary key AUTO_INCREMENT,
col1 int not null default 5,
col2 int null COMMENT 'info for col1',
col3 varchar(20) not null,
col4 varchar(20) unique key
);
 
create table test(
id int primary key,
col_bit    BIT(1),
col_tinyint TINYINT(2) UNSIGNED ZEROFILL,
col_smallint SMALLINT(3) UNSIGNED ZEROFILL,
col_mediumint MEDIUMINT(4) UNSIGNED ZEROFILL,
col_int INT(5) UNSIGNED ZEROFILL,
col_integer INTEGER(6) UNSIGNED ZEROFILL,
col_bigint BIGINT(7) UNSIGNED ZEROFILL,
col_real REAL(8,1) UNSIGNED ZEROFILL,
col_double DOUBLE(9,2) UNSIGNED ZEROFILL,
col_float FLOAT(10,3) UNSIGNED ZEROFILL,
col_decimal DECIMAL(11,4) UNSIGNED ZEROFILL,
col_numeric NUMERIC(12,5) UNSIGNED ZEROFILL,
col_date DATE,
col_time TIME(3),
col_timestamp TIMESTAMP(4),
col_datetime DATETIME(5),
col_year YEAR,
col_char CHAR(10) ,
col_varcgar VARCHAR(20) ,
col_binary BINARY(30),
col_varbinary VARBINARY(40),
col_tinyblob TINYBLOB,
col_blob BLOB,
col_mediumblob MEDIUMBLOB,
col_longblob LONGBLOB,
col_tinytext TINYTEXT ,
col_text TEXT ,
col_mediumtext MEDIUMTEXT ,
col_longtext LONGTEXT ,
col_enum ENUM('a','b','c')
);
 
create table test(
id int primary key,
col1 varchar(20)
)ENGINE = innodb
 AVG_ROW_LENGTH = 20
 DEFAULT CHARACTER SET = utf8
 CHECKSUM = 1
 DEFAULT COLLATE = utf8_general_ci
 COMMENT = 'info of table test'
 CONNECTION = '111111'
 DELAY_KEY_WRITE = 1
 INSERT_METHOD = LAST
 KEY_BLOCK_SIZE = 65536
 MAX_ROWS = 3
 MIN_ROWS = 2
 PACK_KEYS = 1
 ROW_FORMAT = DEFAULT;
</pre>
  
## 2）ALTER TABLE Syntax
<pre>ALTER [IGNORE] TABLE tbl_name
    [alter_specification [, alter_specification] ...]
    <del>[partition_options]</del>
 
alter_specification:
   <del>table_options</del>
  | ADD [COLUMN] col_name column_definition
        [FIRST | AFTER col_name ]
  | ADD [COLUMN] (col_name column_definition,...)
  | CHANGE [COLUMN] old_col_name new_col_name column_definition
        [FIRST|AFTER col_name]
  | MODIFY [COLUMN] col_name column_definition
        [FIRST | AFTER col_name]
  | DROP [COLUMN] col_name
  | ADD [INDEX|KEY] [index_name] (index_col_name,...)
  | DROP {INDEX|KEY} index_name
  | ADD PRIMARY KEY (index_col_name,...)
  | DROP PRIMARY KEY
  <del>| ADD [CONSTRAINT [symbol]] PRIMARY KEY
        [index_type] (index_col_name,...) [index_option] ...
  | ADD [CONSTRAINT [symbol]]
        UNIQUE [INDEX|KEY] [index_name]
        [index_type] (index_col_name,...) [index_option] ...
  | ADD FULLTEXT [INDEX|KEY] [index_name]
        (index_col_name,...) [index_option] ...
  | ADD SPATIAL [INDEX|KEY] [index_name]
        (index_col_name,...) [index_option] ...
  | ADD [CONSTRAINT [symbol]]
        FOREIGN KEY [index_name] (index_col_name,...)
        reference_definition
  | ALGORITHM [=] {DEFAULT|INPLACE|COPY}
  | ALTER [COLUMN] col_name {SET DEFAULT literal | DROP DEFAULT}
  | [DEFAULT] CHARACTER SET [=] charset_name [COLLATE [=] collation_name]
  | CONVERT TO CHARACTER SET charset_name [COLLATE collation_name]
  | {DISABLE|ENABLE} KEYS
  | {DISCARD|IMPORT} TABLESPACE
  | DROP FOREIGN KEY fk_symbol
  | FORCE
  | LOCK [=] {DEFAULT|NONE|SHARED|EXCLUSIVE}
  | ORDER BY col_name [, col_name] ...
  | RENAME {INDEX|KEY} old_index_name TO new_index_name
  | RENAME [TO|AS] new_tbl_name
  | {WITHOUT|WITH} VALIDATION
  | ADD PARTITION (partition_definition)
  | DROP PARTITION partition_names
  | DISCARD PARTITION {partition_names | ALL} TABLESPACE
  | IMPORT PARTITION {partition_names | ALL} TABLESPACE
  | TRUNCATE PARTITION {partition_names | ALL}
  | COALESCE PARTITION number
  | REORGANIZE PARTITION partition_names INTO (partition_definitions)
  | EXCHANGE PARTITION partition_name WITH TABLE tbl_name [{WITH|WITHOUT} VALIDATION]
  | ANALYZE PARTITION {partition_names | ALL}
  | CHECK PARTITION {partition_names | ALL}
  | OPTIMIZE PARTITION {partition_names | ALL}
  | REBUILD PARTITION {partition_names | ALL}
  | REPAIR PARTITION {partition_names | ALL}
  | REMOVE PARTITIONING
  | UPGRADE PARTITIONING</del>
</pre>  
例：
<pre>alter table test add column col5 int not null default 1 first,add column col6 int after col4;
alter table test change column col1 col1_new int after col3;
alter table test modify column col1_new varchar(20) after id;
alter table test drop column col6;
alter table test add key idx_col4(col4);
alter table test drop key idx_col4;
alter table test drop primary key;
alter table test add primary key (id);</pre>  
  
## 3）DROP TABLE Syntax
<pre>
DROP TABLE [IF EXISTS]
    tbl_name [, tbl_name] ...
    [RESTRICT | CASCADE]</pre>  
例：
<pre>drop table if exists test cascade;
drop table test restrict;</pre>  
  
## 4）TRUNCATE TABLE Syntax
<pre>TRUNCATE [TABLE] tbl_name</pre>  
例：
<pre>truncate table test;</pre>  
  
## 5）CREATE INDEX Syntax
<pre>CREATE [UNIQUE|FULLTEXT] INDEX index_name
    [index_type]
    ON tbl_name (index_col_name,...)
    <del>[index_option]
    [algorithm_option | lock_option] ...</del>
 
index_col_name:
    col_name [(length)] [ASC | DESC]
 
index_type:
    USING {BTREE | HASH}</pre>  
例：
<pre>
create unique index idx1 using btree on test(col1);
create index idx2 using hash on test(col2);
create fulltext index idx3 on test(col4);
create fulltext index idx4 on test(col4(10));</pre>  
  
## 6）DROP INDEX Syntax
<pre>DROP INDEX index_name ON tbl_name</pre>  
例：
<pre>drop index idx1 on test;</pre>  
  
<h1 id = "DML">DML</h1>
<h2>1）INSERT Syntax</h2>
<pre>INSERT [LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO] tbl_name
    [(col_name,...)]
    <del>[PARTITION (partition_name [, partition_name] ...)]</del>
    {VALUES | VALUE} ({expr | DEFAULT},...),(...),...
       col_name=expr
        [, col_name=expr] ... ]
    <del>[ON DUPLICATE KEY UPDATE assignment_list]</del>  
<br/>  
INSERT [INTO] tbl_name
    <del>[PARTITION (partition_name [, partition_name] ...)]</del>
    SET col_name={expr | DEFAULT}, ...
      col_name=expr
        [, col_name=expr] ... ]  
<br/>     
<del>INSERT <del>[LOW_PRIORITY | HIGH_PRIORITY] [IGNORE]</del>
    [INTO] tbl_name
    [PARTITION (partition_name [, partition_name] ...)]
    [(col_name [, col_name] ...)]
    SELECT ...
    [ON DUPLICATE KEY UPDATE assignment_list]</del>
</pre>
例：  
<pre>insert into test (col1,col3) values(1,'cust1'),(2,'cust2');
insert into test (col1,col3) values(default,'cust3');
insert into test set col1=4,col3='cust4';
insert into test set col1=default,col3='cust5';
insert into test (col1,col3) values(default,cast(now() as char));</pre>  
  
<h2>2）UPDATE Syntax</h2>
<pre>
UPDATE [LOW_PRIORITY] [IGNORE] table_reference
    SET col_name1={expr1|DEFAULT} [, col_name2={expr2|DEFAULT}] ...
    [WHERE where_condition]
    <del>[ORDER BY ...]
    [LIMIT row_count]</del>
</pre>
例：  
<pre>update test set col3=cast(now() as char) where id=1;
update test set col1=col1*2 where id=2;
update test set col1=default where id=3;</pre>  
  
<h2>3）DELETE Syntax</h2>
<pre>
DELETE [LOW_PRIORITY] [QUICK] [IGNORE] FROM tbl_name
    <del>[PARTITION (partition_name [, partition_name] ...)]</del>
    [WHERE where_condition]
    <del>[ORDER BY ...]
    [LIMIT row_count]</del>
</pre>
例：  
<pre>delete from test where id>5;</pre>  
  
<h2>4）SELECT Syntax</h2>
<pre>
SELECT
    [ALL | DISTINCT | DISTINCTROW ]
      [HIGH_PRIORITY]
      [STRAIGHT_JOIN]
      [SQL_SMALL_RESULT] [SQL_BIG_RESULT] [SQL_BUFFER_RESULT]
      [SQL_CACHE | SQL_NO_CACHE] [SQL_CALC_FOUND_ROWS]
    select_expr [, select_expr ...]
    [FROM table_references
    <del>[PARTITION partition_list]</del>
    [WHERE where_condition]
    [GROUP BY {col_name | expr | position}
      [ASC | DESC], ...<del>[WITH ROLLUP]</del>]
    [HAVING where_condition]
    [ORDER BY {col_name | expr | position}
      [ASC | DESC], ...]
    [LIMIT {[offset,] row_count | row_count OFFSET offset}]
    <del>[PROCEDURE procedure_name(argument_list)]
    [INTO OUTFILE 'file_name'
        [CHARACTER SET charset_name]
        export_options
      | INTO DUMPFILE 'file_name'
      | INTO var_name [, var_name]]
    [FOR UPDATE | LOCK IN SHARE MODE]</del>]
</pre>
例：  
<pre>
select id,col1,col3 from test where id=3;
select distinct col1,col3 from test where id>=3;
select count(*),max(id),col1 from test group by col1 desc having(count(*)>1) order by col1 desc;
select id,col1,col3 from test order by id limit 2 offset 2;
select id,col1,col3 from test order by id limit 2,2;
select 1+1,'test',id,col1*1.1,now() from test limit 3;
select current_date,current_timestamp;</pre>  
  
<h3>4.1）JOIN Syntax</h3>
<pre>table_references:
    <del>escaped_table_reference [,escaped_table_reference] ... </del>
    table_reference [,table_reference] ...

<del>escaped_table_reference:
    table_reference
  | { OJ table_reference }</del> 

table_reference:
    table_factor
  | join_table
 
table_factor:
    tbl_name <del>[PARTITION (partition_names)]</del>
        [[AS] alias]
  | table_subquery [AS] alias
  | ( table_references )
 
join_table:
    table_reference [INNER | CROSS] JOIN table_factor [join_condition]
  | table_reference STRAIGHT_JOIN table_factor
  | table_reference STRAIGHT_JOIN table_factor ON conditional_expr
  | table_reference {LEFT|RIGHT} [OUTER] JOIN table_reference join_condition 
  | table_reference NATURAL [{LEFT|RIGHT} [OUTER]] JOIN table_factor
  
join_condition:
    ON conditional_expr
  | USING (column_list)</pre>
例：  
<pre>select account.* from account,user where user.id=account.userid;
select * from account inner join user on account.userid=user.id;
select * from account left outer join user on account.userid=user.id;
select * from account right outer join user on account.userid=user.id;
select * from account inner join user using (id);
select * from account straight_join user on account.userid=user.id;</pre>  
  
<h3>4.2）UNION Syntax</h3>
<pre>
SELECT ...
UNION [ALL | DISTINCT] SELECT ...
[UNION [ALL | DISTINCT] SELECT ...]</pre>
例：  
<pre>(select * from account order by id limit 5) union (select * from account order by id desc limit 5);
(select * from account order by id limit 5) union all (select * from account order by id desc limit 5);
(select * from account order by id limit 5) union distinct (select * from account order by id desc limit 5);
(select * from account order by id limit 0,3) union (select * from account order by id limit 10,3) union (select * from account order by id limit 20,3);
</pre>  
  
<h2>5）Subquery Syntax</h2>

+ Comparisons Using Subqueries  

``` 
select * from account where id=(select max(id) from account);
```  
+ Subqueries with IN 
```  
select * from account where id in (select id from account where userid=1);
```  
+ Subqueries in the FROM Clause
```  
select count(distinct userid) from (select * from account order by id desc limit 10) as t;
``` 
  
<h2>6）LOAD  Syntax</h2>
<pre>
LOAD DATA [LOW_PRIORITY | CONCURRENT] [LOCAL]  INFILE 'file_name'
    <del>[REPLACE | IGNORE]</del>
    INTO TABLE tbl_name
    <del>[PARTITION (partition_name [, partition_name] ...)]</del>
    [CHARACTER SET charset_name]
    [{FIELDS | COLUMNS}
        [TERMINATED BY 'string']
        [[OPTIONALLY] ENCLOSED BY 'char']
        [ESCAPED BY 'char']
    ]
    [LINES
        [STARTING BY 'string']         
        [TERMINATED BY 'string']
    ]
    <del>[IGNORE number {LINES | ROWS}]</del>
    [(col_name_or_user_var,...)]
    <del> [SET col_name={expr | DEFAULT},
        [, col_name={expr | DEFAULT}] ...]</del>
</pre>
例：  
<pre>
load data local infile '/tmp/acc.txt' into table account fields terminated by ',';</pre>


<h2>7）REPLACE Syntax</h2>
<pre>
REPLACE <del>[LOW_PRIORITY | DELAYED] </del>
    [INTO] tbl_name
    <del>[PARTITION (partition_name [, partition_name] ...)]</del>
    [(col_name [, col_name] ...)]
    {VALUES | VALUE} (value_list) [, (value_list)] ...  
<br/>  
REPLACE <del>[LOW_PRIORITY | DELAYED] </del>
    [INTO] tbl_name
   <del> [PARTITION (partition_name [, partition_name] ...)]</del>
    SET assignment_list  
<br/>  
<del> REPLACE [LOW_PRIORITY | DELAYED]
    [INTO] tbl_name
    [PARTITION (partition_name [, partition_name] ...)]
    [(col_name [, col_name] ...)]
    SELECT ... </del>
</pre>
例：  
<pre>
 REPLACE INTO test VALUES (1, 'Old', '2014-08-20 18:47:00');</pre>


<h1 id = "DAL">DAL</h1>
<h2>1）SET Syntax</h2>
<h3>1.1)SET Syntax for Variable Assignment</h3>
<pre>
SET variable_assignment [, variable_assignment] ...
 
variable_assignment:
      user_var_name = expr
    | param_name = expr
    | local_var_name = expr
    | [<del>GLOBAL</del> | SESSION]
        system_var_name = expr
    | [<del>@@global.</del> | @@session. | @@]
        system_var_name = expr</pre>
No support for setting these multi-variables in one SQL: `autocommit` ，`xa` ，`read only` ，`isolation_level` .  
<h3>1.2)SET CHARACTER SET Syntax</h3>
<pre>
SET {CHARACTER SET | CHARSET}
    {'charset_name' | DEFAULT} </pre>
 
例：
<pre>set names gbk;</pre>

<h3>1.3)SET NAMES Syntax</h3>
<pre>
SET NAMES {'charset_name'
    [COLLATE 'collation_name'] | DEFAULT}</pre>

<h2>2）show</h2>
<pre>SHOW CHARACTER SET [LIKE 'pattern' | WHERE expr]
SHOW COLLATION [LIKE 'pattern' | WHERE expr]
SHOW [FULL] COLUMNS {FROM | IN} tbl_name [LIKE 'pattern' | WHERE expr]
SHOW CREATE TABLE tbl_name
SHOW DATABASES
SHOW ENGINES
SHOW PLUGINS
SHOW PRIVILEGES
SHOW [FULL] TABLES [{FROM | IN} db_name] [LIKE 'pattern' ]
SHOW VARIABLES Syntax
</pre>
例：
<pre>SHOW CHARACTER SET;
SHOW CHARACTER SET like 'utf8';
SHOW CHARACTER SET where maxlen=2;
SHOW COLLATION;
SHOW COLLATION like 'utf8%';
SHOW COLLATION where sortlen=8;
SHOW FULL COLUMNS FROM account;
SHOW FULL COLUMNS IN account LIKE '%id';
SHOW FULL COLUMNS FROM account WHERE Type='int(11)';
SHOW CREATE TABLE account;
SHOW DATABASES;
SHOW ENGINES;
SHOW STORAGE ENGINES;
SHOW PLUGINS;
SHOW PRIVILEGES;
SHOW TABLES;
SHOW TABLES LIKE 'account';
SHOW FULL TABLES;
SHOW FULL TABLES LIKE 'account';
SHOW SESSION VARIABLES;
SHOW GLOBAL VARIABLES;
SHOW GLOBAL VARIABLES LIKE 'log%';
SHOW GLOBAL VARIABLES WHERE Variable_name like 'log%' and Value="ON";
</pre>

<h1 id = "othersql">其他语句支持</h1>
<h2>1）explain</h2>
分布式执行计划
<pre>EXPLAIN SELECT statement</pre>

注意，不支持 <del> EXPLAIN  tbl_name [col_name | wild]</del>  
请使用 DESCRIBE | DESC

<h2>2）explain2</h2>
结点执行计划
<pre>EXPLAIN2 datanode=datanode_name sql=SELECT statement</pre>
<h2>3）describe</h2>
<pre>
{DESCRIBE | DESC}
    tbl_name [col_name | wild]</pre>
不等同于explain
<h2>4）use</h2>
<pre>USE db_name</pre>