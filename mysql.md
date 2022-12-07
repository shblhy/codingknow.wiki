# Mysql

## 1、索引

  索引
  查询次数
  配置
  硬件升级
  集群
  系统配置
  表引擎
  事务、锁使用
  表结构优化
  sql优化



## 2、相关经验与代码
  
  开发规范：  https://blog.csdn.net/shida219/article/details/112760219


## 3、知识点与超链接

  
   3.1 开发规范:https://blog.csdn.net/shida219/article/details/112760219

   3.2 Mysql性能优化 https://blog.csdn.net/m0_52789121/article/details/124776827

   3.3 Mysql集群 https://blog.csdn.net/qq_41296669/article/details/124460465

   3.4 mysql索引类型 https://blog.csdn.net/Ghost_hell/article/details/119822128

   3.5 主从延迟处理 https://blog.csdn.net/yao583224426/article/details/122217533 忍受大法 数据库同步写方案 选择性强制读主 中间件选择路由法 缓存路由大法

## 4、系统性的书籍、理论知识


## 5、度量指标

  UV: 用户访问数 
  QPS：单机 千/万


## 5、考点、习题

###   mysql 大小写处理：
   
    无法建立同名(大小写不同)的表
    无法建立主键同名(大小写不同)的数据
    搜索时默认不区分大小写，搜索 "aa" 可以同时搜索到 "AA"
    需要严格区分大小写应该加 binary： eg. SELECT * FROM pair_pair WHERE BINARY pm2_status='stopP';
    包含与严格区分大小写结合：  SELECT * FROM pair_pair WHERE BINARY pm2_status LIKE "%topP%";

## 6、个人思考解读

