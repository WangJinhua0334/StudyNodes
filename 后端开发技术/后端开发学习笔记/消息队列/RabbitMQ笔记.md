# 二、基础部分（核心概念的讲解）

## 2.1、核心概念以及工作流程

![[核心概念图2.png]]
概念讲解：

- `Broker`
    - 消息中间件的服务节点。对于`Rabbit` 来说，一个`RabbitMQ Broker`可以简单地看作一个`RabbitMQ`服务节点，或者`rabbitMQ`服务实例。大多数情况下也可以将一个`RabbitMQ Broker`看作一台`RabbitMQ`服务器。
- `Virtual Host`
    - 虚拟主机，出于多租户和安全因素设计的，把 AMQP(高级消息队列协议) 的基本组件划分到一个虚拟的分组中，类似于网络中的 `namespace` 概念。当多个不同的用户使用同一个 RabbitMQ server 提供的服务时，可以划分出多个 vhost，每个用户在自己的 vhost 创建 exchange／queue 等
        
- `Connection`
    - `Publisher`／`Consumer` 和 `Broker` 之间的 TCP 连接，通过`Channel`信道传输消息
    
- `Channel（信道）`
    
    - `Channel` 是在 `Connection` 内部建立的逻辑连接，`RabbitMQ`处理的每条`AMQP`指令都是通过信道完成的。
        
    - 每个信道都有一个唯一的ID。
        
    - 如果应用程序支持多线程，通常每个线程把持一个`Channel`，信道共用`Connection`的TCP连接。
        
    - 引入`Channel`，进行TCP连接复用，不仅减少性能开销，同时也便于管理。
        
- `Exchange（重点）`
    
    - message 到达 broker 的第一站，根据分发规则，匹配查询表中的 routing key，分发消息到 queue 中去。常用的类型有direct (point-to-point)、topic (publish-subscribe)、 fanout (multicast)。`Exchange只负责转发消息，不负责存储消息。`
        
- `Queue（重点）`：
    
    - 消息最终被送到这里等待 consumer 取走。
        
- `Binding（重点）`：
    
    - exchange 和 queue 之间的虚拟连接，binding 中可以包含 routing key，Binding 信息被保存到 exchange 中的查询表中，用于 message 的分发依据。
        

`生产者发送消息流程`

1、生产者和Broker建立TCP连接。

2、生产者和Broker建立通道。

3、生产者通过通道消息发送给Broker，由Exchange将消息进行转发。

4、Exchange将消息转发到指定的Queue（队列）

`消费者接收消息流程`

1、消费者和Broker建立TCP连接

2、消费者和Broker建立通道

3、消费者监听指定的Queue（队列）

4、当有消息到达Queue时Broker默认将消息推送给消费者。

5、消费者接收到消息。

6、ack回复

## 2.2、交换机类型

RabbitMQ 的交换机作用是将生产者发送的消息根据不同的规则路由到相应的队列中，以便消费者从队列中获取消息。RabbitMQ 有四种交换机类型，分别是`Direct exchange（直连交换机）`、`Fanout exchange（扇形交换机）`、`Topic exchange（主题交换机）`和`Headers exchange（头部交换机）`。

不同类型的交换机有不同的路由匹配方式，例如：

- `Direct`：直连交换机会根据消息的路由键（routing key）和队列的绑定键（binding key）进行精确匹配，只有当两者完全相同时，消息才会被路由到该队列中。
    
- `Fanout`：扇形交换机会忽略消息的路由键，将消息广播到所有绑定到该交换机的队列中，类似于发布/订阅模式。
    
- `Topic`：主题交换机会根据消息的路由键和队列的绑定键进行模糊匹配，其中绑定键可以使用通配符（* 和 \#）来表示一个或多个单词（单词是一个不包含`.`的字符串），只有当两者符合一定规则时，消息才会被路由到该队列中。
    - `*`代表一个单词
    - `#`代表多个单词（包含零个单词）
- `Header`：头部交换机会根据消息的头部信息（headers）和队列的绑定信息进行匹配，只有当两者包含相同的键值对时，消息才会被路由到该队列中。该交换机性能很差，而且也不实用，基本不会看到它的存在。

==注意：默认交换机：生产者无需指定交换机类型，默认使用的是`Direct交换机`==

## 2.3、消息模型

RabbitMQ有6种消息模型，但是第六种其实是RPC（远程调用），并不是MQ，所以是5种模式。

![image-20230806120919136](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230806120919136.png?lastModify=1714177670)

- `基本消息模型（Basic model）`：这是最简单的消息模型，只涉及一个生产者（Producer）、一个队列（Queue）和一个消费者（Consumer）。生产者将消息发送到队列，消费者从队列中获取消息。这种模型适用于一对一的通信，例如用户注册、邮件发送等场景。
    
- `工作队列模型（Work queues model）`：这是一种扩展的基本消息模型，涉及一个生产者、一个队列和多个消费者。生产者将消息发送到队列，多个消费者竞争从队列中获取消息。这种模型适用于任务分发和负载均衡的场景，例如图片处理、日志分析等场景。
    
- `发布/订阅模型（Publish/Subscribe model）`：这是一种广播式的消息模型，涉及一个生产者、一个交换机（Exchange）和多个队列和消费者。生产者将消息发送到交换机，交换机根据不同的路由规则将消息分发到多个队列，每个队列对应一个消费者。这种模型适用于多对多的通信，例如新闻推送、股票行情等场景。
    
- `路由模型（Routing model）`：这是一种定向的发布/订阅模型，涉及一个生产者、一个直连交换机（Direct exchange）和多个队列和消费者。生产者将消息发送到直连交换机，并指定一个路由键（Routing key），直连交换机根据路由键将消息转发到与之匹配的队列，每个队列对应一个消费者。这种模型适用于根据不同的条件进行消息筛选的场景，例如错误日志、警告日志等场景。
    
- `主题模型（Topic model）`：这是一种更灵活的路由模型，涉及一个生产者、一个主题交换机（Topic exchange）和多个队列和消费者。生产者将消息发送到主题交换机，并指定一个主题键（Topic key），主题交换机根据主题键将消息转发到与之匹配的队列，每个队列对应一个消费者。主题键可以使用通配符来表示多个单词，例如 `*.log` 表示所有以 `.log` 结尾的主题键。这种模型适用于更复杂的条件进行消息筛选的场景，例如不同级别、不同来源、不同类型的日志等场景。
    

### 2.3.1、基本消息模型

生产者生产消息并将消息发送到队列中，消费者从队列中获取消息，队列是存储消息的缓冲区。
这种模型适用于一对一的通信，例如用户注册、邮件发送等场景。

![image-20230806121021802](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230806121021802.png?lastModify=1714177967)

- P：生产者，生产并发送消息。
- C：消费者，接收并消费消息。
- queue：消息队列，图中红色部分。类似一个邮箱，可以缓存消息；生产者向其中投递消息，消费者从其中取出消息。
- `生产者、消费者和消息队列都只有一个`；

### 2.3.2、Work消息模式
 Work queues，也被称为（Task queues），Work消息模式。当消费消息这个动作比较耗时时，生产消息的速度会远远大于消息的消费速度。长此以往，消息就会堆积越来越多，无法及时处理。此时就可以使用work 模型：让多个消费者绑定到一个队列，共同消费队列中的消息。队列中的消息一旦消费，就会消失，因此任务是不会被重复执行的。

