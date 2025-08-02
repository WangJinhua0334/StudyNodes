# 一、集合的分类

## 1. Collection 接口及其子接口

`Collection` 是集合框架的顶层接口之一，表示一组单独的对象（单列集合）。它主要包括以下子接口和实现类：

- **List**：有序集合，允许重复元素，实现类：`ArrayList`、`LinkedList`、`Vector`、`Stack`。
- **Set**：不允许重复元素的集合，实现类：`HashSet`、`LinkedHashSet`、`TreeSet`。
- **Queue**：队列，通常用于先进先出（FIFO）的操作，实现类：`LinkedList`、`PriorityQueue`、`ArrayDeque`。

特点：

- `Collection` 是单列集合的根接口。
- 主要操作：添加、删除、遍历、判断包含等。
- 不支持键值对存储。

## 2. Map 接口

`Map` 是集合框架中另一个重要的顶层接口，表示键值对的集合（双列集合）。它的主要实现类包括：

- **HashMap**：基于哈希表实现，无序。
- **LinkedHashMap**：基于哈希表和链表实现，按插入顺序排序。
- **TreeMap**：基于红黑树实现，按键的自然顺序或自定义比较器排序。
- **Hashtable**：线程安全的哈希表（已过时）。
- **ConcurrentHashMap**：线程安全的高效哈希表。

特点：

- `Map` 是键值对的集合，键唯一，值可以重复。
- 主要操作：添加键值对、删除键值对、根据键获取值、遍历键值对等。
- 不属于`Collection`体系。











# 二、容器的原理讲解

## 2.1 List接口及其实现类

### 2.1.1 List接口

`List` 允许存储重复的元素，并且会按照元素插入的顺序进行维护（可以是插入顺序或特定排序规则）。

```java
// List接口的主要方法

// 添加元素
boolean add(E e); // 在列表末尾添加元素
void add(int index, E element); // 在指定位置插入元素

// 获取元素
E get(int index); // 返回指定索引处的元素

// 修改元素
E set(int index, E element); // 替换指定索引处的元素，并返回被替换的元素

// 删除元素
E remove(int index); // 删除指定索引处的元素，并返回被删除的元素
boolean remove(Object o); // 删除列表中首次出现的指定元素（按值）

// 判断是否包含某个元素
boolean contains(Object o); // 判断列表是否包含指定元素

// 获取列表大小
int size(); // 返回列表中的元素数量

// 判断列表是否为空
boolean isEmpty(); // 判断列表是否为空

// 查找元素索引
int indexOf(Object o); // 返回指定元素首次出现的索引，若不存在则返回 -1
int lastIndexOf(Object o); // 返回指定元素最后一次出现的索引，若不存在则返回 -1

// 清空列表
void clear(); // 移除列表中的所有元素

// 转换为数组
Object[] toArray(); // 将列表转换为一个 Object 数组
<T> T[] toArray(T[] a); // 将列表转换为指定类型的数组

// 子列表
List<E> subList(int fromIndex, int toIndex); // 返回从 fromIndex（包含）到 toIndex（不包含）范围内的子列表视图

// 批量操作
boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到列表末尾
boolean addAll(int index, Collection<? extends E> c); // 从指定位置开始，将指定集合中的所有元素插入到列表中
boolean removeAll(Collection<?> c); // 移除列表中包含在指定集合中的所有元素
boolean retainAll(Collection<?> c); // 仅保留列表中包含在指定集合中的元素，其他元素全部移除
```



### 2.1.2 ArrayList类

`ArrayList` 是 Java 集合框架中 `List` 接口的一个实现类，位于 `java.util` 包中。它基于动态数组实现，具有以下特点：

1. **有序性**：元素按照插入顺序存储（尾插法）。
2. **可重复性**：允许存储重复的元素。
3. **动态扩容**：内部数组会自动扩容，默认情况下容量增长为原来的 1.5 倍。
4. **随机访问**：支持通过索引快速访问元素，时间复杂度为 O(1)。
5. **线程不安全**：`ArrayList` 不是线程安全的，如果需要线程安全的列表，可以使用 `Collections.synchronizedList` 或 `CopyOnWriteArrayList`。

