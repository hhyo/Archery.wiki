# SQL审核
## SQL上线
### 功能说明
MySQL支持比较完整的SQL审核功能，且依赖Inception/goInception工具，oracle、mongodb支持部分审核规则，其他数据库仅支持语句切分和执行，不做审核

### oracle的审核
- 支持解析运行Oracle下PLSQL执行块功能 [#327](https://github.com/hhyo/Archery/issues/327) [#688](https://github.com/hhyo/Archery/pull/688)
- 支持Oracle数据修改备份 [#701](https://github.com/hhyo/Archery/pull/701)
- 支持Oracle update/insert/delete/create table/create index的语法SQL审核 [#701](https://github.com/hhyo/Archery/pull/701)

### mongodb的审核
- mongodb的审核使用mongo的命令执行，所以需要在archery部署的机器或容器中自行下载mongo，并配置环境变量
- mongodb审核在创建索引时必须使用backup:true
- mongodb审核影响行数没有做提前检测，默认为0
- mongodb审核不支持对带.的文档名做操作：如system.roles、system.version
- mongodb审核内容中是对需要配对的字符{}[]()是简单判断左右字符个数是否相等，如果有包含以下：{key:"value_{_"} 或{key:"value("} 或{key:"value]"}等情况会报语法错误

### 相关配置
1. 在系统管理-配置项管理，有Inception/goInception配置项，MySQL审核需要按照配置说明进行配置
2. 建议使用前先完整阅读相关文档
    - [goInception](https://hanchuanchuan.github.io/goInception/)
    - [Inception](https://inception-document.readthedocs.io/)
3. 建议优先选择goInception，Inception已经停止维护
    
## SQL分析