![image-20230608165654706](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230608165654706.png?lastModify=1714177967)

- P：生产者，任务的发布者。
- C1：消费者-1，领取任务并且完成任务，假设完成速度较慢。
- C2：消费者-2：领取任务并完成任务，假设完成速度快。

在此消息模型中，消息分发给消费者的方式有两种：`轮询方式`、`能者多劳`。

- 轮询分发（默认）：采取一人一条信息的顺序执行来消费消息的。
- 能者多劳：队列给消费效率高的消费者发送更多的消息，给消费效率低的消费者发送更少的消息。

### 2.3.3、发布/订阅模式(Fanout)
这种模式是一种广播式的模式，采用Fanout交换机。在这种模式中，只有一个生产者，多个消费者；一个消费者占用一个消息队列。

消息的发送方（发布者，Publisher）不会直接将消息发送给特定的接收方（订阅者，Subscriber），而是将消息发布到一个broker上。多个对这个主题感兴趣的订阅者可以注册并接收这些消息。这种模式解耦了消息的发布者和订阅者，使得系统的可扩展性和灵活性大大增强。

生产者生产消息 -- > `Fanout交换机`收到消息并==广播==给各个消息队列 --> 消息队列接收消息 --> 消费者消费消息
![image-20230608165621099](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230608165621099.png?lastModify=1714177967)

### 2.3.4、路由模式

路由模式使用的是Direct交换机，是一种定向的发布/订阅模式。生产者将消息发送到直连交换机，并指定一个路由键（Routing key），直连交换机根据路由键将消息转发到与之匹配的队列，每个队列对应一个消费者。
![image-20230608165900911](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230608165900911.png?lastModify=1714177670)

- P：生产者，向Exchange发送消息，发送消息时，会指定一个routing key。
- X：direct交换机，接收生产者的消息，然后把消息递交给 与routing key完全匹配的队列。
- C1：消费者，其所在队列指定了需要routing key 为 error 的消息。
- C2：消费者，其所在队列指定了需要routing key 为 info、error、warning 的消息。

==下面详细讲解下Direct交换机的工作原理==

- `Routing key（路由键）`：消息头部的一个属性（默认为空），交换器根据这个路由键将消息发送到匹配的队列中。
    
- `Binding`：exchange 和 queue 之间的虚拟连接，binding 中可以包含 routing key，Binding 信息被保存到 exchange 中的查询表中，用于 message 的分发依据。
    
- `Binding key（绑定键）`：队列和交换机之间的一个属性，它用于表示队列和交换机之间的绑定关系。根据消息的路由键（routing key）和队列的绑定键（binding key）进行匹配，将消息分发到相应的队列中。
    
- `路由策略`：路由策略是指Exchange在收到生产者发送的消息后依据什么规则把消息转发到一个或多个队列中保存。路由策略与三个因素相关：
    
    - Exchange Type（Exchange的类型）
    - Binding Key（Exchange和Queue的绑定关系）
    - Routing Key & headers（消息的标记信息）

交换机根据消息的`Routing Key`来匹配完全一致的 `Binding Key`完成消息的转发。 生产者在将消息发送给交换机的时候，一般会指定一个`Routing Key`，来指定这个消息的路由规则，而这个`Routing Key`需要与`Exchange Type`及`Binding Key`联合使用才能最终生效。在Exchange Type与Binding Key固定的情况下（一般这些内容都是固定配置好的），我们的生产者就可以在发送消息给Exchange时，通过指定Routing Key来决定消息流向哪里。

> 当一个消息被发送到交换机时，交换机会根据消息的路由键（Routing Key）和绑定键（Binding Key）的匹配情况，将消息路由到一个或多个与之绑定的队列中。如果一个队列与交换机没有建立绑定关系，那么这个队列将无法接收到来自该交换机的消息。


### 2.3.5、Topic模式

Topic消息模式使用的是Topic交换机；在Direct模式的基础上，增加了通配符来进行RoutingKey匹配；

通配符讲解：

- `#`：表示任意数量（零个或者多个）单词
- `*`：表示一个单词
    > routing key与binding key 都是一个句点号 `"."` 分隔的字符串。被句点号`"."`分隔开的每一段独立的字符串称为一个单词
![image-20230608172450535](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20230608172450535.png?lastModify=1714177670)
# 三、进阶部分

![image-20240305100144442](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20240305100144442.png?lastModify=1714177670)

> `以下操作的api都是基于springboot整合rabbitmq项目演示的`

## 3.1、生产者相关的操作
- 根据生产者是否等待服务器返回的结果分为
	- `同步发送`：生产者发送消息后，会等待服务器返回发送结果。适用于重要的消息通知。
	- `异步发送`：生产者在发送消息后，不等待消息发送的确认或处理结果，立即返回继续执行其他任务。RabbitMQ 使用回调机制来处理消息的确认
- 根据生产者同一时间发送消息的数量分为
	- `单个发送`
	- `批量发送`。
  在实际使用过程中，`同步-异步`与`单个-批量`组合使用，一般有如下组合：
	- 单个同步发送

### 3.1.1、同步、异步发送消息
#### 3.1.1.1、同步发送消息

`同步发送消息`指的是在调用发送消息的方法后，发送线程会等待消息被RabbitMQ服务器接收的确认。这意味着在消息发送操作完成并得到确认之前，当前线程会被阻塞，无法执行后续操作。

同步发送消息主要通过==发布确认机制==实现。

>要在RabbitMQ中实现发布确认机制，首先需要在生产者端配置`Publisher Confirm`。这通常涉及到以下几个步骤：
	1. `启用确认模式`：在创建频道 (Channel) 时或之后，需要启用发布确认模式。这可以通过调用 `channel.confirmSelect()` 方法来完成。
	2. `发送消息`：接着，像往常一样发送消息到队列。
	3. `等待确认`：发送消息后，生产者需要等待RabbitMQ的确认回调。确认回调有三种实现方式：
		- `channel.waitForConfirms（）`普通发送方确认模式；
		- `channel.waitForConfirmsOrDie（）`批量确认模式；
		- `channel.addConfirmListener（）`异步监听发送方确认模式；
>
> `发布确认机制`、`同步异步`、`单个发送和批量发送`，这三者之间经常组合出现：
> -  同步单个发送（发布确认机制实现同步+单个发送）
> -  异步单个发送（异步发送 + 单个发送）
> -  异步批量发送（异步发送 + 批量发送）
>（没有同步批量发送消息）


