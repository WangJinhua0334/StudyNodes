

# 一、部署



# 二、理论讲解



## 2.1 Redis命令









## 2.2 底层结构

Redis 的底层数据结构分为 **基础结构** 和 **组合结构**，每种结构针对特定场景进行了优化。

![image-20250527下午12436863](./assets/image-20250527%E4%B8%8B%E5%8D%8812436863.png)

### 1、简单动态字符串 SDS

Redis 的字符串类型底层实现。结构如下：

``````c
struct sdshdr {
    int len;     // 当前字符串长度
    int free;    // 剩余可用空间
    char buf[];  // 存储实际数据
}
``````

- **`len`**：记录当前字符串的长度，可以直接通过 `len` 获取字符串长度，而不需要像 C 字符串那样通过遍历 `\0` 来计算。
- **`free`**：记录 `buf` 中尚未使用的空间大小，用于优化内存分配和扩容。
- **`buf`**：存储实际的字符串数据，以 `\0` 结尾（兼容 C 字符串的 API）。

![image-20250527下午12840098](./assets/image-20250527%E4%B8%8B%E5%8D%8812840098.png)



![image-20250527下午12511268](./assets/image-20250527%E4%B8%8B%E5%8D%8812511268.png)



> - **预分配**：当字符串被修改时，SDS 会 **预先分配额外的空间**，减少频繁扩容的开销。
> - **惰性释放**：当字符串缩短时，SDS 不会立即释放未使用的内存，而是将 `free` 字段更新，保留空间供后续使用。
> - **二进制安全**：在 Redis 中不仅可以存储 String 类型的数据，也可能存储一些二进制数据。二进制数据并不是规则的字符串格式，其中会包含一些特殊的字符如 '\0'，在 C 中遇到 '\0' 则表示字符串的结束，但在 SDS 中，标志字符串结束的是 len 属性。

### 2、双向链表

双向链表的结构如下：

```c
struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
}


typedef struct list {
    listNode *head;          // 表头节点
    listNode *tail;          // 表尾节点
    unsigned long len;       // 链表长度
    void *(*dup)(void *ptr); // 节点值复制函数
    void (*free)(void *ptr); // 节点值释放函数
    int (*match)(void *ptr, void *key); // 节点值匹配函数
} list;
```



### 3、压缩列表

**压缩列表（Ziplist）** 是一种高效的内存紧凑型数据结构，用于存储少量元素（如列表、哈希表、有序集合等）。它通过连续内存块和变长编码技术显著减少内存占用，是 Redis 优化小数据量场景的核心实现之一。

![image-20250527下午14849712](./assets/image-20250527%E4%B8%8B%E5%8D%8814849712.png)

- **表头**包含以下三个字段：

  - **`zlbytes`**：4 字节，记录整个压缩列表的总长度（包括自身）。

  - **`zltail`**：4 字节，记录最后一个节点（尾部）到压缩列表起始位置的偏移量，便于快速定位尾部节点。

  - **`zllen`**：2 字节，记录压缩列表中节点的数量。当节点数超过 65535 时，需遍历整个列表计算实际数量。

- **中间节点**：每个节点包含以下字段：
  - `prevlen`1 字节或 5 字节，记录前一个节点的长度。
    - 如果前一个节点长度 < 254，用 1 字节存储。
    
    - 如果前一个节点长度 ≥ 254，用 5 字节存储（第一个字节为 `0xFE`，后 4 字节表示实际长度）。
    
  - `encoding`：1~5 字节，定义当前节点值的类型和长度。
    - **整数类型**：如 `int16_t`、`int32_t` 等（1 字节编码）。
    
    - **字符串类型**：根据长度使用不同编码（如 1 字节、2 字节或 5 字节）。
    
  - **`content`**：实际存储的数据（字符串或整数），长度由 `encoding` 决定。
  
- **表尾标志 **：**`zlend`**：1 字节，固定值 `0xFF`（十进制 255），表示压缩列表的结束。

