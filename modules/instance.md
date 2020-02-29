# 实例管理
## 实例列表
### 功能说明
- 实例类型分为主库/从库，支持的数据库类型为MySQL/MsSQL/Redis/PostgreSQL/Oracle/
- 所有实例均支持查询功能，仅MySQL/MsSQL/Redis/Oracle/PostgreSQL支持上线功能，并且只有MySQL支持执行备份

### 账号权限
| 数据库 | 建议权限 | 说明 |
| --- | --- | --- |
| MySQL | SUPER、PROCESS、REPLICATION CLIENT、 REPLICATION SLAVE |  |
| MsSQL |  |  |
| Redis |  |  |
| PostgreSQL |  |  |
| Oracle |  |  |
| MongoDB |  |  |
### 标签配置
实例标签有两个默认数据：支持上线、支持查询
关联支持上线标签的实例，才能在SQL上线中显示
关联支持查询标签的实例，才能在SQL查询中显示
### BINLOG清理
支持清理实例的BINLOG数据，实际是使用`purge master logs to binlogfile`命令，请谨慎操作
### 阿里云RDS配置
如果需要使用RDS的会话管理和慢日志模块，需要将实例和RDS实例ID进行关联，关联后会通过阿里云的接口来获取相关信息
    
## 会话管理
支持查看和批量终止会话、事物、锁信息
### 账号权限


## 数据库管理
管理实例数据库，支持添加
## 账号管理
管理实例账号，支持增加、授权、删除
## 参数配置
可修改实例动态参数并记录修改历史