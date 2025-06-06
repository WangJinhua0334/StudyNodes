在日常开发中，我们的逻辑都是**同步调用**，顺序执行。

在一些场景下，我们会希望异步调用，将和主线程关联度低的逻辑**异步调用**，以实现让主线程更快的执行完成，提升性能。

例如说：记录用户访问日志到数据库，记录管理员操作日志到数据库中。

> - 异步调用：程序在执行时，不等待异步调用的语句返回结果，就执行后面的程序。
> - 同步调用：程序按照定义的顺序依次执行，每一行程序都必须等待上一行程序执行完成后才能执行。


考虑到异步调用的**可靠性**，我们一般会考虑引入分布式消息队列，例如说 RabbitMQ、RocketMQ、Kafka 等等。但是在一些时候，我们并不需要这么高的可靠性，可以使用**进程内**的队列或者线程池。

>- **进程内**的队列或者线程池，相对**不可靠**的原因是，队列和线程池中的任务仅仅存储在内存中，如果 JVM 进程被异常关闭，将会导致丢失，未被执行。
>- 而分布式消息队列，异步调用会以一个消息的形式，存储在消息队列的服务器上，所以即使 JVM 进程被异常关闭，消息依然在消息队列的服务器上。
>- 所以，使用**进程内**的队列或者线程池来实现异步调用的话，一定要尽可能的保证 JVM 进程的优雅关闭，保证它们在关闭前被执行完成


在 Spring框架中的Spring Task 模块中，提供了`@Async`注解，可以添加在方法上，自动实现该方法的异步调用。

# 一、入门（发布异步任务）

> 1. 引入依赖

```xml
<!-- 引入 Spring Boot 依赖 -->  
<dependency>  
	<groupId>org.springframework.boot</groupId>  
	<artifactId>spring-boot-starter</artifactId>  
</dependency>
```

因为 Spring Task 是 Spring Framework 的模块，所以在我们引入 `spring-boot-web` 依赖后，无需特别引入它。

> 2. 开启异步配置

```java
@SpringBootApplication
@EnableAsync // 开启 @Async 的支持  
public class Application {  
	public static void main(String[] args) {          
		SpringApplication.run(Application.class, args);     
	}  
}
```

- 在类上添加 [`@EnableAsync`](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/scheduling/annotation/EnableAsync.java) 注解，启用异步功能。

> 3. 方法进行异步调用

```java
@Service
public class DemoService{

	private Logger logger= LoggerFactory.getLogger(getClass())

	@Async
	public Integer execute01(){
		logger.info("[execute01]");
		sleep(10);
		return 1;
	}

}
```


# 二、自定义执行器

## 1. 简单入门

Spring默认提供了一个简单实现`SimpleAsyncTaskExecutor`，被`@Async`标注的方法或者类，默认是交给它来执行的。

在实际开发中不同的业务，需要使用各自的执行器；自定义执行器有两种方式：（在自定义线程池时，顺便实现：异步任务全部执行完，线程池才能关闭）

>1.  项目的`application.yaml`文件中进行配置

```yaml
spring:  
  task:  
    # Spring 执行器配置，对应 TaskExecutionProperties 配置类。对于 Spring 异步任务，会使用该执行器。  
    execution:  
      thread-name-prefix: task- # 线程池的线程名的前缀。默认为 task- ，建议根据自己应用来设置  
      pool: # 线程池相关  
        core-size: 8 # 核心线程数，线程池创建时候初始化的线程数。默认为 8 。  
        max-size: 20 # 最大线程数，线程池最大的线程数，只有在缓冲队列满了之后，才会申请超过核心线程数的线程。默认为 Integer.MAX_VALUE        
        keep-alive: 60s # 允许线程的空闲时间，当超过了核心线程之外的线程，在空闲时间到达之后会被销毁。默认为 60 秒  
        queue-capacity: 200 # 缓冲队列大小，用来缓冲执行任务的队列的大小。默认为 Integer.MAX_VALUE 。  
        allow-core-thread-timeout: true # 是否允许核心线程超时，即开启线程池的动态增长和缩小。默认为 true 。  
      shutdown:  
        await-termination: true # 应用关闭时，是否等待定时任务执行完成。默认为 false ，建议设置为 true        
        await-termination-period: 60 # 等待任务完成的最大时长，单位为秒。默认为 0 ，根据自己应用来设置
```

> 2. Java Config 方式

