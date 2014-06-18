Disconf-web详细设计文档
=======

本文档主要阐述了版本 Disconf-Web 的设计。

## 架构方案 ##

- **后端**
	- SpringMvc（3.1.2+)
	- JDBC-Template
	- Mysql
	- RestFul API
	- H2内存数据库测试方案/Junit/SpringTest
- **前端**
	- Jquery
	- Bootstrap
- **前后端接口**
	- Ajax
	- JSON
	- RestFul API

## 表结构设计 ##

配置数据是存储在Mysql里的。

	config      配置（配置文件或配置项）
	    id         		唯一的ID（没有啥意义，主键，自增长而已）
	    type     		配置文件/配置项
	    name			配置文件名/配置项KeY名
	    value			配置文件：文件的内容，配置项：配置值
	    app   			appid
	    version			版本
	    env				envid
	    create_time		生成时间
	    update_time     修改时间
	
	config_group 		配置组
	    id              唯一的ID（组ID，主键，自增长而已）
	    groupname       组名
	    desc            介绍
	
	config_group_relation 配置组与配置关系表
		id				唯一的ID（没有啥意义，主键，自增长而已）
	    group_id        组ID
	    config_id       配置ID

	app
	 	id				APPID（主键，自增长）
		name			APP名(一般是产品线+服务名)
	 	desc			介绍
	 	create_time		生成时间
	 	update_time		修改时间
	
	env  (rd/qa/local可以自定义，默认为 DEFAULT_ENV)
	  	id				环境ID（主键，自增长）
		name			环境名字
	  