内部方法有：

```java
// ArrayList 类的主要方法

// 构造方法
ArrayList(); // 创建一个空的 ArrayList，默认初始容量为 10
ArrayList(int initialCapacity); // 创建一个指定初始容量的 ArrayList
ArrayList(Collection<? extends E> c); // 使用指定集合初始化 ArrayList

// 添加操作
boolean add(E e); // 在列表末尾添加元素
void add(int index, E element); // 在指定位置插入元素

// 获取操作
E get(int index); // 返回指定索引处的元素

// 修改操作
E set(int index, E element); // 替换指定索引处的元素，并返回被替换的元素

// 删除操作
E remove(int index); // 删除指定索引处的元素，并返回被删除的元素
boolean remove(Object o); // 删除列表中首次出现的指定元素（按值）

// 判断操作
boolean contains(Object o); // 判断列表是否包含指定元素
boolean isEmpty(); // 判断列表是否为空

// 查找操作
int indexOf(Object o); // 返回指定元素首次出现的索引，若不存在则返回 -1
int lastIndexOf(Object o); // 返回指定元素最后一次出现的索引，若不存在则返回 -1

// 大小操作
int size(); // 返回列表中的元素数量

// 清空操作
void clear(); // 移除列表中的所有元素

// 转换操作
Object[] toArray(); // 将列表转换为一个 Object 数组
<T> T[] toArray(T[] a); // 将列表转换为指定类型的数组

// 子列表操作
List<E> subList(int fromIndex, int toIndex); // 返回从 fromIndex（包含）到 toIndex（不包含）范围内的子列表视图

// 批量操作
boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到列表末尾
boolean addAll(int index, Collection<? extends E> c); // 从指定位置开始，将指定集合中的所有元素插入到列表中
boolean removeAll(Collection<?> c); // 移除列表中包含在指定集合中的所有元素
boolean retainAll(Collection<?> c); // 仅保留列表中包含在指定集合中的元素，其他元素全部移除

// 迭代器操作
Iterator<E> iterator(); // 返回列表的迭代器
ListIterator<E> listIterator(); // 返回列表的列表迭代器
ListIterator<E> listIterator(int index); // 从指定位置开始返回列表的列表迭代器

// 克隆操作
Object clone(); // 返回 ArrayList 的浅拷贝
```













### 2.1.3 LinkedList 类

`LinkedList` 是 Java 集合框架中 `List` 接口的一个实现类，位于 `java.util` 包中。`LinkedList` 实现了 `Deque` 接口，可以用作栈或队列。具有以下特点：

1. **有序性**：元素按照插入顺序存储。
2. **可重复性**：允许存储重复的元素。
3. **动态结构**：链表结构不需要连续的内存空间，因此插入和删除操作效率较高。
4. **随机访问性能差**：由于底层是链表，随机访问元素需要从头或尾遍历，时间复杂度为 O(n)。
5. **线程不安全**：`LinkedList` 不是线程安全的，如果需要线程安全的列表，可以使用 `Collections.synchronizedList` 或其他线程安全的实现类。

内部的方法有：

