Disconf-client详细设计文档
=======

本文档主要阐述了版本 Disconf-Client 的设计。

## 程序运行流程图 ##

### 版本2.0的设计 ###

![](http://ww1.sinaimg.cn/bmiddle/60c9620fgw1ehirpv9hp6j20s20lgmzt.jpg)

[点击查看大图 ](http://ww1.sinaimg.cn/mw1024/60c9620fgw1ehirpv9hp6j20s20lgmzt.jpg)

**运行流程详细介绍：**

- **启动事件A**：A1-A5是按顺序的事件。
	- A1：扫描静态注解类数据，并注入到配置仓库里。
	- A2：根据仓库里的配置文件、配置项，去 disconf-web 平台里下载配置数据。
	- A3：将下载得到的配置数据值注入到仓库里。
	- A4：根据仓库里的配置文件、配置项，去ZK上监控结点。
	- A5：A1-A4均是处理静态类数据。A5是处理动态类数据，包括：实例化配置的回调函数类；将配置项的值注入到配置项实体里。
- **更新配置事件B**：B1-B6是按顺序的事件。
	- B1：管理员在 Disconf-web 平台上更新配置。
	- B2：Disconf-web 平台发送配置更新消息给ZK指定的结点。
	- B3：ZK通知 Disconf-cient 模块。
	- B4：与A2一样。唯一不同的是它只处理一个配置文件或者一个配置项，而事件A2则是处理所有配置文件和配置项。下同。
	- B5：与A3一样。
	- B6：基本与A4一样，区别是，这里还会将配置项的新值注入到配置项实体里。

### 完全版的设计 ###

![](http://ww3.sinaimg.cn/bmiddle/60c9620fgw1ehisahqqfrj20s20ml41l.jpg)

[点击查看大图 ](http://ww3.sinaimg.cn/mw1024/60c9620fgw1ehisahqqfrj20s20ml41l.jpg)

**运行流程详细介绍：**

与2.0版本的主要区别是支持了：主备分配功能/主备切换事件。

- **启动事件A**：A1-A7是按顺序的事件。
	- A1：从 disconf-web 平台 获取主备机数量。
	- A2：进行主备机竞争。
	- A3：扫描静态注解类数据，并注入到配置仓库里。
	- A4：根据仓库里的配置文件、配置项，去 disconf-web 平台里下载配置数据。
	- A5：将下载得到的配置数据值注入到仓库里。
	- A6：根据仓库里的配置文件、配置项，去ZK上监控结点。
	- A7：A1-A4均是处理静态类数据。A5是处理动态类数据，包括：实例化配置的回调函数类；将配置项的值注入到配置项实体里。
- **更新配置事件B**：B1-B6是按顺序的事件。
	- B1：管理员在 Disconf-web 平台上更新配置。
	- B2：Disconf-web 平台发送配置更新消息给ZK指定的结点。
	- B3：ZK通知 Disconf-cient 模块。
	- B4：与A4一样。
	- B5：与A5一样。
	- B6：基本与A4一样，唯一的区别是，这里还会将配置项的新值注入到配置项实体里。
- **主备机切换事件C**：C1-C7是按顺序的事件。
	- C1：发生主机挂机事件。
	- C2：ZK通知所有被影响到的备机。
	- C3：与A1一样。
	- C4：与A2一样。
	- C5：与A4一样。
	- C6：与A5一样。
	- C7：与A6一样。


## Disconf-client 的启动  ##

启动分成两步，由两个Bean来实现

    <bean id="disconfMgrBean" class="com.baidu.disconf2.client.DisconfMgrBean"
        destroy-method="destory">
        <property name="scanPackage" value="com.baidu.disconf2.demo" />
    </bean>
    <bean id="disconfMgrBean2" class="com.baidu.disconf2.client.DisconfMgrBeanSecond"
        init-method="init" destroy-method="destory">
    </bean>

第一步由Bean com.baidu.disconf2.client.DisconfMgrBean 来控制。第二步由 com.baidu.disconf2.client.DisconfMgrBeanSecond 控制。

### com.baidu.disconf2.client.DisconfMgrBean ###

此Bean实现了BeanFactoryPostProcessor和PriorityOrdered接口。它的Bean初始化Order是最高优先级的。

因此，当Spring扫描了所有的Bean信息后，在所有Bean初始化（init）之前，DisconfMgrBean的postProcessBeanFactory方法将被调用，在这里，Disconf-Client会进行第一次扫描。

扫描按顺序做了以下几个事情：

1. 初始化Disconf-client。
2. 初始化下载模块fetcher。
3. 初始化ZK Watch模块。
4. 扫描用户类，整合分布式配置注解相关的静态类信息至配置仓库里。
5. 使用下载模块fetcher从disconf-web平台上下载配置数据，配置文件下载到本地。
6. 配置文件和配置项的数据会注入到配置仓库里。
7. 使用watch模块为所有配置关联ZK上的结点。

### com.baidu.disconf2.client.DisconfMgrBeanSecond ###

DisconfMgrBean的扫描主要是静态数据的初始化，并未涉及到动态数据。DisconfMgrBeanSecond Bean则是将一些动态的数据写到仓库里。

本次扫描按顺序做了以下几个事情：

1. 将配置更新回调实例放到配置仓库里
2. 为配置项实例注入值。

## 分布式配置的实现  ##

下面将 分别详细阐述 分布式配置文件 和 分布式配置项 的实现方式。

由于目前版本只支持 Spring编程方式，因此，以下均只阐述Spring编程下的实现方式。

### 分布式配置文件的实现 ###

**定义分布式配置文件类**

对于配置文件，我们必须实现一个Java类来表示此 分布式配置文件。如：

	package com.baidu.disconf2.demo.config;
	
	import com.baidu.disconf2.client.common.annotations.DisconfFile;
	import com.baidu.disconf2.client.common.annotations.DisconfFileItem;
	
	/**
	 * Redis配置文件
	 * 
	 * @author liaoqiqi
	 * @version 2014-6-17
	 */
	@DisconfFile(filename = JedisConfig.filename)
	public class JedisConfig {
	
	    public static final String filename = "redis.properties";
	
	    // 代表连接地址
	    private String host;
	
	    // 代表连接port
	    private int port;
	
	    /**
	     * 地址, 分布式文件配置
	     * 
	     * @return
	     */
	    @DisconfFileItem
	    public String getHost() {
	        return host;
	    }
	
	    public void setHost(String host) {
	        this.host = host;
	    }
	
	    /**
	     * 端口, 分布式文件配置
	     * 
	     * @return
	     */
	    @DisconfFileItem
	    public int getPort() {
	        return port;
	    }
	
	    public void setPort(int port) {
	        this.port = port;
	    }
	}

对于此Java类，它必须是Spring托管的。通常情况下，会在applicationContext.xml文件里将配置文件里的值注入到此配置类里：

	<bean id="jedisConfig" class="com.baidu.disconf2.demo.config.JedisConfig">
	    <property name="host" value="${host}" />
	    <property name="port" value="${port}" />
	</bean>

此配置类必须标注为 @DisconfFile，标识它是一个分布式配置文件。且必须指定文件名。

此配置类含有两个配置项，分别是host和port。这两个变量必须有 get/is 方法。且get/is方法名必须是符合JavaBean规范的。

get/is方法规范是：

如果是boolean变量，则前缀是is; 非boolean变量则前缀是get 

我们通过在这两个变量的 get/is 方法上添加 @DisconfFileItem 注解来标注它是分布式配置文件里的配置项。

**Disconf-client优先启动，并从平台上下载配置文件：**

应用程序启动时，当Spring容器扫描了所有Java Bean却还未初始化这些Bean时，disconf-client 模块会优先开始初始化（最高优先级）。它会将 配置文件名、配置项名记录在配置仓库里，然后就会去 disconf-web 平台下载配置文件至classpath目录下。并且，还会到ZK上生成相应的结点。

接着Spring开始初始化用户定义的SpringBean。由于配置文件已经被正确下载至Classpath路径下，因此，JavaBean的配置文件使用的是分布式配置文件，而非本地的配置文件。

**待SpringBean初始化后，Disconf-client会获取配置更新回调类实例：**

此时，Spring上的所有Bean均已被init。Disconf-client模块会再次运行，这时它会去获取用户撰写的配置更新回调函数类实例。

一个配置更新回调函数通常是这样撰写的：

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

此类必须实现接口IDisconfUpdate，它可以不必是Java托管的。如果是SpringBean，则disconf-client会从Spring容器里获取此Bean。如果它不是SpringBean，disconf-client就会new一个实例出来。

使用SpringBean来定义此类的好处是，我们可以使用@Autowired来使用其它SpringBean。比较方便些。

disconf-client根据注解@DisconfUpdateService 以配置文件为Key，将回调函数实例列表放在此Key的Map里。当配置文件更新时，这些回调函数实例就会被按顺序执行。

**配置文件更新时，分布式配置文件会重新被下载：**

当配置文件更新时，disconf-client便会重新从 disconf-web 平台下载配置文件，并重新将值放在配置仓库里。并按顺序进行调用回调函数类的 reload() 方法。

**如何使用分布式配置文件类：**

在上面我们说到，配置文件类中的配置项必须有 get/is 方法，并且必须有@DisconfFileItem注解。

在 get/is 上面添加注解的原因就是为了做切面。

disconf-cient使用Spring AOP拦截 系统里所有含有@DisconfFileItem注解的 get/is 方法，把所有此类请求都定向到用户程序的配置仓库中去获取。

通过这种方式，我们可以实现统一的、集中式的在配置仓库里去获取配置文件数据。这是一种简洁的实现方式。

### 分布式配置项的实现 ###

配置项相对于配置文件，比较灵活。我们可以在任何SpringBean里添加配置项。

如以下是在一个配置文件类里添加配置项：

	package com.baidu.disconf2.demo.config;
	
	import com.baidu.disconf2.client.common.annotations.DisconfFile;
	import com.baidu.disconf2.client.common.annotations.DisconfFileItem;
	import com.baidu.disconf2.client.common.annotations.DisconfItem;
	
	/**
	 * 金融系数文件
	 * 
	 **/
	@DisconfFile(filename = Coefficients.filename)
	public class Coefficients {
	
	    public static final String filename = "coefficients.properties";
	    public static final String key = "discountRate";
	
	    private Double discount = 1.0d;
	
	    private double baiFaCoe;
	
	    private double yuErBaoCoe;
	
	    /**
	     * 阿里余额宝的系数, 分布式文件配置
	     * 
	     * @return
	     */
	    @DisconfFileItem
	    public double getBaiFaCoe() {
	        return baiFaCoe;
	    }
	
	    public void setBaiFaCoe(double baiFaCoe) {
	        this.baiFaCoe = baiFaCoe;
	    }
	
	    /**
	     * 百度百发的系数, 分布式文件配置
	     * 
	     * @return
	     */
	    @DisconfFileItem
	    public double getYuErBaoCoe() {
	        return yuErBaoCoe;
	    }
	
	    public void setYuErBaoCoe(double yuErBaoCoe) {
	        this.yuErBaoCoe = yuErBaoCoe;
	    }
	
	    /**
	     * 折扣率，分布式配置
	     * 
	     * @return
	     */
	    @DisconfItem(key = key)
	    public Double getDiscount() {
	        return discount;
	    }
	
	    public void setDiscount(Double discount) {
	        this.discount = discount;
	    }
	}

或者，我们也可以在一个Service类里添加配置项：

	package com.baidu.disconf2.demo.service;
	
	import org.slf4j.Logger;
	import org.slf4j.LoggerFactory;
	import org.springframework.beans.factory.annotation.Autowired;
	import org.springframework.stereotype.Service;
	
	import com.baidu.disconf2.client.common.annotations.DisconfItem;
	import com.baidu.disconf2.demo.config.Coefficients;
	
	/**
	 * 金融宝服务，计算一天赚多少钱
	 * 
	 * @author liaoqiqi
	 * @version 2014-5-16
	 */
	@Service
	public class BaoBaoService {
	
	    protected static final Logger LOGGER = LoggerFactory
	            .getLogger(BaoBaoService.class);
	
	    public static final String key = "moneyInvest";
	
	    private Double moneyInvest = 1000d;
	
	    @Autowired
	    private Coefficients coefficients;
	
	    /**
	     * 计算百发一天赚多少钱
	     * 
	     * @return
	     */
	    public double calcBaiFa() {
	        return coefficients.getBaiFaCoe() * coefficients.getDiscount()
	                * getMoneyInvest();
	    }
	
	    /**
	     * k 计算余额宝一天赚多少钱
	     * 
	     * @return
	     */
	    public double calcYuErBao() {
	        return coefficients.getYuErBaoCoe() * coefficients.getDiscount()
	                * getMoneyInvest();
	    }
	
	    /**
	     * 投资的钱，分布式配置 <br/>
	     * <br/>
	     * 这里切面无法生效，因为SpringAOP不支持。<br/>
	     * 但是这里还是正确的，因为我们会将值注入到Bean的值里.
	     * 
	     * @return
	     */
	    @DisconfItem(key = key)
	    public Double getMoneyInvest() {
	        return moneyInvest;
	    }
	
	    public void setMoneyInvest(Double moneyInvest) {
	        this.moneyInvest = moneyInvest;
	    }
	
	}

采用哪种方式，由用户选择。

值得注意的是，在第二种实现中，它的方法calcBaiFa() 时调用了 getMoneyInvest() 方法。 getMoneyInvest() 是配置项的get方法，它添加了@DisconfItem注解，表明它是一个配置项，并且会被切面拦截，moneyInvest的值会在配置仓库里获取。但是，可惜的是，SpringAOP是无法拦截"Call myself"方法的。也就是说getMoneyInvest()是无法被切面拦截到的。

为了解决此问题，disconf-client 在对配置项注入时 与 配置文件的注入 略有不同。

配置文件中配置项的值，我们只能从配置仓库里获取。如果SpringAOP没有拦截到，则分布式配置失效了。

而配置项，在实现中，我们不仅将它的值 注入到配置仓库中，而且还注入到配置项所在类的实例里。因此，在上面第二种实现中，虽然 getMoneyInvest()  方法无法被拦截，但是它返回的还是正确的分布式值的。

总结一下，为什么 配置文件 和 配置项 的注入方式不同：

- 配置文件通常有配置文件类，根据用户的编程习惯，它的get方法基本上不会有 “Call myself"的情况。因此，没有必要将值注入到配置文件类里。
- 因为配置文件的读取存在“非一致性读”问题，因此配置文件的读取必须统一集中式的读取，不能分散的读取。因此，配置文件不建议将值注入到配置文件类里，因为这样会导致分散读。
- 因为配置项总是单一的，因此它没有“非一致读”问题。因此将值注入到配置项里也是有理由的。
- 根据用户的编程习惯，配置项的读取极有可能因为“Call myself"问题。因此，将值注入到配置项实例里是必须要完成的一件事。

### 非Spring编程的实现 ###

在非Spring方式下，无法使用AOP切面编程，因此无法统一的拦截配置数据请求。

在这种情况下，用户配置类的实现有两种方式：

1. 配置类的域是static。用户直接访问这些域便可以获取得到配置类数据。
2. 配置类使用单例。用户通过单例访问配置获取配置类数据。

注意：此两种方式均无法自动避免“配置读取不一致问题”。

当事件发生时，用户程序处理配置的方式是：

1. 配置文件更新时，用户程序会去下载配置文件存储到本地，并存储到配置仓库。对于static变量，会注入到配置类中。
对于使用单例实现方式，用户必须在回调函数中进行用户配置类的更新。
2. 配置项更新时，用户程序会去获取配置项数据，并存储到配置中心数据库。对于static变量，会注入到配置类中。
对于使用单例实现方式，用户必须在回调函数中进行用户配置类的更新。

## Zookeeper的目录存储结构 ##

	|----disconf  
	        |----app1_version1_env1        
					|----file
							|----confA.properties	
					|----item
							|----keyA
	        |----app2_version2_env2
					|----file
							|----conf2.properties	
					|----item
							|----key2

## 系统配置 ##

<table border="0" cellspacing="0" cellpadding="0">
  <tr>
   <th width="100px">配置项</th>
   <th width="150px">说明</th>
   <th width="30px">是否必填</th>
   <th width="50px">默认值</th>
  </tr>
  <tr>
    <td width="100px">conf_server_store_action</td>
    <td width="150px">仓库 URL</td>
    <td width="30px">是</td>
    <td width="50px">/api/config</td>
  </tr>
  <tr>
    <td width="100px">conf_server_zoo_action</td>
    <td width="150px">zoo URL</td>
    <td width="30px">是</td>
    <td width="50px">/api/zoo</td>
  </tr>
  <tr>
    <td width="100px">conf_server_master_num_action</td>
    <td width="150px">获取远程主机个数的URL</td>
    <td width="30px">是</td>
    <td width="50px">/api/getmasterinfo</td>
  </tr>
  <tr>
    <td width="100px">conf_server_url_retry_times</td>
    <td width="150px">获取远程配置 重试次数，默认是3次</td>
    <td width="30px">否</td>
    <td width="50px">3</td>
  </tr>
  <tr>
    <td width="100px">conf_server_url_retry_sleep_seconds</td>
    <td width="150px">获取远程配置 重试时休眠时间，默认是2秒 </td>
    <td width="30px">否</td>
    <td width="50px">2</td>
  </tr>
  <tr>
    <td width="100px">zookeeper_url_prefix</td>
    <td width="150px">zookeeper的前缀路径名  </td>
    <td width="30px">是</td>
    <td width="50px">/disconfserver2</td>
  </tr>
  <tr>
    <td width="100px">enable_local_download_dir_in_class_path</td>
    <td width="150px">下载的文件会被迁移到classpath根路径下，强烈建议将此选项置为 true(默认是true)  </td>
    <td width="30px">否</td>
    <td width="50px">true</td>
  </tr>
  <tr>
    <td width="100px">local_dowload_dir</td>
    <td width="150px">下载文件夹, 远程文件下载后会放在这里</td>
    <td width="30px">是</td>
    <td width="50px">./disconf/download</td>
  </tr>
</table>

        	  	