# 一、高并发IO底层原理

## 1.1 io原理

![image-20250419上午101809560](./assets/image-20250419%E4%B8%8A%E5%8D%88101809560.png)

> 内核空间 vs 用户空间

为了避免用户进程直接操作内核，保证内核安全，操作系统将内存（虚拟内存）划分为两部分，一部分是**内核空间（Kernel-Space**），一部分是**用户空间（User-Space）**。 在 Linux系统中，内核模块运行在内核空间，对应的进程处于内核态；而用户程序运行在用户空间，对应的进程处于用户态。

- 操作系统的核心是内核，独立于普通的应用程序，可以访问受保护的内核空间，也有访问底层硬件设备的权限。内核空间总是驻留在内存中，它是为操作系统的内核保留的。

- 应用程序是不允许直接在内核空间区域进行读写，也是不容许直接调用内核代码定义的函数的。每个应用程序进程都有一个单独的用户空间，对应的进程处于用户态，用户态进程不能访问内核空间中的数据，也不能直接调用内核函数的，因此要进行系统调用的时候，就要将进程切换到内核态才能进行。

> 内核缓冲区 vs 用户缓存区

缓冲区的目的，是为了减少频繁地与设备之间的物理交换。计算机的外部物理设备与内存与CPU相比，有着非常大的差距，外部设备的直接读写，涉及操作系统的中断。发生系统中断时，需要保存之前的进程数据和状态等信息，而结束中断之后，还需要恢复之前的进程数据和状态等信息。为了减少底层系统的频繁中断所导致的时间损耗、性能损耗，于是出现了内核缓冲区。

有了内核缓冲区，操作系统会对内核缓冲区进行监控，等待缓冲区达到一定数量的时候，再进行IO设备的中断处理，集中执行物理设备的实际IO操作，通过这种机制来提升系统的性能。至于具体在什么时候执行系统中断（包括读中断、写中断），则由操作系统的内核来决定，应用程序不需要关心。



## 1.2 五种主要的io模型





# 二、Java NIO讲解

## 2.1 概念讲解

在1.4版本之前，Java IO类库是阻塞式IO；从1.4版本开始，引进了新的异步IO库，被称为Java New IO类库，简称为Java NIO。

Java NIO类库的目标，就是要让Java支持非阻塞IO，基于这个原因，更多的人喜欢称Java NIO为非阻塞IO（Non-Block IO），称“老的”阻塞式Java IO为OIO（Old IO）。总体上说，NIO弥补了原来面向流的OIO同步阻塞的不足，它为标准Java代码提供了高速的、面向缓冲区的IO。

Java NIO类库包含以下三个核心组件：

-  Channel（通道）
- Buffer（缓冲区）
- Selector（选择器）

![在这里插入图片描述](./assets/163b0dbf7d0dd5bf43e1380b69e75c85.png)





## 2.2 包解析





### 2.1.1 Buffer

Buffer（缓冲区）本质上是一个内存块（数组），既可以写入数据，也可以从中读取数据。此类与普通的内存块（Java数组）不同的是：NIO Buffer对象，提供了一组比较有效的方法，用来进行写入和读取的交替访问。

#### 1.  重要属性

为了记录读写的状态和属性，Buffer 类额外提供了一些总要的属性，其中有以下三个重要的成员属性：

- capacity：表示内部容量的大小。并不是指内部的内存块 byte[]数组的字节数量，而是指能写入的数据对象的最大限制数量。
  - Buffer类的capacity属性一旦初始化，就不能再改变。原因是什么呢？Buffer类的对象在初始化时，会按照capacity分配内部数组的内存，在数组内存分配好之后，它的大小当然就不能改变了。
  - 一旦写入的对象数量超过了capacity容量，缓冲区就满了，不能再写入了。
- position：表示当前的位置。position属性的值与缓冲区的读写模式有关。在不同的模式下，position属性值的含义是不同的，在缓冲区进行读写的模式改变时，position值会进行相应的调整。
  - 在写入模式下，position的值变化规则如下：
    - 在刚进入到写入模式时，position值为0，表示当前的写入位置为从头开始。
    - 每当一个数据写到缓冲区之后，position会向后移动到下一个可写的位置。
    - 初始的position值为0，最大可写值为`limit`。当position值达到`limit`时，缓冲区就已经无空间可写了。
  - 在读模式下，position的值变化规则如下：
    - 当缓冲区刚开始进入到读取模式时，position会被重置为0。
    - 当从缓冲区读取时，也是从position位置开始读。读取数据后，position向前移动到下一个可读的位置。
    - 在读模式下，limit表示可以读上限。position的最大值，为最大可读上限limit，当position达到limit时，表明缓冲区已经无数据可读。
  - 切换模式：Buffer 类提供了 flip() 方法，用于切换缓冲区的状态，从写模式切换到读模式。通过执行以下两个关键操作实现：
    - 将 `limit` 设置为当前的 `position`：在写模式下，`position` 指向最后一个写入元素之后的位置。调用 `flip()` 后，`limit` 被设置为这个位置，表示缓冲区中有效数据的范围是从 `0` 到 `limit`（不包括 `limit`）。
    - 将 `position` 重置为 `0`：调用 `flip()` 后，`position` 被重置为 `0`，准备从缓冲区的开头开始读取数据。