```java
// LinkedList 类的主要方法

// 构造方法
LinkedList(); // 创建一个空的 LinkedList
LinkedList(Collection<? extends E> c); // 使用指定集合初始化 LinkedList

// 添加操作
boolean add(E e); // 在列表末尾添加元素
void add(int index, E element); // 在指定位置插入元素
boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到列表末尾
boolean addAll(int index, Collection<? extends E> c); // 从指定位置开始，将指定集合中的所有元素插入到列表中
void addFirst(E e); // 在列表开头添加元素
void addLast(E e); // 在列表末尾添加元素

// 获取操作
E get(int index); // 返回指定索引处的元素
E getFirst(); // 返回列表的第一个元素
E getLast(); // 返回列表的最后一个元素

// 修改操作
E set(int index, E element); // 替换指定索引处的元素，并返回被替换的元素

// 删除操作
E remove(int index); // 删除指定索引处的元素，并返回被删除的元素
boolean remove(Object o); // 删除列表中首次出现的指定元素（按值）
E removeFirst(); // 删除并返回列表的第一个元素
E removeLast(); // 删除并返回列表的最后一个元素
boolean removeFirstOccurrence(Object o); // 删除列表中首次出现的指定元素
boolean removeLastOccurrence(Object o); // 删除列表中最后一次出现的指定元素

// 判断操作
boolean contains(Object o); // 判断列表是否包含指定元素
boolean isEmpty();  // 判断列表是否为空

// 查找操作
int indexOf(Object o); // 返回指定元素首次出现的索引，若不存在则返回 -1
int lastIndexOf(Object o); // 返回指定元素最后一次出现的索引，若不存在则返回 -1

// 大小操作
int size(); // 返回列表中的元素数量

// 清空操作
void clear(); // 移除列表中的所有元素

// 转换操作
Object[] toArray(); // 将列表转换为一个 Object 数组
<T> T[] toArray(T[] a); // 将列表转换为指定类型的数组

// 子列表操作
List<E> subList(int fromIndex, int toIndex); // 返回从 fromIndex（包含）到 toIndex（不包含）范围内的子列表视图

// 双端队列操作（Deque 接口支持）
void push(E e); // 将元素压入栈顶（等同于 addFirst）
E pop(); // 弹出栈顶元素（等同于 removeFirst）
E peek(); // 检索但不移除栈顶元素（等同于 getFirst）
E peekFirst(); // 检索但不移除第一个元素
E peekLast(); // 检索但不移除最后一个元素
boolean offer(E e); // 将指定元素添加到队列末尾（等同于 add）
E poll(); // 检索并移除队列头部元素（等同于 removeFirst）
E pollFirst(); // 检索并移除第一个元素
E pollLast(); // 检索并移除最后一个元素
```

### 2.1.4 Vector类

`Vector` 是 Java 集合框架中 `List` 接口的一个实现类，位于 `java.util` 包中。它基于动态数组实现，类似于 `ArrayList`，但与 `ArrayList` 不同的是，`Vector` 是线程安全的（所有方法都被声明为 `synchronized`）。由于其线程安全性，性能通常比 `ArrayList` 略低。

Vector 的特点

1. **有序性**：元素按照插入顺序存储。
2. **可重复性**：允许存储重复的元素。
3. **动态扩容**：内部数组会自动扩容，默认情况下容量增长为原来的 2 倍。
4. **线程安全**：`Vector` 的所有方法都是同步的，适合多线程环境下的操作。
5. **随机访问**：支持通过索引快速访问元素，时间复杂度为 O(1)。

内部的方法有：

```java
// Vector 类的主要方法

// 构造方法
Vector(); // 创建一个空的 Vector，默认初始容量为 10
Vector(int initialCapacity); // 创建一个指定初始容量的 Vector
Vector(int initialCapacity, int capacityIncrement); // 创建一个指定初始容量和扩容增量的 Vector
Vector(Collection<? extends E> c); // 使用指定集合初始化 Vector

// 添加操作
boolean add(E e); // 在列表末尾添加元素
void add(int index, E element); // 在指定位置插入元素
boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到列表末尾
boolean addAll(int index, Collection<? extends E> c); // 从指定位置开始，将指定集合中的所有元素插入到列表中
void addElement(E obj); // 在末尾添加元素（遗留方法）
void insertElementAt(E obj, int index); // 在指定位置插入元素（遗留方法）

// 获取操作
E get(int index); // 返回指定索引处的元素
E elementAt(int index); // 返回指定索引处的元素（遗留方法）
E firstElement(); // 返回第一个元素
E lastElement(); // 返回最后一个元素

// 修改操作
E set(int index, E element); // 替换指定索引处的元素，并返回被替换的元素
void setElementAt(E obj, int index); // 替换指定索引处的元素（遗留方法）

// 删除操作
E remove(int index); // 删除指定索引处的元素，并返回被删除的元素
boolean remove(Object o); // 删除列表中首次出现的指定元素（按值）
void removeAllElements(); // 移除所有元素（遗留方法）
boolean removeElement(Object obj); // 删除指定元素（按值，遗留方法）
void removeElementAt(int index); // 删除指定索引处的元素（遗留方法）

// 判断操作
boolean contains(Object o); // 判断列表是否包含指定元素
boolean isEmpty(); // 判断列表是否为空

// 查找操作
int indexOf(Object o); // 返回指定元素首次出现的索引，若不存在则返回 -1
int indexOf(Object o, int index); // 从指定索引开始查找指定元素首次出现的索引
int lastIndexOf(Object o); // 返回指定元素最后一次出现的索引，若不存在则返回 -1
int lastIndexOf(Object o, int index); // 从指定索引开始反向查找指定元素最后一次出现的索引

// 大小操作
int size(); // 返回列表中的元素数量
int capacity(); // 返回当前容量（即内部数组的大小）

// 清空操作
void clear(); // 移除列表中的所有元素

// 转换操作
Object[] toArray(); // 将列表转换为一个 Object 数组
<T> T[] toArray(T[] a); // 将列表转换为指定类型的数组

// 子列表操作
List<E> subList(int fromIndex, int toIndex); // 返回从 fromIndex（包含）到 toIndex（不包含）范围内的子列表视图

// 迭代器操作
Iterator<E> iterator(); // 返回列表的迭代器
ListIterator<E> listIterator(); // 返回列表的列表迭代器
ListIterator<E> listIterator(int index); // 从指定位置开始返回列表的列表迭代器

// 克隆操作
Object clone(); // 返回 Vector 的浅拷贝
```

