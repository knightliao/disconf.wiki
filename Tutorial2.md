Tutorial 2 分布式的配置文件高级篇: 配置更新的通知
=======

在 [Tutorial 1](https://github.com/knightliao/disconf/wiki/Tutorial1) 里, 我们实现了一个简单的Redis服务程序，此Reids的配置文件存储在分布式服务器 disconf-web 上。

也许有一天，我们需要更新Redis的Host和Port配置数据。这种情况下，你有三种选择：

1. 不使用Disconf。更改线上机器的配置文件 redis.properties，重启服务就可以了。
2. 使用Disconf, 采用 [Tutorial 1](https://github.com/knightliao/disconf/wiki/Tutorial1) 的方案，更改 分布式服务器 disconf-web 上的 redis.properties 文件。 然后重启服务就可以了。和第一种方法的区别在于，不需要更改线上机器的配置文件。
3. 使用Disconf，采用本Tutorial方案，更改 分布式服务器 disconf-web 上的 redis.properties 文件。然后就好了。

本教程就是阐述如何通过简单的配置和极简代码实现第三步的功能。

## 准备工作 ##

完成  [Tutorial 1](https://github.com/knightliao/disconf/wiki/Tutorial1)  上的步骤。

## 第一步：修改 一个简单的Redis服务程序类 ##

在这里，我们这个类添加了一个方法，重新生成了一个Jedis对象，代码如下：

    /**
     * 更改Jedis
     */
    public void changeJedis() {

        LOGGER.info("start to change jedis hosts to: " + jedisConfig.getHost()
                + " : " + jedisConfig.getPort());

        jedis = JedisUtil.createJedis(jedisConfig.getHost(),
                jedisConfig.getPort());

        LOGGER.info("change ok.");
    }

之所以添加这个函数的原因是：在配置更新时，此函数要被调用，从而更改Jedis实例。

整个类的完整代码如下：

	package com.baidu.disconf2.demo.service;

	import org.slf4j.Logger;
	import org.slf4j.LoggerFactory;
	import org.springframework.beans.factory.DisposableBean;
	import org.springframework.beans.factory.InitializingBean;
	import org.springframework.beans.factory.annotation.Autowired;
	import org.springframework.stereotype.Service;
	
	import redis.clients.jedis.Jedis;
	
	import com.baidu.disconf2.demo.config.JedisConfig;
	import com.baidu.disconf2.demo.utils.JedisUtil;
	
	
	/**
	 * 一个简单的Redis服务
	 * 
	 * @author liaoqiqi
	 * @version 2014-6-17
	 */
	@Service
	public class SimpleRedisService implements InitializingBean, DisposableBean {
	
	    protected static final Logger LOGGER = LoggerFactory
	            .getLogger(SimpleRedisService.class);
	
	    // 代表
	    private Jedis jedis = null;
	
	    @Autowired
	    private JedisConfig jedisConfig;
	
	    /**
	     * 关闭
	     */
	    @Override
	    public void destroy() throws Exception {
	
	        if (jedis != null) {
	            jedis.disconnect();
	        }
	    }
	
	    /**
	     * 进行连接
	     */
	    @Override
	    public void afterPropertiesSet() throws Exception {
	
	        jedis = JedisUtil.createJedis(jedisConfig.getHost(),
	                jedisConfig.getPort());
	    }
	
	    /**
	     * 获取一个值
	     * 
	     * @param key
	     * @return
	     */
	    public String getKey(String key) {
	        if (jedis != null) {
	            return jedis.get(key);
	        }
	
	        return null;
	    }
	
	    /**
	     * 更改Jedis
	     */
	    public void changeJedis() {
	
	        LOGGER.info("start to change jedis hosts to: " + jedisConfig.getHost()
	                + " : " + jedisConfig.getPort());
	
	        jedis = JedisUtil.createJedis(jedisConfig.getHost(),
	                jedisConfig.getPort());
	
	        LOGGER.info("change ok.");
	    }
	
	    public Jedis getJedis() {
	        return jedis;
	    }
	
	    public void setJedis(Jedis jedis) {
	        this.jedis = jedis;
	    }
	}

## 第二步： 撰写配置更新回调类 ##

当配置更新时，应用程序要得到通知。因此我们要写一个回调类来响应此“通知”。完整的类如下：

	package com.baidu.disconf2.demo.service;

	import org.slf4j.Logger;
	import org.slf4j.LoggerFactory;
	import org.springframework.beans.factory.annotation.Autowired;
	import org.springframework.stereotype.Service;
	
	import com.baidu.disconf2.client.common.annotations.DisconfUpdateService;
	import com.baidu.disconf2.client.common.inter.IDisconfUpdate;
	import com.baidu.disconf2.demo.config.JedisConfig;
	
	/**
	 * 更新Redis配置时的回调函数
	 * 
	 * @author liaoqiqi
	 * @version 2014-6-17
	 */
	@Service
	@DisconfUpdateService(keys = { JedisConfig.filename })
	public class SimpleRedisServiceUpdateCallback implements IDisconfUpdate {
	
	    protected static final Logger LOGGER = LoggerFactory
	            .getLogger(SimpleRedisServiceUpdateCallback.class);
	
	    @Autowired
	    private SimpleRedisService simpleRedisService;
	
	    /**
	     * 
	     */
	    public void reload() throws Exception {
	
	        simpleRedisService.changeJedis();
	    }
	
	}

**具体步骤是：**

1. 撰写此类，实现 IDisconfUpdate 接口。此类必须是JavaBean，Spring托管的，且 "scope" 都必须是singleton的。
2. 添加 @DisconfUpdateService 注解，keys 值加上 JedisConfig.filename ，表示当 JedisConfig.filename 配置文件更新时，此回调类将会被调用。
3. 在函数 reload() 里调用 SimpleRedisService 的 changeJedis() 方法

## 完结 ##

至此，支持配置更新的 分布式配置文件 的撰写就已经写完了。

当用户在 disconf-web 上更新配置时，你的Redis就会指向新的地址。

系统启动时的日志与 Tutorial1 的LOG相同，下面是部分日志：

	2014-06-18 17:17:07,260 [main] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - ==============	start to process disconf file: redis.properties	=============================
	2014-06-18 17:17:07,261 [main] INFO  com.baidu.disconf2.client.fetcher.inner.restful.file.FetchConfFile
	                - start to download. From: http://127.0.0.1:8089/api/config/file?app=disconf_demo&env=rd&type=0&key=redis.properties&version=1_0_0_0 , TO: D:\10_software\github\disconf\demo\disconf-demo\.\disconf\download\tmp\redis.properties
	2014-06-18 17:17:07,271 [main] INFO  com.baidu.disconf2.client.fetcher.inner.restful.file.FetchConfFile
	                - download success!  D:\10_software\github\disconf\demo\disconf-demo\.\disconf\download\tmp\redis.properties
	2014-06-18 17:17:07,276 [main] INFO  com.baidu.disconf2.client.fetcher.inner.restful.RestfulMgr
	                - Move to: D:\10_software\github\disconf\demo\disconf-demo\target\classes\redis.properties
	2014-06-18 17:17:07,278 [main] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - redis.port=8309
	2014-06-18 17:17:07,278 [main] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - redis.host=10.48.57.42
	2014-06-18 17:17:07,418 [main] INFO  com.baidu.disconf2.client.watch.inner.NodeWatcher
	                - monitor path: (/disconf/disconf_demo_1_0_0_0_rd/file/redis.properties,redis.properties,FILE) has been added!

这里显示，配置数据是：

	redis.host=10.48.57.42
	redis.port=8309

当发生配置更新时，LOG如下：

	2014-06-18 17:25:33,334 [main-EventThread] INFO  com.baidu.disconf2.client.watch.inner.NodeWatcher
	                - ============GOT UPDATE EVENT: (/disconf/disconf_demo_1_0_0_0_rd/file/redis.properties,redis.properties,FILE)======================
	2014-06-18 17:25:33,337 [main-EventThread] INFO  com.baidu.disconf2.client.fetcher.inner.restful.file.FetchConfFile
	                - start to download. From: http://127.0.0.1:8089/api/config/file?app=disconf_demo&env=rd&type=0&key=redis.properties&version=1_0_0_0 , TO: D:\10_software\github\disconf\demo\disconf-demo\.\disconf\download\tmp\redis.properties
	2014-06-18 17:25:33,373 [main-EventThread] INFO  com.baidu.disconf2.client.fetcher.inner.restful.file.FetchConfFile
	                - download success!  D:\10_software\github\disconf\demo\disconf-demo\.\disconf\download\tmp\redis.properties
	2014-06-18 17:25:33,377 [main-EventThread] INFO  com.baidu.disconf2.client.fetcher.inner.restful.RestfulMgr
	                - Move to: D:\10_software\github\disconf\demo\disconf-demo\target\classes\redis.properties
	2014-06-18 17:25:33,379 [main-EventThread] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - redis.port=8310
	2014-06-18 17:25:33,379 [main-EventThread] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - redis.host=10.48.57.42
	2014-06-18 17:25:33,520 [main-EventThread] INFO  com.baidu.disconf2.client.watch.inner.NodeWatcher
	                - monitor path: (/disconf/disconf_demo_1_0_0_0_rd/file/redis.properties,redis.properties,FILE) has been added!
	2014-06-18 17:25:33,520 [main-EventThread] INFO  com.baidu.disconf2.client.core.DisconfCoreMgr
	                - start to call class com.baidu.disconf2.demo.service.SimpleRedisServiceUpdateCallback
	2014-06-18 17:25:33,521 [main-EventThread] INFO  com.baidu.disconf2.client.store.aspect.DisconfAspectJ
	                - using disconf store value: (host , 10.48.57.42)
	2014-06-18 17:25:33,521 [main-EventThread] INFO  com.baidu.disconf2.client.store.aspect.DisconfAspectJ
	                - using disconf store value: (port , 8310)
	2014-06-18 17:25:33,521 [main-EventThread] INFO  com.baidu.disconf2.demo.service.SimpleRedisService
	                - start to change jedis hosts to: 10.48.57.42 : 8310
	2014-06-18 17:25:33,522 [main-EventThread] INFO  com.baidu.disconf2.client.store.aspect.DisconfAspectJ
	                - using disconf store value: (host , 10.48.57.42)
	2014-06-18 17:25:33,522 [main-EventThread] INFO  com.baidu.disconf2.client.store.aspect.DisconfAspectJ
	                - using disconf store value: (port , 8310)
	2014-06-18 17:25:33,522 [main-EventThread] INFO  com.baidu.disconf2.demo.service.SimpleRedisService
	                - change ok.

可以看到，配置已经更新成

	redis.host=10.48.57.42
	redis.port=8310

并且，SimpleRedisService中的jedis实体也被重新生成，指向了新的地址。