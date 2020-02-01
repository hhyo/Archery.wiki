# 功能模块介绍
### 实例管理
- 功能说明：
    1. 实例类型分为主库/从库，支持的数据库类型为MySQL/MsSQL/Redis/PostgreSQL/Oracle/MongoDB
    2. 所有实例均支持查询功能，仅MySQL/MsSQL/Redis/Oracle/PostgreSQL支持上线功能，并且只有MySQL支持执行备份
    3. 通过实例标签：支持上线、支持查询来控制实例是否在SQL上线/查询中显示
- 相关配置：
    1. 通过实例管理->实例列表维护实例信息

### 资源组
- 功能说明：资源组是一堆资源对象的集合，与用户关联后用来隔离资源访问权限，可以根据项目组进行划分，目前资源组可关联的对象有用户、实例，不同资源组的对象隔离，组成员仅可以查看组关联对象的数据
- 相关配置：
    1. 在系统管理-资源组管理页面，进行组管理以及组关联对象管理，用户必须关联资源组才能访问对应实例等资源信息
    
### 权限组
- 功能说明：权限组是使用django自带的权限管理模块，是一堆权限集合，工作流审批依赖权限组，用户可以关联到多个权限组，可以根据职能进行划分，如开发组、项目经理组、DBA组等
- 权限定义：目前定义了如下权限，可按照需求自主配置，可使用[del_permissions.sql](https://github.com/hhyo/Archery/blob/master/src/init_sql/del_permissions.sql)脚本清理系统权限，仅保留自定义权限，启动菜单开头的对应菜单权限，其他对应功能权限
- 权限清单

| 权限CODE | 权限名称 | 权限说明 |
| --- | --- | --- |
| menu_dashboard | 菜单 Dashboard |   |
| menu_sqlcheck | 菜单 SQL审核 |  |
| menu_sqlworkflow | 菜单 SQL上线 | 默认index页面，必须所有用户都拥有该权限，如果使用自定义index可以自行调整 |
| menu_sqlanalyze | 菜单 SQL分析 |  |
| menu_query | 菜单 SQL查询 |  |
| menu_sqlquery | 菜单 在线查询 |  |
| menu_queryapplylist | 菜单 查询权限申请 |  |
| menu_sqloptimize | 菜单 SQL优化 |  |
| menu_sqladvisor | 菜单 优化工具 |  |
| menu_slowquery | 菜单 慢查日志 |  |
| menu_dbdiagnostic | 菜单 会话管理 |  |
| menu_binlog2sql | 菜单 Binlog2SQL |  |
| menu_schemasync | 菜单 SchemaSync |  |
| menu_instance | 菜单 实例管理 |  |
| menu_param | 菜单 参数配置 |  |
| menu_instance_list | 菜单 实例列表 |  |
| menu_instance_user | 菜单 实例用户列表 |  |
| menu_system | 菜单 系统管理 |  |
| menu_document | 菜单 相关文档 |  |
| menu_themis | 菜单 数据库审核 |  |
| sql_submit | 提交SQL上线工单 | 能提交SQL上线工单 |
| sql_review | 审核SQL上线工单 | 可以查看和审核所在资源组的所有SQL上线工单 |
| sql_execute_for_resource_group | 执行SQL上线工单(资源组粒度) | 可以执行所在资源组所有审核通过的SQL上线工单  |
| sql_execute | 执行SQL上线工单(仅自己提交的) | 可以执行自己提交的审核通过的SQL上线工单 |
| sql_analyze | 执行SQL分析 | 可以执行SQL分析功能 |
| optimize_sqladvisor | 执行SQLAdvisor | 可以在优化工具中执行SQLAdvisor获取优化建议 |
| optimize_sqltuning | 执行SQLTuning | 可以在优化工具中执行SQLTuning获取语句执行信息，能够真实执行语句，建议仅开放给DBA |
| optimize_soar | 执行SOAR | 可以在优化工具中执行SOAR获取优化建议 |
| query_applypriv | 申请查询权限 | 可以申请数据查询权限 |
| query_mgtpriv | 管理查询权限 | 可以查看和管理资源组内的用户查询权限，支持修改结果集限制、有效时间以及删除权限 |
| query_review | 审核查询权限 | 可以查看和审核所在资源组的所有查询权限申请工单 |
| query_submit | 提交SQL查询 | 可以使用SQL在线查询 |
| query_all_instances | 可查询所有实例 | 拥有所有实例所有数据的权限，无需再次申请 |
| process_view | 查看会话 | 可以查看实例的会话列表 |
| process_kill | 终止会话 | 可以终止实例会话，建议仅开放给DBA |
| tablespace_view | 查看表空间 | 可以查看实例TOP表空间数据 |
| trxandlocks_view | 查看锁信息 | 可以查看实例锁数据 |
| param_view | 查看实例参数列表 | 可以查看实例参数数据 |
| param_edit | 修改实例参数 | 可以修改实例参数 |

- 相关配置：
    1. 注册的用户和LDAP登录的用户会被分配到默认权限组，默认权限组权限可在系统配置中修改
    2. 在系统管理-用户管理中编辑用户可以给用户分配不同的权限组
    3. 在系统管理-其他配置管理-权限组管理页面，进行组的维护
    
### 工作流
- 功能说明：项目提供简单的多级审批流配置，审批流程和资源组以及审批类型相关，不同资源组和审批类型可以配置不同的审批流程，审批流程配置的是权限组，可避免审批人单点的问题
- 相关配置：
    1. 在系统管理-配置项管理页面，可进行组工单审批流程的配置
    2. 对于SQL上线和SQL查询权限工单，如果用户拥有('sql_review', '审核SQL上线工单')、('sql_execute_for_resource_group', '执行SQL上线工单')、('query_review', '审核查询权限')权限，就可以查看到当前用户所在资源组的所有工单
    3. 工单待审核时，关联当前审批权限组、并且关联工单所在资源组的用户，均可查看审核工单（资源组隔离）
    4. 待办列表包含当前用户可审核的所有工单
    
### 消息通知
- 功能说明：在工单提交、审核、取消、执行的各个阶段都会通过对应的方式通知用户，目前通知类型分为两种，分别是邮件和钉钉，钉钉是关联资源组，该资源组所有的申请、审核通知都会调用钉钉机器人发送，邮件则会发送给具体的用户（配置用户的email信息）
- 相关配置：
    1. 在系统管理-配置项管理中修改相关配置
    2. 在系统管理-资源组管理页面，修改资源组的钉钉webhook信息
- 通知触发场景以及通知对象整理(仅邮件区分通知用户)

| 通知类型 |触发场景 | 通知对象 |附加描述|    
| --- | --- | --- | --- |    
| SQL上线申请/查询权限申请 | 提交申请 | 按照提交工单所选资源组配置的审批流程，发送给审批流程第一级权限组所包含的用户，并且仅发给权限组中关联了该资源组的用户，同时抄送给提交申请选择的通知人|通知对象需要具备两个条件：关联工单所在资源组并且关联了当前审批权限组|    
| SQL上线申请  | 取消申请 | 和提交申请保持一致 ||    
| SQL上线申请/查询权限申请  | 审核通过（非最终审核通过） | 按照提交工单所选资源组配置的审批流程，发送给下一级审批权限组所包含的用户，并且仅发给权限组中关联了该资源组的用户 |通知对象需要具备两个条件：关联该资源组并且关联了下级审批权限组|    
| SQL上线申请/查询权限申请  | 审核通过（最终审核通过） | 仅发送给申请人 ||    
| SQL上线申请/查询权限申请  | 审核不通过 | 仅发送给申请人 ||    
| SQL上线申请  | 执行结束 | 发送给申请人、抄送关联工单所在资源组的DBA(目前权限组固定为DBA) |仅关联了权限组名为【DBA】并且关联工单所在资源组的用户会收到抄送通知|       
| DDL工单通知  | DDL工单正常执行结束 | 发送给系统配置中ddl_notify_auth_group所配置的权限组关联的所有用户 |仅当DDL工单正常执行结束才会通知，执行异常不会通知|   
| Binlog2SQL通知  | Binlog2SQL执行结束 | 发送给当前操作用户 |用户需要配置邮箱才可以接收通知|  
 
### SQL审核
- 功能说明：仅MySQL支持SQL审核，且依赖Inception/goInception工具，其他实例仅支持语句切分和执行，不做审核
- 相关配置：
    1. 在系统管理-配置项管理，有Inception/goInception配置项，需要按照配置说明进行配置
    2. 建议使用前先完整阅读[goInception](https://hanchuanchuan.github.io/goInception/)和[Inception](https://inception-document.readthedocs.io/)项目文档
    3. 建议优先选择goInception，Inception已经停止维护
    
### SQL查询
- 功能说明：在线查询基于Inception的语法树打印来判断用户执行的SQL所包含的库和表，从而进行相关的权限校验和数据脱敏，其中脱敏是依据用户配置的脱敏规则和字段，对查询结果进行脱敏处理后返回，脱敏规则采取正则表达式，可自主配置数据脱敏的位置，并且查询日志中会记录权限校验和脱敏情况
- 相关配置：
    1. 在系统管理-配置项管理开启SQL查询，并且打开DATA_MASKING配置
    2. 在系统管理-实例管理中添加从库，申请权限、审批通过后即可进行在线查询，账号建议仅开放SELECT权限，管理员不做权限校验
    3. 关于QUERY_CHECK配置项，是用于控制是否允许查询Inception不支持的语法，如复杂的嵌套查询等，关闭校验会导致Inception解析失败的查询语句权限校验和脱敏功能失效，请谨慎使用）
    4. 在其他配置管理-全部后台数据中配置脱敏字段和规则
        - 脱敏规则配置参考：

        | 规则类型 | 规则脱敏所用的正则表达式，表达式必须分组，隐藏的组会使用****代替 | 需要隐藏的组 | 规则描述 |
        | --- | --- | --- | --- |
        | 手机号 | (.{3})(.*)(.{4}) | 2 | 保留前三后四|
        | 证件号码 | (.*)(.{4})$ | 2 | 隐藏后四位|
        | 银行卡 | (.*)(.{4})$ | 2 | 隐藏后四位|
        | 邮箱 | (.\*)@(.\*) | 2 | 去除后缀|
        
### SlowQuery
- 功能说明：采用percona-toolkit的[pt_query_digest](https://www.percona.com/doc/percona-toolkit/LATEST/pt-query-digest.html)收集慢日志，在系统中进行展示，并且支持一键获取优化建议
- 相关配置：
    1. 安装percona-toolkit，以centos为例
    
        ```bash
        yum -y install https://www.percona.com/downloads/percona-toolkit/3.1.0/binary/redhat/7/x86_64/percona-toolkit-3.1.0-2.el7.x86_64.rpm
        ```
        
    2. 使用[mysql_slow_query_review.sql](https://github.com/hhyo/Archery/blob/master/src/init_sql/mysql_slow_query_review.sql)在Archery数据库中创建慢日志收集表
    3. 将[analysis_slow_query.sh](https://github.com/hhyo/Archery/blob/master/src/script/analysis_slow_query.sh)部署到各个mysql实例，注意修改脚本里面的`hostname="${mysql_host}:${mysql_port}"`与Archery实例列表中添加的实例信息一致
- 相关issue [慢查询日志配置](https://github.com/hhyo/Archery/issues/377)

### SQLAdvisor
- 功能说明：利用美团SQLAdvisor对收集的慢日志进行优化，一键获取优化建议，[项目地址](https://github.com/Meituan-Dianping/SQLAdvisor)
- 相关配置：
    1. 安装SQLAdvisor，docker镜像已包含
    2. 在系统管理-配置项管理中修改SQLADVISOR为程序路径，路径需要完整，docker部署的请修改为'/opt/archery/src/plugins/sqladvisor'

### SQLTuning
- 功能说明：协助DBA高效、快速地优化语句，[文章链接](https://dbaplus.cn/blog-77-736-1.html)

### SOAR
- 功能说明：SOAR(SQL Optimizer And Rewriter)是一个对SQL进行优化和改写的自动化工具。 由小米人工智能与云平台的数据库团队开发与维护，[项目地址](https://github.com/XiaoMi/soar)
- 相关配置：
    1. 在系统管理-配置项管理中修改SOAR_PATH为程序路径，路径需要完整，docker部署的请修改为'/opt/archery/src/plugins/soar'
    2. 修改SOAR_TEST_DSN为测试环境连接信息

### Binlog2SQL
- 功能说明：将Binlog2SQL模块可视化，从MySQL binlog解析出你要的SQL。根据不同选项，你可以得到原始SQL、回滚SQL、去除主键的INSERT SQL等，支持异步获取文件，并且通知执行结果，[项目地址](https://github.com/danfengcao/binlog2sql)
- 相关配置：
    1. 安装Binlog2SQL，以centos为例，docker镜像已包含
      ```
       git clone https://github.com/danfengcao/binlog2sql.git && cd binlog2sql
       pip install -r requirements.txt
      ```
    2. 在系统管理-配置项管理中修改BINLOG2SQL为程序路径，路径需要完整到py文件，docker部署的请修改为'/opt/archery/src/plugins/binlog2sql/binlog2sql.py'


### SchemaSync
- 功能说明：对比不同数据库的Schema信息，输出修改语句和回滚语句，SchemaSync不仅限于表结构，它可以处理的对象还有：视图、事件、存储过程、函数、触发器、外键。[项目地址](https://github.com/hhyo/SchemaSync)
- 相关配置：
    1. 安装SCHEMASYNC(依赖Python2)，以centos为例，docker镜像已包含
    
        ```bash
         virtualenv venv4schemasync  --python=python2 \
         source venv4schemasync/bin/activate \
         yum install -y python-devel \
         pip install schema-sync mysql-python
        ```
    
    2. 在系统管理-配置项管理中修改SCHEMASYNC为程序路径，路径需要完整，docker部署的请修改为'/opt/venv4schemasync/bin/schemasync'

### Themis
- 功能说明：整合数据库审核项目Themis，Themis是宜信公司DBA团队开发的一款数据库审核产品。可帮助DBA、开发人员快速发现数据库质量问题，提升工作效率。[项目地址](https://github.com/CreditEaseDBA/Themis)
- 相关配置：
    1. 修改archery配置文件mongodb相关的配置，注意账号权限，docker部署的修改宿主机文件重启容器即可
    3. 将规则文件[rule.json](https://github.com/hhyo/archery/blob/master/src/script/rule.json)导入mongodb，命令参考：      
      `mongoimport -h 127.0.0.1 --port 27017 -d themis -c rule -u root -p 123456 --upsert rule.json --authenticationDatabase admin`
    4. 发布任务即可查看审核结果，其中除对象审核外，都依赖收集的慢日志信息

### 阿里云RDS管理
- 功能说明：调用阿里云SDK对RDS进行管理，支持管理慢日志、进程、表空间，其中进程和表空间需要管理权限的key
- 相关配置：
    1. 在其他配置管理-全部后台数据中，添加阿里云账号的accesskey信息、实例对应关系，即可使用rds管理

### 集成LDAP
- 功能说明：对接LDAP认证，无需添加账号即可使用平台功能，开启LDAP后，会在每次登录时同步LDAP用户信息至审核平台
- 相关配置：
    1. 修改配置文件并添加管理员
     ```
       ENABLE_LDAP=True
       AUTH_LDAP_BIND_DN = 'cn=xxx,dc=xxx,dc=com'
       AUTH_LDAP_BIND_PASSWORD = '123456'
     ```
    2. 修改相关设置项，设置中仅提供最简配置，具体可参考模块[django-auth-ldap](https://github.com/django-auth-ldap/django-auth-ldap)
