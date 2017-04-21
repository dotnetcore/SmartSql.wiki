# SmartSql
## 0. Why ?
 - MyBatis.Net 不再更新维护。
 - 拥抱 跨平台、.NET Core，是时候了。 
 - 基于Dapper，不再重复造轮子。Dapper性能你懂的。

## 1. So SmartSql
 - SmartSql = Dapper + MyBatis 
 - TargetFramework: .NETStandard,Version=v1.4

## 2. 主要特性 (√ 为已完成，未打 √ 为计划特性)
- 1 ORM 
  - 1.1 Sync √
  - 1.2 Async √
- 2 XmlConfig & XmlStatement -> Sql  √
  - 2.1 SmartSqlMapConfig & SmartSqlMap √  (是的，你猜对了，和MyBatis一样，通过XML配置分离SQL。)
  - 2.2 Config Hot Update ->ConfigWatcher & Reload √ (配置文件热更新：当你需要修改Sql的时候，直接修改SqlMap配置文件，保存即可。)
- 3 读写分离 √
  - 3.1 读写分离 √ 
  - 3.2 多读库 权重筛选 √ （配置多读库，根据读库权重选举读库）
- 4 Logging √
  - 4.1 NLog √ （当你需要跟踪调试的时候一切都是那么一目了然）
- 5 DAO
  - 5.1 DAO √
  - 5.2 DAO Tool  √
    - 5.2.1 Template Xml & Entity & DAO  √
    - 5.2.2 Generate Tool  √
- 6 Query Cache  √
  - 6.1 SmartSql.Cache.Memory  √
      - 6.1.1 Fifo  √
      - 6.1.2 Lru  √
  - 6.2 SmartSql.Cache.Redis  √
- 7 ~~分布式事务~~
- 8 ~~主从同步~~