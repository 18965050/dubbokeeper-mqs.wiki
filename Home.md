## 使用注意
1. 修改`pom.xml`文件中的注册中心, 数据库等配置信息
2. 如果在intellij中, 直接rebuild project, 或可通过`mvn clean package -DskipTest`来打包
3. 如果要采集业务应用的服务监控数据, 请在业务应用(服务提供方,消费方)中配置`dubbo.monitor.protocol=registry`
4. 注意如果业务应用采用redis作为注册中心, 则当进行上述(3)的配置后, 服务调用会抛出"Unsupported redis cluster:failsafe. The redis cluster only supported failover or replicate."异常. 
   这是Dubbo原生的一个bug, 对于RedisRegistry多次实例化产生的, 而配置`dubbo.monitor.protocol=registry`后, DubboMonitorFactory#createMonitor()方法中会给url添加"cluster=failsafe"参数, 
   导致再次实例化RedisRegistry对象校验不通过而抛出异常.此bug至今还未解决, 而我们的版本中已经修复了此问题. 

## 修改点
1. 提供内嵌Tomcat容器应用启动, 不再需要部署到外部web容器中
2. 提供接入dubbo-monitor后, 对采集并存储的监管数据进行定时清理功能
3. 优化服务路由配置, 支持路由参数force和enabled的配置(原来force固定为false, 表示当路由规则不匹配时失效; 原来enabled创建时为false, 需要手动启动路由规则)

## 源码分析

### 源码分析
![整理流程](attachment/img/whole-flow.png)

### `dubbo.monitor.protocol=registry`的作用
`dubbo.monitor.protocol=registry`配置目的是让DubboKeeper接入dubbo-monitor模块, 这样可以采集dubbo监控数据并进行统计处理. 流程分析如下:
![dubbo.monitor.protocol=registry流程分析](attachment/img/dubbo.monitor.protocol.workflow.png)
