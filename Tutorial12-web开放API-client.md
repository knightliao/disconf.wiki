Tutorial 12 disconf-web 为客户端 开放的 Http API
=======

## 前言

- 目标：让开发者具有自定义开发客户端的能力
- 目前已经支持 java

以下接口均不需要权限控制，Http-Rest 风格

### /api/config/item

- 描述：获取配置项
- url示例: /api/config/item?app=disconf_demo&env=rd&version=1_0_0_0&key=discountRate
- 请求类型: GET
- 参数

    |#|name   |desc   |是否必要|
    |---|-------|-------|----|
    |1|app  |app值 |是|
    |2|version |version值  |是|
    |3|env |env值  |是|
    |4|key |配置项的key  |是|
    
- 返回示例:

    {"status":1,"message":"","value":"0.5"}
    
- curl 示例

        ➜  disconf git:(dev) curl 'http://disconf.com/api/config/item?app=disconf_demo&env=rd&version=1_0_0_0&key=discountRate'
        {"status":1,"message":"","value":"0.5"}

    
### /api/config/file

- 描述：获取配置文件
- url示例: /api/config/file?app=disconf_demo&env=rd&version=1_0_0_0&key=autoconfig.properties
- 请求类型: GET
- 参数

    |#|name   |desc   |是否必要|
    |---|-------|-------|----|
    |1|app  |app值 |是|
    |2|version |version值  |是|
    |3|env |env值  |是|
    |4|key |配置文件的key  |是|
    
- 返回示例: 文件
- curl 示例

        ➜  disconf git:(dev) curl 'http://disconf.com/api/config/file?app=disconf_demo&env=rd&version=1_0_0_0&key=autoconfig.properties'
        auto=bbdxxjdccdcccdxdcdc
        xx%







