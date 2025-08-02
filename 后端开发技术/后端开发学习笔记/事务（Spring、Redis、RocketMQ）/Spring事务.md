
Spring事务分为`本地事务`和`分布式事务`。事务是数据库中的概念，保证数据库操作的ACID特性
>`本地事务`：指在一个单一的数据库或资源管理器内执行的操作集合。这些操作要么全部成功完成并提交（commit），要么在遇到错误时全部回滚（rollback），以保证数据的一致性。
>
>`分布式事务`是指跨越多个独立的数据库或资源管理器的操作集合。每个参与的资源管理器都必须同意对数据进行一致性的修改。为了协调这些跨系统的操作，通常使用两阶段提交协议（2PC）或者更先进的补偿机制如SAGA模式。


# 1. 本地事务（一般称为Spring事务）
> 看这篇微信公众号文章即可
> https://mp.weixin.qq.com/s/6tRPXwXnWUW4mVfCdBlkog
>
> 对应的视频：【Spring 事务一网打尽】https://www.bilibili.com/video/BV1Eq4y1R7Ds?p=3&vd_source=26ac1728944c886af9cbbfa262ed938f



## 事务的特性（ACID）

- **原子性（Atomicity）：** 一个事务（transaction）中的所有操作，要么全部完成，要么全部不完成，不会结束在中间某个环节。事务在执行过程中发生错误，会被回滚（Rollback）到事务开始前的状态，就像这个事务从来没有执行过一样。即，事务不可分割、不可约简。
- **一致性（Consistency）：** 在事务开始之前和事务结束以后，数据库的完整性没有被破坏。这表示写入的资料必须完全符合所有的预设约束、触发器、级联回滚等。
- **隔离性（Isolation）：** 数据库允许多个并发事务同时对其数据进行读写和修改，隔离性可以防止多个事务并发执行时由于交叉执行而导致数据的不一致。事务隔离分为不同级别，包括未提交读（Read Uncommitted）、提交读（Read Committed）、可重复读（Repeatable Read）和串行化（Serializable）。
- **持久性（Durability）:** 事务处理结束后，对数据的修改就是永久的，即便系统故障也不会丢失。



# 事务的传播机制

事务的传播机制定义了**事务方法在被其他事务方法调用时，事务如何传播和协调**。当一个事务方法被另一个事务方法调用时，Spring 会根据传播行为决定：

- 是否需要开启新事务。
- 是否加入已有事务。
- 是否挂起已有事务。
- 是否抛出异常。

| **传播行为**         | **描述**                                                     |
| :------------------- | ------------------------------------------------------------ |
| **REQUIRED（默认）** | 默认的Spring事物传播级别，若当前存在事务，则加入该事务，若不存在事务，则新建一个事务 |
| **REQUIRE_NEW**      | 若当前没有事务，则新建一个事务。若当前存在事务，则新建 一个事务，新老事务相互独立。外部事务抛出异常回滚不会影响内部事务的正常提交 |
| **NESTED**           | 如果当前存在事务，则嵌套在当前事务中执行。如果当前没有事务， 则新建一个事务，类似于REQUIRE_NEW |
| **SUPPORTS**         | 支持当前事务，若当前不存在事务，以非事务的方式执行           |
| **SUPPORTED**        | 以非事务的方式执行，若当前存在事务，则把当前事务挂起         |
| **MANDATORY**        | 强制事务执行，若当前不存在事务，则抛出异常                   |
| **NEVER**            | 以非事务的方式执行，如果当前存在事务，则抛出异常             |

假定方法A调用方法B，则：

| **方法B定义的事务类型**                                 | **A方法有事务时**                                            | **A方法无事务** |
| :------------------------------------------------------ | :----------------------------------------------------------- | --------------- |
| @Transactional(propagation = Propagation.REQUIRED)      | B和A事务合并成一个事务                                       | B新建一个事务   |
| @Transactional(propagation = Propagation.REQUIRES_NEW)  | B新建一个事务，和A事务无关，互不影响（A回滚不会影响到B的提交） | B新建一个事务   |
| @Transactional(propagation = Propagation.NESTED)        | B新建一个A的子事务，A回滚会导致B已经提交的事务一起回滚；B回滚不会影响到A | B新建一个事务   |
| @Transactional(propagation = Propagation.SUPPORTS)      | B加入到A事务中                                               | B无事务         |
| @Transactional(propagation = Propagation.NOT_SUPPORTED) | 挂起A事务，B以无事务方式执行                                 | B无事务         |
| @Transactional(propagation = Propagation.MANDATORY)     | B加入到A事务中                                               | B抛异常         |
| @Transactional(propagation = Propagation.NEVER)         | B抛异常                                                      | B无事务         |



## required（默认）





## requires_new

> `requires_new`机制强制创建一个完全独立的新事务，与外部事务完全隔离。
>
> - **独立的数据库连接**：
>   - 每个事务（外部事务和内部事务）使用 不同的数据库连接。
>   - 内部事务提交后，其对数据库的修改会立即生效（即使外部事务尚未提交）。
> - **事务隔离性**：
>   - 内部事务与外部事务 完全隔离，互不干扰。
>   - 外部事务的回滚 不会影响内部事务的提交结果，反之亦然。

| **特性**              | **说明**                                                     |
| --------------------- | ------------------------------------------------------------ |
| **独立性**            | 内部事务与外部事务完全隔离，互不影响。                       |
| **资源隔离**          | 使用不同的数据库连接，避免资源竞争。                         |
| **提交/回滚互不干扰** | 内部事务提交后，修改立即生效；外部事务回滚不会影响内部事务的提交结果。 |
| **适用场景**          | 需要独立事务的操作（如日志记录、异步任务、关键数据备份等）。 |