## 2.2  Set接口及其实现类

### 2.2.1 Set 接口简介

`Set` 是 Java 集合框架中的一个接口，位于 `java.util` 包中。它继承自 `Collection` 接口，并具有以下特点：

1. 无序性：`Set` 中的元素没有固定的顺序（某些实现类如 `LinkedHashSet` 会维护插入顺序）。

2. 不可重复性：`Set` 不允许存储重复的元素。如果尝试添加重复的元素，操作将被忽略。使用 `equals` 和 `hashCode` 方法来判断元素是否重复。

3. 常用实现类：

   - `HashSet`：基于哈希表实现，不保证元素的顺序，性能较高。
   - `LinkedHashSet`：基于哈希表和链表实现，维护插入顺序。
   - `TreeSet`：基于红黑树实现，元素按照自然顺序或自定义排序规则排序。

   接口的内部方法有：

   ```java
   // 添加操作
   boolean add(E e); // 如果 Set 中尚未包含指定元素，则将其添加到集合中
   
   // 删除操作
   boolean remove(Object o); // 如果存在指定元素，则从集合中移除该元素
   
   // 判断操作
   boolean contains(Object o); // 判断集合是否包含指定元素
   boolean isEmpty(); // 判断集合是否为空
   
   // 大小操作
   int size(); // 返回集合中的元素数量
   
   // 清空操作
   void clear(); // 移除集合中的所有元素
   
   // 批量操作
   boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到当前集合中
   boolean removeAll(Collection<?> c); // 移除当前集合中包含在指定集合中的所有元素
   boolean retainAll(Collection<?> c); // 仅保留当前集合中包含在指定集合中的元素
   
   // 转换为数组
   Object[] toArray(); // 将集合转换为一个 Object 数组
   <T> T[] toArray(T[] a); // 将集合转换为指定类型的数组
   
   // 迭代器操作
   Iterator<E> iterator(); // 返回集合的迭代器
   ```

   

### 2.2.2  HashSet 类

`HashSet` 是 Java 集合框架中 `Set` 接口的一个实现类，位于 `java.util` 包中。它基于哈希表（`HashMap`）实现，具有以下特点：

1. **基于哈希表实现**：
   - `HashSet` 内部使用 `HashMap` 存储数据，元素作为 `HashMap` 的键，值是一个固定的占位对象（`PRESENT`）。
   - 插入、删除和查找操作依赖于哈希函数和哈希表结构。
2. **不可重复性**：
   - 通过 `equals` 和 `hashCode` 方法判断元素是否重复。
   - 如果两个对象的 `hashCode` 相同且通过 `equals` 比较相等，则它们不能同时存在于 `HashSet` 中。
