# 说明
项目基于archer，调整部分自需功能，不定期更新，[查看开发计划](https://github.com/hhyo/archer/projects/1)  
master分支是最新代码，但是不保证功能稳定，建议使用最新[release包](https://github.com/hhyo/archer/releases/)

## 系统体验
[在线体验](http://52.221.195.102) 
  
|  权限组 | 账号 | 密码 |
| --- | --- | --- |
|  管理员| archer | archer |
|  工程师| engineer | archer |
|  DBA| dba | archer |

## 功能说明
1. 资源组管理  
   支持自定义资源组，资源组成员之间审批流程、主库配置、钉钉通知等资源隔离  
2. 审批流程改造  
   SQL上线审核、查询权限审核接入工作流，审批流程支持多级，自主配置  
3. 跳过inception执行工单  
   对于inception不支持的语法，如子查询更新，可以跳过inception直接执行，但无法生成回滚语句   
4. 快速上线其他实例  
   在工单详情可快速提交相同SQL内容到其他实例，可适用于test>beta>ga等多套环境维护的需求  
5. 数据库会话管理   
   管理主库实例的连接会话，可以批量KIll PROCESS  
6. SQL优化增加SQLTuning方式  
   [查看介绍](http://dbaplus.cn/blog-77-736-1.html)  
7. 配置项动态化  
   除数据库依赖外大多数配置项都转移到数据库中，可动态变更，避免重启服务  
8. SQL工单类型区分  
   自动判断DML&DDL，并且支持统计  
9. SQL工单自动审批  
   支持正则判断工单是否需要人工审批，开启自动审批后，不在正则范围内的SQL语句无需审批，系统自动审核  
10. 权限组管理  
   支持自定权限组，隔离用户操作权限 