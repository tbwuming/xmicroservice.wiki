1. maven
```
<dependency>
	<groupId>com.github.ulisesbocchio</groupId>
	<artifactId>jasypt-spring-boot-starter</artifactId>
</dependency>
```

2. application.yml
```
# 加密的salt
jasypt:
  encryptor:
    password: 123456

spring:
  datasource:
    druid:
      # 数据库连接信息
      url: jdbc:mysql://127.0.0.1:3306/xmicroservice?zeroDateTimeBehavior=convertToNull&useSSL=false
      username: root
      #password: rootroot
      # 务必使用ENC包起来
      password: ENC(KGt5P4Z2OqNG0gTK7wHQPR6vm1KTmr4b)
```

3. 生成加密后的密码
``` java
package com.xms.usercenter.util;

import org.jasypt.encryption.StringEncryptor;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT) 
public class JasyptEncryptor {

	@Autowired
        StringEncryptor stringEncryptor;
	
	@Before
	public void setUp() throws Exception {
	}

	@Test
	public void test() {
		String result = stringEncryptor.encrypt("rootroot");
                System.out.println(result); 
	}

}
```