> **压缩列表的“压缩”体现在哪里呢？**
>
> - 压缩列表将所有节点存储在一块 **连续的内存块** 中，无需像双向链表那样为每个节点分配额外的 `prev` 和 `next` 指针（64 位系统下每个指针占 8 字节）。
> - 根据数据类型和大小选择 **最优的编码方式**，避免固定长度的浪费，节点的长度是由后一个节点的`prevlen`字段存储

### 4、快表

**快表（QuickList）** 是 Redis 3.2 引入的一种复合数据结构，结合了 **压缩列表（Ziplist）** 和 **双向链表（LinkedList）** 的优点，旨在解决 Redis 列表（List）类型在内存效率和性能之间的权衡问题。

QuickList 的核心思想是：

- **将多个压缩列表（Ziplist）作为节点**，组成一个双向链表。
- 每个节点（`quicklistNode`）包含一个压缩列表（Ziplist）和元数据信息。
- 压缩列表中的元素可以是整数或字符串，且支持 LZF 算法压缩（可选）。

```java
typedef struct quicklistNode {
    quicklistNode *prev;   // 指向前一个节点
    quicklistNode *next;   // 指向后一个节点
    unsigned char *zl;     // 指向当前节点的 ziplist 或压缩后的 LZF 数据
    unsigned int sz;       // ziplist 的原始大小（压缩前）
    unsigned int count : 16; // 当前 ziplist 中元素的数量
    unsigned int encoding : 2; // 编码方式（RAW=未压缩，LZF=压缩）
    unsigned int container : 2; // 容器类型（默认为 ZIPLIST）
    unsigned int recompress : 1; // 标记是否需要重新压缩
    unsigned int attempted_compress : 1; // 仅用于测试
    unsigned int extra : 10; // 保留字段
} quicklistNode;


typedef struct quicklist {
    quicklistNode *head;   // 指向头节点
    quicklistNode *tail;   // 指向尾节点
    unsigned long count;   // 快表中所有元素的总数
    unsigned int len;      // 快表中节点（ziplist）的数量
    int fill : 16;         // 每个 ziplist 节点的最大容量（元素数或字节数）
    unsigned int compress : 16; // 压缩策略（两端不压缩的节点数）
} quicklist;
```

![image-20250527下午21446938](./assets/image-20250527%E4%B8%8B%E5%8D%8821446938.png)

### 5、跳跃表（skiplist）

跳表（**Skip List**）是一种**基于链表的动态数据结构**，通过引入多级索引来加速查找、插入和删除操作。它的核心思想是通过“分层”的方式，将有序链表的查找效率从 O(n)*O*(*n*) 提升到 **平均 O(log⁡n)\*O\*(log\*n\*)**，性能接近平衡树（如红黑树、AVL树），但实现更简单且更适合并发场景。

sorted set 类型的排序功能便是通过「跳跃列表」数据结构来实现。

跳表由多层链表组成，每一层都是对下一层的“索引”：

- **最底层**：包含所有元素的完整链表（类似普通有序链表）。
- **上层索引**：每层通过“跳跃指针”跳过部分节点，形成稀疏的快速通道。
- **节点结构**：每个节点包含多个层级的指针（`forward`）和一个后退指针（`backward`），用于快速定位和遍历。

![image-20250527下午20352713](./assets/image-20250527%E4%B8%8B%E5%8D%8820352713.png)



### 6、整数集合

 **整数集合（IntSet）** 是一种专门用于存储整数的有序集合结构，是 Redis 集合（Set）数据类型的底层实现之一。它通过紧凑的内存布局和动态编码优化，实现了高效的内存利用和快速的查找、插入、删除操作。以下是对其核心特性和实现的详细讲解：

结构如下：

```java
typedef struct intset {
    uint32_t encoding;  // 编码方式（16位、32位或64位整数）
    uint32_t length;    // 集合中元素的数量
    int8_t contents[];  // 存储元素的数组（实际类型由 encoding 决定）
} intset;
```

