升级记录
=======

## 下一版本 2.6.13 待发布（静请期待）  ##

- 对于不需要动态更新配置的配置文件：支持通过简单配置批量下载
- fix bug: 配置里解析Integer（或类似非String）数据时出错
- Zoo Preifix: client get this value from server, not from local config

## 2.6.11 & 2.6.12   ##

- 修复BUG: 当不使用Disconf时，close会有Null异常
- 打日志策略更新：原则上日志为Debug，出错为ERROR，需要注意为WARN
 
## 2.6.10 ##

- change log: 
    - 注入静态配置域时不再打印错误字段
    - 配置完成后打印配置仓库时打印方式pretty化 
- 修复BUG: 支持空配置文件类，如EmptyConf.java，可以使用它来实现简单的同步

## 2.6.9 ##

- FixBug：找不到 disconf_sys.properties 
- 增加功能：
	- 支持静态配置文件分布式
	- 支持配置配置项分布式

## 2.6.8  ##

- Init Version