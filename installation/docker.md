docker部署
======================
## 安装docker
- [安装 Docker](https://yeasy.gitbooks.io/docker_practice/install/) 

```
curl -fsSL https://get.docker.com -o get-docker.sh | sudo sh
```   
- [安装 Docker Compose](https://yeasy.gitbooks.io/docker_practice/compose/install.html)

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## 准备运行配置
具体可参考：[https://github.com/hhyo/Archery/tree/master/src/docker-compose  ](https://github.com/hhyo/Archery/tree/master/src/docker-compose)  

docker-compose.yml文件内的services可按照本身的运行环境来调整，同时注意检查版本号是否正确，比如说外部已经装好了mysql、redis、inception，就可以将对应的services删除，但是需要注意修改settings.py文件的相关配置，具体可以参考[修改配置](https://archerydms.com/installation/manual/#_5)

## 启动
下载 [Releases](https://github.com/hhyo/archery/releases/)文件，解压后进入docker-compose文件夹

```bash
# 启动
docker-compose -f docker-compose.yml up -d

# 表结构初始化
docker exec -ti archery /bin/bash
cd /opt/archery
source /opt/venv4archery/bin/activate
python3 manage.py makemigrations sql  
python3 manage.py migrate 

# 数据初始化
python3 manage.py dbshell<sql/fixtures/auth_group.sql
python3 manage.py dbshell<src/init_sql/mysql_slow_query_review.sql

# 创建管理用户
python3 manage.py createsuperuser

# 重启
docker restart archery

# 日志查看和问题排查
docker logs archery -f --tail=50
```

## 访问
http://127.0.0.1:9123

## 启动后配置
在启动后 Archery 有一些配置(如Inception , 资源组, 权限组等)需要按需配置, 请详细阅读 [配置项说明](https://archerydms.com/configuration/) , 按照自己的需要进行配置
