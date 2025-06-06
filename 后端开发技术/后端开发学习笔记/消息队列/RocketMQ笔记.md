# 一、 部署
## 1.1 MacOS安装
在MacOS上安装Apache RocketMQ，你可以遵循以下步骤：

1. **环境准备**:
   - 确保你的MacOS系统已经安装了Java Development Kit (JDK) 1.8或更高版本。可以通过在终端输入 `java -version` 来检查JDK版本。
   - 安装`Homebrew`（如果尚未安装），Homebrew是一个包管理器，可以简化在MacOS上的软件安装过程。在终端中执行以下命令来安装Homebrew：
     ```
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```

2. **下载RocketMQ**:
   - 访问Apache RocketMQ的官方网站或者其GitHub仓库的Release页面，下载最新版本的RocketMQ二进制发行包。通常文件名为`rocketmq-all-x.x.x-bin-release.zip`，其中x.x.x代表版本号。

3. **解压并配置RocketMQ**:
   - 将下载的zip文件解压到一个你想要存放RocketMQ的目录，例如 `/Users/your_username/Documents/RocketMQ`。
   - 在RocketMQ的解压目录下，你需要手动创建一个`logs`目录，因为某些配置文件默认会指向这个目录来存储日志。

4. **修改配置文件**:
   - 进入到解压后的目录中的`conf`文件夹，这里有多个配置文件，主要是`broker.conf`和`namesrv.conf`。
   - 根据需要修改这些配置文件，比如调整内存分配、设置存储路径等。特别是确保`broker.conf`中的`brokerIP1`、namesrvAddr等配置正确指向你的Nameserver地址。

5. **启动Nameserver**:
   - 打开终端，切换到RocketMQ的`bin`目录，然后执行以下命令来启动Nameserver：
     ```
     sh startup.sh -n localhost:9876
     ```
   - 这里`localhost:9876`是Nameserver的默认监听地址和端口，根据你的配置修改。

6. **启动Broker**:
   - 同样在`bin`目录下，执行以下命令来启动Broker：
     ```
     sh startup.sh broker -c ../conf/broker.conf
     ```
   - 确保这里的路径和配置文件名与你的实际情况相符。

7. **验证安装**:
   - 你可以通过查看`logs`目录下的日志文件来确认Nameserver和Broker是否启动成功。
   - 另外，可以通过发送和接收消息的示例程序来进一步验证RocketMQ是否工作正常。
   
## 1.2 Linux安装





## 1.3 Windows安装
在Windows系统上安装Apache RocketMQ，你可以按照以下步骤操作：

