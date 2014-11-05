TutorialSummary 分布式配置系统功能概述
=======

## 托管配置 ##

通过简单的注解类方式 托管配置。托管后，本地不需要此配置文件，统一从配置中心服务获取。

当配置被更新后，**注解类的数据自动同步**。

    @Service
    @DisconfFile(filename = "redis.properties")
    public class JedisConfig

[https://github.com/knightliao/disconf/wiki/Tutorial1](https://github.com/knightliao/disconf/wiki/Tutorial1)

## 配置更新回调 ##

如果配置更新时，您需要的是 **不仅注解类自动同步，并且其它类也需要做些变化**，那么您需要一个回调来帮忙。

    @Service
    @Scope("singleton")
    @DisconfUpdateService(classes = { JedisConfig.class })
    public class SimpleRedisServiceUpdateCallback implements IDisconfUpdate 

[https://github.com/knightliao/disconf/wiki/Tutorial2](https://github.com/knightliao/disconf/wiki/Tutorial2)

## 支持配置项 ##

变量亦支持分布式配置哦

    @DisconfItem(key = key)
    public Double getMoneyInvest() {
        return moneyInvest;
    }

[https://github.com/knightliao/disconf/wiki/Tutorial3](https://github.com/knightliao/disconf/wiki/Tutorial3)

    
## 支持静态配置 ##

除了支持@Service类以外，我们还支持 静态配置

    @DisconfFile(filename = "static.properties")
    public class StaticConfig {
    
        private static int staticVar;
    
        @DisconfFileItem(name = "staticVar", associateField = "staticVar")
        public static int getStaticVar() {
            return staticVar;
        }
    }

[https://github.com/knightliao/disconf/wiki/Tutorial4](https://github.com/knightliao/disconf/wiki/Tutorial4)

## 支持非注解简单托管配置文件 ##

如果你的配置文件只是希望集中式管理+更新动态更新，**并不想注入到代码里**，可以选择此功能。

值得说的是，此种方式支持 .xml 格式配置文件。

    <!-- 托管的配置文件 disconf只负责推送 不会注入到代码里 -->
    <bean id="disconfMgrJustHostFileBean2"
        class="com.baidu.disconf.client.mybeans.DisconfMgrJustHostFileBean">
        <property name="justHostFiles">
            <list>
                <value>atomserverm_slave.properties</value>
                <value>testXml.xml</value>
            </list>
        </property>
    </bean>

[https://github.com/knightliao/disconf/wiki/Tutorial5](https://github.com/knightliao/disconf/wiki/Tutorial5)

## 过滤要进行托管的配置 ##

有时候你不想托管所有的配置文件，有1~2个配置文件你只想和本地的，可以：

    # 忽略哪些分布式配置，用逗号分隔
    ignore=jdbc-mysql.properties

[https://github.com/knightliao/disconf/wiki/Tutorial7](https://github.com/knightliao/disconf/wiki/Tutorial7)











