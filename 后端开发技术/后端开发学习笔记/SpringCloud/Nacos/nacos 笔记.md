
>启动 nacos




# 注册中心（与springcloud融合）

> 1. 添加依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    <version>2023.0.3.2</version>
</dependency>
```

可以在Spring Cloud Alibaba官网查看版本关系说明，建议您使用最新的2023.x版本。 ：[版本说明](https://sca.aliyun.com/docs/2023/overview/version-explain/)

> 2. 配置服务提供者

服务提供者通过`Nacos`的服务注册发现功能将其服务注册到 `Nacos server`上;

21. 在微服务中的`application.yaml`中配置`Nacos server`的地址

```yaml
server:
	port: 8080
spring:
	application:
		name: service-provider
	cloud:
		nacos:
			discovery:
				server-addr: localhost:8848
```

22.  通过 Spring Cloud 原生注解 `@EnableDiscoveryClient`开启服务注册发现功能

```java
@SpringBootApplication
@EnableDiscoveryClient
public class NacosProviderApplication {

  public static void main(String[] args) {
    SpringApplication.run(NacosProviderApplication.class, args);
  }

  @RestController
  class EchoController {
    @RequestMapping(value = "/echo/{string}", method = RequestMethod.GET)
    public String echo(@PathVariable String string) {
      return "Hello Nacos Discovery " + string;
    }
  }
}
```

> 3. 配置服务消费者：服务消费者通过`Nacos`的服务注册发现功能从`Nacos server`上获取到它要调用的服务

31. 在 `application.yaml`中配置`Nacos server`的地址
```yaml
server:
	port: 8081
spring:
	application:
		name: server-consumer
	cloud:
		nacos:
			discovery:
				server-addr: localhost:8848
```

32.  通过`Spring Cloud`原生注解`@EnableDiscoveryClient`开启服务注册发现功能。
```java
@SpringBootApplication
@EnableDiscoveryClient
public class NacosConsumerApplication {

    @LoadBalanced
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    public static void main(String[] args) {
        SpringApplication.run(NacosConsumerApplication.class, args);
    }

    @RestController
    public class TestController {

        @Autowired
        private RestTemplate restTemplate;
    
        @Autowird
        private DiscoveryClient discoveryClient;

        @RequestMapping(value = "/echo/{str}", method = RequestMethod.GET)
        public String echo(@PathVariable String str) {
						discoveryClient.getInstances("service-");
            return restTemplate.getForObject("http://service-provider/echo/" + str, String.class);
        }
    }
}




```











33. 通过`Spring Cloud`原生注解`@EnableDiscoveryClient`开启服务注册发现功能。给`RestTemplate`实例添加`@loadBalanced`注解，开启`@LoadBalanced`与`Ribbon`的集成
```java
@SpringBootApplication
@EnableDiscoveryClient
public class NacosConsumerApplication {

    @LoadBalanced
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    public static void main(String[] args) {
        SpringApplication.run(NacosConsumerApplication.class, args);
    }

    @RestController
    public class TestController {

        private final RestTemplate restTemplate;

        @Autowired
        public TestController(RestTemplate restTemplate) {this.restTemplate = restTemplate;}

        @RequestMapping(value = "/echo/{str}", method = RequestMethod.GET)
        public String echo(@PathVariable String str) {
            return restTemplate.getForObject("http://service-provider/echo/" + str, String.class);
        }
    }
}
```

RestTemplate类中getForObject(url, class)，


# 配置中心（与 springcloud 融合）

引入配置中心的依赖
```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
    <version>2023.0.3.2</version>
</dependency>
```

##  1. 在`application.yaml`中配置`nacos server`的地址

```yaml
spring:
	application:
		name: springclouddemo2023x
	config:
		import[0]: nacos:springclouddemo2023x.properties?group=DEFAULT_GROUP
		import[1]: nacos:{dataId1}?group={group1}
	cloud:
		nacos:
			config:
				server-addr: 127.0.0.1:8848
```

通过spring.config.import将 `dataId` 为 `springclouddemo2023x.properties` ，`group`=`DEFAULT_GROUP`的配置作为配置源。 如果需要指定多个nacos配置作为属性源

 ## 2. 通过 Spring 的 `@Value` 以及 `@NacosConfig` 注解设置属性值。

```java
@RestController
public class ConfigController {

  @Value("${plainKey}")
  String testKey;

  @NacosConfig(dataId = "routeconfig",group = "config",key = "rate")
  String rate;

  @RequestMapping("/testPlainKey")
  public String test() {
    return testKey;
  }