3. **无序性**：
   - 元素的存储顺序与插入顺序无关，具体顺序取决于哈希表的内部实现。
   - 如果需要维护插入顺序，可以使用 `LinkedHashSet`。
4. **动态扩容**：当哈希表的负载因子（`load factor`）超过阈值时，`HashSet` 会自动扩容，重新分配内存并重新计算哈希值。

```java
// 构造方法
HashSet(); // 创建一个空的 HashSet，默认初始容量为 16，加载因子为 0.75
HashSet(int initialCapacity); // 创建一个指定初始容量的 HashSet，默认加载因子为 0.75
HashSet(int initialCapacity, float loadFactor); // 创建一个指定初始容量和加载因子的 HashSet
HashSet(Collection<? extends E> c); // 使用指定集合初始化 HashSet

// 添加操作
boolean add(E e); // 如果 Set 中尚未包含指定元素，则将其添加到集合中

// 删除操作
boolean remove(Object o); // 如果存在指定元素，则从集合中移除该元素

// 判断操作
boolean contains(Object o); // 判断集合是否包含指定元素
boolean isEmpty(); // 判断集合是否为空

// 大小操作
int size(); // 返回集合中的元素数量

// 清空操作
void clear(); // 移除集合中的所有元素

// 批量操作
boolean addAll(Collection<? extends E> c); // 将指定集合中的所有元素添加到当前集合中
boolean removeAll(Collection<?> c); // 移除当前集合中包含在指定集合中的所有元素
boolean retainAll(Collection<?> c); // 仅保留当前集合中包含在指定集合中的元素

// 转换为数组
Object[] toArray(); // 将集合转换为一个 Object 数组
<T> T[] toArray(T[] a); // 将集合转换为指定类型的数组

// 迭代器操作
Iterator<E> iterator(); // 返回集合的迭代器
```



## 2.3 Queue 接口及其实现类

### 2.3.1 Queue接口

Queue 是 Java 集合框架中的一个接口，位于 java.util 包中。它通常用于实现队列数据结构（FIFO：先进先出）。除了基本的集合操作外，Queue 提供了额外的方法来插入、提取和检查元素。

特点：

- 先进先出 (FIFO)：默认情况下，队列按照元素进入的顺序处理。
- 可选阻塞操作：某些实现（如 BlockingQueue）支持阻塞插入和移除操作，适用于生产者-消费者模式。
- 常用实现类：
  - LinkedList：基于链表实现，实现了 Deque 接口，可以作为队列使用。
  - PriorityQueue：基于堆实现，允许按照自定义优先级处理元素。
  - ArrayDeque：基于数组实现，也可以用作栈或队列。

接口的方法有：

```java
// 插入操作
boolean add(E e); // 将指定元素插入此队列中，在成功时返回 true；如果当前没有可用空间，则抛出 IllegalStateException
E element(); // 获取但不移除此队列的头；如果此队列为空，则抛出 NoSuchElementException

// 移除操作
boolean offer(E e); // 将指定元素插入此队列中，在成功时返回 true；如果当前没有可用空间，则返回 false
E remove(); // 获取并移除此队列的头；如果此队列为空，则抛出 NoSuchElementException
E poll(); // 获取并移除此队列的头，如果此队列为空，则返回 null

// 检查操作
E peek(); // 获取但不移除此队列的头；如果此队列为空，则返回 null
```



# 三、Map集合



## 2.1 map接口

`Map` 是 Java 集合框架中的一个接口，位于 `java.util` 包中。与 `List` 和 `Set` 不同，`Map` 存储键值对（key-value pairs），每个键映射到一个值。`Map` 中的键是唯一的，但不同的键可以映射到相同的值。

**特点**：

- **键唯一性**：每个键最多只能映射到一个值，即不能有重复的键。
- **无序性**：除非特别指定，否则 `Map` 中的元素没有固定的顺序。
- **线程不安全**：标准的 `Map` 实现类不是线程安全的，需要使用同步包装器或其他线程安全的实现类。

**Map 接口的主要方法**