- limit：读写的限制。在不同的模式下，limit的值的含义是不同的，具体分为以下两种情况：
  - 在写入模式下，limit属性值的含义为可以写入的数据最大上限。在刚进入到写入模式时，limit的值会被设置成缓冲区的capacity容量值，表示可以一直将缓冲区的容量写满。
  - 在读取模式下，limit的值含义为最多能从缓冲区中读取到多少数据。
- mark：读位置或者写位置的一个备份，供后续恢复时使用。在缓冲区操作（读或者写）的过程当中，可以将当前的position的值，临时存入mark属性中；需要恢复的时候，可以再从mark中取出之前的值，恢复到position属性中，然后，后续可以重新从position位置开始处理（读取或者写入）。

![image-20250421下午14639145](./assets/image-20250421%E4%B8%8B%E5%8D%8814639145.png)



#### 2. 重要方法

```java
// 返回缓冲区的容量（capacity）
public final int capacity();

// 返回缓冲区中当前的限制（limit）
public final int limit();

// 设置缓冲区的限制（limit），并返回缓冲区本身
public Buffer limit(int newLimit);

// 返回缓冲区的当前位置（position）
public final int position();

// 设置缓冲区的当前位置（position），并返回缓冲区本身
public Buffer position(int newPosition);

// 返回缓冲区的标记（mark），如果没有设置标记，则返回 -1
public Buffer mark();

// 将缓冲区的 position 重置为之前设置的 mark 值
public Buffer reset();

// 清空缓冲区，将 position 设置为 0，limit 设置为 capacity，并丢弃 mark
public Buffer clear();

// 切换缓冲区为读模式，将 limit 设置为当前 position，然后将 position 设置为 0，并丢弃 mark
public Buffer flip();

// 重绕缓冲区，将 position 设置为 0，并丢弃 mark
public Buffer rewind();

// 返回缓冲区中剩余可操作的数据量（limit - position）
public final int remaining();

// 检查缓冲区是否还有剩余数据（position < limit）
public final boolean hasRemaining();

// 检查缓冲区是否为只读
public abstract boolean isReadOnly();
```

> Buffer 是一个抽象的接口，定义了缓冲区的基本操作（如 capacity()、position()、limit() 等），但它本身并没有定义具体的读写方法（如 put 和 get）

#### 3. 子类

- ByteBuffer：用于存储字节数据；
- CharBuffer：用于存储字符数据；
- ShortBuffer：用于存储Short类型数据；
- IntBuffer：用于存储Int类型数据；
- LongBuffer：用于存储Long类型数据；
- FloatBuffer：用于存储Float类型数据；
- DoubleBuffer：用于存储Double类型数据；









### 2.1.2 Channel

Channel，国内大多翻译成“通道”。Channel和Stream的一个显著的不同是：Stream是单向的，譬如InputStream是单向的只读流，OutputStream是单向的只写流；而Channel是双向的，既可以用来进行读操作，又可以用来进行写操作。

![image-20250419上午105929753](./assets/image-20250419%E4%B8%8A%E5%8D%88105929753.png)

`Channel`只是一个接口，代码如下

```java
public interface Channel extends Closeable {
    public boolean isOpen();
    public void close() throws IOException;
}
```

但是有多个实现类，



NIO中的Channel的主要实现有：

1. FileChannel 用于文件IO操作

2. DatagramChannel 用于`UDP`的IO操作

3. SocketChannel 用于`TCP`的传输操作

4. ServerSocketChannel 用于`TCP`连接监听操作

> - `FileChannel`通道是不能注册到`Selector`中的，后面三个是可以注册`Selector`中的。
> - SocketChannel 与ServerSocketChannel 的区别



#### 1. FileChannel

`FileChannel`是专门操作文件的通道。通过`FileChannel`，既可以从一个文件中读取数据，也可以将数据写入到文件中。特别申明一下，`FileChannel`为阻塞模式，不能设置为非阻塞模式。

##### 1. 获取FileChannel通道

- 通过文件的输入流、输出流获取FileChannel文件通道

  ```java
  //创建一个文件输入流
  FileInputStream fis = new FileInputStream(srcFile);
  //获取文件流的通道
  FileChannel inChannel = fis.getChannel();
  
  //创建一个文件输出流
  FileOutputStream fos = new FileOutputStream(destFile);
  //获取文件流的通道
  FileChannel outchannel = fos.getChannel();
  ```

- 通过RandomAccessFile文件随机访问类，获取FileChannel文件通道实例

  ```java
  // 创建 RandomAccessFile 随机访问对象
  RandomAccessFile rFile = new RandomAccessFile("filename.txt"，"rw");
  //获取文件流的通道（可读可写）
  FileChannel channel = rFile.getChannel();
  ```

##### 2. 读取FileChannel通道

在大部分应用场景，从通道读取数据都会调用通道的int read（ByteBufferbuf）方法，它从通道读取到数据写入到ByteBuffer缓冲区，并且返回读取到的数据量。