  @RequestMapping("/rate")
  public String rate() {
    return rate;
  }
}
```

@Value和@NacosConfig都可以将nacos的属性注入到Spring Bean的字段中，两者的区别在于：

- @Value是Spring提供的注解，nacos中的属性源是众多属性源之一，通过@Value引用配置值会收到其他属性源的影响，优先级为JVM>ENV>Nacos
- @Value默认不支持运行期动态更新，需要结合@RefreshScope注解实现动态刷新，@NacosConfig默认支持运行期动态更新。
- @NacosConfig需要设置目标的dataId和group以及配置中的指定key，不受其他属性源影响，准确性更高。
- @NacosConfig支持复杂对象的注入，如自定义JavaBean以及其集合类型，如Set List及Map。
- @NacosConfig可以作用于SpringBean，类似@ConfigurationProperties。

##  3. 配置参数自动刷新

有三种方式实现配置参数自动刷新 
- `@value("${xx}”)`获取配置+`@RefreshScope` 实现自动刷新。
- `@ConfigurationProperties` 无感自动刷新。
- `NacosConfigManager` 监听配置变化。

### 1. 使用 `@Value("${xx}")` 获取配置 + `@RefreshScope` 实现自动刷新

这种方式是最常见的实现配置动态刷新的方法之一。

- **如何使用**：
    - 在需要注入配置的类上添加 `@RefreshScope` 注解。
    - 使用 `@Value("${property.name:default}")` 注解来注入具体的配置值。

```
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.stereotype.Component;

@Component
@RefreshScope // 必须添加此注解以支持配置的动态刷新
public class MyConfig {

    @Value("${my.custom.property:default}")
    private String customProperty;

    public String getCustomProperty() {
        return customProperty;
    }
}
```

- **优点**：简单易用，适合于只需要动态刷新少量配置项的场景。
- **缺点**：对于大量配置项，逐个使用 `@Value` 注解进行注入可能会显得繁琐。

### 2. 使用 `@ConfigurationProperties` 实现无感自动刷新

`@ConfigurationProperties` 是一种更为优雅的方式来批量管理一组相关的配置属性，并且支持自动刷新。

- **如何使用**：
    - 创建一个配置类，并使用 `@ConfigurationProperties(prefix = "some.prefix")` 来指定前缀。
    - 将该类标记为 `@Component` 或者在配置类中使用 `@EnableConfigurationProperties` 来启用它。
    - 同样需要在类上添加 `@RefreshScope` 注解以支持自动刷新。

```
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.stereotype.Component;

@Component
@RefreshScope
@ConfigurationProperties(prefix = "my")
public class MyConfigProperties {

    private String customProperty;

    // Getter and Setter
    public String getCustomProperty() {
        return customProperty;
    }

    public void setCustomProperty(String customProperty) {
        this.customProperty = customProperty;
    }
}
```

- **优点**：适合管理大量相关联的配置属性，代码更加整洁。
- **缺点**：需要额外定义 POJO 类来映射配置属性。

### 3. 使用 `NacosConfigManager` 监听配置变化

这种方法提供了更底层的控制，允许开发者直接监听特定配置的变化，并在回调函数中执行自定义逻辑。

- **如何使用**：
    - 注入 `NacosConfigManager` Bean。
    - 使用 `addListener` 方法注册监听器。

```
import com.alibaba.nacos.api.config.ConfigService;
import com.alibaba.nacos.api.config.listener.Listener;
import com.alibaba.nacos.spring.context.annotation.config.NacosValue;
import com.alibaba.nacos.spring.context.event.config.NacosConfigReceivedEvent;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

import javax.annotation.PostConstruct;
import java.util.concurrent.Executor;

@Component
public class MyConfigChangeListener {

    @Autowired
    private ConfigService configService;

    @PostConstruct
    public void init() throws Exception {
        String dataId = "example";
        String group = "DEFAULT_GROUP";

        configService.addListener(dataId, group, new Listener() {
            @Override
            public Executor getExecutor() {
                return null;
            }

            @Override
            public void receiveConfigInfo(String configInfo) {
                System.out.println("配置发生变化：" + configInfo);
                // 处理配置变化
            }
        });
    }

    // 或者使用事件监听的方式
    @EventListener(NacosConfigReceivedEvent.class)
    public void onNacosConfigReceived(NacosConfigReceivedEvent event) {
        System.out.println("接收到配置变更事件：" + event.getConfigInfo());
    }
}
```

- **优点**：提供了对配置变化的细粒度控制，适用于需要对配置变化做出复杂响应的场景。
- **缺点**：相比前两种方法，代码较为复杂，开发成本较高。

> 思考：Nacos中的数据集 和 application,properties 有相同的配置项，哪个生效？
> nacos导入的优先，若声明导入多个 nacos 配置，那么排在前面的优先


## 4. 数据隔离

 1. 在`application.yaml`中选择什么环境（开发环境、测试环境、生产环境），每个环境都映射了一个`Namespace`。
 2. 每个微服务使用`namespace`中的 某一个`Group`
 3. 使用`Data-id`区分配置文件


![[../../../Pasted image 20250512102049.png]]

