```java
// 添加或更新操作
V put(K key, V value); // 将指定的键值对插入到此映射中
void putAll(Map<? extends K, ? extends V> m); // 从指定映射中复制所有键值对到此映射中

// 删除操作
V remove(Object key); // 如果存在，则从映射中移除指定键及其对应的值
void clear(); // 移除映射中的所有键值对

// 获取操作
V get(Object key); // 返回指定键所映射的值；如果不存在该键，则返回 null
boolean containsKey(Object key); // 判断此映射是否包含指定键
boolean containsValue(Object value); // 判断此映射是否包含指定值
int size(); // 返回映射中的键值对数量
boolean isEmpty(); // 判断映射是否为空

// 视图操作
Set<K> keySet(); // 返回映射中所有键组成的集合视图
Collection<V> values(); // 返回映射中所有值组成的集合视图
Set<Map.Entry<K, V>> entrySet(); // 返回映射中所有键值对组成的集合视图

// 替换操作
default V replace(K key, V value); // 仅当指定键已经关联了一个值时，替换该键的值
default void replaceAll(BiFunction<? super K, ? super V, ? extends V> function); // 使用给定函数替换映射中的每个键值对

// 其他操作
default V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction); // 如果指定键尚未关联值，则计算其值并放入映射中
default V computeIfPresent(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction); // 如果指定键已关联值，则基于旧值和给定计算函数重新计算新值
default V compute(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction); // 对指定键进行计算，并将计算结果放入映射中
```

1. **选择合适的实现类**：
   - 根据具体需求选择合适的 `Map` 实现类。例如，对于需要排序的情况，可以选择 `TreeMap`；对于需要保持插入顺序的情况，可以选择 `LinkedHashMap`。
2. **线程安全性**：
   - 标准的 `Map` 实现类不是线程安全的。如果需要线程安全的 `Map`，可以使用 `Collections.synchronizedMap` 或 `ConcurrentHashMap`。

## 2.2 HashMap类

`HashMap` 是 Java 集合框架中 `Map` 接口的一个实现类，位于 `java.util` 包中。它基于哈希表（hash table）实现，允许我们存储键值对，并通过键快速访问对应的值。`HashMap` 提供了常数时间复杂度的插入、删除和查找操作（平均情况下），但在最坏的情况下（如大量哈希冲突时），这些操作的时间复杂度可能退化为 O(n)。

**特点**

- **键唯一性**：每个键最多只能映射到一个值，即不能有重复的键。
- **无序性**：除非特别指定，否则 `HashMap` 中的元素没有固定的顺序。如果需要保持插入顺序，可以使用 `LinkedHashMap`。
- **非线程安全**：`HashMap` 不是线程安全的。如果需要在多线程环境中使用，可以考虑使用 `Collections.synchronizedMap` 或 `ConcurrentHashMap`。
- **允许 `null` 键和 `null` 值**：`HashMap` 允许一个 `null` 键和多个 `null` 值。

**HashMap 的底层实现**

`HashMap` 的底层数据结构是一个数组加链表或红黑树的形式（JDK 1.8 及之后）。具体来说：

1. **数组（Node<K,V>[] table）**：每个数组元素称为“桶”（bucket），每个桶可以存放一个节点（Node）或一个红黑树的根节点。
2. **链表/红黑树（Node<K,V> 或 TreeNode<K,V>）**：
   - 当多个键的哈希值相同时，它们会被存储在一个链表中。
   - 如果链表长度超过一定阈值（默认为8），链表会转换为红黑树以提高查找效率。
3. **扩容机制**：当 `HashMap` 中的元素数量超过了负载因子（load factor）与当前容量的乘积时，`HashMap` 会自动进行扩容（通常是原来的两倍），并重新计算所有元素的哈希值和位置。

**HashMap 的主要方法**

