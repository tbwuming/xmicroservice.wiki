0. postman
调试可以使用postman

1. maven
``` 
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-test</artifactId>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>junit</groupId>
	<artifactId>junit</artifactId>
	<scope>test</scope>
</dependency>
```

2. controller
``` java
package com.xms.usercenter.controller;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;

import com.xms.domain.ResultDO;
import com.xms.usercenter.domain.User;
import com.xms.usercenter.service.UserService;

/**
 * url 路径为类上面的路径+方法的路径，如{[/xms/user/{id}]} 和 {[/xms/{name}]}
 */
@RestController
@RequestMapping("/xms/v1/users")
public class UserController {

	@Autowired
	private UserService userService;

	/**
	 * http://localhost:8081/xms/v1/users/5
	 */
	@RequestMapping(value = "/{id}", method = RequestMethod.GET)
	public ResultDO<User> getUserById(@PathVariable Long id) {
		User user = userService.getUserById(id);
		return new ResultDO<User>(user);
	}

	/**
	 * http://localhost:8081/xms/v1/users/name/xxoo
	 */
	@RequestMapping(value = "/name/{name}", method = RequestMethod.GET)
	public ResultDO<List<User>> getUserByName(@PathVariable String name) {
		List<User> userList = userService.getUserByName(name);
		return new ResultDO<List<User>>(userList);
	}

	/**
	 * http://localhost:8081/xms/v1/users/
	 */
	@RequestMapping(value = "/", method = RequestMethod.POST)
	public ResultDO<User> addUser(@RequestBody User user) {
		ResultDO<User> result = null;
		int ret = userService.addUser(user);
		if (ret > 0) {
			result = new ResultDO<User>(user);
		} else {
			result = new ResultDO<User>(1001, "add user failure");
		}

		return result;
	}

	/**
	 * http://localhost:8081/xms/v1/users/10
	 */
	@RequestMapping(value = "/{id}", method = RequestMethod.PUT)
	public ResultDO<User> updateUser(@PathVariable Long id, @RequestBody User user) {
		user.setId(id);	// 有可能json串生成的user里没有id值
		
		ResultDO<User> result = null;
		int ret = userService.updateUser(user);
		if (ret > 0) {
			result = new ResultDO<User>(user);
		} else {
			result = new ResultDO<User>(1001, "update user failure");
		}

		return result;
	}
}

```

