## FAQ
### 错误日志地址
```
/downloads/log/archery.log
/downloads/log/soar.log
# docker查看
docker logs archery -f --tail=10
```

### SQL上线相关
#### 首先建议完整阅读[Inception使用规范及说明文档](https://inception-document.readthedocs.io/)
#### 提交查询语句，执行完成后没有结果反馈
SQL上线仅支持DML\DDL语句，查询请使用在线查询模块
#### 实例不显示数据库
archery会默认过滤一些系统和测试数据库，过滤列表为`'information_schema', 'performance_schema', 'mysql', 'test', 'sys'`
#### 工单状态一直执行中
1. 登录inception，使用`inception get processlist;`确认语句执行状态
2. 查看日志是否有执行报错的信息，目前执行报错不会修改状态工单为执行异常，会在后续调整
3. 检查系统管理-其他配置管理-全部后台数据，DJANGO-Q的Failed tasks是否有失败记录，如果错误信息为`'<' not supported between instances of 'NoneType' and 'int' : `，则使用的inception版本不正确，推荐使用项目推荐版本，或者是按照下面的修改方式修改MySQLdb信息

### 检测SQL报错的几种情况
#### Must start as begin statement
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

### 无法生成回滚语句
- 阅读[Inception 备份功能说明](https://inception-document.readthedocs.io/zh_CN/latest/backup/)以及[Inception 对线上配置需求](https://inception-document.readthedocs.io/zh_CN/latest/requires/)
- 检查系统配置里面inception相关配置
- 检查inception配置文件inc.cnf里面的inception_remote_相关配置
- 检查inception审核用户和备份用户权限，权限参考
    ```
    — inception备份用户
    GRANT SELECT, INSERT, CREATE ON *.* TO 'inception_bak'
    — inception审核用户（主库配置用户，如果要使用会话管理需要赋予SUPER权限，如果需要使用OSC，请额外配置权限）
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, REPLICATION CLIENT, REPLICATION SLAVE ON *.* TO 'inception'
    — archery在线查询用户（从库配置用户）
    GRANT SELECT ON *.* TO 'archery_read'
    ```
- 检查binlog是否开启，并且格式需要为ROW，binlog_row_image为FULL
- 检查DML的表是否存在主键
- 检查语句是否有影响数据
- 检查备份库是否开启autocommit
- 关联更新不会生成备份
- mariadb不会生成备份

### 申请查询权限不显示实例信息
在线查询仅显示slave实例，即使没有slave，也建议单独创建一个只读账号，在实例管理内添加为slave，并且准备好终止语句的脚本定时执行，避免对业务造成影响

### 在线查询报错
- 检查inception的连接以及inception对查询实例的连接
- 语句包含mysql关键字，可关闭inception的关键字检测，具体设置参考[Inception所支持的参数变量](https://inception-document.readthedocs.io/zh_CN/latest/variables/)
- 提示语和inception相关，在了解风险的情况下可关闭QUERY_CHECK校验

### 脱敏字段添加过于繁琐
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

### 脱敏查询规则未生效
- 检查是否开启了脱敏配置
- 检查脱敏字段是否命中（是否区分大小写，实例名称和从库名称是否一致）
- 检查脱敏规则的正则表达式是否可以匹配到数据，无法匹配的会返回原结果
- 检查是否关闭了QUERY_CHECK参数，导致inception无法解析的语句未脱敏直接返回结果

### 慢日志不显示
- 检查脚本内的配置，hostname和实例配置表中的内容是否保持一致
- 检查慢日志收集表mysql_slow_query_review_history是否存在记录，并且hostname_max是否和实例配置的host:port一致

### 页面样式显示异常
#### runserver/debug.sh启动
因为settings里面关闭了debug，即DEBUG = False，需要在启动命令后面增加 --insecure
#### nginx+gunicorn/startup.sh启动
是因为nginx的静态资源配置不正确，无法加载样式
```
location /static {
         alias /archery/static; #此处指向settings.py配置项STATIC_ROOT目录的绝对路径，用于nginx收集静态资源，一般默认为archery按照目录下的static目录
                    }
```

### 无法登录（确认用户名和密码正确）
检查用户is_active字段是否为1