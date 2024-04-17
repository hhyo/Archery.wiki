# 开发者指南
## 基础开发环境
开发需要 redis, mysql 作为基础, 可使用 docker 进行搭建, 或使用 mysql 提供的安装程序进行搭建, 预先创建一个 db archery, 并将连接串写进环境变量 

```shell
# 根目录下的 .env 文件
DATABASE_URL="mysql://root:密码@127.0.0.1:3306/archery"
```

然后创建 migrations, 这样可以 django 可以帮你自己创建数据库

```shell
# migrations
python manage.py makemigrations sql
python manage.py makemigrations
python manage.py migrate

# 安装开发用的依赖

pip install -r dev-requirements.txt
```

最后 python manage.py runserver 即可开始运行和相关开发

## 单元测试
本项目使用 pytest 做单元测试, 可以先学习 pytest 相关知识, 或参考已有的单元测试, 相关链接如下:
1. pytest https://docs.pytest.org/en/7.1.x/getting-started.html
2. pytest-django https://pytest-django.readthedocs.io/

在上面的基础环境搭建完成后, 你可以在根目录使用 `pytest` 命令运行单元测试 

在运行单元测试时，如果报错“Failed to open the referenced table 'auth_group'”，请在数据库中执行“set GLOBAL foreign_key_checks=0;” 即可解决。

## 数据库引擎
为了兼容多种数据库资源, 我们引入了数据库引擎(``Engine``)的概念, 具体代码在 ``sql/engines/``目录下, 具体实现类似``java`` 的``Interface``, 基本思路如下:

1. 定义一个``EngineBase`` https://github.com/hhyo/Archery/blob/master/sql/engines/__init__.py 
```python
class EngineBase:
    """enginebase 只定义了init函数和若干方法的名字, 具体实现用mysql.py pg.py等实现"""

    def __init__(self, instance=None):
        self.conn = None
        if instance:
            self.instance = instance
            self.instance_name = instance.instance_name
            self.host = instance.host
            self.port = int(instance.port)
            self.user = instance.user
            self.password = instance.raw_password

    def get_connection(self, db_name=None):
        """返回一个conn实例"""

    @property
    def name(self):
        """返回engine名称"""
        return 'base'

    @property
    def info(self):
        """返回引擎简介"""
        return 'Base engine'

    def get_all_databases(self):
        """获取数据库列表, 返回一个ResultSet，rows=list"""
        return ResultSet()

    def get_all_tables(self, db_name):
        """获取table 列表, 返回一个ResultSet，rows=list"""
        return ResultSet()

    def get_all_columns_by_tb(self, db_name, tb_name):
        """获取所有字段, 返回一个ResultSet，rows=list"""
        return ResultSet()

    def describe_table(self, db_name, tb_name):
        """获取表结构, 返回一个 ResultSet，rows=list"""
        return ResultSet()

    def query_check(self, db_name=None, sql=''):
        """查询语句的检查、注释去除、切分, 返回一个字典 {'bad_query': bool, 'filtered_sql': str}"""

    def filter_sql(self, sql='', limit_num=0):
        """给查询语句增加结果级限制或者改写语句, 返回修改后的语句"""

    def query(self, db_name=None, sql='', limit_num=0, close_conn=True):
        """实际查询 返回一个ResultSet"""

    def query_masking(self, db_name=None, sql='', resultset=None):
        """传入 sql语句, db名, 结果集,
        返回一个脱敏后的结果集"""
        return resultset

    def execute_check(self, db_name=None, sql=''):
        """执行语句的检查 返回一个ReviewSet"""

    def execute(self):
        """执行语句 返回一个ReviewSet"""

    def get_execute_percentage(self):
        """获取执行进度"""

    def get_rollback(self, workflow):
        """获取工单回滚语句"""
```
2. 继承``EngineBase``来具体实现这些方法, 为了保证所有的方法返回的数据类型一致, 我们定义了 ``ResultSet`` 和 ``ReverSet`` 对象, 分别对应查询的结果集和审核/执行工单的结果集, 各方法要求的返回参见方法下方的小说明

具体对象的定义不做详细叙述, 参见代码 https://github.com/hhyo/Archery/blob/master/sql/engines/models.py

3. 在``get_engine``处增加入口 https://github.com/hhyo/Archery/blob/master/sql/engines/__init__.py#L74


### 如何接入不支持的数据库

1. 在``model``层加入新数据库的名字 https://github.com/hhyo/Archery/blob/master/sql/models.py#L72

2. 在``engines``目录下新增一个 ``python`` 文件, 如``oracle.py`` , 文件内部定义一个``Engine``, 并继承``EngineBase``:
```python
from sql.engines import EngineBase


class OracleEngine(EngineBase):
    def get_connection(self, db_name=None):
...
```
将 ``get_connection ,query_check, filter_sql, query, get_all_databases, get_all_tables, get_all_columns_by_tb, describe_table`` 方法实现后, 这种数据库的查询方法就可用了

将其他方法实现后, 工单执行就可用了, 所有实现都可以暂时使用伪实现, 如脱敏, 语句检查等, 只要返回值和文档中要求一致即可

3. 在``get_engine``函数中加入新类型数据库的入口 https://github.com/hhyo/Archery/blob/master/sql/engines/__init__.py#L74 
在下方加入
```
    elif instance.db_type == 'oracle':
        from .oracle import OracleEngine
    return OracleEngine(instance=instance)
```

一个接入范例 Redis的接入: https://github.com/hhyo/Archery/pull/101