3. controller test
``` java
package com.xms.usercenter.controller;

import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.util.LinkedHashMap;
import java.util.Map;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.test.web.servlet.request.MockHttpServletRequestBuilder;
import org.springframework.test.web.servlet.request.MockMvcRequestBuilders;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;

import com.xms.usercenter.UserCenterApplication;

import net.minidev.json.JSONObject;

/**
 * @SpringBootTest的 classes参数指定启动类,如果包名一致可以替换成
 *                  <p>
 * @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
 * @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT, classes = UserCenterApplication.class)
 * 
 * <p>
 * JSONPath详见：
 * https://blog.csdn.net/luxideyao/article/details/77802389
 * https://blog.csdn.net/qq_20641565/article/details/77162868
 */
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT, classes = UserCenterApplication.class)
public class UserControllerTest {

	@Autowired
	private WebApplicationContext context;

	private MockMvc mvc;

	@Before
	public void setUp() throws Exception {
		// mvc = MockMvcBuilders.standaloneSetup(new UserController()).build();
		// 由于是需要Service和Dao层，因此需要使用WebApplicationContext
		mvc = MockMvcBuilders.webAppContextSetup(context).build();
	}

	/*{
	    "success": true,
	    "code": 0,
	    "message": null,
	    "data": {
	        "id": 1,
	        "gmtCreate": null,
	        "gmtModified": null,
	        "features": null,
	        "name": "jimmy",
	        "age": 20,
	        "address": "北京海淀人民大学"
	    }
	}*/
	@Test
	public void test_getUserById() throws Exception {
		// 构建get请求，访问路径以及请求头，主要是Content-Type
		MockHttpServletRequestBuilder requestBuilder = MockMvcRequestBuilders.get("/xms/v1/users/1").accept(MediaType.APPLICATION_JSON);

		// 执行请求
		ResultActions resultActions = mvc.perform(requestBuilder);

		// 打印响应结果
		resultActions.andDo(print());

		// 判断http响应状态是否是成功返回200, Content-Type是否是application/json;charset=UTF-8
		resultActions.andExpect(status().isOk()).andExpect(content().contentType(MediaType.APPLICATION_JSON_UTF8_VALUE));

		// 判断返回的Body中的json串id是否为1，name是否为jimmy,获取json的节点要以 $. 开头
		resultActions.andExpect(jsonPath("$.data.id").value("1")).andExpect(jsonPath("$.data.name").value("jimmy"));
	}
	
	/*{
	    "success": true,
	    "code": 0,
	    "message": null,
	    "data": [
	        {
	            "id": 4,
	            "gmtCreate": "2018-03-23T07:18:29.000+0000",
	            "gmtModified": "2018-03-23T07:18:29.000+0000",
	            "features": "hornor:2;",
	            "name": "xxoo",
	            "age": 16,
	            "address": "马连洼北路too"
	        },
	        {
	            "id": 5,
	            "gmtCreate": "2018-03-23T09:05:48.000+0000",
	            "gmtModified": "2018-03-23T09:05:48.000+0000",
	            "features": "school:1;hornor:2;",
	            "name": "xxoo",
	            "age": 16,
	            "address": "马连洼北路too"
	        }
	    ]
	}*/
	@Test
	public void test_getUserByName() throws Exception {
		// 构建get请求，访问路径以及请求头，主要是Content-Type
		MockHttpServletRequestBuilder requestBuilder = MockMvcRequestBuilders.get("/xms/v1/users/name/xxoo").accept(MediaType.APPLICATION_JSON);

		// 执行请求
		ResultActions resultActions = mvc.perform(requestBuilder);

		// 打印响应结果
		resultActions.andDo(print());

		// 判断http响应状态是否是成功返回200, Content-Type是否是application/json;charset=UTF-8
		resultActions.andExpect(status().isOk()).andExpect(content().contentType(MediaType.APPLICATION_JSON_UTF8_VALUE));

		// 判断返回的Body中的json串,该串是个数组，数组下标从0开始
		resultActions.andExpect(jsonPath("$.data[1].id").value("5")).andExpect(jsonPath("$.data[1].name").value("xxoo"));
	}

	/*{
	    "success": true,
	    "code": 0,
	    "message": null,
	    "data": {
	        "id": 12,
	        "gmtCreate": null,
	        "gmtModified": null,
	        "features": null,
	        "name": "test_addUser",
	        "age": 12,
	        "address": "菊园"
	    }
	}*/
	@Test
	public void test_addUser() throws Exception {
		// 构建POST请求参数
		Map<String, Object> param = new LinkedHashMap<String, Object>();
		param.put("name", "test_addUser");
		param.put("age", 12);
		param.put("address", "菊园");
		
		// 构建post请求，访问路径以及请求头，主要是Content-Type
		// 如果不添加contentType，则会报错：java.lang.AssertionError: Status expected:<200> but was:<415>
		// 415	Unsupported Media Type	服务器无法处理请求附带的媒体格式
		MockHttpServletRequestBuilder requestBuilder = MockMvcRequestBuilders.post("/xms/v1/users/").contentType(MediaType.APPLICATION_JSON).content(JSONObject.toJSONString(param));

		// 执行请求
		ResultActions resultActions = mvc.perform(requestBuilder);

		// 打印响应结果
		resultActions.andDo(print());

		// 判断http响应状态是否是成功返回200, Content-Type是否是application/json;charset=UTF-8
		resultActions.andExpect(status().isOk()).andExpect(content().contentType(MediaType.APPLICATION_JSON_UTF8_VALUE));

		// 判断返回的Body中的json串,该串是个数组，数组下标从0开始
		resultActions.andExpect(jsonPath("$.success").value(true));
	}
	
	/*{
	    "success": true,
	    "code": 0,
	    "message": null,
	    "data": {
	        "id": 10,
	        "gmtCreate": null,
	        "gmtModified": null,
	        "features": null,
	        "name": "test_updateUser",
	        "age": 12,
	        "address": "菊园"
	    }
	}*/
	@Test
	public void test_updateUser() throws Exception {
		// 构建POST请求参数
		Map<String, Object> param = new LinkedHashMap<String, Object>();
		param.put("name", "test_updateUser");
		param.put("age", 12);
		param.put("address", "菊园");
		
		// 构建put请求，访问路径以及请求头，主要是Content-Type
		// 如果不添加contentType，则会报错：java.lang.AssertionError: Status expected:<200> but was:<415>
		// 415	Unsupported Media Type	服务器无法处理请求附带的媒体格式
		MockHttpServletRequestBuilder requestBuilder = MockMvcRequestBuilders.put("/xms/v1/users/10").contentType(MediaType.APPLICATION_JSON).content(JSONObject.toJSONString(param));

		// 执行请求
		ResultActions resultActions = mvc.perform(requestBuilder);

		// 打印响应结果
		resultActions.andDo(print());

		// 判断http响应状态是否是成功返回200, Content-Type是否是application/json;charset=UTF-8
		resultActions.andExpect(status().isOk()).andExpect(content().contentType(MediaType.APPLICATION_JSON_UTF8_VALUE));

		// 判断返回的Body中的json串,该串是个数组，数组下标从0开始
		resultActions.andExpect(jsonPath("$.success").value(true));
	}
	
}

// param 使用
@Test
public void test1() throws Exception {
	mvc.perform(MockMvcRequestBuilders.get("/data/getMarkers")
			.contentType(MediaType.APPLICATION_JSON_UTF8)
			.param("lat", "123.123").param("lon", "456.456")
			.accept(MediaType.APPLICATION_JSON))
			.andExpect(MockMvcResultMatchers.status().isOk())
			.andDo(MockMvcResultHandlers.print())
			.andExpect(MockMvcResultMatchers.content().string(Matchers.containsString("SUCCESS")));
}

```

4. jsonpath

https://blog.csdn.net/luxideyao/article/details/77802389
https://blog.csdn.net/qq_20641565/article/details/77162868

5. rest

https://blog.philipphauer.de/testing-restful-services-java-best-practices/
http://blog.didispace.com/springbootrestfulapi/
http://www.ruanyifeng.com/blog/2014/05/restful_api.html

6. 注意事项

```
 1. @RequestMapping(value = "/{id}", method = RequestMethod.GET)
 GET 查询, HEAD 获取资源的元数据, POST 新增, PUT 修改, PATCH 部分修改, DELETE 删除, OPTIONS 获取信息，关于资源的哪些属性是客户端可以改变的, TRACE

 2. mock方法
 // mvc = MockMvcBuilders.standaloneSetup(new UserController()).build();
 // 由于是需要Service和Dao层，因此需要使用WebApplicationContext
 mvc = MockMvcBuilders.webAppContextSetup(context).build();
```