```java
// 添加或更新操作
V put(K key, V value); // 将指定的键值对插入到此映射中，如果存在相同键，则更新其值
void putAll(Map<? extends K, ? extends V> m); // 将指定映射中的所有键值对复制到此映射中

// 删除操作
V remove(Object key); // 如果存在，则从映射中移除指定键及其对应的值
void clear(); // 移除映射中的所有键值对

// 获取操作
V get(Object key); // 返回指定键所映射的值；如果不存在该键，则返回 null
boolean containsKey(Object key); // 判断此映射是否包含指定键
boolean containsValue(Object value); // 判断此映射是否包含指定值
int size(); // 返回映射中的键值对数量
boolean isEmpty(); // 判断映射是否为空

// 视图操作
Set<K> keySet(); // 返回映射中所有键组成的集合视图
Collection<V> values(); // 返回映射中所有值组成的集合视图
Set<Map.Entry<K, V>> entrySet(); // 返回映射中所有键值对组成的集合视图

// 替换操作
default V replace(K key, V value); // 仅当指定键已经关联了一个值时，替换该键的值
default void replaceAll(BiFunction<? super K, ? super V, ? extends V> function); // 使用给定函数替换映射中的每个键值对

// 其他操作
default V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction); // 如果指定键尚未关联值，则计算其值并放入映射中
default V computeIfPresent(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction); // 如果指定键已关联值，则基于旧值和给定计算函数重新计算新值
default V compute(K key, BiFunction<? super K, ? super V, ? extends V> remappingFunction); // 对指定键进行计算，并将计算结果放入映射中
```



## 2.3 ConcurrentHashMap

`ConcurrentHashMap` 是 Java 集合框架中的一个线程安全的哈希表实现，它提供了比同步包装器（如 `Collections.synchronizedMap(new HashMap<>())`）更好的并发性能。

#### **分段锁机制（JDK 1.7 及之前）**

在 JDK 1.7 及之前的版本中，`ConcurrentHashMap` 主要通过一种叫做“分段锁”（Segment）的技术来实现高并发访问。其基本思想是将整个哈希表划分为多个片段（Segment），每个 Segment 都是一个独立的锁。这样，在多线程环境下，不同的线程可以同时对不同的 Segment 进行操作，从而减少了锁竞争，提高了并发度。

- **结构**：`ConcurrentHashMap` 被分成若干个 Segment，每个 Segment 维护着自己的链表数组。
- **并发度**：默认情况下，`ConcurrentHashMap` 分成 16 个 Segment，这意味着理论上最多可以同时支持 16 个线程的并发写入操作（如果这些线程正好分布在不同的 Segment 上）。
- **读取操作**：对于读取操作，`ConcurrentHashMap` 不需要加锁，因为它是基于 volatile 关键字来保证可见性的。

#### **CAS + synchronized 锁（JDK 1.8 及之后）**

从 JDK 1.8 开始，`ConcurrentHashMap` 对其实现进行了重大改进，放弃了原有的分段锁机制，转而采用了一种更细粒度的锁策略，主要依赖于 CAS（Compare-And-Swap，比较并交换）操作和 synchronized 关键字。

**主要特点**

1. **数据结构**：底层依然是数组+链表/红黑树的形式，但不再使用 Segment 来进行分段锁定，而是直接对每个桶（bucket）进行锁定。
2. **锁的粒度更细**：在插入、删除或修改节点时，只会对该节点所在的链表或者红黑树进行锁定，而不是锁定整个 Segment，这大大提高了并发度。
3. **CAS 操作**：使用 CAS 操作来进行无锁化的更新尝试，比如插入新节点时会先尝试 CAS 更新头结点指针，只有当 CAS 失败（即有其他线程已经修改了该位置的数据）时才会进入锁控制流程。
4. **扩容机制**：当 `ConcurrentHashMap` 达到容量限制时会发生扩容。与 `HashMap` 类似，扩容过程中会重新计算元素的位置，并将其移动到新的数组中。不过，`ConcurrentHashMap` 的扩容过程是支持并发执行的，即多个线程可以同时参与扩容过程。
5. **弱一致性迭代器**：`ConcurrentHashMap` 提供了弱一致性的迭代器，这意味着即使在迭代过程中有其他线程修改了映射，迭代器也不会抛出 `ConcurrentModificationException` 异常，而是可能会看到旧值或新值，但不会导致程序崩溃。



# 四、线程安全性









