

## 索引 ##

- [更新日志](https://github.com/knightliao/disconf/wiki/updates) 
- demos
     - [disconf-demos-java](https://github.com/knightliao/disconf-demos-java)
- 开放API：
    - 让开发者具有自定义定制web控制台界面的能力: [Tutorial12 web开放API](https://github.com/knightliao/disconf/wiki/Tutorial12-open-api-for-web)  
    - 让开发者具有自定义开发客户端的能力: [Tutorial12 web开放API-client](https://github.com/knightliao/disconf/wiki/Tutorial12-open-api-for-web-client)  
- Tutorials
    - [TutorialSummary 功能总体概述](https://github.com/knightliao/disconf/wiki/TutorialSummary)
    - java client tutorials:
        - [Tutorial 1 分布式的配置文件](https://github.com/knightliao/disconf/wiki/Tutorial1)
        - [Tutorial 2 分布式的配置文件高级篇: 配置更新的通知](https://github.com/knightliao/disconf/wiki/Tutorial2)
        - [Tutorial 3 分布式的配置项](https://github.com/knightliao/disconf/wiki/Tutorial3)
        - [Tutorial 4 分布式静态配置文件和静态配置项](https://github.com/knightliao/disconf/wiki/Tutorial4)
        - [Tutorial 5 非注解式(托管式)的分布式配置文件动态管理](https://github.com/knightliao/disconf/wiki/Tutorial5)
        - [Tutorial 7 可自定义的部分托管的分布式配置](https://github.com/knightliao/disconf/wiki/Tutorial7)
        - [Tutorial 8 基于XML的分布式配置文件管理](https://github.com/knightliao/disconf/wiki/Tutorial8)
        - [Tutorial 9 实现真正意义上的统一上线包](https://github.com/knightliao/disconf/wiki/Tutorial9)
        - [Tutorial 10 实现一个配置更新下载器agent](https://github.com/knightliao/disconf/wiki/Tutorial10)
        - [配置说明](https://github.com/knightliao/disconf/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
        - [Tutorial 11 配置文件下载地址讨论](https://github.com/knightliao/disconf/wiki/Tutorial11-config-download-path)
        - [Tutorial 13 增加统一的回调类 灵活处理更新配置通知, unify-notify模式](https://github.com/knightliao/disconf/wiki/Tutorial13-unify-notify)
        - [Tutorial 14 配置更新时的另种bean通知机制, bean setter模式](https://github.com/knightliao/disconf/wiki/Tutorial14-bean-setter-mode)
        - （随着以-jar方式启动的程序变得越来越流行）当使用以-jar方式启动的程序（非tomcat,web方式）时，例如springboot时，可以无缝对接（不会出现配置文件找不到的情况）: https://github.com/knightliao/disconf/wiki/2.6.33
        - 增加统一的类 来个性化编程式的获取任何配置数据, 目前只支持 .properties 文件 https://github.com/knightliao/disconf/wiki/2.6.34
    - disconf web tutorials:
        - [Tutorial 6 disconf-web 功能详解](https://github.com/knightliao/disconf/wiki/Tutorial6)
        - 其它开源的disconf-web：
            - https://github.com/comlkz/disconf-web
    - 其它
        - [异常考虑](https://github.com/knightliao/disconf/wiki/%E5%BC%82%E5%B8%B8%E8%80%83%E8%99%91)
        - [局限性和注意事项](https://github.com/knightliao/disconf/wiki/%E5%B1%80%E9%99%90%E6%80%A7%E5%92%8C%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)
        - [注意事项](https://github.com/knightliao/disconf/wiki/%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)
        - [Zookeeper异常考虑](https://github.com/knightliao/disconf/wiki/Zookeeper%E5%BC%82%E5%B8%B8%E8%80%83%E8%99%91)
- 详细设计
    - [disconf client详细设计文档](https://github.com/knightliao/disconf/wiki/disconf-client%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    - [disconf web详细设计文档](https://github.com/knightliao/disconf/wiki/disconf-web%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)
    - [细节讨论](https://github.com/knightliao/disconf/wiki/%E7%BB%86%E8%8A%82%E8%AE%A8%E8%AE%BA)
    - [局限性和注意事项](https://github.com/knightliao/disconf/wiki/%E5%B1%80%E9%99%90%E6%80%A7%E5%92%8C%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)
- 文章
    - [分布式配置管理平台Disconf](https://github.com/knightliao/disconf/wiki/%E5%88%86%E5%B8%83%E5%BC%8F%E9%85%8D%E7%BD%AE%E7%AE%A1%E7%90%86%E5%B9%B3%E5%8F%B0Disconf)

- 注意事项
    - 找不到 get/set方法，请使用 Lombok [https://github.com/knightliao/disconf/issues/38](https://github.com/knightliao/disconf/issues/38)