> - **紧凑存储**：所有元素存储在一块连续的内存中，避免了指针开销；根据元素的大小动态选择最合适的编码方式，节省内存
>
> - **有序排序**：`contents` 数组中的元素始终按从小到大有序排列

### 7、哈希表

**哈希表（Hash）** 是一种用于存储键值对的数据结构，特别适合存储结构化的对象（如用户信息、商品属性等）。它通过 `HSET`、`HGET`、`HGETALL` 等命令操作，具有高效查询、内存紧凑等优势。以下是 Redis 哈希表的详细讲解：

> redis 的哈希表和Java 中的 hashMap一样，由数组+链表构成（拉链法解决 hash 冲突）。

**哈希表的扩容机制（渐进式扩容机制）**

将扩容操作拆分为多个小步骤，在每次对数据结构的操作（如插入、查询、删除）时，逐步迁移部分数据到新结构中。

![image-20250527下午82457140](./assets/image-20250527%E4%B8%8B%E5%8D%8882457140.png)

## 2.3 数据类型及其操作

以下是 Redis 各种数据类型及其常用操作命令的 Markdown 格式代码块：

### 1. 字符串（String）

#### 操作

```bash
# 设置键值对
SET key value

# 获取键的值
GET key

# 增加键对应的整数值
INCR key

# 减少键对应的整数值
DECR key

# 增加键对应的整数值指定增量
INCRBY key increment

# 减少键对应的整数值指定减量
DECRBY key decrement
```

#### 底层原理

Redis 的 String 实际上是一个 **简单动态字符串（Simple Dynamic String, SDS）** 结构。SDS 是 Redis 自定义的一种数据结构，用于高效地处理字符串。它不仅包含了字符串的内容，还包含了一些额外的信息来优化内存管理和操作效率。

==简单动态字符串（SDS）== ：结构组成：一个 SDS 包含三个主要部分：

- len：记录了 SDS 中已占用的空间长度，即实际字符串的长度。
- free：表示当前分配但未使用的空间大小，方便后续扩展而不需要频繁地重新分配内存。
- buf[]：实际存储字符串内容的数组，以空字符 \0 结尾，兼容 C 字符串函数库。





### 2. 哈希（Hash）

#### 操作

```bash
# 为哈希表中的字段设置值
HSET key field value

# 获取哈希表中指定字段的值
HGET key field

# 同时设置多个字段
HMSET key field1 value1 [field2 value2 ...]

# 获取哈希表中所有字段和值
HGETALL key

# 判断哈希表中是否存在某个字段
HEXISTS key field

# 删除哈希表中的一个或多个字段
HDEL key field1 [field2 ...]
```

#### 底层原理

Hash 在 Redis 中是一种用于存储字段和值之间映射的数据结构，类似于 Java 或者 Python 中的字典（Dictionary）。它非常适合用来表示对象。

**底层实现**：Redis 的 Hash 实现采用了两种不同的编码方式来优化内存使用和性能：

- ziplist（压缩列表）：当 Hash 的元素数量较少且每个键值对都比较小时，Redis 使用 ziplist 来存储。Ziplist 是一种紧凑的数据结构，所有元素被连续地存储在一个块中。
- hashtable（哈希表）：当 Hash 中的元素数量超过配置参数 hash-max-ziplist-entries 或者任一元素大小超过 hash-max-ziplist-value 时，Redis 将转换为 hashtable 形式存储。Hashtable 提供了更好的扩展性和更快的访问速度，但占用更多内存。





### 3. 列表（List）

#### 操作

```bash
# 将一个或多个值插入到列表头部
LPUSH key value1 [value2 ...]

# 将一个或多个值插入到列表尾部
RPUSH key value1 [value2 ...]

# 从列表左侧弹出元素
LPOP key

# 从列表右侧弹出元素
RPOP key

# 获取列表中指定范围内的元素
LRANGE key start stop

# 获取列表长度
LLEN key
```

#### 底层原理











### 4. 集合（Set）

#### 操作

