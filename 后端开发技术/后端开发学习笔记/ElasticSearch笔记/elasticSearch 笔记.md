# 一、ElasticSearch 基础知识

## 1.1 初识 ElasticSearch

elasticsearch 是一款非常强大的开源[搜索引擎](https://so.csdn.net/so/search?q=搜索引擎&spm=1001.2101.3001.7020)，可以帮助我们从海量数据中快速找到需要的内容。结合 kibana 、 Logstash 、 Beats ，也就是 elastic stack （ ELK ）。被广泛应用在日志数据分析、实时监控等领域。

![image-20250418上午113706333](./assets/image-20250418%E4%B8%8A%E5%8D%88113706333.png)

>2004 年 Shay Banon 基于 Lucene 开发了 Compass
>	2010 年 Shay Banon 重写了 Compass ，取名为 Elasticsearch 。
>	官网地址：https://www.elastic.co/cn/
>	相比与 lucene ， Elasticsearch具备下列优势：
>
>- 支持分布式，可水平扩展
>- 提供 Restful 接口，可被任何语言调用



`ElasticSearch` 是面向文档型数据库，一条数据在这里就是一个文档。为了方便大家理解，我们将 Elasticsearch 里存储文档数据和关系型数据库 MySQL 存储数据的概念进行一个类比

![image-20250418下午120449978](./assets/image-20250418%E4%B8%8B%E5%8D%88120449978.png)

ES 里的 Index 可以看做一个库，而 Types 相当于表，Documents 则相当于表的行。这里 Types 的概念已经被逐渐弱化，Elasticsearch 6.X 中，一个 index 下已经只能包含一个type，Elasticsearch 7.X 中, Type 的概念已经被删除了。



## 1.2 核心概念

### 集群

集群是一组`Elasticsearch`节点的集合。节点根据用途不同会划分出不同的角色，且节点之间相互通信。常用于处理大规模数据集，目的是实现容错和高可用。

`Elasticsearch`集群需要一个唯一标识的集群名称来防止不必要的节点加入。集群大小从单个节点到数千个节点不等，具体大小取决于实际业务场景。

### 节点

`节点`是指一个`Elasticsearch`实例，更确切地说，它是一个`Elasticsearch`进程。`节点`可以部署到物理机或者虚拟机上。每当`Elasticsearch`启动时，`节点`就会开始运行。每个`节点`都有唯一标识的名称，在部署多`节点`集群环境的时候我们要注意不要写错`节点`名称。

### 索引

索引是Elasticsearch中用于存储和管理相关数据的逻辑容器。索引可以看作数据库中的一个表，它包含了一组具有相似结构的文档。

在Elasticsearch中，数据以JSON格式的文档存储在索引内。每个索引具有唯一的名称，以便在执行搜索、更新和删除操作时进行引用。索引的名称可以由用户自定义，但必须全部小写。

总之，索引是Elasticsearch中用于组织、存储和检索数据的一个核心概念。通过将数据划分为不同的索引，用户可以更有效地管理和查询相关数据。

> **类别**是索引中的一个逻辑分类，用于区分具有不同结构的文档。一个索引可以包含多个类型，每个类型类似关系型数据库中的表。但在 Elasticsearch 7.x 版本之后，类型（Type）被官方逐步弃用并最终移除。
>
> | 版本 | Type                                             |
> | ---- | ------------------------------------------------ |
> | 5.x  | 支持多种 type                                    |
> | 6.x  | 只能有一种 type                                  |
> | 7.x  | 默认不再支持自定义索引类型（默认类型为：`_doc`） |







>
>
>



### 分片

分片是对索引进行==水平拆分==，并且其本身具有完整的功能和独立性，可以将分片近似看作“独立索引”。当处理涉及多个数据分片的查询时，Elasticsearch会将查询请求分发到各个相关的分片，并将它们的结果集进行聚合。

对于使用Elasticsearch的应用程序来说，它无须了解底层数据的分片结构或处理这种复杂性，因为整个查询和结果集合的过程对于应用程序（进而对于用户）来说是完全“透明”的。这种设计带来了极高的便利性，允许应用程序更专注于数据处理和用户交互，而不需要关心底层数据存储和检索的细节。

### 副本

生产环境下，硬件随时可能发生故障。为了保证集群的容错性和高可用性、提高查询的吞吐率，Elasticsearch提供了复制数据的特性。分片可以被复制，被复制的分片称为“主分片”，主分片的复制版本称为“副本分片”或简称为“副本”，

创建索引时需要指定主分片，且主分片数一经指定就不支持动态更新了。

副本同样需要在创建索引时指定，每个分片可以有O或多个副本，副本数支持动态更新。当某主分片所在的数据节点不可用时，会导致主分片丢失现象，若短时间内不对此采取补救措施，集群会将该分片对应的副本提升为新的主分片。

> Elasticsearch 7.X版本之后，默认主分片数为1，副本分片数为1。

### 文档

关系型数据库将数据以行或元组为单位存储在数据库表中，而Elasticsearch将数据以文档为单位存储在索引中。作为Elasticsearch的基本存储单元，文档是指存储在Elasticsearch索引中的JSON对象。

文档中的数据由键值对构成。键是字段的名称，值是不同数据类型的字段。不同的数据类型包含但不限于字符串类型、数字类型、布尔类型、对象类型等。



### 字段

字段是Elasticsearch中最小的单个数据单元，类似于关系型数据库表中的字段。

与关系型数据库不同的是，Elasticsearch的一个字段可以设定两种或两种以上的数据类型，通过定义multi-field来灵活地满足复杂的业务需求



### 映射

映射类似于关系型数据库中的Schema，可以近似地理解为“表结构”。



### 分词

倒排索引的本质是使用户以O(1)的时间复杂度快速召回结果数据。而分词则是构建倒排索引的重要一环。

英文文本中，空格就是切分语句或短语的“屏障”。但中文文本中则没有了这道“屏障”，于是分词就变得就不那么简单，需要由专门的分词算法构建的分词器来实现。



### 分词器

在Elasticsearch中，分词器（Tokenizer）是分析过程中的一个重要组成部分。它负责将文本数据分割成单独的词汇单元（tokens），这些tokens随后可以被进一步处理以支持全文搜索等功能。Elasticsearch中的分析过程包括字符过滤、分词和token过滤三个阶段，而分词器主要负责第二个阶段。

> [分词器看这篇文章](https://booksea.blog.csdn.net/article/details/135327954?fromshare=blogdetail&sharetype=blogdetail&sharerId=135327954&sharerefer=PC&sharesource=Happy_lifer&sharefrom=from_link)



### 字段级索引

索引分为**正向索引**和**倒排索引**，==elasticsearch 采用倒排索引==  ，对文档内容分词，分成一个一个的词条，对词条创建索引，并记录词条所在文档的信息。查询时先根据词条查询到文档 id ，而后获取到文档。

- 文档（ document ）：每条数据就是一个文档，文档数据会被序列化为 json 格式后存储在 elasticsearch 中

- 词条（ term ）：文档按照语义分成的词语

> - **正向索引**：指文档到关键词的映射关系，即对于给定的一个或多个文档，记录每个文档中出现的所有单词及其位置等信息。
>
> - **倒排索引**：从关键词到文档的映射关系，即针对每个词汇建立一个列表，记录包含该词的所有文档编号及可能的相关信息。





# 二、部署











# 三、索引

定义索引不止限于名称，同时可以指定**索引设置**、**索引映射**、**索引别名**等。

> ==命名规则==
>
> - **字符限制**
>   - 索引名称只能包含小写字母（a-z）、数字（0-9）、连字符（-）以及下划线（_）。
>   - 名称不能包含大写字母、空格或其他特殊字符。
> - **首字符要求**
>   - 索引名称必须以小写字母或数字开头，不能以连字符或下划线作为开头。
> - **长度限制**
>   - 虽然没有明确的最大长度规定，但为了兼容性和可管理性，建议保持名称简短且有意义。
> - **保留名称**
>   - 避免使用单个下划线`_`作为索引名称，因为这可能与内部使用的名称冲突。
>   - 同样地，避免使用以点号`.`开头的名称，这些通常用于系统保留或隐藏的索引。

## 索引设置（settings）

索引设置是控制索引行为的配置集合，分为**静态**和**动态**两种类型。

| 类型         | 修改时机                                                  | 典型配置项                               |
| :----------- | :-------------------------------------------------------- | :--------------------------------------- |
| **静态设置** | 只能在索引创建时设置                                      | `number_of_shards`, `analysis`           |
| **动态设置** | 借助`update settings`的方式进行动态更新，更新后立即生效。 | `number_of_replicas`, `refresh_interval` |

静态设置有这些配置

| 分片和路由设置                              |           |            |                                                |
| :------------------------------------------ | :-------- | :--------- | :--------------------------------------------- |
| 参数名称                                    | 类型      | 默认值     | 描述                                           |
| `index.number_of_shards`                    | integer   | 1          | 主分片数量，设置后不可修改                     |
| `index.routing_partition_size`              | integer   | 1          | 自定义路由的分区大小，必须小于number_of_shards |
| `index.initial_recovery.shards`             | integer   | -          | 初始恢复时的并发分片数                         |
|                                             |           |            |                                                |
| **存储与压缩设置**                          |           |            |                                                |
| `index.codec`                               | string    | "lucene"   | 压缩算法，可选"best_compression"               |
| `index.store.type`                          | string    | "fs"       | 存储类型："fs"(默认)、"niofs"、"mmapfs"        |
| `index.shrink.max_primary_shard_size`       | byte_size | -          | 收缩索引时的最大主分片大小                     |
|                                             |           |            |                                                |
| **分析器与分词设置**                        |           |            |                                                |
| `index.analysis.*`                          | object    | -          | 所有分析器、分词器、token过滤器的配置          |
| `index.analysis.analyzer.default.type`      | string    | "standard" | 默认分析器类型                                 |
|                                             |           |            |                                                |
| **索引结构限制**                            |           |            |                                                |
| `index.mapping.nested_objects.limit`        | integer   | 10000      | 单个文档中嵌套对象的最大数量                   |
| `index.mapping.total_fields.limit`          | integer   | 1000       | 索引中字段的最大数量                           |
| `index.mapping.depth.limit`                 | integer   | 20         | 字段嵌套的最大深度                             |
| `index.mapping.field_name_length.limit`     | integer   | -          | 字段名最大长度限制                             |
|                                             |           |            |                                                |
| **软删除和历史保留**                        |           |            |                                                |
| `index.soft_deletes.enabled`                | boolean   | true(7.0+) | 是否启用软删除                                 |
| `index.soft_deletes.retention_lease.period` | time      | "12h"      | 软删除保留时间                                 |

动态设置有以下这些：

| **设置名称**                                 | **描述**                                                     | **默认值**  |
| -------------------------------------------- | ------------------------------------------------------------ | ----------- |
| `index.number_of_replicas`                   | 每个主分片的副本数量。增加副本数可以提高搜索性能和数据冗余度。 | 1           |
| `index.auto_expand_replicas`                 | 自动扩展副本的数量。例如，设置为 `0-all` 表示根据集群中的节点数自动调整副本数量。 | false       |
| `index.refresh_interval`                     | 控制文档写入后多久被刷新到搜索可见，默认为 1 秒。设为 -1 可以关闭自动刷新，适用于批量导入。 | 1s          |
| `index.max_result_window`                    | 控制从 `_search` API 返回的最大偏移量（即 `from + size` 的最大值）。 | 10000       |
| `index.max_inner_result_window`              | 控制嵌套查询（如 `inner_hits`）返回的最大偏移量。            | 100         |
| `index.blocks.read_only_allow_delete`        | 将索引置于只读模式，除了删除操作外不允许其他写操作。         | false       |
| `index.priority`                             | 索引恢复时的优先级，数字越大优先级越高。                     | 1           |
| `index.hidden`                               | 是否隐藏索引，仅对跨集群搜索功能有效。                       | false       |
| `index.routing.allocation.include.*`         | 根据节点属性（如磁盘类型、硬件配置等）包含特定节点进行分片分配。 | -           |
| `index.routing.allocation.exclude.*`         | 根据节点属性排除特定节点进行分片分配。                       | -           |
| `index.routing.allocation.require.*`         | 要求分片必须分配到具有特定属性的节点上。                     | -           |
| `index.merge.scheduler.max_thread_count`     | 设置合并调度器的最大线程数。                                 | CPU核心数/2 |
| `index.codec`                                | 设置存储时使用的压缩算法。                                   | default     |
| `index.search.idle.after`                    | 在没有搜索活动后，索引进入空闲状态前等待的时间。             | 30s         |
| `index.unassigned.node_left.delayed_timeout` | 当节点离开时，延迟分配未分配的分片的时间。                   | 1m          |



## 索引映射（mappings）

Mapping（映射）是定义索引中字段的结构、数据类型及其属性的核心机制。它决定了数据如何被存储、索引和查询，类似于传统数据库中的表结构定义（Schema）。

索引映射分为**动态映射**和**静态映射**。

- **动态映射**：是指在插入文档时，Elasticsearch **自动推断字段类型**并创建映射。无需预先定义字段结构，系统会根据字段值的类型（如字符串、数字、日期等）动态生成映射。
  - **缺点**：类型可能会被推断错误，而且字段一旦被推断，无法直接修改（需重建索引）。
- **静态映射**：是手动定义字段类型和属性，在创建索引时明确指定每个字段的结构、分词器、是否可搜索等行为。

> [官方文档对其详细说明](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/mapping-parameters)

```json
{
  // settings
  
  // mappings
  "mappings": {
    // 1. 索引级别配置
    "dynamic":  // 动态映射控制
    "dynamic_templates":  // 动态模板
    ...
    
    // 2. 设置索引的字段
   	"properties": {
      	"field-name": {
          // 字段级别配置
          "type":      // 字段类型
          "index":     // 字段级索引
          "analyzer":  // 分词器
          "fields":    // 多字段支持
          
        }
    }
  }
}
```

索引映射由**元数据字段**、**映射参数**和**字段数据类型**构成。**元数据字段**是索引级别配置，**字段数据类型**是字段级别配置，但是**映射参数**中部分参数是索引级别，部分是字段数据类型。

> - **索引级别配置**：针对整个索引的全局设置，决定了索引的物理结构、性能策略和生命周期管理，这些参数在创建索引时通过 settings 和 mappings 配置。
> - **字段级别配置**：是针对单个字段的详细定义，决定了字段的数据类型、索引方式、分词规则等。这些配置在 mappings.properties 中定义，直接影响字段的存储和查询行为。

索引映射中**索引级别配置**有：

- **元数据字段**：自动添加到文档中的特殊字段，它们提供了关于文档或索引的元信息。定义位置：`mappings._<meta-field-name>`

  - `_index`：描述文档所属的索引。

  - `_id`：文档的唯一标识符（**主键**），可以由用户指定，也可以自动生成。

  - `_source`：存储原始的文档内容。默认情况下，这个字段是启用的，但可以根据需要禁用或定制化其行为（如仅存储部分字段）。

  - `_size`：表示 _source 字段的大小（字节）。仅在 `_source` 启用时生效，支持排序、聚合操作。

  - `_field_names`：包含索引中文档的所有字段名称。有助于执行字段存在性查询。

  - `_routing`：控制文档路由至哪个分片。默认基于文档ID进行哈希计算，但可以通过设置 _routing 字段来自定义路由逻辑。

  - `_parent`：定义父子关系。已被嵌套对象类型和join数据类型所取代，后者更适合处理复杂的关系模型。

  - `_version`：每个文档都有一个版本号，每次文档更新时都会增加。可用于实现乐观并发控制。

- 部分映射参数：
  - `dynamic`：控制是否允许动态添加未定义的字段（动态映射）。可选值有：
    - `true`（默认）：允许动态添加字段。
    - `false`：禁止动态添加字段。
    - `"strict"`：严格模式，若字段未定义且未显式忽略，则写入文档时会报错。
  - `date_detection`：控制是否自动检测字段值是否为日期格式（默认为 `true`）。
  - `dynamic_date_formats`：定义额外的日期格式列表，用于动态映射中的日期检测。	
  - `dynamic_templates`：定义动态模板，根据字段名或类型自动匹配规则并应用字段配置。
  - `enabled`：控制是否启用字段的映射处理（默认为 true）。若设为 false，字段将不会被索引或存储。
  - `default`：为字段提供默认映射规则（仅在动态映射时生效）。
  - `numeric_detection`：控制是否自动检测数字字段（默认为 false）。
  - `meta`：为索引添加元数据（非结构化信息），通常用于存储自定义的描述性信息。

**字段级别配置**：定义了每个字段的数据类型以及它应该如何被索引和存储。定义位置：`mappings.properties.<field_name>.<字段级别配置>`

- **type**：定义字段的数据类型，值是**字段数据类型**

  - **简单数据类型**：

    - `Text`：用于全文搜索的字符串字段。这些字段会被分析器分解成多个词项以便索引。

    - `Keyword`：适用于结构化的、非全文搜索的字符串值。例如标签、状态等。不进行分词处理。
    - `Number (integer, float, double, etc.)`：支持整数和浮点数类型，适用于数值范围查询和聚合操作。
    - `Date`：用于日期时间的字段。支持多种格式，并允许精确到毫秒级别的时间戳。
    - `Boolean`：表示布尔值（true 或 false）。
    - `Binary`：存储二进制数据，通常不会被索引或搜索。

  - **复杂数据类型**：

    - `Object`：嵌套 JSON 对象（如用户地址信息）。支持动态映射，不允许数组中的对象独立查询（需使用 nested 类型）。
    - `nested`：独立索引数组中的对象（如订单商品列表）。每个嵌套对象作为独立文档存储，支持独立查询和聚合
    - `flattened`：将复杂对象存储为单个字段。适用于结构不确定的数据（如动态日志）。不支持嵌套查询。
    - `Geo-point`：存储经纬度（如地图定位），支持地理距离查询、附近搜索。
    - ` Geo-shape`：存储多边形、线等复杂地理形状。
    - `Join`：定义父子文档关系，实现同一索引内的文档之间的一对多关系建模。==要求父文档和子文档在同一分片。==
    - `Range  (integer_range, float_range, date_range, etc.)`：特定于范围的数据类型，方便执行范围查询。
    - `ip`：存储 ip地址（ipv4/6）

- **index**：控制字段值是否被索引（默认为 true）。可选值有：
  - `true`：字段可被搜索（需倒排索引）。
  - `false`：字段不可被搜索（仅存储在 _source 中）。
- **analyzer**：定义索引时使用的分词器。
- **search_analyzer**：定义搜索时使用的分词器。
- **format**：定义字段的格式（常用于日期或数字类型）。
- **doc_values**：控制是否启用列式存储（支持排序、聚合，默认为 true 对部分类型开启）。
- **copy_to**：将字段值复制到另一个字段，用于多字段联合查询。
- **fields**：为字段定义多字段映射（如 text 类型同时支持 keyword 子字段）。
- **ignore_above**：设置字段值的最大长度，超过该长度的值将被忽略索引。
- **null_value**：定义字段值为 null 时的默认值（仅支持 keyword 类型）。
- **normalizer**：定义字段值的规范化规则（通常用于 keyword 类型，如小写转换）。
- **fielddata**：控制是否为文本字段启用内存中的词典（支持聚合，默认为 false）。
- **store**：控制字段值是否单独存储（默认为 false，值存储在 _source 中）。

- **index_options**：控制倒排索引记录的内容（如是否记录词频、位置等）。可选值有：
  - docs：仅记录文档 ID。
  - freqs：记录文档 ID 和词频。
  - positions：记录文档 ID、词频和位置。
  - offsets：记录文档 ID、词频、位置和字符偏移量。
- **coerce**：控制是否自动转换字段值的类型（如将字符串转为数字）。

- **ignore_malformed**：控制是否忽略格式错误的字段值（如日期解析失败）。



## 索引别名（Aliases）
为索引设置别名，简化查询和管理，支持无缝切换索引。





## 索引操作



### 创建索引

创建索引时，可以指定分片（Shard）和副本（Replica）数量，以及字段的映射（Mapping）规则。

**1、基本创建**

```json
PUT /my_index
{
  "settings": {
    "number_of_shards": 3,  // 分片数（主分片）
    "number_of_replicas": 2  // 副本数
  },
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "price": { "type": "double" },
      "category": { "type": "keyword" }
    }
  }
}
```

- 分片（Shard）：数据水平拆分的单元，提升并发处理能力。
- 副本（Replica）：分片的备份，保障高可用性。
- 映射（Mapping）：定义字段的类型（如 text、keyword、date）和分析器。

**2、使用索引模板自动创建**

通过索引模板（Index Template），可以为符合特定命名规则的索引自动应用配置：

```json
PUT /_template/logs_template
{
  "index_patterns": ["logs-*"],
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" }
    }
  }
}
```

> 创建索引的时候，需要配置`settings`和`mapping`。



### 删除索引

删除索引会永久移除数据和配置。

**1、删除单个索引**

```json
DELETE /my_index
```

**2、批量删除索引**

```json
DELETE /logs-*
```



### 查看索引信息

**1、查看所有索引**

```json
GET /_cat/indices?v
```

**2、查看特定索引的设置和映射**

```json
GET /my_index/_settings
GET /my_index/_mapping
```



## 正向索引和倒排索引

**正向索引**是一种传统的索引方式，它记录的是文档ID到文档内容的映射关系。每个文档（Document）存储其包含的所有词条（Term）及其位置信息。

**特点**

- 文档ID → 文档内容：通过文档ID可以直接获取文档的原始内容。
- 适合精确查询：例如通过文档ID快速定位文档内容。
- 不适合模糊搜索：如果需要根据关键词查找文档，必须逐个扫描所有文档，效率低。

假设文档 id 为 1 的内容为：

```json
{
  "title": "Elasticsearch Guide",
  "content": "Elasticsearch is a search engine",
  "author": "John"
}
```

则正向索引会存储：

```json
文档ID: 1 → { "title": "Elasticsearch Guide", "content": "Elasticsearch is a search engine", "author": "John" }
```



**倒排索引**是`Elasticsearch`的核心数据结构，它记录的是**词条**到**文档ID**的映射关系。每个词条（Term）关联包含该词条的所有文档ID及位置信息。

**特点**

- 词条 → 文档ID列表：通过词条快速定位包含该词条的文档。
- 支持高效搜索：例如模糊搜索、多条件组合查询。
- 存储额外信息：如词频（Term Frequency）、位置（Position）、偏移量（Offset）等。



对于以下两个文档：

```
文档1: "Elasticsearch is a powerful search engine."
文档2: "Elasticsearch allows you to store, search, and analyze data efficiently."
```

倒排索引可能如下：

```
词典（Term Dictionary）:
  "Elasticsearch" → [文档1的ID, 位置1; 文档2的ID, 位置1]
  "is" → [文档1的ID, 位置2]
  "a" → [文档1的ID, 位置3]
  ...
```

> **索引、正向索引和倒排索引的区别**
>
> - **索引**：好比数据库中的数据表（文档 id 、文档内容）
> - **正向索引**：类似于数据表的主键索引（文档 id、词条列表）
> - **倒排索引**：类似于针对关键字所在的列添加的数据表索引（词条、文档 id 列表）
>
> ![image-20250616上午13821734](./assets/image-20250616%E4%B8%8A%E5%8D%8813821734.png)



# 四、文档

Elasticsearch 中的文档（Document）是存储数据的基本单位，相当于mysql中数据表中的行记录，支持 **CRUD**（增删改查）和批量操作。

## 新增文档

### 新增单个文档

> 1. 指定文档 id

```json
POST /<索引名>/_doc/<id> { 
	"字段1": "值1",
	"字段2": "值2" 
}
```

> 2. 自动生成 id

```json
POST /<索引名>/_doc { 
	"字段1": "值1" 
}
```



### 新增批量文档

`Elasticsearch`批量操作是bulk操作。批量操作是写入优化中最重要的优化指标之一。因为相比于一条条插入数据，批量写入数据能有效减少刷新以及段合并操作、提高写入效率。第三方Elasticsearch数据同步工具elastic-dump的本质就是结合reindex与批量bulk操作。

Elasticsearch 的`Bulk API `允许在单个请求中执行多个操作（如 index、create、update 或 delete）。批量新增文档通常使用 index 或 create 操作。

Bulk API 请求的格式是 **NDJSON**（Newline Delimited JSON），每行是一个 JSON 对象，分为两部分：

- **操作行**：指定操作类型（如 index）和元数据（如索引名、文档 ID）。
- **数据行**：包含要索引的文档内容。

每行必须以换行符 \n 结束，包括最后一行。

**示例**

假设你有一个索引 my_index，文档类型（Elasticsearch 7.x 及以上已移除 _type，默认使用 _doc），要批量插入以下两份文档：

```json
{ "name": "John Doe", "age": 25 } 
{ "name": "Mary Smith", "age": 32 }
```

对应的 Bulk API 请求如下：

```json
POST /my_index/_bulk  
{ "index": { "_id": "1" } }  // 操作行
{ "name": "John Doe", "age": 25 }  // 数据行

{ "index": { "_id": "2" } } 
{ "name": "Mary Smith", "age": 32 }
```

- **URL**：`POST /<index>/_bulk`（如果所有文档属于同一索引）。
- **请求头**：`Content-Type: application/x-ndjson`。
- **注意**：每行必须是独立的 JSON 对象，不能包含数组或多余的逗号。



## 删除文档

在 Elasticsearch 中，删除文档可以通过 `Delete API` 或 `Bulk API`实现，具体取决于是删除单个文档还是批量删除。

> 

### 删除单个文档

使用 `Delete API` 删除指定索引中的单个文档。语法如下：

```json
DELETE /<index>/_doc/<id>
```

- <index>：目标索引名称。

- <id>：要删除的文档 ID。

**示例**

删除索引 `my_index` 中 `ID` 为 1 的文档：

```http
DELETE /my_index/_doc/1
```

如果成功删除，响应如下：

```json
{
  "_index": "my_index",
  "_id": "1",
  "_version": 2,
  "result": "deleted",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 1,
  "_primary_term": 1
}
```

文档不存在，返回`404 Not Found`

```json
{
  "_index": "my_index",
  "_id": "1",
  "result": "not_found"
}
```

### 批量删除文档

#### 使用 Bulk API

**语法**：与批量新增类似，使用 NDJSON 格式，每行指定 delete 操作和元数据：

```http
POST /_bulk
{ "delete": { "_index": "<index>", "_id": "<id>" } }
```

**示例**：删除 my_index 中 ID 为 1 和 2 的文档：

```json
POST /_bulk 
{ "delete": { "_index": "my_index", "_id": "1" } }
{ "delete": { "_index": "my_index", "_id": "2" } }
```

#### 使用 Delete By Query

Delete By Query API 通过查询匹配文档并将其删除，类似于 SQL 的 DELETE WHERE。

```json
POST /<index>/_delete_by_query
{
  "query": {
    <query_conditions>
  }
}
```

- `<index>`：目标索引名称（支持通配符，如 my_index* 或多个索引用逗号分隔，如 index1, index2）。

- `<query_conditions>`：查询条件，使用 Elasticsearch 查询 DSL（如 match、range 等）。

> 在实际业务开发中，为了避免误删（类似于linux rm-f）操作，建议先进行查询(search)，核对返回结果，确认无误后，再执行delete_by_query操作



### 删除文档的底层原理（未完成）





## 修改文档

在 Elasticsearch 中，修改文档通常通过 Update API（更新单个文档）或 Update By Query API（根据查询条件批量更新文档）实现。

### 修改单个文档

`Update API `用于更新指定索引中的单个文档，可以通过覆盖字段、执行脚本或部分更新来实现。语法：

```json
POST /<index>/_update/<id>
{
  "doc": { <fields_to_update> },
  "script": { <script_to_execute> },
  "upsert": { <document_if_not_exists> }
}
```

- <index>：目标索引名称。
- <id>：要更新的文档 ID。
- doc：部分更新，合并到现有文档。
- script：执行脚本更新（如增量计算）。
- upsert：如果文档不存在，插入新文档。

### 修改批量文档

`Update By Query API`用于根据查询条件批量更新文档，类似于 SQL 的 UPDATE WHERE。

**语法**：

```json
POST /<index>/_update_by_query
{
  "query": { <query_conditions> },
  "script": { <script_to_execute> },
  "doc": { <fields_to_update> }
}
```

- `<index>`：目标索引（支持通配符或多索引）。

- `query`：匹配要更新的文档。

- `script` 或 `doc`：定义更新操作。

> **立即可见**：设置 `refresh=true` 确保更新立即生效，但增加延迟；

**示例 1：批量更新字段**

将 my_index 中 status 为 inactive 的文档的 status 改为 active：

```http
POST /my_index/_update_by_query 
{  
	"query": {
  		"match": {      
  				"status": "inactive"    
      }  
  }, 
	"doc": {    
			"status": "active"  
  } 
}
```



## 文档迁移

文档迁移通常指将文档从一个索引、集群或版本迁移到另一个索引、集群或版本。常见的场景包括版本升级、集群迁移（如从自托管到 Elastic Cloud）、数据重组或从 Elasticsearch 迁移到 OpenSearch。



### 为什么需要迁移

在MySQL中要修改已有的库表中某个字段的类型是比较方便的，尤其可以借助第三方可视化工具navicat修改。数据量小很快就能生效，数据量大，就是时间问题。试问类似操作在Elasticsearch如何实现呢？当然，这个问题也可以转换成“Elasticsearch如何快速修改字段类型？

对于上述问题，需使用reindex操作进行索引数据迁移，有两种不同的方法，如下。

- 同集群索引数据迁移：Elasticsearch如何将一个索引的数据克隆到另外一个索引？
- 跨集群索引数据迁移：Elasticsearch如何将一个集群的索引数据克隆到另外一个集群？

读者若熟悉第三方工具，可能立马会想到elastic-dump、Logstash等。除了上述工具，Elasticsearch自身有何方式来实现呢？业务零掉线的情况下如何实现数据迁移呢？

### 同集群索引之间的全量数据迁移

在 Elasticsearch 中，同集群索引之间的数据迁移通常使用 Reindex API 实现，因为它简单高效，适用于将文档从一个索引复制到另一个索引（例如，优化映射、拆分索引或合并数据）

#### 全量迁移





#### 基于特定条件的迁移







### 不同集群索引之间的数据迁移





## 文档检索



### 全文检索

全文检索（`Full-Text Search`）是指基于文本内容的搜索功能，允许用户通过关键词、短语或其他模糊匹配方式查找文档，依托 Apache Lucene 的倒排索引和分析器（Analyzer）实现高效的文本搜索。

#### Match分词检索

- **分词匹配**：将查询字符串分词后，独立匹配每个词条，允许词条分散出现。
- **逻辑控制**：默认使用 `OR` 逻辑（可配置为 `AND`），匹配任意一个词条即可返回文档。
- **适用场景**：需要召回率高、允许词条分散的场景（如商品搜索、日志分析）。

**示例**

```json
POST  <index_name>/_search 
{
  "query": {
    "match": {
      "address": {
        "query": "read a book",
        "operator": "or"
      }
    }
  }
}
```







#### Match Phrase短语检索

- **短语匹配**：要求查询字符串中的词条**按顺序且连续**地出现在文档中。
- **逻辑控制**：严格顺序和连续性，不允许词条分散。
- **适用场景**：需要精确匹配短语的场景（如法律条款、技术术语）。

```json
{
  "query": {
    "match_phrase": {
      "address": {
        "query": "read a book",
        "slop": 0
      }
    }
  }
}
```

- **分词结果**：`["read", "a", "book"]`。
- **匹配逻辑**：仅返回包含 `"read a book"` 连续短语的文档。
- 结果：
  - 匹配 `"read a book"`（完全匹配）。
  - **不匹配** `"read a good book"`（中间多了一个词）。
  - **不匹配** `"book a read"`（顺序错误）。

> **参数说明**
>
> - `slop`：允许词条间的最大间隔（默认 0）。例如，slop=1 允许词条间插入一个词（如 "read book" 可匹配 "read a book"）。
> - `zero_terms_query`：控制无词条匹配时的行为（如 "none" 或 "all"）。

#### Multi-Match检索

multi_match 是一种 **多字段检索** 查询方式，允许在多个字段中执行相同的查询字符串，并根据不同的匹配策略（type）和字段权重（boost）返回相关结果。

>与 `match` 的区别：
>
>- `match` 是单字段检索，而 `multi_match` 是多字段检索。
>- `multi_match` 可以指定多个字段，并为每个字段分配不同的权重（`boost`）。

```json
{
  "query": {
    "multi_match": {
      "query": "<search_term>",
      "fields": ["<field1>", "<field2>"],
      "type": "<matching_type>",
      "tie_breaker": <float>
    }
  }
}
```

**关键参数说明**

| **参数**          | **作用**                                                     |
| ----------------- | ------------------------------------------------------------ |
| **`query`**       | 查询字符串（如 `"北京"`）。                                  |
| **`fields`**      | 要搜索的字段列表（如 `["name", "description"]`）。           |
| **`type`**        | 匹配策略（默认为 `best_fields`），决定如何计算字段匹配权重。 |
| **`tie_breaker`** | 在 `best_fields` 策略中，调整其他字段的权重（范围 `[0,1]`）。 |



#### Query String检索

`query_string` 用于在多个字段中执行复杂的搜索，支持布尔逻辑、通配符、正则表达式等，支持多字段查询、通配符查询、模糊查询、范围查询等多种检索类型。

> 与 `match` 和 `multi_match` 的区别：
>
> - `match` 和 `multi_match` 更适合简单的关键词匹配，而 `query_string` 支持复杂的组合查询。
> - `query_string` 对语法敏感，若输入错误可能导致查询失败，而 `match` 和 `multi_match` 更加宽容。

**语法**：

```json
{
  "query": {
    "query_string": {
      "query": "北京 AND 上海",
      "default_field": "content",
      "default_operator": "OR",
      "fields": ["title", "content"],
      "allow_leading_wildcard": true,
      "analyze_wildcard": false
    }
  }
}
```

**关键参数说明**

| **参数**                 | **作用**                                                  |
| ------------------------ | --------------------------------------------------------- |
| `query`                  | 必填项，查询字符串（如 `"北京 AND 上海"`）。              |
| `default_field`          | 默认搜索字段（如果查询中未指定字段）。                    |
| `fields`                 | 可选，指定多个字段进行搜索（如 `["title", "content"]`）。 |
| `default_operator`       | 默认布尔运算符（`OR` 或 `AND`，默认为 `OR`）。            |
| `allow_leading_wildcard` | 是否允许前导通配符（如 `*search`），默认为 `true`。       |
| `analyze_wildcard`       | 是否分析通配符中的内容，默认为 `false`。                  |
| `escape`                 | 是否转义特殊字符，默认为 `false`。                        |

### 精确匹配检索

**精确匹配**（Exact Match）是指在数据检索或信息查询中，**要求输入的查询条件与目标数据完全一致**，包括字段值、短语顺序、大小写、标点符号等细节。只有当查询词与目标内容**完全一致**时，才会返回匹配结果。

#### term检索：单字段精确检索









#### terms检索：多字段精确检索









#### range检索：范围检索







#### exists检索：是否存在检索





#### wildcard检索：通配符检索





#### prefix检索：前缀匹配检索



### 多表关联检索





### 组合检索





### 高亮、排序和分页



#### 高亮

**高亮（Highlighting）**的作用是将搜索结果中与查询匹配的部分以特殊格式标记出来（如加粗、变色等），以便用户快速识别和定位相关内容。

```html
Elasticsearch 的 <em>高亮</em> 功能可以标记查询匹配的文本...
```



#### 排序





#### 分页





















> 1. 普通查询：通过文档 id 快速获取单个文档

```json
GET /索引名/_doc/文档 id
```

> 2. DSL查询：构建复杂的查询逻辑，支持多种查询类型和条件组合。

```json
GET /<index_name>/_search { 
	"query": {
		 "<查询类型>": { 
			 "<字段名>": "<查询值或条件>" 
		 } 
	 } 
}
```

- 查询类型：直接网上搜，省的写






### 2.3.1 DSL查询文档

#### 1. DSL 查询语法分类
Elasticsearch 提供了基于 JSON 的 DSL （ Domain Specific Language）来定义查询。常见的查询类型包括：

- 查询所有：查询出所有数据，一般测试用。例如： match_all
- 全文检索（ full text ）查询：利用分词器对用户输入内容分词，然后去倒排索引库中匹配。例如：
  - match_query
  - multi_match_query
- 精确查询：根据精确词条值查找数据，一般是查找 keyword 、数值、日期、 boolean 等类型字段。
- 地理（ geo ）查询：根据经纬度查询。例如：geo_distance、geo_bounding_box
- 复合（ compound ）查询：复合查询可以将上述各种查询条件组合起来，合并查询条件。

#### 2. DSL 查询语法

```java
GET /indexName/_search
{
  "query": {
    " 查询类型 ": {
      " 查询条件 ": " 条件值 "
    }
  }
}
```

#### 3. 查询所有

```java
GET /hotel/_search
{
  "query": {
    "match_all": {}
  }
}
```

#### 4. 全文检索查询

全文检索查询，会对用户输入内容分词，常用于搜索框搜索：

- match查询：根据一个字段查询

  ```java
  GET /hotel/_search
  {
    "query": {
      "match": {
        "city": "杭州"
      }
    }
  }
  ```

- multi_match查询：根据多个字段查询，参与查询字段越多，查询性能越差。

  ```json
  GET /hotel/_search
  {
    "query": {
      "multi_match": {
        "query": "四",
        "fields": [
          "star_name",
          "name"
        ]
      }
    }
  }
  ```

#### 5. 精确查询

精确查询一般是查找 keyword 、数值、日期、 boolean 等类型字段。所以不会对搜索条件分词。常见的有：

- term ：根据词条精确值查询，根据词条精确匹配，一般搜索 keyword 类型、数值类型、布尔类型、日期类型字段。

  ```json
  GET /hotel/_search
  {
    "query": {
      "term": {
        "city": {
          "value": "上海"
        }
      }
    }
  }
  ```

- `range`：根据值的范围查询

  ```json
  GET /hotel/_search
  {
    "query": {
      "range": {
        "price": {
          "gte": 70,
          "lte": 80
        }
      }
    }
  }
  ```

#### 6. 地理查询

根据经纬度查询。常见的使用场景包括：

- 携程：搜索我附近的酒店
- 滴滴：搜索我附近的出租车
- 微信：搜索我附近的人

例如：

- geo_bounding_box ：查询 geo_point 值落在某个矩形范围的所有文档

  ```java
  GET /hotel/_search
  {
    "query": {
      "geo_bounding_box": {
        "location": {
          "top_left": {
            "lat": 24,
            "lon": 35
          },
          "bottom_right": {
            "lat": 22,
            "lon": 33
          }
        }
      }
    }
  }
  ```

- geo_distance ：查询到指定中心点小于某个距离值的所有文档

  ```java
  GET /hotel/_search
  {
    "query": {
      "geo_distance": {
        "distance": "500km",
        "location": "22,33"
      }
    }
  }
  ```

### 2.3.2 搜索结果出来

#### 1. 排序

elasticsearch 支持对搜索结果排序，默认是根据相关度算分（ _score ）来排序。可以排序字段类型有： keyword类型、数值类型、地理坐标类型、日期类型等。

```json
GET /hotel/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    {
      "price": "desc" // 排序字段和排序方式 ASC 、 DESC
    }
  ]
}
```

#### 2. 分页

elasticsearch 默认情况下只返回 top10 的数据。而如果要查询更多数据就需要修改分页参数了。
elasticsearch 中通过修改 from 、 size 参数来控制要返回的分页结果：

```json
GET /hotel/_search
{
  "query": {
    "match_all": {}
  },
  "from": 0, // 分页开始的位置，默认为0
  "size": 10, // 期望获取的文档总数
  "sort": [
    {"price": "asc"}
    ]
}
```

#### 3. 深度分页问题

ES 是分布式的，所以会面临深度分页问题。例如按 price 排序后，获取 from = 990 ， size =10 的数据：聚合所有结果，重新排序选取前 1000 个。

1. 首先在每个数据分片上都排序并查询前1000 条文档。
2. 然后将所有节点的结果聚合，在内存中重新排序选出前 1000 条文档。
3. 最后从这 1000 条中，选取从 990 开始的10 条文档。

如果搜索页数过深，或者结果集（ from +size ）越大，对内存和 CPU 的消耗也越高。因此 ES 设定结果集查询的上限是 10000。
针对深度分页， ES 提供了两种解决方案，官方文档：
• search after ：分页时需要排序，原理是从上一次的排序值开始，查询下一页数据。官方推荐使用的方式。
• scroll ：原理将排序数据形成快照，保存在内存。官方已经不推荐使用。

#### 4. 高亮

高亮：就是在搜索结果中把搜索关键字突出显示。在页面中给标签添加 css 样式

```java
GET /hotel/_search
{
  "query": {
    "term": {
      "city": {
        "value": "上海"
      }
    }
  },
  "highlight": {
    "fields": {
      "city": {
        "pre_tags": "<em>",
        "post_tags": "<em>"
      }
    }
  }
}

```

```java
{
  "took": 0,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.6486585,
    "hits": [
      {
        "_index": "hotel",
        "_id": "1",
        "_score": 1.6486585,
        "_source": {
          "name": "张三",
          "email": "zy@itcast.cn",
          "price": 12,
          "score": 12,
          "brand": "汉庭",
          "city": "上海",
          "star_name": "五星",
          "business": "虹桥",
          "location": "23.423424, 34.32131",
          "pic": "/1/2/3"
        },
        "highlight": {
          "city": [
            "<em>上海<em>"
          ]
        }
      }
    ]
  }
}
```



### 2.3.3 新增文档

```json
POST /索引库名/_doc/文档 id
{
  " 字段 1": " 值 1",
  " 字段 2": " 值 2",
  " 字段 3": {
    " 子属性 1": " 值 3",
    " 子属性 2": " 值 4"
  }
}
```

举例：

```json
POST /iam/_doc/2
{
  "info": "Java工程师",
  "email": "zy@itcast.cn",
  "age": 20,
  "name": {
    "firstName": "张",
    "fullName": "张三"
  }
}
```

返回的结果

````json
{
  "_index": "iam",
  "_id": "2",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 3,
  "_primary_term": 1
}
````

### 2.3.4 删除文档

```java
DELETE /索引库名/_doc/文档 id
```

```java
DELETE /iam/_doc/2
```

返回的结果

```java
{
  "_index": "iam",
  "_id": "2",
  "_version": 2,
  "result": "deleted",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 4,
  "_primary_term": 1
}
```



### 2.3.5 修改文档

方式一：全量修改，会删除旧文档，添加新文档

```java
PUT /iam/_doc/1
{
  "info": "Java攻城狮",
  "email": "zy@itcast.cn",
  "name": {
    "firstName": "云",
    "fullName": "赵云"
  }
}
```

返回的结果

```java
{
  "_index": "iam",
  "_id": "1",
  "_version": 7,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 8,
  "_primary_term": 1
}
```

方式二：增量修改，修改指定字段值

```java
POST /iam/_update/1
{
  "doc": {
    "email": "ZhaoYun@itcast.cn"
  }
}
```