```java
RandomAccessFile aFile = new RandomAccessFile(fileName, "rw");
//获取通道（可读可写）
FileChannel channel=aFile.getChannel();
//获取一个字节缓冲区
ByteBuffer buf = ByteBuffer.allocate(CAPACITY);
int length = -1;
//调用通道的 read 方法，读取数据并买入字节类型的缓冲区
while ((length = channel.read(buf)) != -1) {
		//……省略 buf 中的数据处理
}
```

##### 3. 写入FileChannel通道

写入数据到通道，在大部分应用场景，都会调用通道的write（ByteBuffer）方法，此方法的参数是一个ByteBuffer缓冲区实例，是待写数据的来源。write(ByteBuffer)方法的作用，是从ByteBuffer缓冲区中读取数据，然后写入到通道自身，而返回值是写入成功的字节数。

```java
//如果 buf 处于写入模式（如刚写完数据），需要 flip 翻转 buf，使其变成读取模式
buf.flip();
int outlength = 0;
//调用 write 方法，将 buf 的数据写入通道
while ((outlength = outchannel.write(buf)) != 0) {
		System.out.println("写入的字节数：" + outlength);
}
```

##### 4. 关闭通道

当通道使用完成后，必须将其关闭。关闭非常简单，调用close( )方法即可。

```java
//关闭通道
channel.close( );
```

##### 5. 强制刷新到磁盘

在将缓冲区写入通道时，出于性能原因，操作系统不可能每次都实时将写入数据落地（或刷新）到磁盘，完成最终的数据保存。如果在将缓冲数据写入通道时，需要保证数据能落地写入到磁盘，可以在写入后调用一下FileChannel的force()方法。

```java
//强制刷新到磁盘
channel.force(true);
```

#### 2. SocketChannel与ServerSocketChannel





#### 3. DatagramChannel







### 2.1.3 Selector 

在介绍Selector选择器之前，首先介绍一下这个前置的概念：IO事件。

#### 1.  IO事件

什么是IO事件呢？IO事件表示通道某种IO操作已经就绪、或者说已经做好了准备。

例如，如果一个新Channel链接建立成功了，就会在Server Socket Channel上发生一个IO事件，代表一个新连接一个准备好，这个IO事件叫做“接收就绪”事件。再例如，一个Channel通道如果有数据可读，就会发生一个IO事件，代表该连接数据已经准备好，这个IO事件叫做 “读就绪” 事件。

Java NIO将NIO事件进行了简化，只定义了四个事件，这四种事件用SelectionKey的四个常量来表示：

- SelectionKey.OP_CONNECT：表示一个通道已完成或正在尝试完成连接操作
- SelectionKey.OP_ACCEPT：表示一个服务器端的 `ServerSocketChannel` 已准备好接受新的客户端连接请求
- SelectionKey.OP_READ：表示一个通道已准备好被读取数据。当底层缓冲区中有可用数据时，会触发此事件。
- SelectionKey.OP_WRITE：表示一个通道已准备好写入数据。通常情况下，通道总是处于可写状态，因此 `OP_WRITE` 不会经常被注册，除非需要确保写入操作不会阻塞。

> 以上的事件类型常量定义在`SelectionKey`类中。如果选择器要监控通道的多种事件，可以用“按位或”运算符来实现。

#### 2.  Selector

Selector的本质，就是去查询这些IO就绪事件，所以，它的名称就叫做 Selector选择者。

从编程实现维度来说，IO多路复用编程的第一步，是把通道注册到选择器中，第二步则是通过选择器所提供的事件查询（select）方法，查询这些注册的通道是否有已经就绪的IO事件（例如可读、可写、网络连接完成等）。

由于一个选择器只需要一个线程进行监控，所以，我们可以很简单地使用一个线程，通过选择器去管理多个连接通道。

##### 1. SelectionKey

Channel向Selector注册时，会产生一个唯一的SelectionKey，SelectionKey 由Selector 管理，间接实现了 Selector 管理 Channel。

SelectionKey是IO事件的记录者（或存储者），SelectionKey 有两个核心成员，存储着自己关联的Channel上的感兴趣IO事件和已经发生的IO事件。这两个核心成员定义在实现类SelectionKeyImpl中，代码如下：

```java
public class SelectionKeyImpl extends AbstractSelectionKey {
    final SelChImpl channel; //关联的 Channel
    public final SelectorImpl selector; // 关联的 选择键
    private int index;
    private volatile int interestOps; //关联的 Channel 上的感兴趣 IO 事件
    private int readyOps; //已经发生的 IO 事件, 来自关联的 Channel
}
```

##### 2. slectionKeys与keys

`slectionKeys`与`keys`都是用来存储 `SelectionKey` 的

- **`keys()`**：用于查看所有注册到 `Selector` 上的通道，无论它们是否有就绪事件。它适合于监控和调试。
- **`selectedKeys()`**：用于处理当前有就绪事件的通道。应用程序应遍历此集合并处理每个 `SelectionKey`，完成后记得从集合中移除已处理的键。







# 三、Java AIO









# 