```bash
# 向集合添加一个或多个成员
SADD key member1 [member2 ...]

# 返回集合中的所有成员
SMEMBERS key

# 判断成员是否在集合中
SISMEMBER key member

# 移除集合中的一个或多个成员
SREM key member1 [member2 ...]

# 返回两个集合的交集
SINTER key1 [key2 ...]

# 返回两个集合的并集
SUNION key1 [key2 ...]

# 返回两个集合的差集
SDIFF key1 [key2 ...]
```

#### 底层原理

Set 是一个无序的不重复元素集合，支持集合间的交集、并集、差集等操作。

**底层实现**：同样，Set 也有两种不同的内部编码方式：

- **intset（整数集合）**：如果 Set 中的所有成员都是整数，并且数量不超过 set-max-intset-entries 配置的最大值，那么 Redis 会使用 intset 来存储这些整数。Intset 是一种高效的存储小范围整数的方式。
- **hashtable（哈希表）**：一旦 Set 中包含了非整数类型的成员或者超过了上述限制，Redis 就会切换到 hashtable 来存储数据。Hashtable 能够高效地处理任意类型的元素，并保证集合内的唯一性。



### 5. Sorted Set

#### 操作

```bash
# 添加一个或多个成员到有序集合，或更新已存在成员的分数
ZADD key score1 member1 [score2 member2 ...]

# 按索引范围返回有序集合中的成员
ZRANGE key start stop [WITHSCORES]

# 按分数范围返回有序集合中的成员
ZRANGEBYSCORE key min max [WITHSCORES]

# 移除有序集合中的一个或多个成员
ZREM key member1 [member2 ...]

# 返回有序集合中成员的数量
ZCARD key

# 返回有序集合中指定分数范围内的成员数量
ZCOUNT key min max

# 返回成员的排名（从小到大）
ZRANK key member
```

#### 底层原理

Sorted Set 使用了一种叫做 跳表（Skip List） 加上 哈希表 的组合方式：

- **跳表**：提供了一种快速查找和遍历已排序数据的方法，平均时间复杂度为 O(log N)。跳表允许快速插入、删除以及根据分数或排名获取元素。
- **哈希表**：用于维护成员到分数的映射关系，使得通过成员名查找分数的操作可以在常数时间内完成。



### 6. Bitmaps

```bash
# 对位图中指定偏移量的位设置值（0 或 1）
SETBIT key offset value

# 获取位图中指定偏移量的位的值
GETBIT key offset

# 统计位图中值为 1 的位的数量
BITCOUNT key [start end]
```

### 7. HyperLogLog

```bash
# 将一个或多个元素添加到 HyperLogLog 中
PFADD key element [element ...]

# 返回估算的唯一元素数量
PFCOUNT key

# 合并多个 HyperLogLog 并存储结果
PFMERGE destkey sourcekey1 [sourcekey2 ...]
```

### 8. Geospatial

```bash
# 将指定的地理空间位置（经度、纬度、成员）添加到指定的键
GEOADD key longitude latitude member

# 计算两个成员之间的距离
GEODIST key member1 member2 [unit]

# 获取指定成员的地理位置
GEOPOS key member1 [member2 ...]

# 查询指定位置附近的成员
GEORADIUS key longitude latitude radius unit [WITHDIST] [WITHCOORD] [ASC|DESC]
```

通过以上代码块，你可以方便地将这些命令复制到你的项目文档中，或者直接用于学习和参考。







## 2.4 Redis 持久化

`Redis` 提供了两种主要的持久化方式来将内存中的数据保存到硬盘上，以防止数据丢失。这两种方式分别是 `RDB（Redis DataBase）`和` AOF（Append Only File）`。



### 1、RDB（Redis DataBase）

#### 原理

`RDB` 是一种**快照形式**的持久化方法，它会在指定的时间间隔内生成当前 `Redis` 实例中所有数据集的一个快照，并将其存储在一个 `dump.rdb` 文件中（磁盘）。当满足配置文件中设定的条件时（例如，在过去15分钟内至少有1个键发生变化），`Redis` 会自动触发一次快照操作。

