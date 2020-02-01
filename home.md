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
python3 manage.py loaddata initial_data.json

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
- [配置项说明](/configuration/)

## 基础设置
#### 添加实例
- 实例类型分为主库/从库，支持的数据库类型为MySQL/MsSQL/Redis/PostgreSQL/Oracle
- 所有实例均支持查询功能，仅MySQL/Redis/Oracle支持上线功能，并且只有MySQL支持执行备份
- 通过实例标签：支持上线、支持查询来控制实例是否在SQL上线/查询中显示

![-w1336](images/15529192079184.jpg)
#### 添加资源组
资源组是一堆资源对象的集合，与用户关联后用来隔离资源访问权限，详细说明：[资源组](https://github.com/hhyo/archery/wiki/使用说明#资源组)

![-w1340](images/15529189518269.jpg)
![-w1312](images/15529190652776.jpg)
#### 资源组关联用户/实例
用户必须关联资源组才能访问资源组内的实例资源
![-w1340](images/15529191190913.jpg)
![-w1334](images/15529191438684.jpg)
#### 添加权限组
权限组是一堆权限的集合，类似于角色的概念，工作流的审批配置就是配置的权限组。详细说明：[权限组](https://github.com/hhyo/archery/wiki/使用说明#权限组)
![-w1343](images/15529197314816.jpg)
- 权限组可以按照角色来创建，比如DBA、工程师、主程，可自由分配提交、审核、执行、会话管理等权限。
- 仅[sql|permission]开头的权限是控制业务操作的权限，其他都是控制Django管理后台的权限，与业务无关

![-w1332](images/15529197679761.jpg)
#### 用户关联权限组/权限
用户所拥有的权限=用户所在权限组的权限+给用户单独分配的权限
![-w1173](images/15529204329135.jpg)

#### 设置工单上线和查询的审批流程
项目提供简单的多级审批流配置，审批流程和资源组以及审批类型相关，不同资源组和审批类型可以配置不同的审批流程，审批流程配置的是权限组，可避免审批人单点的问题，详细说明：[工作流](https://github.com/hhyo/archery/wiki/使用说明#工作流)
![-w1335](images/15529205213863.jpg)
#### 设置默认资源组和默认权限组
可在系统配置中进行修改   
配置部分基础权限和实例，设置默认资源组和默认权限组，新用户第一次登录时会自动关联，可避免用户登录后出现403（未授权）