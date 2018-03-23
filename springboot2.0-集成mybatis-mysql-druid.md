1. maven
``` xml
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
</dependency>
<dependency>
	<groupId>org.mybatis.spring.boot</groupId>
	<artifactId>mybatis-spring-boot-starter</artifactId>
</dependency>
<dependency>
	<groupId>com.alibaba</groupId>
	<artifactId>druid-spring-boot-starter</artifactId>
</dependency>
```

2. application.yml
```
spring:
  datasource:
    druid:
      # 数据库连接信息
      url: jdbc:mysql://127.0.0.1:3306/xmicroservice?zeroDateTimeBehavior=convertToNull&useSSL=false
      username: root
      password: rootroot
      driver-class-name: com.mysql.jdbc.Driver
      # 线程池初始化大小, 最小, 最大 , 获取连接等待超时的时间，单位毫秒
      initial-size: 4
      min-idle: 2
      max-active: 8
      max-wait: 60000
      # 用来检测连接是否有效的sql，如果validationQuery为null，testOnBorrow、testOnReturn、testWhileIdle都不会起作用
      # 申请连接时执行validationQuery检测连接是否有效，做了这个配置会降低性能
      # 归还连接时执行validationQuery检测连接是否有效，做了这个配置会降低性能
      # 申请连接的时候检测，如果空闲时间大于timeBetweenEvictionRunsMillis，执行validationQuery检测连接是否有效
      validation-query: SELECT 1 FROM DUAL
      test-on-borrow: false
      test-on-return: false
      test-while-idle: true
      # 如果连接空闲时间大于等于minEvictableIdleTimeMillis则关闭物理连接,单位毫秒;连接保持空闲而不被驱逐的最小时间
      min-evictable-idle-time-millis: 300000
      time-between-eviction-runs-millis: 60000
      # 配置监控统计拦截的filters，去掉后监控界面sql无法统计，wall用于防火墙
      filters: stat,wall,slf4j
         
# 指定mybatis-config.xml 和   所有的*Mapper.xml 路径地址，注意不能写成com/xms/usercenter/mapper/*.xml，免得和该路径下的其他xml文件混淆
mybatis:
  config-location: classpath:mybatis-config.xml 
  mapper-locations:
  - classpath:com/xms/usercenter/mapper/**Mapper.xml
```

3. mybatis-config.xml
/usercenter/src/main/resources/mybatis-config.xml
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">

<configuration>

	<settings>
		<setting name="callSettersOnNulls" value="true" />
		<setting name="cacheEnabled" value="true" />
		<setting name="lazyLoadingEnabled" value="true" />
		<setting name="aggressiveLazyLoading" value="true" />
		<setting name="multipleResultSetsEnabled" value="true" />
		<setting name="useColumnLabel" value="true" />
		<setting name="useGeneratedKeys" value="false" />
		<setting name="autoMappingBehavior" value="PARTIAL" />
		<setting name="defaultExecutorType" value="SIMPLE" />
		<setting name="mapUnderscoreToCamelCase" value="true" />
		<setting name="localCacheScope" value="SESSION" />
		<setting name="jdbcTypeForNull" value="NULL" />
	</settings>

	<typeAliases>
		<typeAlias alias="Integer" type="java.lang.Integer" />
		<typeAlias alias="Long" type="java.lang.Long" />
		<typeAlias alias="String" type="java.lang.String"/>
		<typeAlias alias="HashMap" type="java.util.HashMap" />
		<typeAlias alias="LinkedHashMap" type="java.util.LinkedHashMap" />
		<typeAlias alias="ArrayList" type="java.util.ArrayList" />
		<typeAlias alias="LinkedList" type="java.util.LinkedList" />

		<typeAlias alias="User" type="com.xms.usercenter.domain.User" />
	</typeAliases>
	
	<!--  已经在application.yml中指定mapper-locations了，这里再指定就会报如下错误 -->
	<!--  Mapped Statements collection already contains value for com.xms.usercenter.mapper.UserMapper.selectUserById -->
	<!-- <mappers>
		<package name="com.xms.usercenter.mapper"/>
	</mappers> -->

</configuration>
```