==如果 Redis 非正常关闭（如断电），可能会丢失最后一次快照之后的所有修改，因为 RDB 只在特定时间点创建快照。==  

redis 提供了两个命令来生成 rdb 文件，分别是`save`和`bgsave`（这两个命令都是配置在 `redis.conf`中）

- `save`：在主程序执行`save`命令期间，redis 不能处理其他命令，**线上禁止使用**
- `bgsave`：redis 会`fork`一个子进程出来，让它去进行 `rdb`持久化操作，那么主程序可以接受redis 客户端的命令操作。

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%8850556553.png" style="zoom:45%;" />

> ==RDB 缺点==
>
> - RDB执行间隔时间长,两次RDB之间写入数据有丢失的风险
> - fork子进程,压缩,写出RDB文件都比较耗时

#### 实现

在`redis.conf`中配置

```conf
save 900 1  # 如果900秒内至少有1个键被更改，则执行快照
save 300 10 # 如果300秒内至少有10个键被更改，则执行快照
save 60 10000 # 如果60秒内至少有10000个键被更改，则执行快照
# ----------------- 上述配置，默认触发bgsave持久化----------------

dir /var/lib/redis   // 设置持久化文件存放的位置
dbfilename dump.rdb  // 设置持久化文件的文件名
```

### 2、AOF（Append Only File）

**工作原理**

- AOF 记录服务器接收到的每个==写操作命令==  ，在下次启动时通过重新执行这些命令来重建原始数据集。
- AOF 文件是==以追加的方式写的==  ，这意味着每次对 Redis 数据进行修改的操作都会记录到 AOF 文件中。

**优点**

- **数据更安全**：AOF 提供了比 RDB 更好的数据安全性，因为它可以更细粒度地控制数据的持久化频率。
- **灵活性**：可以根据需要选择不同的同步策略（每秒同步、每次修改同步或不同步）。

**缺点**

- **文件体积较大**：由于 AOF 记录了所有的写操作，因此其文件大小通常大于 RDB 文件。
- **恢复速度较慢**：相比 RDB，AOF 的恢复速度可能会稍慢一些，因为它需要重放整个日志文件。

**同步策略**

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%8851557273.png" alt="image-20250606下午51557273" style="zoom:50%;" />

> 因为是记录命令，AOF文件会比RDB文件大的多。而且AOF会记录对同一个key的多次写操作，但只有最后一次写操作才
> 有意义。有以下两种方案进行优化：
>
> 1. 通过执行`bgrewriteaof`命令，可以让AOF文件执行重写功能，用最少的命令达到相同效果。
>
> ![](./assets/image-20250606%E4%B8%8B%E5%8D%8851737300.png)
>
> 2. Redis会在触发阈值时自动去重写AOF文件。阈值也可以在redis.conf中配置：
>
>    ```conf
>    # AOF文件比上次文件 增长超过多少百分比则触发重写
>    auto-aof-rewrite-percentage 100
>    # AOF文件体积最小多大以上才触发重写
>    auto-aof-rewrite-min-size 64mb
>    ```



> ==既然有RDB了，为什么还需要AOF呢？==
>
> - **减少数据丢失风险**
>    RDB 的快照间隔可能无法满足高可靠性场景的需求。例如，金融交易系统需要尽可能少的数据丢失，AOF 的 `everysec` 策略可以保证最多丢失 1 秒的数据。
>
> - **支持细粒度恢复**
>
>   RDB 只能恢复到最后一次快照，而 AOF 可以通过修改日志文件实现更灵活的恢复。













### 3、混合持久化

从 Redis 4.0 开始，支持 RDB 和 AOF 的混合持久化模式。在这种模式下，AOF 文件不仅包含日志形式的数据，还会定期包含一个 RDB 格式的快照部分，这样可以在一定程度上减少 AOF 文件的大小，并加快恢复速度。



### 4、如何选择？

