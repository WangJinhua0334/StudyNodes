
Spring事务分为`本地事务`和`分布式事务`
事务是数据库中的概念，保证数据库操作的ACID特性
>`本地事务`：指在一个单一的数据库或资源管理器内执行的操作集合。这些操作要么全部成功完成并提交（commit），要么在遇到错误时全部回滚（rollback），以保证数据的一致性。
>`分布式事务`是指跨越多个独立的数据库或资源管理器的操作集合。每个参与的资源管理器都必须同意对数据进行一致性的修改。为了协调这些跨系统的操作，通常使用两阶段提交协议（2PC）或者更先进的补偿机制如SAGA模式。


## 1. 本地事务（一般称为Spring事务）
看这篇微信公众号文章即可
https://mp.weixin.qq.com/s/6tRPXwXnWUW4mVfCdBlkog

对应的视频：【Spring 事务一网打尽】https://www.bilibili.com/video/BV1Eq4y1R7Ds?p=3&vd_source=26ac1728944c886af9cbbfa262ed938f

## 2. 分布式事务



