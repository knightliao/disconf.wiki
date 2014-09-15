Tutorial 5 非注解式的分布式配置文件动态管理
=======

在 [Tutorial 1](https://github.com/knightliao/disconf/wiki/Tutorial1) 里, 我们实现了一个简单的Redis服务程序，它使用分布式配置进行管理，此Reids的配置文件存储在分布式服务器 disconf-web 上。它使用的是注解式的配置管理。

Disconf亦支持非注解式的分布式配置管理，方法就是在定义 com.baidu.disconf.client.DisconfMgrBean 时，添加fileList属性：

    <bean id="disconfMgrBean" class="com.baidu.disconf.client.DisconfMgrBean"
        destroy-method="destory">
        <property name="scanPackage" value="com.baidu.disconf.demo" />
        <property name="fileList">
            <list>
                <value>atomserverl.properties</value>
            </list>
        </property>
    </bean>

该配置文件列表将被Disconf全部托管。实例启动时，这些配置文件将被下载，当配置更改时，实例亦能感知到，并重新下载这些配置。