- **使用场景**：如果你的应用程序对数据完整性和耐久性要求较高，建议启用 AOF；如果对性能要求更高，且能够容忍一定的数据丢失风险，则可以选择 RDB。
- **结合使用**：实际上，很多生产环境会选择同时开启 RDB 和 AOF。这样既可以利用 RDB 的高效性进行快速备份和恢复，也能借助 AOF 提供更好的数据安全性。

通过合理配置这两种持久化方式，可以根据实际需求平衡数据安全性和系统性能。

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%8853056861.png" alt="image-20250606下午53056861" style="zoom:50%;" />



## 2.5、架构

![image-20250606下午120102400](./assets/image-20250606%E4%B8%8B%E5%8D%88120102400.png)

### 1、主从复制

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%8884422832.png" alt="image-20250606下午84422832" />

> **`repl_backlog`**主要用于 **主从复制**，是一个**环形缓冲区**（FIFO），存储主节点最近的写命令。
>
> - 当从节点断线重连时，如果偏移量（`offset`）仍在 `repl_backlog` 范围内，则触发**增量同步（PSYNC）**，否则需要**全量同步（SYNC）**
> - **不涉及磁盘持久化**，纯内存操作，重启后丢失。

> ==主从复制模式中，为什么使用 RDb，而不使用 AOF 呢？==
>
> - **主节点生成同步文件**：主节点生成 RDB 所消耗的性能低
> - **传输过程**：RDB 传输快
> - **从节点加载同步文件**：RDB 文件小，那么加载也快

![image-20250606下午93539508](./assets/image-20250606%E4%B8%8B%E5%8D%8893539508.png)

> 什么时候执行全量同步？
>
> - slave节点第一次连接master节点时
> - slave节点断开时间太久，repL_baklog中的offset已经被覆盖时
>
> 什么时候执行增量同步？
>
> - slave节点断开又恢复，并且在rePLbaklog中能找到offset时

### 2、哨兵模式

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%8894729863.png" alt="image-20250606下午94729863" style="zoom:50%;" />

#### 服务状态监控

![image-20250606下午94913846](./assets/image-20250606%E4%B8%8B%E5%8D%8894913846.png)

> 哨兵既会监控主节点，也会监控从节点。

#### 选举 master

![image-20250606下午94954091](./assets/image-20250606%E4%B8%8B%E5%8D%8894954091.png)

> 选举思路简化：
>
> 1. 筛选出符合要求的 slave 节点
> 2. 根据优先级
> 3. offset越大，优先级越高

#### 故障转移

![image-20250606下午95037123](./assets/image-20250606%E4%B8%8B%E5%8D%8895037123.png)

#### boot项目使用哨兵模式

为了使应用程序能够利用 Redis Sentinel 实现高可用性，需要正确配置 `RedisTemplate` 使用哨兵模式。![image-20250606下午95917719](./assets/image-20250606%E4%B8%8B%E5%8D%8895917719.png)

### 3、分片集群模式

> 主从和哨兵模式可以解决高可用、高并发读的问题，但是依然没有解决这两个问题：
>
> - 海量数据存储问题
> - 高并发写的问题

使用分片集群可以解决上述问题，分片集群特征：

1. 集群中有多个 `master`，每个`master`保存不同的数据
2. 每个`master`都可以有多个`slave`节点
3. `master`之间通过`ping`监测彼此健康状态
4. 客户端请求可以访问集群任意节点，最终都会被转发到正确节点

<img src="./assets/image-20250606%E4%B8%8B%E5%8D%88100629717.png" alt="image-20250606下午100629717" style="zoom: 50%;" />

#### 散列插槽

- **键空间划分**：当一个键需要存储时，Redis首先使用CRC16算法对键名进行计算，并取计算结果的前16384位模作为该键对应的哈希槽编号。这样，每个键都被映射到0到16383之间的某个哈希槽。
- **哈希槽分配**：这16384个哈希槽会被分配给集群中的不同节点。例如，在一个有3个节点的集群中，可能有5461个哈希槽被分配给第一个节点，另外5461个分配给第二个节点，剩下的5462个分配给第三个节点。
- **数据存储**：根据键计算出对应的哈希槽后，Redis会将数据存储到负责该哈希槽的节点上。如果客户端请求的数据不在当前节点，则该节点会返回正确的节点信息给客户端，客户端可以据此直接连接到正确的节点进行操作。



