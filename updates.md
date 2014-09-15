升级记录
=======

## 下一版本 2.6.14 待发布（敬请期待）  ##

预计发布时间：2014年9月18日

- disconf-client: 支持非注解方式（写在配置文件里）的配置文件统一化
- disconf-client fix bug: 静态配置文件无法动态更新的BUG
- disconf-client: ZK session expire time enlarge from 5 to 30 seconds
- disconf-web: 支持更便捷人性化的ZK查询
- disconf-web: 配置文件的输入支持 直接文本输入+上传配置文件方式
- disconf-web: 支持配置文件下载
- disconf-web: 支持显示配置所影响的机器源，并提供配置数据校验工具
- disconf-web: 全新Web主页
- disconf-client: 支持自定义过滤分布式配置

## 2.6.13 ## 

发布于：2014年9月4日 

- fix bug: 配置里解析Integer（或类似非String）数据时出错
- Zoo Preifix: client get this value from server, not from local config
- fix bug: disconf不是最高优先级启动，导致在本地没有配置文件时，PropertyPlaceholderConfigurer在Disconf启动前初始化，
location为空，因此它认为没有配置文件存在，出现Spring启动失败。
修改方法是，使用BeanDefinitionRegistryPostProcessor使Disconf最高优先级启动，这样后面执行PropertyPlaceholderConfigurer初始化
时就可以发现所有的配置文件。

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