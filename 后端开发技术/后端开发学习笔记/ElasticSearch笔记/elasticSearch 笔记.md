# 一、部署

# 二、ElasticSearch 基础知识

## 2.1 初识 ElasticSearch

### 2.1.1 什么是ElasticSearch

elasticsearch 是一款非常强大的开源[搜索引擎](https://so.csdn.net/so/search?q=搜索引擎&spm=1001.2101.3001.7020)，可以帮助我们从海量数据中快速找到需要的内容。结合 kibana 、 Logstash 、 Beats ，也就是 elastic stack （ ELK ）。被广泛应用在日志数据分析、实时监控等领域。

![image-20250418上午113706333](./assets/image-20250418%E4%B8%8A%E5%8D%88113706333.png)

>2004 年 Shay Banon 基于 Lucene 开发了 Compass
>	2010 年 Shay Banon 重写了 Compass ，取名为 Elasticsearch 。
>	官网地址：https://www.elastic.co/cn/
>	相比与 lucene ， Elasticsearch具备下列优势：
>
>- 支持分布式，可水平扩展
>- 提供 Restful 接口，可被任何语言调用



### 2.1.2 数据格式

`ElasticSearch` 是面向文档型数据库，一条数据在这里就是一个文档。为了方便大家理解，我们将 Elasticsearch 里存储文档数据和关系型数据库 MySQL 存储数据的概念进行一个类比

![image-20250418下午120449978](./assets/image-20250418%E4%B8%8B%E5%8D%88120449978.png)

ES 里的 Index 可以看做一个库，而 Types 相当于表，Documents 则相当于表的行。这里 Types 的概念已经被逐渐弱化，Elasticsearch 6.X 中，一个 index 下已经只能包含一个type，Elasticsearch 7.X 中, Type 的概念已经被删除了。



### 2.1.3 索引

索引分为正向索引和倒排索引，elasticsearch 采用倒排索引，对文档内容分词，分成一个一个的词条，对词条创建索引，并记录词条所在文档的信息。查询时先根据词条查询到文档 id ，而后获取到文档。

- 文档（ document ）：每条数据就是一个文档，文档数据会被序列化为 json 格式后存储在 elasticsearch 中

- 词条（ term ）：文档按照语义分成的词语

> - **正向索引**：指文档到关键词的映射关系，即对于给定的一个或多个文档，记录每个文档中出现的所有单词及其位置等信息。
>
> - **倒排索引**：从关键词到文档的映射关系，即针对每个词汇建立一个列表，记录包含该词的所有文档编号及可能的相关信息。



### 2.1.4 分词器

在Elasticsearch中，分词器（Tokenizer）是分析过程中的一个重要组成部分。它负责将文本数据分割成单独的词汇单元（tokens），这些tokens随后可以被进一步处理以支持全文搜索等功能。Elasticsearch中的分析过程包括字符过滤、分词和token过滤三个阶段，而分词器主要负责第二个阶段。

> [分词器看这篇文章](https://booksea.blog.csdn.net/article/details/135327954?fromshare=blogdetail&sharetype=blogdetail&sharerId=135327954&sharerefer=PC&sharesource=Happy_lifer&sharefrom=from_link)

## 2.2 索引库操作


### 2.2.1 settings(索引设置)
`settings`定义索引的底层配置参数，如分片数、副本数、刷新间隔等。主要的配置项有：
- **`number_of_shards`**：主分片数量（创建时固定，不可修改）。
- **`number_of_replicas`**：副本分片数量（可动态调整）。
- **`refresh_interval`**：控制数据刷新到倒排索引的频率（默认 `1s`）。
- **`analysis`**：定义分词器（如 `ik_max_word`）和分析规则。
- **`translog.durability`**：事务日志的持久化策略（`request` 或 `async`）。
- **`merge.policy`**：分片合并策略（如最大分片大小）。


### 2.2.2 索引映射

Mapping（映射）是定义索引中字段的结构、数据类型及其属性的核心机制。它决定了数据如何被存储、索引和查询，类似于传统数据库中的表结构定义（Schema）。常见的 mapping 属性包括：

- type ：字段数据类型，常见的简单类型有：
  - 字符串： text (那些需要通过分词器处理后再存储到搜索引擎中的数据)、 keyword(指的是不需要被分词器解析的数据类型)
  - 数值： long 、 integer 、 short 、 byte 、 double 、 float
  - 布尔： boolean
  - 日期： date
  - 对象： object
- index ：是否创建索引，默认为 true
- `index_options`（索引选项）：控制倒排索引的详细程度。**可选值**：
    - `doc`：仅记录文档 ID（最小存储）。
    - `freqs`：记录文档 ID 和词频（支持 `term` 查询）。
    - `positions`：记录位置信息（支持短语搜索）。
    - `offsets`：记录字符偏移量（支持高亮显示）。
- analyzer ：**常用分析器**：
    - `standard`：标准分词（默认）。
    - `ik_max_word`：中文最大分词（适合搜索）。
    - `keyword`：不分词（适合 `keyword` 类型）。
- properties ：该字段的子字段

### 2.2.3 索引别名（Aliases）
为索引设置别名，简化查询和管理，支持无缝切换索引。



### 2.2.4 创建索引

ES 中通过 Restful 请求操作索引库、文档。请求内容用 DSL 语句来表示，创建索引库和 mapping 的 DSL 语法如下：

```json
PUT /索引库名称
{
  "mappings": {
    "properties": {
      " 字段名 ": {
        "type": "text",
        "analyzer": "ik_smart"
      },
      " 字段名 2": {
        "type": "keyword",
        "index": "false"
      },
      " 字段名 3": {
        "properties": {
          " 子字段 ": {
            "type": "keyword"
          }
        }
      }
    }
  }
}

```

例如：

```json
PUT /iam
{
  "mappings": {
    "properties": {
      "info":{
        "type": "text",
        "analyzer": "ik_smart"
      },
      "email":{
        "type": "keyword",
        "index": "false"
      },
      "name":{
        "properties": {
          "firstName": {
            "type": "keyword"
          }
        }
      }
    }
  }
}

```

返回的结果为：

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "index": "iam"
}

```

### 2.2.5 其它操作

```json
# 查看索引
GET /索引库名称

# 删除索引
DELETE /索引库名称

# 修改索引
PUT / 索引库名 /_mapping

PUT /iam/_mapping
{
  "properties": {
    "age": {
      "type": "integer"
    }
  }
}

```


## 2.3 文档操作

Elasticsearch 中的文档（Document）是存储数据的基本单位，支持 **CRUD**（增删改查）和批量操作。

### 2.3.1 新增文档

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


### 2.3.2 查询文档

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


### 2.3.3 删除


### 2.3.4 修改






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

