# 快速开始
## [在线体验](https://demo.archerydms.com)

| 账号 | 密码 |
| --- | --- |
| archer | archer |

## 部署
### 准备运行配置
具体可参考：[https://github.com/hhyo/Archery/tree/master/src/docker-compose  ](https://github.com/hhyo/Archery/tree/master/src/docker-compose)  

### 启动
下载 [Releases](https://github.com/hhyo/archery/releases/)文件，解压后进入docker-compose文件夹
如果网络受限可访问码云地址: [gitee](https://gitee.com/rtttte/Archery/releases)

```bash
#启动
docker-compose -f docker-compose.yml up -d

#表结构初始化
docker exec -ti archery /bin/bash
cd /opt/archery
source /opt/venv4archery/bin/activate
python3 manage.py makemigrations sql  
python3 manage.py migrate

#数据初始化
python3 manage.py dbshell<sql/fixtures/auth_group.sql
python3 manage.py dbshell<src/init_sql/mysql_slow_query_review.sql

#创建管理用户
python3 manage.py createsuperuser

#重启服务
docker restart archery

#日志查看和问题排查
docker logs archery -f --tail=10
logs/archery.log
```
### 访问
http://127.0.0.1:9123/

## 修改配置项
- [配置项说明](https://archerydms.com/configuration/)

## 基础设置
#### 添加实例
- 实例类型分为主库/从库，支持的数据库类型为MySQL/MsSQL/Redis/PostgreSQL/Oracle/MongoDB/Phoenix，功能支持明细可查看功能清单
- 资源组：实例都需要关联资源组，才能被关联资源组的用户访问
- 实例标签：通过支持上线、支持查询的标签来控制实例是否在SQL上线/查询中显示，要使用上线和查询的实例需要关联标签

![-w1336](images/15529192079184.jpg)
#### 添加资源组
资源组是一堆资源对象的集合，与用户关联后用来隔离资源访问权限，一般可以按照项目组划分

![-w1340](images/15529189518269.jpg)
#### 资源组关联用户/实例
用户必须关联资源组才能访问资源组内的实例资源
- 关联对象管理可以批量关联实例和用户
- 在添加用户和实例的时候也可以批量关联资源组

![-w1334](images/15529191438684.jpg)
#### 添加权限组
权限组是一堆权限的集合，类似于角色的概念，工作流的审批配置就是配置的权限组
- 权限组可以按照角色来创建，比如DBA、工程师、项目经理，目前系统初始化数据中会提供五个默认权限组，也可自由分配权限
- 仅[sql|permission]开头的权限是控制业务操作的权限，其他都是控制Django管理后台的权限，与业务无关，可不分配

![-w1332](images/15529197679761.jpg)
#### 用户关联权限组/权限
用户所拥有的权限=用户所在权限组的权限+给用户单独分配的权限
![-w1173](images/15529204329135.jpg)

#### 设置工单上线和查询的审批流程
项目提供简单的多级审批流配置，审批流程和资源组以及审批类型相关，不同资源组和审批类型可以配置不同的审批流程，审批流程配置的是权限组，可避免审批人单点的问题
![-w1335](images/15529205213863.jpg)
#### 设置默认资源组和默认权限组
可在系统配置中进行修改，详见 [配置项说明](https://archerydms.com/configuration/)  
设置默认资源组和默认权限组，新用户第一次登录时会自动关联，可避免用户登录后出现403（未授权）的问题

#### 关于mongodb的查询和审核
- mongodb的查询放弃redash查询重新支持原生的查询语法，目前【在线查询】时支持的方法为：查询计划按钮、db.col.find().explain()、db.col.getIndexes()、db.col.find().count()、db.col.aggregate()等，能基本满足日常查询需求
- mongodb查询结果返回美化，以表格的形式显示更直观，点每行首的+可以美化json的格式显示单行结果，同时支持查询结果字段排序
- mongodb查询结果返回的字段是检测第一条和最后一条数据中所有的字段为基准，如果要精确查询指定字段，请在查询的时候投影相关字段
- mongodb的审核使用mongo的命令执行，所以需要在archery部署的机器或容器中自行下载mongo，并配置环境变量
- mongodb审核在创建索引时必须使用backup:true
- mongodb审核影响行数没有做提前检测，默认为0
- mongodb审核不支持对带.的文档名做操作：如system.roles、system.version
- mongodb审核内容中是对需要配对的字符{}[]()是简单判断左右字符个数是否相等，如果有包含以下：{key:"value_{_"} 或{key:"value("} 或{key:"value]"}等情况会报语法错误
