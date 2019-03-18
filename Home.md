<div align="center">

# <a href="http://139.199.0.191/" target="_blank" rel="noopener noreferrer">Archery</a> 

[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/dba-archery/community)
[![Build Status](https://travis-ci.org/hhyo/archery.svg?branch=master)](https://travis-ci.org/hhyo/archery)
[![Release](https://img.shields.io/github/release/hhyo/archery.svg)](https://github.com/hhyo/archery/releases/)
[![codecov](https://codecov.io/gh/hhyo/archery/branch/master/graph/badge.svg)](https://codecov.io/gh/hhyo/archery)
[![version](https://img.shields.io/badge/python-3.6.5-blue.svg)](https://www.python.org/downloads/release/python-365/)
[![version](https://img.shields.io/badge/django-2.0-brightgreen.svg)](https://docs.djangoproject.com/zh-hans/2.0/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](http://github.com/hhyo/archery/blob/master/LICENSE)

[文档](https://github.com/hhyo/archery/wiki) | [FAQ](https://github.com/hhyo/archery/wiki/FAQ) | [Releases](https://github.com/hhyo/archery/releases/)

</div>


介绍
============
archery的定位是SQL审核查询平台，同时附加部分简易的日常DB运维功能，不涉及主机、备份管理等

快速开始
===============
### 部署
- [Docker部署（推荐）](https://github.com/hhyo/archery/wiki/部署#docker部署)
- [手动部署](https://github.com/hhyo/archery/wiki/部署#手动部署)

### 修改配置项
- [配置项说明](配置项说明)

### 基础设置
##### 添加实例
实例类型分为主库/从库，支持的数据库类型为MySQL/MsSQL(仅支持查询)，主库用于SQL上线审核执行，从库用于SQL查询。
![-w1336](images/15529192079184.jpg)
##### 添加资源组
资源组是一堆资源对象的集合，与用户关联后用来隔离资源访问权限，详细说明：[资源组](https://github.com/hhyo/archery/wiki/使用说明#资源组)

![-w1340](images/15529189518269.jpg)
![-w1312](images/15529190652776.jpg)
##### 资源组关联用户/实例
用户必须关联资源组才能访问资源组内的实例资源
![-w1340](images/15529191190913.jpg)
![-w1334](images/15529191438684.jpg)
##### 添加权限组
权限组是一堆权限的集合，类似于角色的概念，工作流的审批配置就是配置的权限组。详细说明：[权限组](https://github.com/hhyo/archery/wiki/使用说明#权限组)
![-w1343](images/15529197314816.jpg)
- 权限组可以按照角色来创建，比如DBA、工程师、主程，可自由分配提交、审核、执行、会话管理等权限。
- 仅[sql|permission]开头的权限是控制业务操作的权限，其他都是控制Django管理后台的权限

![-w1332](images/15529197679761.jpg)
##### 用户关联权限组/权限
用户所拥有的权限=用户所在权限组的权限+给用户单独分配的权限
![-w1173](images/15529204329135.jpg)

##### 设置工单上线和查询的审批流程
项目提供简单的多级审批流配置，审批流程和资源组以及审批类型相关，不同资源组和审批类型可以配置不同的审批流程，审批流程配置的是权限组，可避免审批人单点的问题，详细说明：[工作流](https://github.com/hhyo/archery/wiki/使用说明#工作流)
![-w1335](images/15529205213863.jpg)
##### 设置默认资源组和默认权限组
可配置部分基础权限和实例，设置默认资源组和默认权限组，新用户第一次登录时会自动关联，可避免用户登录后出现403（未授权）

贡献代码
===============
开发计划：https://github.com/hhyo/archery/projects   
如果你有兴趣一起维护此项目，可查看上面的开发计划，并且在对应issues中留言，当然也可以提交不在计划列表中功能，我们将为你提供有限的、必要的支持（开发环境搭建、 PyCharm Open Source License）等，期待你的加入
问题反馈
===============
[Issues](https://github.com/hhyo/archery/issues)是本项目所推崇的沟通渠道，如果在使用过程中遇到问题，请先查阅文档，如果仍无法解决，请查看相关日志，保存截图信息，给我们提交[Issues](https://github.com/hhyo/archery/issues)，请按照模板提供相关信息，否则可能会被直接关闭，感谢支持