在Spring AMQP中，同步发送消息（确保消息已经被RabbitMQ服务器接收），可以使用`RabbitTemplate`类的`convertAndSend`方法，同时传入`MessagePostProcessor`来处理返回的消息确认（确认消息已被Broker接收）。
````tab
tab: java 
```java
import com.rabbitmq.client.*;

import java.io.IOException;
import java.util.concurrent.TimeoutException;

public class SyncMessageSender {
    private static final String QUEUE_NAME = "sync_queue";

    public static void main(String[] argv) throws IOException, TimeoutException {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        
        try (Connection connection = factory.newConnection();
             Channel channel = connection.createChannel()) {
            
            // 开启发布确认模式
            channel.confirmSelect();

            // 声明队列，如果不存在则创建
            channel.queueDeclare(QUEUE_NAME, true, false, false, null);

            String message = "Hello, this is a synchronous message!";
            channel.basicPublish("", QUEUE_NAME, null, message.getBytes("UTF-8"));

            // 等待确认，这里使用简单的阻塞方法演示
            if (!channel.waitForConfirms()) {
                System.out.println("Message was not confirmed.");
            } else {
                System.out.println("Message has been confirmed.");
            }
        }
    }
}

```
tab:spring 
```java
\\ RabbitMQConfig
@Configuration
public class RabbitConfig {

    @Bean
    public ConnectionFactory connectionFactory() {
        CachingConnectionFactory factory = new CachingConnectionFactory("localhost");
        factory.setPublisherConfirmType(CachingConnectionFactory.ConfirmType.CORRELATED);
        return factory;
    }

    @Bean
    public RabbitTemplate rabbitTemplate(ConnectionFactory connectionFactory) {
        RabbitTemplate rabbitTemplate = new RabbitTemplate(connectionFactory);
        rabbitTemplate.setMandatory(true); // 可选：设置为true时，未路由的消息会触发ReturnCallback
        rabbitTemplate.setConfirmCallback(confirmCallback()); // 设置确认回调
        rabbitTemplate.setReturnCallback(returnCallback()); // 可选：设置返回回调，处理未路由消息
        return rabbitTemplate;
    }

    // 确认回调
    @Bean
    public ConfirmCallback confirmCallback() {
        return (correlationData, ack, cause) -> {
            if (ack) {
                System.out.println("消息发送成功: " + correlationData);
            } else {
                System.out.println("消息发送失败: " + cause);
            }
        };
    }

    // 返回回调
    @Bean
    public ReturnCallback returnCallback() {
        return (message, replyCode, replyText, exchange, routingKey) -> {
            System.out.println("消息未被路由，Exchange: " + exchange + ", RoutingKey: " + routingKey);
        };
    }
}

\\ Producer.java
import org.springframework.amqp.core.AmqpTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

@Service
public class MessageService {

    @Autowired
    private AmqpTemplate rabbitTemplate;

    public boolean sendMessageAndWaitForConfirm(
							    String queueName, 
							    Object message, 
							    long timeoutInSeconds
	) throws InterruptedException {
        final CountDownLatch latch = new CountDownLatch(1);
        final UUID correlationId = UUID.randomUUID();

        // 定义一个确认回调，当消息被确认时，countDown
        rabbitTemplate.setConfirmCallback(
		        (correlationData, ack, cause) -> {
		            if (
			            correlationData != null && 
			            correlationData
				            .getId().equals(correlationId.toString())
					) {
		                if (ack) {
		                    System.out.println("消息发送成功，ID: " + correlationId);
		                } else {
		                    System.out.println("消息发送失败，原因: " + cause);
		                }
		                latch.countDown(); // 无论成功还是失败，都释放计数器
					}
		        }
        );

        // 发送消息，附带correlationData以便在回调中识别
        rabbitTemplate.convertAndSend(
		        queueName, 
		        message, 
		        new CorrelationData(correlationId.toString())
		);

        // 等待确认，超时则中断等待
        boolean awaitResult = latch.await(
			        timeoutInSeconds,
			        TimeUnit.SECONDS
		);
        if (!awaitResult) {
            System.out.println("等待确认超时，ID: " + correlationId);
        }
        return awaitResult;
    }
}
```
````

#### 3.1.1.2、异步发送消息
在Spring AMQP中，异步发送消息意味着发送消息时不阻塞当前线程，而是让消息发送操作在后台线程中执行，完成后通过回调等方式告知结果。

异步实现发送消息有多种方式：
	- `使用spring AMQP的RabbitTemplate + 异步注解`：通过spring框架中的`RabbitTemplate`，可以非常方便地异步发送消息，通过在服务方法上添加`@Async`注解，可以确保发送的消息可以异步执行。
	- `原生客户端手动实现异步+手动创建线程池`：直接使用RabbitMQ的Java客户端库，可以手动创建线程或者线程池来异步发送消息。
	- `结合 RabbitMQ 客户端和 Java 的 CompletableFuture`：可以在发送消息的同时获取一个 Future对象，从而以异步回调或者组合异步操作的方式来处理发送结果。
	- `集成第三方异步框架`：结合其他的Java异步框架，如 Vert.x、Quarkus等，它们内部提供了异步处理机制，可以与 RabbitMQ 客户端集成，实现异步消息发送。
	- `基于Reactor的异步发送`：RabbitMQ 客户端支持 Reactor模式，可以使用 reactor.rabbitmg 中的类进行异步发送。这种方式利用响应式编程模型，提供了更高级别的异步控制能力。

````tab

tab: RabbitTemplate
```java
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class AsyncMessageSender {

	@Autowired
    private RabbitTemplate rabbitTemplate;

	//需要在启动类上添加注解@EnableAsync，表示开启异步处理
    @Async
    public void sendMessage(String queueName, String message) {
        rabbitTemplate.convertAndSend(queueName, message);
        System.out.println("异步发送消息至 " + queueName + ": " + message);
    }
}

```
tab: AsyncRabbitTemplate
```java
@Autowired
private AsyncRabbitTemplate asyncRabbitTemplate;

public void sendMessageAsync(String queueName, String message) {
    ListenableFuture<RabbitMQReply> future = asyncRabbitTemplate.sendAndReceive(queueName, message);
    future.addCallback(result -> {
        System.out.println("收到回复: " + result);
    }, throwable -> {
        System.out.println("发送失败: " + throwable.getMessage());
    });
}

```




tab:原生客户端
```java
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class AsyncRabbitSender {

    public static void main(String[] args) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        // 更多配置...
        
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();

        String queueName = "myQueue";
        String message = "Hello RabbitMQ!";
        
        // 使用线程池异步发送
        java.util.concurrent.ExecutorService executor = java.util.concurrent.Executors.newSingleThreadExecutor();
        executor.submit(
		    () -> {
	            try {
	                channel.basicPublish("", queueName, null, message.getBytes());
	                System.out.println("异步发送消息: " + message + " 到队列: " + queueName);
	            } catch (Exception e) {
	                e.printStackTrace();
	            } finally {
	                try {
	                    channel.close();
	                    connection.close();
	                } catch (Exception ignore) {}
	            }
	        }
        );
        executor.shutdown();
    }
}
```
tab: 使用 CompletableFuture
```java
import java.util.concurrent.CompletableFuture;
import com.rabbitmq.client.*;

public class CompletableFutureExample {

    public static void main(String[] args) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        // 更多配置...
        
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        
        String queueName = "myQueue";
        String message = "Hello via CompletableFuture!";
        
        CompletableFuture.runAsync(() -> {
            try {
                channel.basicPublish(
	                "", 
					queueName, 
					null, 
					message.getBytes()
				);
                System.out.println("消息发送完成");
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                try {
                    channel.close();
                    connection.close();
                } catch (Exception ignore) {}
            }
        });
    }
}

```
tab:
````

### 3.1.2、逐条、批量发送消息

消息的发送可以分为`单个发送`和`批量发送`。
#### 3.1.2.1、逐条发送消息
单个发送消息（也称为逐条发送消息）是指生产者一次发送一条消息。