假设有一个外层方法 `methodA` 和一个内层方法 `methodB`，其中 `methodA` 使用 `REQUIRED` 传播行为，`methodB` 使用 `REQUIRES_NEW` 传播行为：

```java
@Transactional(propagation = Propagation.REQUIRED)
public void methodA() {
    // 外部事务开始
    methodB(); // 调用内部事务
    // 外部事务继续
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
public void methodB() {
    // 内部事务开始（独立于外部事务）
    // 内部事务提交或回滚
}
```

**流程图**：

```
1. methodA 开始外部事务（Transaction A）
2. methodB 被调用：
   a. 挂起 Transaction A（保存其资源）
   b. 创建新事务 Transaction B（绑定新连接）
3. Transaction B 执行完毕：
   a. 提交或回滚 Transaction B
   b. 恢复 Transaction A（恢复资源）
4. Transaction A 继续执行或提交/回滚
```

## nested

### **1. NESTED 的核心原理**
- **共享事务上下文**：
  - 如果当前存在事务（外层事务），`NESTED` 会在该事务中创建一个**嵌套事务**，共享外层事务的数据库连接。
  - 如果当前没有事务，`NESTED` 会退化为 `REQUIRED`，即创建一个新的事务。
- **保存点（Savepoint）**：
  - 嵌套事务通过数据库的 **Savepoint** 机制实现。Spring 在执行嵌套事务时会设置一个保存点。
  - 如果嵌套事务失败并回滚，仅回滚到保存点，外层事务可以继续执行。
  - 如果外层事务失败并回滚，嵌套事务的修改也会被回滚。
- **提交与回滚**：
  - **嵌套事务提交**：嵌套事务的提交不会立即生效，而是将修改标记为“临时提交”，等待外层事务最终提交时一并提交。
  - **嵌套事务回滚**：仅回滚到保存点，不影响外层事务的其他操作。
  - **外层事务回滚**：整个事务（包括嵌套事务的修改）都会被回滚。

---

### **2. NESTED 的工作流程**
假设有一个外层方法 `methodA` 和一个内层方法 `methodB`，其中 `methodA` 使用 `REQUIRED` 传播行为，`methodB` 使用 `NESTED` 传播行为：

```java
@Service
public class OrderService {

    @Transactional(propagation = Propagation.REQUIRED)
    public void methodA() {
        // 外层事务操作
        saveOrder();
        methodB(); // 调用嵌套事务
        // 外层事务继续
    }

    @Transactional(propagation = Propagation.NESTED)
    public void methodB() {
        // 嵌套事务操作
        saveSubOrders();
    }
}
```

**流程图**：
```
1. methodA 开始外层事务（Transaction A）
2. methodB 被调用：
   a. 在 Transaction A 中设置保存点（Savepoint S）
   b. 执行嵌套事务（Transaction B）
3. 如果 methodB 成功提交：
   a. 修改标记为“临时提交”
4. 如果 methodB 失败并回滚：
   a. 回滚到保存点 S，不影响 Transaction A
5. Transaction A 提交或回滚：
   a. 如果提交，Transaction B 的修改一并提交
   b. 如果回滚，Transaction B 的修改也被回滚
```

---

### **3. NESTED 的特点**
| **特性**           | **说明**                                                     |
| ------------------ | ------------------------------------------------------------ |
| **共享连接**       | 嵌套事务与外层事务使用相同的数据库连接，减少资源开销。       |
| **部分回滚**       | 嵌套事务失败时，仅回滚到保存点，外层事务可继续执行。         |
| **依赖外层事务**   | 外层事务回滚时，嵌套事务的修改也会被回滚。                   |
| **数据库支持要求** | 依赖数据库是否支持 Savepoint（如 MySQL InnoDB、PostgreSQL）。 |
| **事务独立性**     | 嵌套事务的提交/回滚不影响外层事务，但外层事务的回滚会影响嵌套事务。 |

---

### **4. 与 REQUIRES_NEW 的区别**
| **对比项**     | **NESTED**                             | **REQUIRES_NEW**                       |
| -------------- | -------------------------------------- | -------------------------------------- |
| **事务独立性** | 依赖外层事务，共享连接。               | 完全独立，使用新连接。                 |
| **回滚行为**   | 外层事务回滚时，嵌套事务也会回滚。     | 外层事务回滚不影响内层事务的提交结果。 |
| **可见性**     | 嵌套事务能看到外层事务的修改。         | 内层事务看不到外层事务的未提交修改。   |
| **资源消耗**   | 资源复用，效率更高。                   | 创建新连接，资源开销较大。             |
| **适用场景**   | 需要部分回滚的复杂业务（如订单拆分）。 | 需要完全隔离的操作（如日志记录）。     |

---

### 7. 示例代码
```java
@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;

    @Transactional(propagation = Propagation.REQUIRED)
    public void updateUser(User user) {
        // 更新主用户信息
        userRepository.updateMainInfo(user);
        try {
            // 嵌套事务更新子信息
            updateSubInfo(user.getSubInfo());
        } catch (Exception e) {
            System.out.println("子信息更新失败，主信息继续");
        }
    }

    @Transactional(propagation = Propagation.NESTED)
    public void updateSubInfo(SubInfo subInfo) {
        // 更新子信息
        if (subInfo.isInvalid()) {
            throw new RuntimeException("子信息无效");
        }
        userRepository.updateSubInfo(subInfo);
    }
}
```

---





## supports



## not_supported



## mandatory



## never









# 2. 分布式事务