```java
import org.springframework.beans.factory.DisposableBean; 
import org.springframework.context.annotation.Bean; 
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor; 
import java.util.concurrent.ExecutorService; 
import java.util.concurrent.TimeUnit; 
@Configuration 
public class TaskExecutorConfig implements DisposableBean { 
	private ThreadPoolTaskExecutor taskExecutor; 
	
	@Bean 
	public ThreadPoolTaskExecutor taskExecutor() { 
		this.taskExecutor = new ThreadPoolTaskExecutor(); 
	    this.taskExecutor.setCorePoolSize(8); 
		this.taskExecutor.setMaxPoolSize(20); 
		this.taskExecutor.setQueueCapacity(200); 
		this.taskExecutor.setKeepAliveSeconds(60); 
		this.taskExecutor.setThreadNamePrefix("task-"); 
		this.taskExecutor.setAllowCoreThreadTimeOut(true); 
		this.taskExecutor.initialize(); return this.taskExecutor; 
	} 

	@Override 
	public void destroy() throws Exception { 
		if (this.taskExecutor != null && !this.taskExecutor.getThreadPoolExecutor().isTerminated()) { 
			// 尝试优雅地关闭线程池 
			this.taskExecutor.shutdown(); 
			// 等待任务完成的最大时长为60秒 
			if (!this.taskExecutor.getThreadPoolExecutor().awaitTermination(60, TimeUnit.SECONDS)) { 
				// 超时后还未结束，尝试强制关闭 
				this.taskExecutor.getThreadPoolExecutor().shutdownNow(); 
			} 
		} 
	} 
}

```

## 2. 多个自定义执行器

通过实现 `AsyncConfigurer` 接口来配置自定义的执行器，并且还可以为特定的异步方法指定不同的执行器。这意味着你不仅可以提供一个默认的异步执行器，还可以在需要时为带有 `@Async` 注解的方法指定其他的执行器。

> 实现步骤

1. **实现 `AsyncConfigurer` 接口**：在这个实现类中，你可以定义默认的异步任务执行器和异常处理器（如果需要）。
   
2. **定义额外的执行器 Bean**：除了在 `AsyncConfigurer` 中定义的默认执行器外，你还可以定义其他特定用途的执行器 Bean。
   
3. **使用 `@Async` 注解并指定执行器名称**：对于希望使用非默认执行器的任务，在 `@Async` 注解中指定执行器的 bean 名称。


> 示例

> 1. 自定义执行器

```java
import org.springframework.context.annotation.Bean; 
import org.springframework.context.annotation.Configuration; 
import org.springframework.scheduling.annotation.AsyncConfigurer; 
import org.springframework.scheduling.annotation.EnableAsync; 
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor; 

@Configuration 
@EnableAsync 
public class AsyncConfig implements AsyncConfigurer { 

	// 默认执行器 
	@Override 
	public Executor getAsyncExecutor() { 
		ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor(); 
		executor.setCorePoolSize(5); 
		executor.setMaxPoolSize(10); 
		executor.setQueueCapacity(25); 
		executor.setThreadNamePrefix("DefaultTask-"); 
		executor.initialize(); return executor; 
	} 
		
	// 为I/O密集型任务定义的执行器 
	@Bean("ioTaskExecutor") 
	public Executor ioTaskExecutor() { 
		ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor(); 
		executor.setCorePoolSize(10); 
		executor.setMaxPoolSize(20); 
		executor.setQueueCapacity(500); 
		executor.setThreadNamePrefix("IOTask-"); 
		executor.initialize(); 
		return executor; 
	} 
	
	// 为CPU密集型任务定义的执行器 
	@Bean("cpuTaskExecutor") 
	public Executor cpuTaskExecutor() { 
		ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor(); 
		executor.setCorePoolSize(7); 
		executor.setMaxPoolSize(14); 
		executor.setQueueCapacity(200); 
		executor.setThreadNamePrefix("CPUTask-"); 
		executor.initialize(); 
		return executor; 
	} 
}
```


> 2. 通过`@Async`给异步方法选择那个自定义执行器

```java
import org.springframework.scheduling.annotation.Async; 
import org.springframework.stereotype.Service; 

@Service 
public class MyAsyncService { 

	@Async // 使用默认执行器 
	public void defaultAsyncMethod(String parameter) { 
		System.out.println("Executing with default executor: " + parameter); 
	} 
	
	@Async("ioTaskExecutor") // 使用I/O密集型任务执行器 
	public void ioIntensiveAsyncMethod(String parameter) { 
		System.out.println("Executing with IO task executor: " + parameter); 
	} 
	
	@Async("cpuTaskExecutor") // 使用CPU密集型任务执行器 
	public void cpuIntensiveAsyncMethod(int count) throws InterruptedException { 
		Thread.sleep(1000); // 模拟耗时操作 
		System.out.println("Executing with CPU task executor: " + count); 
	} 
}
```