#### 3.1.2.2、批量发送
Spring-AMQP 提供的批量发送消息，它提供了一个 `MessageBatch` 消息收集器，将发送给**相同 Exchange + RoutingKey 的消息们**，“**偷偷**”收集在一起，当满足条件时候，一次性批量发送提交给 RabbitMQ Broker 。

Spring-AMQP 通过 [BatchingRabbitTemplate](https://github.com/spring-projects/spring-amqp/blob/master/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/core/BatchingRabbitTemplate.java) 提供批量发送消息的功能。如下是三个条件，满足**任一**即会批量发送：

- 【数量】`batchSize` ：超过收集的消息数量的最大条数。
- 【空间】`bufferLimit` ：超过收集的消息占用的最大内存。
- 【时间】`timeout` ：超过收集的时间的最大等待时长，单位：毫秒。😈 不过要注意，这里的超时开始计时的时间，是**以最后一次发送时间为起点**。也就说，每调用一次发送消息，都以当前时刻开始计时，重新到达 `timeout` 毫秒才算超时。

另外，BatchingRabbitTemplate 提供的批量发送消息的能力**比较弱**。对于同一个 BatchingRabbitTemplate 对象来说，**同一时刻只能有一个批次(保证 Exchange + RoutingKey 相同)**，否则会报错。

```java
// RabbitConfig.java  
 ​  
 @Configuration  
 public class RabbitConfig {  
 ​  
     @Bean  
     public BatchingRabbitTemplate batchRabbitTemplate(ConnectionFactory connectionFactory) {  
         // 创建 BatchingStrategy 对象，代表批量策略  
         int batchSize = 16384; // 超过收集的消息数量的最大条数。  
         int bufferLimit = 33554432; // 每次批量发送消息的最大内存  
         int timeout = 30000; // 超过收集的时间的最大等待时长，单位：毫秒  
         BatchingStrategy batchingStrategy = new SimpleBatchingStrategy(
											         batchSize, 
											         bufferLimit, 
											         timeout
											 );  
 ​  
         // 创建 TaskScheduler 对象，用于实现超时发送的定时器  
         TaskScheduler taskScheduler = new ConcurrentTaskScheduler();  
 ​  
         // 创建 BatchingRabbitTemplate 对象  
         BatchingRabbitTemplate batchTemplate = new BatchingRabbitTemplate(
												         batchingStrategy, 
												         taskScheduler
												);  
         batchTemplate.setConnectionFactory(connectionFactory);  
         return batchTemplate;  
     }  
 }

 // DemoProducer.java  
 ​  
 @Component  
 public class DemoProducer {  
 ​  
     @Autowired  
     private BatchingRabbitTemplate batchingRabbitTemplate;  
 ​  
     public void syncSend(Integer id) {  
         // 创建 DemoMessage 消息  
         Demo05Message message = new DemoMessage();  
         message.setId(id);  
         // 同步发送消息  
         batchingRabbitTemplate.convertAndSend(
					         DemoMessage.EXCHANGE, 
					         DemoMessage.ROUTING_KEY, 
					         message
		 );  
     }  
 }
```

> 请注意，虽然`BatchingRabbitTemplate`帮助你在客户端层面实现了批量发送，但RabbitMQ本身仍是以单条消息的形式处理这些批量消息的，即它不支持跨多条消息的事务或原子性批量操作。在RabbitMQ中，每条消息的确认依然是独立的。

==在批量发送消息的基础上进行异步发送呢？==
> 只有`批量异步发送消息`，没有`批量同步发送`。

```java
 @Autowired  
 private BatchingRabbitTemplate batchingRabbitTemplate;  
 ​  
 public void batchAsyncSendMessage(List<String> messages, String queueName) {  
     messages.forEach(message -> {  
         batchingRabbitTemplate.convertAndSend(queueName, message, correlationData -> {  
             // 这里是异步回调，当消息被添加到待发送队列时触发  
             System.out.println("消息已加入批量发送队列: " + message);  
             return null;  
         });  
     });  
 }  
 ​  
 // 或者，如果需要在所有消息都发送完成后进行回调  
 public void batchAsyncSendMessageWithGlobalCallback(List<String> messages, String queueName) {  
     final CountDownLatch latch = new CountDownLatch(messages.size());  
 ​  
     messages.forEach(message -> {  
         batchingRabbitTemplate.convertAndSend(queueName, message, correlationData -> {  
             latch.countDown(); // 每发送一条消息就减一  
             return null;  
         });  
     });  
 ​  
     // 等待所有消息都发送完成  
     try {  
         latch.await(); // 可能需要设置超时时间  
         System.out.println("所有消息已批量异步发送完成");  
     } catch (InterruptedException e) {  
         Thread.currentThread().interrupt();  
         throw new RuntimeException("等待消息发送完成时发生中断", e);  
     }  
 }
```

> `convertAndSend`方法都是非阻塞的，消息被加入到待发送队列后立即返回，由`BatchingRabbitTemplate`内部机制负责批量发送。对于每个消息，你可以提供一个回调函数来跟踪消息是否成功加入待发送队列。而对于整个批量发送操作的完成，可以通过计数器或其他并发控制手段来实现。

### 3.1.3、生产者确认

在使用 RabbitMQ 的时候，可以通过消息持久化操作来解决因为服务器的异常崩溃而导致的消息丢失，除此之外，我们还会遇到一个问题，==当消息的生产者将消息发送出去之后，消息到底有没有正确地到达服务器呢？==如果不进行特殊配置，默认情况下发送消息的操作是不会返回任何信息给生产者的，也就是默认情况下生产者是不知道消息有没有正确地到达服务器。如果在消息到达服务器之前已经丢失，持久化操作也解决不了这个问题，因为消息根本没有到达服务器，何谈持久化？

RabbitMQ针对这个问题，提供了两种解决方式：
- 通过事务机制实现；
- 通过发送方确认 （publisher confirm）机制实现。

#### 3.1.3.1、事务机制实现
RabbitMQ客户端与事务机制有关的方法有三个：
- `channel.txSelect`：用于将当前的信道设置成事务模式；
- `channel.txCommit`：提交事务；
- `channel.txRollback`：事务回滚；

在通过`channel.tx Select`方法开启事务之后，我们便可以发布消息给`RabbitMQ`了，如果事务提交成功，则消息一定到达了`RabbitMQ`中，如果在事务提交执行之前由于`RabbitMQ`异常崩溃或者其他原因抛出异常，这个时候我们便可以将其捕获，进而通过执行`channel.txRollback`方法来实现事务回滚。与此同时可以进行消息重发。

```java
try{  
   channel.txSelect();  
   channel.basicPublish(
			   exchange, 
			   routingKey, 
			   MessageProperties.PERSISTENT_TEXT_PLAIN,
			   msg.getBytes()
   );  
   int result = 1 / 0;  
   channel.txCommit();  
 } catch (Exception e) {  
   e.printStackTrace();  
   channel.txRollback();  
}
```

> 注意这里的RabbitMQ中的事务机制与大多数数据库中的事务概念并不相同，需要注意区分。

但是使用事务机制会“吸干”RabbitMQ的性能，那么有没有更好的方法既能保证消息发送方确认消息已经正确送达，又能基本上不带来性能上的损失呢？从AMQP协议层面来看并没有更好的办法，但是RabbitMQ提供了一个改进方案，即发送方确认机制。

#### 3.1.3.2、发送确认机制实现

生产者将信道设置成`confirm`（确认）模式，所有在该信道上面发布的消息都会被指派一个唯一的ID（从1开始），一旦消息被投递到所有匹配的队列之后，RabbitMQ 就会发送一个确认（Basic.Ack）给生产者（包含消息的唯一 ID），这就使得生产者知晓消息已经正确到达了目的地了。如果消息和队列是可持久化的，那么确认消息会在消息写入磁盘之后发出。

>==发布的消息什么时候被broker确认？==
>- 对于不可路由的消息,broker 将在 exchange 验证消息不会路由到任何队列（发回一个空的队列列表）后发出确认;如果消息被设置为"必需消息"发布,即 BasicPublish() 方法的 "mandatory" 入参为true,那么 BasicReturn 事件将在 BasicAcks 事件之前触发.否定确认 BasicNacks 事件也是如此.
>
>- 对于可路由消息，当所有队列都接受消息时才触发 BasicAcks 事件。对于路由到持久话队列的持久性消息，这意味着持久化到磁盘后才会触发 BasicAcks 事件；对于消息的镜像队列,这意味着所有镜像都已接受该消息后才会触发 BasicAcks 事件.

发布者确认分为：
- `同步单个确认` ：每次发送一条消息后，生产者都会阻塞等待该消息的确认，然后再发送下一条消息。
- `异步单个确认`：每次消息发送后，RabbitMQ会针对每条消息异步地发送确认或否定给生产者，通过回调函数处理每个消息的结果。
- `异步批量确认`：- 生产者可以配置RabbitMQ在一个确认回调中处理多条消息的确认。当设置`basicAck`的`multiple`标志为true时，一个确认可以代表一批消息的成功处理。生产者需要维护消息发送的序列号，以便在回调中正确处理哪些消息被确认。
![[异步批量确认.png]]

> 不存在批量同步确认：`同步确认`和`批量`概念上就存在矛盾。
> - `同步确认`：生产者在发送完消息后会立即等待RabbitMQ的确认响应（线程阻塞）。这意味着生产者在接收到消息确认之前不会继续发送下一条消息。
> - `异步确认`：生产者在发送消息后立即继续发送下一条消息，无需等待每条消息的确认。生产者需要注册一个回调函数，当消息被RabbitMQ确认或否定时，这个回调函数会被调用。

RabbitMQ 回传给生产者的确认消息中的 deliveryTag 包含了确认消息的序号，此外RabbitMQ也可以设置channel.basicAck方法中的multiple参数，表示到这个序号之前的所有消息都已经得到了处理。注意辨别这里的确认和消费时候的确认之间的异同。


> 事务机制在一条消息发送之后会使发送端阻塞，以等待`RabbitMQ` 的回应，之后才能继续发送下一条消息。相比之下，发送方确认机制最大的好处在于它可以是异步的，一旦发布一条消息，生产者应用程序就可以在等信道返回确认的同时继续发送下一条消息，当消息最终得到确认之后，生产者应用程序便可以通过回调方法来处理该确认消息，如果 RabbitMQ 因为自身内部错误导致消息丢失，就会发送一条nack （Basic.Nack）命令，生产者应用程序同样可以在回调方法中处理该nack命令。

生产者通过调用`channel.confirmSelect`方法（即Confirm.Select命令）将信道设置为`confirm`模式，之后RabbitMQ会返回`Confirm.Select-Ok`命令表示同意生产者将当前信道设置为confirm模式。所有被发送的后续消息都被ack或者nack一次，不会出现一条消息既被ack又被nack的情况，并且RabbitMQ也并没有对消息被confirm的快慢做任何保证。



## 3.2、无法路由的消息

消息发送到交换机后，由于各种原因（交换机没有绑定队列、没有匹配的绑定），无法被队列存储起来。对于这种消息，有两种方法：

- 将消息返回给生产者
- 丢弃消息
- 将消息发送给备份交换机
    

### 3.2.1、将消息丢弃或者返回给生产者

`channel.basicPublish` 是 RabbitMQ 客户端 API 中的一个方法，它用于从生产者发送消息到 RabbitMQ 服务器上的一个交换器（Exchange）。通过`mandatory`参数告知`RabbitMQ`，当消息在传递过程中不可到达目的地时，是否将该消息返回给生产者。

- `mandatory=true`：如果交换器无法根据自身的类型和路由键找到一个符合条件的队列，那么RabbitMQ会调用Basic.Return命令将消息返回给生产者
- `mandatory=false`：如果交换器无法根据自身的类型和路由键找到一个符合条件的队列，直接丢弃消息。
```java
 void basicPublish(  
     String exchange,  
     String routingKey,  
     boolean mandatory,  
     BasicProperties props,  
     byte[] body  
 )
```

> 生产者如何获取到没有被正确路由到合适队列的消息呢？
```java
// 创建通道  
Channel channel = connection.createChannel();  
  ​  
// 声明交换机和队列，以及绑定  
channel.exchangeDeclare(EXCHANGE_NAME, "direct", true, false, null);  
channel.queueDeclare(QUEUE_NAME, true, false, false, null);  
channel.queueBind(QUEUE_NAME, EXCHANGE_NAME, ROUTING_KEY);  
  ​  
// 创建ReturnListener实例  
channel.addReturnListener(new ReturnListener() {  
	@Override  
	public void handleReturn(
				int replyCode, 
				String replyText,
				String exchange, 
				String routingKey, 
				AMQP.BasicProperties properties, 
				byte[] body
	) throws IOException {  
	   // 在这里处理未正确路由的消息  
	   String message = new String(body, StandardCharsets.UTF_8);  
	   System.out.println("Message could not be routed: " + message);  
	   // 可以在这里执行错误处理或重新投递逻辑  
	}  
});  
​  
// 发布消息，同时设置mandatory为true  
String message = "Hello RabbitMQ";  
channel.basicPublish(
		EXCHANGE_NAME, 
		ROUTING_KEY, 
		true, 
		MessageProperties.PERSISTENT_TEXT_PLAIN, 
		message.getBytes()
);
```

### 3.2.2、将消息发送给备份交换机

在Spring AMQP中，可以使用RabbitMQ的原生特性——备用交换机（Alternate Exchange, AE）来实现普通交换机的消息传递到备份交换机的功能。要为一个交换机设置备份交换机，需要在声明普通交换机时提供`alternate-exchange`参数，并指定其值为备份交换机的名称。

以下是如何在Spring AMQP的Java配置类中设置这一行为：

```java
 @Configuration  
 public class RabbitConfig {  
 ​  
     @Bean  
     public Exchange backupExchange() {  
         return ExchangeBuilder.fanoutExchange("backupExchange").durable(true).build();  
     }  
 ​  
     @Bean  
     public Exchange mainExchange() {  
         Map<String, Object> args = new HashMap<>();  
         args.put("alternate-exchange", "backupExchange"); // 设置备用交换机名  
         return ExchangeBuilder.directExchange("mainExchange")  
                 .durable(true)  
                 .withArguments(args)  
                 .build();  
     }  
 ​  
     // 如果需要，还可以声明并绑定队列到mainExchange  
     @Bean  
     public Queue myQueue() {  
         return new Queue("myQueue", true);  
     }  
 ​  
     @Bean  
     public Binding binding(Queue myQueue, Exchange mainExchange) {  
         return BindingBuilder.bind(myQueue).to(mainExchange).with("some.routing.key");  
     }  
 }
```

在这个配置中，当消息到达`mainExchange`但无法根据路由键成功路由到任何绑定的队列时，消息会被自动转发到`backupExchange`。`mainExchange`在声明时指定了备用交换机为`backupExchange`。

当然，确保`backupExchange`已经被正确地声明并且存在。此外，实际应用中可能还需要考虑消息在备用交换机上的后续处理，比如是否需要有对应的队列绑定到这个备用交换机上以便存储或消费这些消息。

备份交换机通常配置为`Fanout`类型的交换机，这样它可以将接收到的消息广播到所有与之绑定的队列。这对于审计、监控或者处理异常消息流非常有用，例如：

- 异常处理：当主交换机或队列发生故障时，备份机制可以保证消息得以安全存储或进一步处理。
    
- 日志记录：所有未被正常路由的消息可以被发送到专门的日志队列进行记录。
    
- 警告机制：通过将备份交换机与一个报警队列绑定，可以在消息无法正常路由时及时发出警报。
    

在RabbitMQ中，要为一个交换机设置备份交换机，需要在声明普通交换机时提供`alternate-exchange`参数，并指定其值为备份交换机的名称。

### 3.2.3、总结

- 如果设置的备份交换器不存在，客户端和RabbitMQ服务端都不会有异常出现，此时消息会丢失。（默认情况是丢失消息）
    
- 如果备份交换器没有绑定任何队列，客户端和RabbitMQ服务端都不会有异常出现，此时消息会丢失。
    
- 如果备份交换器没有任何匹配的队列，客户端和RabbitMQ 服务端都不会有异常出现，此时消息会丢失。
    
- 如果备份交换器和mandatory参数一起使用，那么mandatory参数无效。
    

## 3.3、消息相关的概念

有关消息的概念有：过期时间、死信（dead message）、消息的延时发送、优先级

### 3.3.1、过期时间（TTL）

TTL， Time to Live的简称，即过期时间。RabbitMQ可以对消息和队列设置TTL。

目前有两种方法可以设置消息的TTL。第一种方法是通过队列属性设置，队列中所有消息都有相同的过期时间。第二种方法是对消息本身进行单独设置，每条消息的TTL可以不同。如果两种方法一起使用，则消息的TTL以两者之间较小的那个数值为准。消息在队列中的生存时间一旦超过设置的TTL值时，就会变成“死信”（Dead Message） 消费者将无法再收到该消息。

#### 3.3.1.1、设置队列的过期时间

当你希望队列中的所有消息都有相同的过期时间时，可以在声明队列时设置 `x-message-ttl` 参数。以下是在Spring AMQP中声明带有过期时间的队列示例：

 ```java
 @Bean  
 public Queue queueWithTtl() {  
     Map<String, Object> args = new HashMap<>();  
     args.put("x-message-ttl", 60000); // 设置消息过期时间为60秒  
     return new Queue("queueName", true, false, false, args);  
 }
```

或者在RabbitMQ的命令行工具（如rabbitmqctl）或管理界面中设置：

 # 假设队列已经存在，更新其属性  
 rabbitmqctl set_policy TTL_Policy "queueName" '{"message-ttl":60000}' --apply-to queues

这里的 `60000` 表示消息的过期时间，单位为毫秒。

#### 3.3.1.2、设置消息的过期时间

如果希望每条消息有不同的过期时间，可以在发送消息时设置消息属性 `expiration`。在Spring AMQP中：

```java
 import org.springframework.amqp.core.Message;  
 import org.springframework.amqp.core.MessagePostProcessor;  
 import org.springframework.amqp.rabbit.core.RabbitTemplate;  
 ​  
 // ...  
 ​  
 @Autowired  
 private RabbitTemplate rabbitTemplate;  
 ​  
 public void sendMessageWithCustomTtl(String payload, long ttlInMilliseconds) {  
     // 创建一个MessagePostProcessor用于设置消息的过期时间  
     MessagePostProcessor messagePostProcessor = message -> {  
     message.getMessageProperties()
		   .setExpiration(
			   String.valueOf(ttlInMilliseconds)
	       );  
         return message;  
     };  
     // 发送消息，并应用MessagePostProcessor  
     rabbitTemplate.convertAndSend(
		     "yourExchange", 
		     "yourRoutingKey",
		     payload,
		     messagePostProcessor
	 );  
 }  
 ​  
 // 示例调用  
 sendMessageWithCustomTtl("Hello World!", 120000); 
 // 设置这条消息在120秒后过期
```

这里同样是以毫秒为单位设置消息的有效期。

> - 如果同时在队列和消息级别都设置了TTL，消息的实际过期时间将是两者之中较短的一个。当消息过期后，它通常会成为死信，可以根据队列配置被投递到相应的死信交换机（Dead Letter Exchange, DLX）。
>     
> - ==值得注意的是，RabbitMQ并不会实时扫描队列来查找过期消息并立即将其移除。==实际上，只有当消息到达队列头部（即将被消费者取出）时，才会检查其是否已过期。这意味着，即使队列中某个位置的消息已经过期，它也必须等待前面的所有消息都被正常处理后，才能被识别为过期并按照死信策略处理。
>     

### 3.3.2、死信与死信交换机

死信（dead message）是指无法被消费的消息。消息变成死信一般由于以下几种情况：
1. 消息被拒绝 （Basic.Reject/Basic.Nack），并且设置requeue参数为false；
2. 消息过期；
3. 路由的队列满载，消息无法进入队列。
> 死信：无法被消费的消息，和无法路由的消息是有区别的。

当消息在一个队列中变成死信（dead message）之后，被重新发送到另一个交换机中（死信交换机）。绑定在死信交换机的队列就称之为死信队列。

死信交换机的英文名为Dead-Letter-Exchange，简称DLX。DLX也是一个正常的Exchange，和一般的Exchange没有区别，交换机类型根据实际需求来设置。

设置死信交换机和死信队列代码如下：
```java
import org.springframework.amqp.core.Binding;  
import org.springframework.amqp.core.BindingBuilder;  
import org.springframework.amqp.core.DeadLetterExchange;  
import org.springframework.amqp.core.DirectExchange;  
import org.springframework.amqp.core.Queue;  
import org.springframework.amqp.rabbit.annotation.EnableRabbit;  
import org.springframework.context.annotation.Bean;  
import org.springframework.context.annotation.Configuration;  
 ​  
@Configuration  
@EnableRabbit // 开启RabbitMQ支持  
public class RabbitMQConfig {  
	// 1.定义交换机（普通交换机、死信交换机）  
	// 1.1定义死信交换机  
	@Bean  
	public DirectExchange dlx() {  
		return new DirectExchange("deadLetterExchange", true, false);  
	}  
	// 1.2定义其他常规交换机  
	@Bean  
	public DirectExchange regularExchange() {  
		return new DirectExchange("regularExchange", true, false);  
	}  

	// 2. 定义队列（正常队列、死信队列）  
	// 2.1 定义正常队列，并设置死信交换机及其路由键  
	@Bean  
	public Queue normalQueue() {  
		Map<String, Object> args = new HashMap<>();  
		args.put("x-dead-letter-exchange", "deadLetterExchange"); // 死信交换机名  
		args.put("x-dead-letter-routing-key", "routingKeyForDlx"); // 死信路由键（可选，如果不设置则默认使用原消息的routing key）  
		args.put("x-message-ttl", 60000); // 设置消息TTL（可选，用于演示过期后的死信生成）  
		return new Queue("normalQueue", true, false, false, args);  
	}  
	// 2.2 定义死信队列  
	@Bean  
	public Queue deadLetterQueue() {  
		return new Queue("deadLetterQueue", true, false, false);  
	}  
​  
	// 3. 交换机和队列的绑定   
	​  
	// 3.1绑定正常队列到常规交换机  
	@Bean  
	public Binding bindNormalQueueToRegularExchange() {  
		return BindingBuilder.bind(normalQueue())  
			.to(regularExchange())  
			.with("routingKeyForRegularExchange");  
	}  
	// 绑定正常队列到死信交换机（自动由RabbitMQ处理，无需手动绑定）  
	// 3.2 绑定死信队列到死信交换机  
	@Bean  
	public Binding bindDeadLetterQueueToDlx() {  
		return BindingBuilder.bind(deadLetterQueue())  
			.to(dlx())  
			.with("routingKeyForDlx");  
	}  
}
```

> 总结下设置死信队列和死信交换机的步骤：
> 
> 1. 定义死信交换机和普通交换机；
>     
> 2. 定义普通队列和死信队列；定义普通队列的时候，需要为其设置`x-dead-letter-exchange`、`x-dead-letter-routing-key(可选)`属性。
>     

![image-20240427上午100828237](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/9.%20%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/assets/image-20240427%E4%B8%8A%E5%8D%88100828237.png?lastModify=1714182874)

### 3.3.3、消息的延迟发送

`延迟消息`是指当消息被发送后，并不想让消费者立刻拿到消息，而是等待特定的时间后，消费者才能拿到这个消息进行消费。消息的延迟发送需要用到`延迟队列`。在AMQP协议中，或者RabbitMQ本身没有直接支持延迟队列的功能，但是可以通过前面所介绍的DLX和TTL模拟出延迟队列的功能。

### 3.3.4、消息的优先级

## 3.5、消费消息

## 3.6、持久化

所谓持久化，就是RabbitMQ会将内存中的数据(Exchange 交换器，Queue 队列，Message 消息)固化到磁盘，以防异常情况发生时，数据丢失，提高RabbitMQ的可靠性。其中，RabblitMQ的持久化分为三个部分：

1. 交换器(Exchange)的持久化
    
2. 队列(Queue)的持久化
    
3. 消息(Message)的持久化
    

### 3.6.1、交换机持久化

交换机持久化是指将交换机的信息写入磁盘，以便在服务器重启后恢复交换机的状态。

RabbitMQ提供了一个durable参数来设置交换机的持久化，如果为true，那么交换机会在服务器重启后仍然存在。如果为false，那么交换机会在服务器重启后消失，消息的发送方就无法正常发送消息。

设置交换机持久化，需要用到如下方法：

 ```java
 Exchange.DeclareOk exchangeDeclare(String exchange,  
                                    String type,   
                                    boolean durable) throws IOException;  

 ​  
 Exchange.DeclareOk exchangeDeclare(String exchange,   
                                    String type,   
                                    boolean durable,   
                                    boolean autoDelete,  
                                    Map<String, Object> arguments) throws IOException;  
 Exchange.DeclareOk exchangeDeclare(String exchange, String type) throws IOException;  
 Exchange.DeclareOk exchangeDeclare(String exchange,  
                                    String type,  
                                    boolean durable,  
                                    boolean autoDelete,  
                                    boolean internal,  
                                    Map<String, Object> arguments) throws IOException;  
 void exchangeDeclareNoWait(String exchange,  
                            String type,  
                            boolean durable,  
                            boolean autoDelete,  
                            boolean internal,  
                            Map<String, Object> arguments) throws IOException;  
 Exchange.DeclareOk exchangeDeclarePassive(String name) throws IOException;
 ```

- `exchange`：交换机名称
- `type`：交换机类型
- `durable`：交换机是否持久化
- `autoDelete`：假如没有任何队列绑定到交换机上，则删除交换机
- `internal`：指示是否是内部交换机，即仅供内部使用，客户端无法直接发送消息到内部交换机。
- `arguments`：其他参数的映射，你可以在此处指定其他参数。这是一个键值对的映射，键是参数的名称，值是参数的值。

一般情况下，定义交换机使用如下方法：
```java
 //durable为true则开启持久化  
 Exchange.DeclareOk exchangeDeclare(String exchange,  
                                    String type,  
                                    boolean durable)throws IOException
```

- `exchange`：交换机名称
- `type`：交换机类型，常见的类型有：fanout、direct、topic
- `durable`：是否持久化；`true`代表开启持久化，`false`代表不持久化。

### 3.6.2、队列持久化

队列的持久化是通过在声明队列时将durable参数置为true实现的。如果队列不设置持久化，那么在RabbitMQ服务重启之后，相关队列的元数据会丢失，此时数据也会丢失。正所谓“皮之不存，毛将焉附”，队列都没有了，消息又能存在哪里呢？队列的持久化能保证其本身的元数据不会因异常情况而丢失，但是并不能保证内部所存储的消息不会丢失。

```java
Connection connection = connectionFactory.newConnection();  
 Channel channel = connection.createChannel();  
 //第二个参数设置为true，代表队列持久化  
 channel.queueDeclare("queue.persistent.name", true, false, false, null);

Channel类中的queueDeclare的完整定义：

     Queue.DeclareOk queueDeclare(String queue,   
                                  boolean durable,   
                                  boolean exclusive,   
                                  boolean autoDelete,   
                                  Map<String, Object> arguments  
                                 ) throws IOException;
```

- `queue`：队列的名称
- `exclusive`：排他队列，如果一个队列被声明为排他队列，该队列仅对首次申明它的连接可见，并在连接断开时自动删除。这里需要注意三点：
    - 排他队列是基于连接可见的，同一连接的不同信道是可以同时访问同一连接创建的排他队列；
    - ”首次”，如果一个连接已经声明了一个排他队列，其他连接是不允许建立同名的排他队列的，这个与普通队列不同；
    - 即使该队列是持久化的，一旦连接关闭或者客户端退出，该排他队列都会被自动删除的，这种队列适用于一个客户端发送读取消息的应用场景。
- `autoDelete`：自动删除，如果该队列没有任何订阅的消费者，该队列会被自动删除。适用于临时队列。

### 3.6.3、消息的持久化

持久化队列并不代表队列里的消息能持久化；如果要将消息持久化，需要在生产消息的时候对消息进行持久化设置。

设置了队列和消息的持久化，当 RabbitMQ 服务重启之后，消息依旧存在。单单只设置队列特久化，重启之后消息会丢失；单单只设置消息的持久化，重启之后队列消失，继而消息也丢失。单单设置消息持久化而不设置队列的持久化显得毫无意义。

> 尽管告诉 RabbitMQ 将消息保存到磁盘，但是依然存在当消息刚准备存储在磁盘的时候 但是还没有存储完，消息还在缓存的一个间隔点。此时并没有真正写入磁盘。持久性保证并不强，但是对于我们的简单任务队列而言，这已经绰绰有余了。

消息的持久化配置如下：

 ```java
 AMQP.BasicProperties.Builder builder = new AMQP.BasicProperties.Builder();  
 builder.deliveryMode(2);  
 AMQP.BasicProperties properties = builder.build();  
 channel.basicPublish("exchange.persistent",  
                      "persistent",  
                      properties,  
                      "persistent_test_message".getBytes()  
                     );
```

消息的持久化通过`Channel`类中的方法

```java
 void basicPublish(String exchange,  
                   String routingKey,   
                   BasicProperties props,   
                   byte[] body) throws IOException;  
 ​  
 void basicPublish(String exchange,   
                   String routingKey,  
                   boolean mandatory,   
                   BasicProperties props,   
                   byte[] body) throws IOException;  
 ​  
 void basicPublish(String exchange,   
                   String routingKey,   
                   boolean mandatory,   
                   boolean immediate,   
                   BasicProperties props,   
                   byte[] body) throws IOException;  
```
- `exchange`：交换机`exchange`的名称
    
- `routingKey`：routingKey的名称
    
- `body`：发送的消息体
    
- 有关`mandatory`和`immediate`的详细解释可以参考这篇文章：[http://t.csdn.cn/B04kp](http://t.csdn.cn/B04kp)
    
- `BasicProperties props`查看这个
    
    
    
    > `deliveryMode`代表消息是否持久化；`deliveryMode=1`代表不持久化，`deliveryMode=2`代表持久化。
    

### 3.6.4、持久化需要注意的点

可以将所有的消息都设置为持久化，但是这样会严重影响RabbitMQ的性能（随机）。写入磁盘的速度比写入内存的速度慢得不只一点点。对于可靠性不是那么高的消息可以不采用持久化处理以提高整体的吞吐量。在选择是否要将消息持久化时，需要在可靠性和吐吞量之间做一个权衡。

将交换器、队列、消息都设置了持久化之后就能百分之百保证数据不丢失了吗？答案是否定的。

- 从消费者来说，如果在订阅消费队列时将autoAck参数设置为true，那么当消费者接收到相关消息之后，还没来得及处理就宕机了，这样也算数据丢失。这种情况很好解决，将autoAck参数设置为false，并进行手动确认。
    
- 在持久化的消息正确存入 RabbitMQ 之后，还需要有一段时间（虽然很短，但是不可忽视）才能存入磁盘之中。RabbitMQ并不会为每条消息都进行同步存盘的处理，可能仅仅保存到操作系统缓存之中而不是物理磁盘之中。如果在这段时间内RabbitMQ服务节点发生了宕机、重启等异常情况，消息保存还没来得及落盘，那么这些消息将会丢失。这个问题怎么解决呢？这里可以引入RabbitMQ的镜像队列机制，相当于配置了副本，如果主节点（master）在此特殊时间内挂掉，可以自动切换到从节点（slave)，这样有效地保证了高可用性，除非整个集群都挂掉。虽然这样也不能完全保证 RabbitMQ 消息不丢失，但是配置了镜像队列要比没有配置镜像队列的可靠性要高很多，在实际生产环境中的关键业务队列一般都会设置镜像队列。还可以在发送端引入事务机制或者发送方确认机制来保证消息已经正确地发送并存储至RabbitMQ中，前提还要保证在调用channel.basicPublish方法的时候交换器能够将消息正确路由到相应的队列之中。
    

# RabbitMQ实战

## 集成Spring

## 集成SpringBoot

### Spring amqp介绍

Spring AMQP 是对 Spring基于 AMQP 的消息收发解决方案，它是一个抽象层，不依赖于特定的AMQP Broker 实现和客户端的抽象，所以可以很方便地替换。

`spring amqp`有五大组件

- ConnectionFactory：连接工厂的接口，默认实现`CachingConnectionFactory`类
    
- AmqpAdmin：管理RabbitMQ服务的类，用于在RabbitMQ中声明交换机、队列、绑定等资源。
    
- Message：
    
- MessageConvertor
    
- RabbitTemplate
    

#### 1. ConnectionFactory接口

spring amqp中的连接工厂接口，用于创建连接。springboot当中默认使用`CachingConnectionFactory`类

在启动`spring amqp`模块时，springboot会读取`application.yml`或者`application.properties`文件中的信息创建`CachingConnectionFactory`Bean并将其注入到IoC容器中。

#### 2、AmqpAdmin接口

AmqpAdmin接口是管理RabbitMQ中交换机声明、队列声明、绑定声明的接口，实现类只有`RabbitAdmin`。

#### 3. AmqpTemplate接口

`AmqpTemplate` 是 Spring AMQP 中的一个接口，它定义了一系列用于发送和接收消息的方法。

Spring Boot 项目中引入了 Spring Boot Starter AMQP 依赖后，springboot会自动创建`RabbitTemplate`bean并将其注入ioc容器中。

当你需要发送大量消息到RabbitMQ中，如果使用普通的 `RabbitTemplate` 逐条发送消息，可能会降低发送的效率。`BatchRabbitTemplate` 就是为了解决这个问题而设计的，它可以批量发送消息，减少网络开销和连接建立的次数，提高发送消息的效率。

`BatchRabbitTemplate` 并不是 Spring AMQP 的标准组件，而是 Spring AMQP 的扩展功能之一。如果你需要在项目中使用 `BatchRabbitTemplate`，你可能需要额外的配置和依赖，即不能通过`application.yml`文件中设置`BatchRabbitTemplate`的属性。

#### 3. Message类

`Message`是Spring AMQP对消息的封装

#### 4. MessageConvertor接口

- RabbitMQ的消息在网络传输中需要转换成byte[]（字节数组）进行发送，消费者需要对字节数组进行解析
    
- 在SpringAMQP中，消息会被封装为org.springframework.amqp.core.Message对象。消息的序列化和反序列化，就是处理Message的消息体body对象
    - 如果消息已经是byte[]格式，就不需要转换
    - 如果是String，会转换成byte[]
    - 如果是Java对象，会使用JDK序列化将对象转换为byte[]（体积大，效率差）
在调用RabbitTemplate的converAndSend()方法发送消息时，会使用MessageConvertor进行消息的序列化，默认使用SimpleMessageConverter。

#### 5. MessageListener接口

MessageListener 是SpringAMQP 异步消息投递的监听器接口，它只有一个方法onMessage，用于处理消息队列推送来的消息，作用类似于JavaAPI中的Consumer。

在 Spring AMQP 中，几乎都是使用以下两个注解来监听消息：
> - **@RabbitListener**：注解用于标注方法或类，表示该方法或类是一个消息监听器，用于监听指定的队列。
> - **@RabbitHandler**：用于标识消费者端类中的方法，表示该方法用于处理特定类型的消息。  

- `@RabbitListener`标注在类上时，需要与`@RabbitHandler`注解一起使用。
    - `@RabbitHandler`标识在被`@RabbitListener`标识的类的方法上，表示该方法用于处理特定类型的消息。
    - 在同一个类中可以存在多个被 `@RabbitHandler` 注解标注的方法，每个方法可以处理不同类型的消息。
- 标注在方法上时，就不需要使用`@RabbitHandler`注解了。直接让该方法用于消息的监听和处理。
    

### Spring amqp的使用

#### ConnectionFactory的创建

`ConnectionFactory`的创建有两种方式：

- `application.yml`中进行配置
    
    -  ​
        
- 配置类中创建`ConnectionFactory`Bean对象。
    

#### Exchange、Queue、Binding的创建

交换机、队列、绑定的创建既可以在