#### 集群伸缩

Redis 集群的伸缩基于 哈希槽（Hash Slot） 的迁移实现。整个集群有 16384 个哈希槽，每个槽对应一个键值对集合。通过将这些槽分配到不同节点，Redis 集群实现了数据的分布式存储和负载均衡。

- 扩容：添加新节点后，将部分哈希槽从现有节点迁移至新节点。
- 缩容：移除节点前，将该节点管理的哈希槽迁移至其他节点。

伸缩过程中，槽迁移是核心操作，确保数据分布的动态调整。



#### 故障转移











## 2.6、分布式锁



### 1、普通锁

> 分布式锁需要拥有以下特性：
>
> 1. 互斥：在任何给定时刻，只有一个客户端可以持有锁；
>
> 2. 无死锁：任何时刻都有可能获得锁，即使获取锁的客户端崩溃；
>
> 3. 容错：只要大多数 `Redis`的节点都已经启动，客户端就可以获取和释放锁。

#### 加锁

通过原子操作`set`和唯一标识符来确保**互斥**和**无死锁**。`set`命令需要结合`nx（not exists）`和`ex（过期时间）`参数实现加锁。

```java
SET lock:resource unique_value NX PX 30000 //原子指令
```

- `unique_value`：唯一标识符，确保不能释放不是自己加的锁。
- `NX`表示不存在的时候，才创建键值对
- 执行命令，返回“ok”表示加锁成功；

> 由于`set`操作的过程中能定义过期时间，避免了加锁操作的原子性问题。





#### 释放锁

解锁操作需要确保释放的是自己加的锁，不能释放别人的锁。

在执行 `DEL` 指令的时候，我们要想办法检查下这个锁是不是自己加的锁再执行删除指令。

```java
// 比对 value 与 唯一标识
if (redis.get("lock:168").equals(random_value)){
   redis.del("lock:168"); //比对成功则删除
 }
```

>  出现了一个问题：这是 `GET + DEL` 指令组合而成的，这里又会涉及到原子性问题。
>
> - 通过`lua`脚本实现

```lua
// lua 代码
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

```java
// 使用 Jedis 客户端
public boolean tryLock(Jedis jedis, String lockKey, String clientId, int expireTime) {
    String result = jedis.set(lockKey, clientId, "NX", "PX", expireTime);
    return "OK".equals(result);
}

public boolean releaseLock(Jedis jedis, String lockKey, String clientId) {
    String luaScript = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";
    Object result = jedis.eval(luaScript, 1, lockKey, clientId);
    return (Long) result == 1L;
}
```

### 2、可重入锁

> **什么是可重入锁？**
>
> 如果一个线程已经持有了某个锁，那么它可以再次获取这个锁而不会被阻塞。
>
> - 可重入锁内部会维护一个计数器来记录获取锁的次数。每次成功获取锁时计数器加一，每次释放锁时计数器减一。只有当计数器归零时，锁才真正被释放，其他等待的线程才能获取到这把锁。
>
> - 锁会跟踪当前持有它的线程。如果另一个线程尝试获取已被占用的锁，则会被阻塞直到锁被释放

Redis String 数据结构无法满足可重入锁，key 表示锁定的资源，value 是客户端唯一标识，可重入没地方放了。

可以使用 Redis hash 结构实现，key 表示被锁的共享资源， hash 结构的 fieldKey 存储客户端唯一标识，fieldKey 的 value 则保存加锁的次数。

<img src="./assets/image-20250606%E4%B8%8A%E5%8D%88104007265.png" style="zoom:50%;" />

#### 加锁

可重入锁加锁的过程中有以下场景需要考虑。

1. 锁已经被 A 客户端获取，客户端 B 获取锁失败。
2. 锁已经被客户端 A 获取，客户端 A 多次执行获取锁操作。
3. 锁没有被其他客户端获取，那么此刻获取锁的客户端可以获取成功。

按照之前的经验，多个操作的原子性可以用 lua 脚本实现。可重入锁加锁 lua 脚本如下。

```lua
if ((redis.call('exists', KEYS[1]) == 0) or
   (redis.call('hexists', KEYS[1], ARGV[2]) == 1)) 
