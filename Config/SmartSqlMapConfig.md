``` xml
<?xml version="1.0" encoding="utf-8" ?>
<SmartSqlMapConfig xmlns="http://SmartSql.net/schemas/SmartSqlMapConfig.xsd">
  <Settings
    IsWatchConfigFile="true"
  />
  <Database>
    <DbProvider Name="SqlClientFactory" ParameterPrefix="@" Type="System.Data.SqlClient.SqlClientFactory,System.Data.SqlClient"/>
    <Write Name="WriteDB" ConnectionString="Data Source=.;database=TestDB;uid=sa;pwd=SmartSql.net"/>
    <Read Name="ReadDB-0" ConnectionString="Data Source=.;database=TestDB;uid=sa;pwd=SmartSql.net" Weight="80"/>
    <Read Name="ReadDB-1" ConnectionString="Data Source=.;database=TestDB;uid=sa;pwd=SmartSql.net" Weight="20"/>
  </Database>
  <SmartSqlMaps>
    <SmartSqlMap Path="Maps/T_Test.xml"></SmartSqlMap>
  </SmartSqlMaps>
</SmartSqlMapConfig>
```
## Settings
| 属性 | 取值 | 说明 |
| ------------- |:-------------:| -----:|
| IsWatchConfigFile | bool | 是否开启配置监控（用于配置文件热更新） |

## Database
| 元素 | 说明 |
| ------------- |:-----:|
| DbProvider |  数据访问提供者 |
| Write |  写库 |
| Read |  读库 |

## DbProvider
| 属性 | 取值 | 说明 |
| ------------- |:-------------:| -----:|
| Name | string | 名称 |
| ParameterPrefix | string | 参数前缀（SqlServer:**@** | MySQL:**?** |Oracle:**:**） |
| Type | string | 类型 |
## Write
| 属性 | 取值 | 说明 |
| ------------- |:-------------:| -----:|
| Name | string | 名称 |
| ConnectionString | string |数据库访问字符串 |
## Read
| 属性 | 取值 | 说明 |
| ------------- |:-------------:| -----:|
| Name | string | 名称 |
| ConnectionString | string |数据库访问字符串 |
| Weight | int |读库权重（用于权重筛选） |

## SmartSqlMaps
| 元素 | 说明 |
| ------------- |:-----:|
| SmartSqlMap |  Sql配置映射文件 |
## SmartSqlMap
| 属性 | 取值 | 说明 |
| ------------- |:-------------:| -----:|
| Path | string | 文件路径 |
