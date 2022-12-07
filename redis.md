# Redis

## 1、索引



  数据结构  string hash list set sorted set
  bigkey 无法准确预料数据规模 举例 社交类大v的关注列表  不得不使用时 用hmget代替hgetall  @3.1  
  缓存穿透、缓存击穿、缓存雪崩        @3.1
  热点缓存Key重建                  @3.1
  缓存与数据库双写不一致  （分布式读写锁/阿里cancal中间件,监控数据库binlog来设置缓存）  @3.1
  开发规范                        @3.1  

  Redis-benchmark 测试性能
  集群



## 2、相关经验与代码
  pythonlib - Xt4Redis
  开发规范：  阿里巴巴官方Redis开发规范.pdf ; @3.1


## 3、知识点与超链接

  
   3.1【Redis】6. Redis缓存设计与性能优化 https://blog.csdn.net/janewash/article/details/123363580
   3.2 Redis性能优化 https://blog.csdn.net/weixin_46619605/article/details/121836678
   3.3 redis cluster 集群 https://www.cnblogs.com/lykxqhh/p/5690923.html
   3.4 redis 单机 性能优化 https://blog.csdn.net/zhengzhaoyang122/article/details/112293953

## 4、系统性的书籍、理论知识

## 5、度量指标

  UV: 用户访问数 
  QPS：单机（加备份）最高十万


## 5、考点、习题

## 6、个人思考解读

