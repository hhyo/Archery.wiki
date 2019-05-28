若遇到无法解决的问题，请查看相关日志，保存截图信息，提交[Issues](https://github.com/hhyo/archery/issues)  
请先进行issue搜索，或许就可以解决你的问题

错误日志地址
============
```bash
downloads/log/archery.log
downloads/log/qcluster.log
downloads/log/soar.log
# docker查看
docker logs archery -f --tail=10
```

SQL上线相关
==============
SQL审核、执行、备份都基于Inception实现，建议使用SQL审核前先完整阅读[Inception使用规范及说明文档](https://inception-document.readthedocs.io/)，同时请使用推荐的Inception版本：https://github.com/hhyo/inception

## 无法选择资源组、实例
用户必须关联资源组才能访问资源组内的实例等资源信息，用户和实例之间目前是通过资源组间接关联，可在系统管理-资源组管理页面，进行组管理以及组关联对象管理
通过实例标签：支持上线、支持查询来控制实例是否在SQL上线/查询中显示，必须给实例关联相应标签

## 选择MySQL实例后不显示数据库
系统会默认过滤系统和测试数据库，过滤列表为
```
information_schema
performance_schema
mysql
test
sys
```

## 检测SQL报错
#### Must start as begin statement* 或者 TypeError: '<' not supported between instances of 'NoneType' and 'int'
Inception版本不正确导致，可以按照下列方法修改，或者直接使用推荐版本
```
#修改venv4archer/lib/python3.6/site-packages/MySQLdb/connections.py
def show_warnings(self):
"""Return detailed information about warnings as a
sequence of tuples of (Level, Code, Message). This
is only supported in MySQL-4.1 and up. If your server
is an earlier version, an empty sequence is returned."""
if self._server_version[0] is None: return () #增加一行，解决语法SQL语法错误时弹出的报错信息
if self._server_version < (4,1): return ()
self.query("SHOW WARNINGS")
r = self.store_result()
warnings = r.fetch_row(0)
return warnings
```
#### The backup dbname is too long
主库配置的连接信息过长，Inception生成备份时需要依靠连接信息创建备份数据库，可使用ip或者cname别名缩短连接名信息
#### invalid source infomation
inception用来审核的账号，密码不能包含*
#### Incorrect database name ''**
inception检查不支持子查询
#### Invalid remote backup information**
inception无法连接备份库

## 工单状态一直是执行中
从1.4.0版本开始，执行工单改成异步队列操作，由Django-Q模块处理，使用redis作为缓存
1. 检查日志记录确认是否正常启动了Django-Q服务，日志文件为`downloads/log/archery.log`、`downloads/log/qcluster.log`，启动参考[启动django-q](https://github.com/hhyo/archery/wiki/部署#启动django-q)
2. 使用`python manage.py qmonitor`确认qcluster的运行状态
3. 检查日志是否有执行报错的信息，1.4.5以前版本执行报错不会修改状态工单为执行异常。
4. 检查系统管理-其他配置管理-全部后台数据，DJANGO-Q的Failed tasks记录，该表会记录所有失败的task执行信息
![-w1317](images/15528955334760.jpg)

5. 登录inception，使用`inception get processlist;`确认语句执行状态，部分场景下可能出现备份耗时过长

## 无法生成回滚语句
错误信息一般如下所示，或者显示备份数据库不存在，请按照以下checklist逐一排查
![-w1338](images/15528931832496.jpg)
1. 阅读[Inception 备份功能说明](https://inception-document.readthedocs.io/zh_CN/latest/backup/)以及[Inception 对线上配置需求](https://inception-document.readthedocs.io/zh_CN/latest/requires/)
2. 检查系统配置里面inception备份库的相关配置
3. 检查inception配置文件inc.cnf里面的inception_remote_相关配置
4. 检查inception审核用户和备份用户权限，权限参考
    ```sql
    — inception备份用户
    GRANT SELECT, INSERT, CREATE ON *.* TO 'inception_bak'
    — inception审核用户（主库配置用户，如果要使用会话管理需要赋予SUPER权限，如果需要使用OSC，请额外配置权限）
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, REPLICATION CLIENT, REPLICATION SLAVE ON *.* TO 'inception'
    ```
    
5. 检查binlog是否开启，并且格式需要为ROW，binlog_row_image为FULL
6. 检查DML的表是否存在主键
7. 检查语句是否有影响数据
8. 检查备份库是否开启autocommit
9. mariadb不会生成备份

SQL查询相关
==============
## 申请查询权限选择资源组后不显示实例信息
* 在线查询仅显示关联了【支持查询】标签的实例，并且用户所在资源组需要关联该实例
* 建议单独创建一个只读账号，来区分上线实例和查询实例
## MySQL查询报错
* 检查inception的连接以及inception对查询实例的连接
* 若语句包含mysql关键字，可关闭inception的关键字检测，具体设置参考[Inception所支持的参数变量](https://inception-document.readthedocs.io/zh_CN/latest/variables/)
* 若提示语和inception解析语法树相关，可参考配置项[QUERY_CHECK说明](https://github.com/hhyo/archery/wiki/配置项说明#query_check)

## 脱敏字段添加过于繁琐
可参考下面的脚本，定时运行即可
```bash
DIR="$( cd "$( dirname "$0"  )" && pwd  )"
cd $DIR
archery_host=127.0.0.1
archery_port=3306 
archery_user=
archery_db=archery
archery_pw=

# 获取archery所有slave实例信息
mysql -h$archery_host -P$archery_port -u$archery_user -p$archery_pw $archery_db -N -e "select 
instance_name,host,port 
from sql_instance  where type='slave';">instances.list

# 清空表
mysql -h$archery_host -P$archery_port -u$archery_user -p$archery_pw $archery_db -N -e "truncate table data_masking_columns;"

# 获取脱敏字段信息
cat instances.list|while read instance_name host port 
do 
mysql -h$host -P$port -u$user -p$pw -N -e "
SELECT
  CASE WHEN COLUMN_NAME LIKE '%phone%'
 THEN 1
  WHEN COLUMN_NAME LIKE '%mobile%'
 THEN 1
 WHEN COLUMN_NAME LIKE '%id_number%'
 THEN 3
 WHEN COLUMN_NAME LIKE '%mail%'
 THEN 5
 END AS rule_type,
  1 AS active,
  '$instance_name' instance_name,
  TABLE_SCHEMA table_schema,
  TABLE_NAME table_name,
  COLUMN_NAME column_name,
  COLUMN_COMMENT column_comment
FROM information_schema.COLUMNS
WHERE (COLUMN_NAME LIKE '%phone%' OR COLUMN_NAME LIKE '%mobile%' OR COLUMN_NAME LIKE '%id_number%' OR COLUMN_NAME LIKE '%mail%' )
AND TABLE_SCHEMA NOT IN ('information_schema', 'performance_schema', 'mysql', 'test', 'sys') 
AND TABLE_NAME NOT LIKE 'tmp%';">$instance_name.txt

# 更新表数据
mysql -h$archery_host -P$archery_port -u$archery_user -p$archery_pw $archery_db -N -e "load data local infile '$instance_name.txt' replace into table data_masking_columns fields terminated by '\t' ( rule_type,active,instance_name,table_schema,table_name,column_name,column_comment);"
done
```

## 脱敏查询规则未生效
1. 检查配置管理是否开启了脱敏配置
2. 检查脱敏字段是否命中（名称区分大小写，实例名称和从库名称是否一致）
3. 检查脱敏规则的正则表达式是否可以匹配到数据，无法匹配的会返回原结果
4. 检查是否关闭了QUERY_CHECK参数

SQL优化相关
=============
## 慢日志不显示
1. 检查脚本内的配置，hostname和实例配置表中的内容是否保持一致，比如实例列表配置如下
![-w1125](images/15528944044843.jpg)
则脚本内的hostname就应该为`hostname="mysql:3306"`
2. 检查慢日志收集表mysql_slow_query_review_history是否存在记录，并且hostname_max是否和实例配置的host:port一致

inception相关
=============
## inception测试连接失败
* 报错如：ValueError: invalid literal for int() with base 10: 'Inception2'
* 修改如下代码后，成功连接：
```
vim /opt/dba/archery_1.5.3/venv4archery150/lib/python3.6/site-packages/pymysql/connections.py
```
* 将 786行
```
def _request_authentication(self):
    # https://dev.mysql.com/doc/internals/en/connection-phase-packets.html#packet-Protocol::HandshakeResponse
    if int(self.server_version.split('.', 1)[0]) >= 5:
        self.client_flag |= CLIENT.MULTI_RESULTS
```
* 修改为
```
def _request_authentication(self):
    # https://dev.mysql.com/doc/internals/en/connection-phase-packets.html#packet-Protocol::HandshakeResponse
    if self.server_version.split('.', 1)[0] == 'Inception2':
        self.client_flag |= CLIENT.MULTI_RESULTS
    elif int(self.server_version.split('.', 1)[0]) >= 5:
        self.client_flag |= CLIENT.MULTI_RESULTS
```

其他
=======
## 页面样式显示异常
通常显示如下
![-w1337](images/15528948822161.jpg)
这是因为NGINX的静态资源配置不正确，无法访问样式文件，修改相关配置即可，假如
settings.py配置项为：`STATIC_ROOT = os.path.join(BASE_DIR, 'static')`
archery部署路径为：`/opt/archery`，则location修改为
```
location /static {
         alias /opt/archery/static; 
       }
```

## 普通用户点击修改密码后无法登录管理页面
进入用户管理页面开启职员状态即可
![-w1330](images/15528951801767.jpg)

## MS SQL server 连接异常
![](https://user-images.githubusercontent.com/35367394/56347930-f82c9b00-61f7-11e9-8ccf-daf3324df0e3.png)

需要安装 msodbc驱动，具体参加[官方文档](https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-2017)