# 三、异步回调

将异步任务交给线程池来执行，但是需要主线程去获取异步任务执行的结果，这是阻塞的。

如果想让主线程以非阻塞方式获取异步任务的结果，那么需要使用回调机制；

实现回调机制，可以使用`CompletableFutureTask`类，也可以使用`AsyncResult<V>`类来接收异步任务的结果。而且还能顺便实现`异步任务异常处理`

```java
@Test  
public void task04() throws ExecutionException, InterruptedException {  

    long now = System.currentTimeMillis();  
    logger.info("[task04][开始执行]");  
  
    // 执行任务  
    AsyncResult<Integer> execute01Result = demoService.execute01AsyncWithListenableFuture();  
    
    logger.info("[task04][execute01Result 的类型是：({})]",execute01Result.getClass().getSimpleName());  
    
    execute01Result.addCallback(new SuccessCallback<Integer>() { // 增加成功的回调  
        @Override  
        public void onSuccess(Integer result) {  
            logger.info("[onSuccess][result: {}]", result);  
        }  
  
    }, new FailureCallback() { // 增加失败的回调  
  
        @Override  
        public void onFailure(Throwable ex) {  
            logger.info("[onFailure][发生异常]", ex);  
        }  
  
    });  
    /**
    execute01Result.addCallback(new ListenableFutureCallback<Integer>() { // 增加成功和失败的统一回调  
  
        @Override  
        public void onSuccess(Integer result) {  
            logger.info("[onSuccess][result: {}]", result);  
        }  
  
        @Override  
        public void onFailure(Throwable ex) {  
            logger.info("[onFailure][发生异常]", ex);  
        }  
  
    });  */
    // 阻塞等待结果  
    execute01Result.get();  
  
    logger.info("[task04][结束执行，消耗时长 {} 毫秒]", System.currentTimeMillis() - now);  
}
```


- 对于有返回值或带有`Future<T>`/`ListenableFuture<T>`/`CompletableFuture<T>`等类型的异步方法，可以通过`Future.get()`获取结果时捕获异常，或者更灵活地使用`ListenableFuture.addCallback()`（需要引入`spring-aspects`模块以支持）和`CompletableFuture.exceptionally()`等方式来处理异常。
- 这种方式更加灵活，允许你在调用者侧针对每个具体的异步方法设置不同的异常处理逻辑。

> 对于不带返回值的异步任务，若执行失败后，上述方式是无法实现的，那么需要用到 SpringMVC 中的全局异常处理器。


# 四、异步异常处理器

- 在Spring中，你可以通过实现`AsyncUncaughtExceptionHandler`接口来定义一个全局的异常处理器，用于处理那些没有返回值（即方法返回类型为`void`）的异步方法抛出的异常。
- 无法直接处理带有返回值的异步方法抛出的异常。

所以，异步异常处理器不能替代`异步回调`中的 异常回调

> 实现步骤

> 1. 创建异步异常处理器(需要实现`AsyncUncaughtExceptionHandler`接口)

```java
import org.springframe.aop.interceptor.AsyncUncaughtExceptionHandler;

class CustomAsyncExceptionHandler implements AsyncUncaughtExceptionHandler { 

	@Override 
	public void handleUncaughtException(Throwable ex, Method method, Object... params) { 
		System.out.println("Exception occurred in " + method.getName() + ", with parameter: " + Arrays.toString(params)); ex.printStackTrace(); 
	} 
}
```

> 2. 将异步异常处理器传给`AsyncConfigurer`接口的实现类，或者在异步异常处理器上标注`@Component`(表示交给 Spring Bean容器管理)

```java
import org.springframework.scheduling.annotation.AsyncConfigurer;

@Configuration 
@EnableAsync 
public class AsyncConfig implements AsyncConfigurer { 

	@Override 
	public Executor getAsyncExecutor() { 
		ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor(); 
		executor.setCorePoolSize(2); 
		executor.setMaxPoolSize(10); 
		executor.initialize(); 
		return executor; 
	} 
	
	@Override 
	public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() { 
		return new CustomAsyncExceptionHandler(); 
	} 
} 
```