### 1. 下载RocketMQ
- 访问[Apache RocketMQ官方网站](https://rocketmq.apache.org/download/)的下载页面，或者直接前往[Apache镜像站](https://archive.apache.org/dist/rocketmq/)选择合适的版本下载。推荐选择最新稳定版，如`rocketmq-all-x.x.x-bin-release.zip`，其中`x.x.x`代表版本号。

### 2. 解压文件
- 将下载的ZIP文件解压缩到一个没有中文和空格的目录中，例如`C:\RocketMQ`。

### 3. 配置环境变量
- 右键点击“此电脑” -> “属性” -> “高级系统设置” -> “环境变量”。
- 新建系统变量：
  - 变量名：`ROCKETMQ_HOME`
  - 变量值：解压后的RocketMQ目录路径，例如`C:\RocketMQ`。

### 4. 启动Nameserver
- 打开命令提示符（CMD）。
- 切换到RocketMQ的`bin`目录，例如：
  ```cmd
  cd C:\RocketMQ\bin
  ```
- 启动Nameserver服务：
  ```cmd
  start mqnamesrv
  ```

### 5. 启动Broker
- 继续在命令提示符中，启动Broker服务，确保先配置好`broker.conf`（位于`conf`目录下），如果需要自动创建主题，可以在启动命令中加入相应参数：
  ```cmd
  start mqbroker -n 127.0.0.1:9876 autoCreateTopicEnable=true
  ```
  其中`127.0.0.1:9876`是Nameserver的地址和端口。

### 6. 验证安装
- 观察命令行输出，确认Nameserver和Broker启动成功，没有错误信息。
- 可以通过编写简单的Java程序或使用RocketMQ提供的命令行工具来发送和接收消息，验证RocketMQ是否工作正常。

### 7. （可选）安装RocketMQ管理控制台
- RocketMQ也提供了Web控制台用于管理和监控，你可以在GitHub上找到相关项目，如`apache/rocketmq-externals`中的`rocketmq-console`，根据项目文档自行部署。

## 1.4 Docker安装
在Docker环境下安装Apache RocketMQ，可以遵循以下步骤：

### 1. 安装Docker
确保你的系统中已经安装了Docker。如果没有，请访问[Docker官网](https://www.docker.com/)根据你的操作系统下载并安装Docker。

### 2. 拉取RocketMQ镜像
打开终端或命令提示符，执行以下命令来拉取最新的RocketMQ镜像。这里以`foxiswho/rocketmq`为例，该镜像是社区维护的一个RocketMQ Docker镜像。

```bash
docker pull foxiswho/rocketmq:latest
```

### 3. 启动Nameserver
接下来，使用以下命令启动Nameserver服务。这将创建一个新的Docker容器并在后台运行它。

```bash
docker run -d --name rmqnamesrv -p 9876:9876 foxiswho/rocketmq:latest sh mqnamesrv
```

### 4. 启动Broker
然后，启动Broker服务，并链接到Nameserver容器。你可能需要调整Broker的配置，因此先创建并配置Broker。

```bash
docker run -d --name rmqbroker --link rmqnamesrv:nameserver -e "JAVA_OPTS=-Drocketmq.broker.ip1=$(docker inspect --format '{{ .NetworkSettings.IPAddress }}' rmqbroker)" foxiswho/rocketmq:latest sh mqbroker -c /opt/rocketmq/conf/broker.conf autoCreateTopicEnable=true
```

注意，上面的命令启用了`autoCreateTopicEnable`，这意味着Broker会自动创建不存在的主题。根据需要调整这个和其他参数。

### 5. 配置与调整
如果你需要修改Broker的配置（比如持久化路径、刷盘策略等），可以通过以下步骤：
- 使用`docker exec -it rmqbroker bash`进入Broker容器。
- 使用文本编辑器（如`vi`或`nano`）修改`/opt/rocketmq/conf/broker.conf`文件。
- 修改完配置后，重启Broker容器以应用新配置。

### 6. （可选）启动RocketMQ Dashboard
若要可视化管理RocketMQ，你可以单独部署RocketMQ Dashboard。这通常需要额外的Docker镜像和配置，具体步骤可参照RocketMQ Dashboard项目的官方文档或Docker Hub页面。

### 7. 验证安装
- 通过命令行工具`mqadmin`或直接编写生产者和消费者程序来测试RocketMQ是否工作正常。
- 访问Nameserver的Web管理界面（如果安装了RocketMQ Dashboard的话）来查看集群状态。


## 1.5、RocketMQ集群
![[RocketMQ架构.png]]

### 1.5.1、数据复制和刷盘策略
![[RocketMQ数据复制与刷盘策略.png]]

#### 1.5.1.1、复制策略
`复制策略`是Broker的Master与Slave间的数据同步方式。分为同步复制与异步复制：
- `同步复制`：消息写入master后，master会等待slave同步数据成功后才向producer返回成功ACK
- `异步复制`：消息写入master后，master立即向producer返回成功ACK，无需等待slave同步数据成功

> 异步复制策略会降低系统的写入延迟，RT变小，提高了系统的吞吐量

#### 1.5.1.2、刷盘策略
刷盘策略指的是broker中消息的落盘方式，即消息发送到broker内存后消息持久化到磁盘的方式。分为同步刷盘与异步刷盘：
- 同步刷盘：当消息持久化到broker的磁盘后才算是消息写入成功。
- 异步刷盘：当消息写入到broker的内存后即表示消息写入成功，无需等待消息持久化到磁盘。

> 1. 异步刷盘策略会降低系统的写入延迟，RT变小，提高了系统的吞吐量。
> 2. 消息写入到Broker的内存，一般是写入到了PageCache。
> 3. 对于异步 刷盘策略，消息会写入到PageCache后立即返回成功ACK。但并不会立即做落盘操作，而是当PageCache到达一定量时会自动进行落盘。


### 1.5.2、Broker集群模式
根据Broker集群中各个节点间关系的不同，Broker集群可以分为以下几类：

#### 1.5.2.1、 单Master
只有一个broker（其本质上就不能称为集群）。这种方式也只能是在测试时使用，生产环境下不能使用，因为存在单点问题。

#### 1.5.2.2、 多Master

broker集群仅由多个master构成，不存在Slave。同一Topic的各个Queue会平均分布在各个master节点上。

- 优点：配置简单，单个Master宕机或重启维护对应用无影响，在磁盘配置为RAID10时，即使机器宕机不可恢复情况下，由于RAID10磁盘非常可靠，消息也不会丢（异步刷盘丢失少量消息，同步刷盘一条不丢），性能最高；
- 缺点：单台机器宕机期间，这台机器上未被消费的消息在机器恢复之前不可订阅（不可消费），消息实时性会受到影响。

> 以上优点的前提是，这些Master都配置了RAID磁盘阵列。如果没有配置，一旦出现某Master宕机，则会发生大量消息丢失的情况。

#### 1.5.1.3、多Master多Slave模式-异步复制

broker集群由多个master构成，每个master又配置了多个slave（在配置了RAID磁盘阵列的情况下，一个master一般配置一个slave即可）。master与slave的关系是主备关系，即master负责处理消息的读写请求，而slave仅负责消息的备份与master宕机后的角色切换

异步复制即前面所讲的复制策略中的异步复制策略，即消息写入master成功后，master立即向producer返回成功ACK，无需等待slave同步数据成功。

该模式的最大特点之一是，当master宕机后slave能够自动切换为master。不过由于slave从master的同步具有短暂的延迟（毫秒级），所以当master宕机后，这种异步复制方式可能会存在少量消息的丢失问题。

> 1. Slave从Master同步的延迟越短，其可能丢失的消息就越少 。 
> 2. 对于Master的RAID磁盘阵列，若使用的也是异步复制策略，同样也存在延迟问题，同样也可能会丢失消息。但RAID阵列的秘诀是微秒级的（因为是由硬盘支持的），所以其丢失的数据量会更少。

#### 1.5.1.4、 多Master多Slave模式-同步双写

该模式是多Master多Slave模式的同步复制实现。所谓同步双写，指的是消息写入master成功后，master会等待slave同步数据成功后才向producer返回成功ACK，即master与slave都要写入成功后才会返回成功ACK，也即双写。

该模式与异步复制模式相比，优点是消息的安全性更高，不存在消息丢失的情况。但单个消息的RT略高，从而导致性能要略低（大约低10%）。

该模式存在一个大的问题：对于目前的版本，Master宕机后，Slave 不会自动切换到Master。

#### 1.5.1.5、最佳实践

一般会为Master配置RAID10磁盘阵列，然后再为其配置一个Slave。即利用了RAID10磁盘阵列的高效、安全性，又解决了可能会影响订阅的问题。

- RAID磁盘阵列的效率要高于Master-Slave集群。因为RAID是硬件支持的。也正因为如此，所以RAID阵列的搭建成本较高。
- 多Master+RAID阵列，与多Master多Slave集群的区别是什么？
	- 多Master+RAID阵列，其仅仅可以保证数据不丢失，即不影响消息写入，但其可能会影响到消息的订阅。但其执行效率要远高于多Master多Slave集群
	- 多Master多Slave集群，其不仅可以保证数据不丢失，也不会影响消息写入。其运行效率要低于多Master+RAID阵列

### 1.5.3、集群搭建（未完成）




# 二、RocketMQ模型讲解

## 2.1、概念模型
![[RocketMQ模型.png]]
### 2.1.1、消息（Message）与消息标识（MessageId）
`消息`是指消息系统所传输信息的物理载体，生产和消费数据的最小单位，每条消息必须属于一个`主题`

每个消息拥有唯一的`MessageId`，且可以携带具有业务标识的Key，以方便对消息的查询。  

不过需要注意的是，`MessageId`有两个：在生产者`send()`消息时会自动生成一个`MessageId（msgId)`，当消息到达`Broker`后，`Broker`也会自动生成一个`MessageId(offsetMsgId)`。`msgId、offsetMsgId`与`key`都称为消息标识。
- `msgId`
	由producer端生成，其生成规则为：  producerIp + 进程pid + MessageClientIDSetter类的ClassLoader的hashCode +  当前时间 + AutomicInteger自增计数器。
- `offsetMsgId`
	由broker端生成，其生成规则为： brokerIp + 物理分区的offset（Queue中的偏移量）。
- `key`
	由用户指定的业务相关的唯一标识。

### 2.1.2、队列（Queue）  与偏移量（Offset）

`队列`是存储消息的物理实体，消息`先进先出`。

一般我们只关心暴露到客户端的 offset。不指定的话，就是指 Message Queue 下面的 ofset。Message queue 是无限长的数组。一条消息进来下标就会涨 1，而这个数组的下标就是 offset。

### 2.1.3、主题（Topic）
`Topic`表示一类消息的集合，每个主题包含若干条消息，每条消息只能属于一个主题，是RocketMQ进行消息订阅的基本单元。

一个生产者可以同时发送多种`Topic`的消息，而一个消费者只对某种特定的`Topic`感兴趣，即只可以订阅和消费一种`Topic`的消息。

### 2.1.4、标签（Tag）
为消息设置的标签，用于同一主题下区分不同类型的消息。来自同一业务单元的消息，可以根据不同的业务目的在同一主题下设置不同的标签。
`Topic`是消息的一级分类，`Tag`是消息的二级分类。

### 2.1.5、分组
在Apache RocketMQ中，**分组**的概念主要体现在两个核心组件上：**消费者分组（Consumer Group）** 和 **生产者组（Producer Group）**。这两个分组的概念分别服务于不同的目的，但都围绕着消息传递的核心机制，旨在提升系统的可扩展性、可靠性和管理便利性。

#### 1、消费者分组
1. **消息分配**：消费者分组是RocketMQ中消费者逻辑组织的方式。同一分组内的消费者会协同工作，共同消费一个或多个Topic的消息。在集群消费模式下，一个Topic的消息只会被该分组内的一个消费者消费，实现负载均衡的同时也确保了消息不被重复消费。而在广播消费模式下，分组内的每个消费者都会收到全部消息，适用于需要每个节点都处理消息的场景。
2. **水平扩展**：通过增加同一个分组内的消费者数量，可以水平扩展消费能力，提升消息处理速度和系统的吞吐量。
3. **高可用**：如果分组内某个消费者实例宕机，其他消费者会继续消费，保障消息处理的连续性。

#### 2、生产者组
1. **负载均衡**：生产者组是生产者实例的逻辑集合，它们发送相同类型的消息到RocketMQ。在RocketMQ 5.x及以后版本，生产者变为匿名模式，不再强制要求设置生产者组，简化了配置。但在早期版本中，同一生产者组内的生产者会将消息均衡地发送到不同的队列（Queue）上，实现生产端的负载均衡。
2. **一致性**：生产者组可以用来保证消息的一致性，尤其是在需要保证消息顺序或事务消息的场景中，同一个组内的生产者会遵循相同的消息发送策略和事务处理逻辑。
分组机制在RocketMQ中扮演着关键角色，它不仅帮助实现了消息的高效、可靠传递，还为系统设计提供了灵活性和可扩展性。通过合理配置消费者和生产者分组，开发者可以构建出既能够应对高并发又具备高可用性的消息驱动架构。

## 2.2、物理模型
![[RocketMQ架构.png]]

### 2.2.1、消息（Message）
消息：生产或消费的数据，对于RocketMQ来说，消息就是字节数组。

### 2.2.2、消息位点
### 2.2.3、主机（Broker）
Broker充当着消息中转角色，负责存储、转发消息。

![[../../Pasted image 20240519191340.png]]


- `Remoting Module`： 整个Broker的实体，负责处理来自clients端的请求。而这个Broker实体则由以下模块构成。
- `Client Manager`：客户端管理器。负责接收、解析客户端（Producer/Consumer）请求，管理客户端。例如，维护Consumer的Topic订订阅信息
- `Store Service`：存储服务。提供方便简单的APl接口，处理消息存储到物理硬盘和消息查询功能。
- `HA Service`：高可用服务，提供Master Broker 和 Slave Broker之间的数据同步功能。
- `Index Service`：索引服务。根据特定的Message key，对投递到Broker的消息进行索引服务，同时也提供根据Message Key对消息进行快速查询的功能。

为了增强Broker性能与吞吐量，Broker一般都是以集群形式出现的。Broker节点集群是一个主从集群，即集群中具有Master与 Slave两种角色。

### 2.2.4、NameServer
`NameServer`是整个RocketMQ的“大脑”，它是RocketMQ的服务注册中心，所以RocketMQ需要先启动`NameServer`再启动`Broker`。

>- `Broker`在启动时向所有`NameServer`注册（主要是服务器地址等），生产者在发送消息之前先从NameServer获取Broker服务器地址列表（消费者一样），然后根据负载均衡算法从列表中选择一台服务器进行消息发送。
>- `NameServer`与每台`Broker`服务保持`长连接`，并间隔30S检查Broker是否存活，如果检测到Broker宕机，则从路由注册表中将其移除。这样就可以实现RocketMQ的高可用。

### 2.2.5、Producer（生产者）
消息发布者，负责生产并发送消息至RocketMQ。

### 2.2.6、Consumer（消费者）
消息订阅者，负责从RocketMQ接收并消费消息。

### 2.2.7、物理架构中的整体运转
1. NameServer先启动
2. Broker启动时向NameServer注册
3. 生产者在发送某个主题的消息之前先从NamerServer获取Broker服务器地址列表（有可能是集群），然后根据负载均衡算法从列表中选择一台Broker进行消息发送。
4. NameServer与每台Broker服务器保持长连接，并间隔30S检测Broker是否存活，如果检测到Broker宕机（使用心跳机制，如果检测超过120S），则从路由注册表中将其移除。
5. 消费者在订阅某个主题的消息之前从NamerServer获取Broker服务器地址列表（有可能是集群），但是消费者选择从Broker中订阅消息，订阅规则由Broker配置决定。



# 三、应用

## 3.1、发送消息
发送消息的行为可以分为：同步、异步

### 3.1.1、同步发送



### 3.1.2、异步发送




## 3.2、存储消息


## 3.3、消费