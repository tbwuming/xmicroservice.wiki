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
                <!-- 使用在Mapper.xml文件中的别名 -->
		<typeAlias alias="User" type="com.xms.usercenter.domain.User" />
	</typeAliases>
	
	<!--  已经在application.yml中指定mapper-locations了，这里再指定就会报如下错误 -->
	<!--  Mapped Statements collection already contains value for com.xms.usercenter.mapper.UserMapper.selectUserById -->
	<!-- <mappers>
		<package name="com.xms.usercenter.mapper"/>
	</mappers> -->

</configuration>
```

4. Mapper.xml
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.xms.usercenter.mapper.UserMapper">

	<select id="selectUserById" parameterType="Long" resultType="User">
		select * from user where
		id = #{id}
	</select>

	<select id="selectUserByName" parameterType="String" resultType="User">
		select * from user
		where name = #{name}
	</select>

	<insert id="insertUser" parameterType="User" useGeneratedKeys="true"
		keyProperty="id">
		insert into User (name, age, address, features, gmt_create, gmt_modified)
		values
		(#{name}, #{age}, #{address}, #{features}, now(), now())
	</insert>

	<update id="updateUser">
		update User set
			gmt_modified = #{gmtModified}
			<if test="name != null">,name = #{name}</if>
			<if test="age != null">,age = #{age}</if>
			<if test="address != null">,address = #{address}</if>
			<if test="features != null">,features = #{features}</if>
		where id = #{id}
	</update>
</mapper>
```

5. 启动类
``` java
package com.xms.usercenter;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@MapperScan("com.xms.usercenter.mapper")
public class UserCenterApplication {

	public static void main(String[] args) {
		SpringApplication.run(UserCenterApplication.class, args);
	}
}

```

6. 测试类
``` java
package com.xms.usercenter.service;

import java.util.List;

import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

import com.xms.usercenter.domain.User;

@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT) 
public class UserServiceTest {
	
	@Autowired
	private UserService userService;

	@Before
	public void setUp() throws Exception {
	}

	@Test
	public void test_getUserById() {
		User user = userService.getUserById(1L);
		Assert.assertTrue(user != null && user.getId() == 1L);
	}
	
	@Test
	public void test_getUserByName() {
		List<User> userList = userService.getUserByName("jimmy");
		for (User user : userList) {
			Assert.assertTrue(user != null && "jimmy".equals(user.getName()));
		}
	}
	
	@Test
	public void test_addUser() {
		User user = new User();
		user.setName("xxoo");
		user.setAge(16);
		user.setAddress("马连洼北路");
		user.addFeature("school", "1");
		
		int ret = userService.addUser(user);
		Assert.assertTrue(ret == 1);
	}
	
	@Test
	public void test_updateUser() {
		List<User> userList = userService.getUserByName("xxoo");
		for (User user : userList) {
			user.setAddress("马连洼北路too");
			user.addFeature("hornor", "2");
			
			int ret = userService.updateUser(user);
			Assert.assertTrue(ret == 1);
		}
		
	}

}

```

7. controller
``` java
package com.xms.usercenter.controller;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.xms.usercenter.domain.User;
import com.xms.usercenter.service.UserService;

@RestController
@RequestMapping("/xms")
public class UserController {

	@Autowired
	private UserService userService;
	
	/**
	 * http://localhost:8081/xms/user/5
	 */
	@RequestMapping("/user/{id}")
    public User findUserById(@PathVariable Long id) {
        return userService.getUserById(id);
    }
	
	/**
	 * http://localhost:8081/xms/xxoo
	 */
	@RequestMapping("{name}")
    public List<User> findUserById(@PathVariable String name) {
        return userService.getUserByName(name);
    }
}
```

8. 注意
```
/****************************************************************************************
 1. 启动类要加如下标识：
 @MapperScan("com.springms.cloud.mapper.**") 或者在每个 Mapper 接口文件上添加 @Mapper 也可以；

 2. druid 监控
 http://localhost:8081/druid/index.html

 3. 浏览器访问
 http://localhost:8081/user/4 可以看到用户ID=4的信息成功的被打印出来

 4. jdbc:mysql://127.0.0.1:3306/xmicroservice?zeroDateTimeBehavior=convertToNull&useSSL=false
       错误1：在JDBC连接Mysql数据库的过程中出现了如下的警告信息:

	 WARN: Establishing SSL connection without server's identity verification is not recommended. According to MySQL 5.5.45+, 5.6.26+ and 5.7.6+ requirements SSL connection must be established by default if explicit option isn't set. For compliance with existing applications not using SSL the verifyServerCertificate property is set to 'false'. You need either to explicitly disable SSL by setting useSSL=false, or set useSSL=true and provide truststore for server certificate verification.

	是Mysql数据库的SSL连接问题，提示警告不建议使用没有带服务器身份验证的SSL连接，是在MYSQL5.5.45+, 5.6.26+ and 5.7.6+版本中才有的这个问题。解决办法在警告中已经说明了：

	1）在数据库连接的url中添加useSSL=false;
	2）url中添加useSSL=true，并且提供服务器的验证证书。

	错误2：java.sql.SQLException: Value '0000-00-00 00:00:00' can not be represented as java.sql.Timestamp
	在jdbc的url加上   zeroDateTimeBehavior参数：对于值为0000-00-00   00:00:00（默认值）的纪录，根据不同的配置，会返回不同的结果：

	1）不配置：默认返回异常
	2）zeroDateTimeBehavior=round   0001-01-01   00:00:00.0
	3）zeroDateTimeBehavior=convertToNull   null
 
 5. 依赖注入，UserDaoImpl添加Repository，UserServiceImpl添加@Service
 	SpringBoot的实现方式基本都是通过注解实现的，跟Spring注解注入差不多，相关的常见注解有Autowired、Resource、Qualifier、Service、Controller、Repository、Component。
	1).Autowired是自动注入，自动从spring的上下文找到合适的bean来注入
	2).Resource用来指定名称注入
	3).Qualifier和Autowired配合使用，指定bean的名称
	4).Service，Controller，Repository分别标记类是Service层类，Controller层类，数据存储层的类，spring扫描注解配置时，会标记这些类要生成bean。
	5).Component是一种泛指，标记类是组件，spring扫描注解配置时，会标记这些类要生成bean。

 6. mybatis 文档
 http://www.mybatis.org/mybatis-3/zh/index.html

 7. Druid 文档
 https://github.com/alibaba/druid
 https://github.com/alibaba/druid/tree/master/druid-spring-boot-starter
 ****************************************************************************************/
```