then
    redis.call('hincrby', KEYS[1], ARGV[2], 1);
    redis.call('pexpire', KEYS[1], ARGV[1]);
  return nil;
end;
return redis.call('pttl', KEYS[1]);
```

- `KEYS[1]`是 lockKey 表示获取的锁资源，比如 `lock:168`。

- `ARGV[1]` 表示表示锁的有效时间（单位毫秒）。

- `ARGV[2]` 表示客户端唯一标识，在 Redisson 中使用 `UUID:ThreadID`。

> - 如果当前客户端 **没有持有锁**，但锁不存在或者由自己持有，则尝试加锁。
> - 如果已经持有锁，则增加重入计数（即：支持多次进入同一把锁）。
> - 设置锁的自动过期时间，防止死锁。
> - 如果锁已被其他客户端持有，则返回当前锁的剩余生存时间（`pttl`），表示加锁失败。

#### 解锁

解锁逻辑复杂一些，不仅要保证不能删除别人的锁。还要确保，重入次数为 0 才能解锁。

解锁代码执行方式与加锁类似，三个返回值含义如下。

- 1 代表解锁成功，锁被释放。
- 0 代表可重入次数被减 1。
- `nil` 代表其他线程尝试解锁，解锁失败。



```lua
if (redis.call('hexists', KEYS[1], ARGV[2]) == 0) then
    return nil;
end;
local counter = redis.call('hincrby', KEYS[1], ARGV[2], -1);
if (counter > 0) then
    redis.call('pexpire', KEYS[1], ARGV[1]);
    return 0;
else
    redis.call('del', KEYS[1]);
    return 1;
end;
return nil;
```

- `KEYS[1]`是 lockKey，表示锁的资源，比如 `lock:order:pay`。
- `ARGV[1]`，锁的超时时间。
- `ARGV[2]`，Hash 表的 FieldKey。

首先使用 `hexists` 判断 Redis 的 Hash 表是否存在 `fileKey`，如果不存在则直接返回 `nil`解锁失败。

若存在的情况下，且唯一标识匹配，使用 `hincrby` 对 fileKey 的值 -1，然后判断计算之后可重入次数。当前值 > 0 表示持有的锁存在重入情况，重新设置超时时间，返回值 1；

若值小于等于 0，表明锁释放了，执行 `del`释放锁。

## 2.7、Redisson







## 2.8、布隆过滤器

布隆过滤器（Bloom Filter）是一种空间效率非常高的概率型数据结构，主要用于判断一个元素是否在一个集合中。它的优点是能够以较小的存储代价实现快速查找，并且可以处理海量数据；缺点是有一定的误判率，即可能会错误地认为某个不在集合中的元素实际上在集合中（假阳性），但不会出现假阴性（即如果布隆过滤器说某个元素不在集合中，那它一定不在）。

**初始化**

- 创建一个长度为 m 的位数组（bit array），并将其所有位初始化为0。
- 选择 k 个独立的哈希函数（hash function），这些哈希函数的输出范围均应在 [0, m-1] 之间。

**添加元素**

- 当向布隆过滤器中添加一个元素时，该元素会经过 k 个哈希函数的计算，得到 k 个哈希值。
- 根据这 k 个哈希值，在位数组中标记对应的位置为1（若已经是1，则保持不变）。

**查询元素**

- 当需要查询一个元素是否存在于布隆过滤器中时，同样使用相同的 k 个哈希函数对该元素进行计算。
- 如果所有根据哈希函数计算出的位置上的值均为1，则认为该元素可能存在于集合中（存在假阳性的可能性）。
  如果有任何一个位置上的值为0，则确定该元素肯定不存在于集合中。









# 三、SpringBoot整合