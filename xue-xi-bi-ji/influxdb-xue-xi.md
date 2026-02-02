# InfluxDb学习

### 1.基础

#### 1.1时序数据库的定义

​ 什么是时间序列数据（Time Series Data，TSD，以下简称时序）从定义上来说，就是一串按时间维度索引的数据。用描述性的语言来解释什么是时序数据，简单的说，就是这类数据描述了某个被测量的主体在一个时间范围内的每个时间点上的测量值。它普遍存在于IT基础设施、运维监控系统和物联网中。

对时序数据进行建模的话，会包含三个重要部分，分别是：主体，时间点和测量值。套用这套模型，你会发现你在日常工作生活中，无时无刻不在接触着这类数据。

* 如果你是一个运维人员，监控数据是一类时序数据，例如对于机器的CPU的监控数据，就是记录着每个时间点机器上CPU的实际消耗值。
* 如果你是银行主管，银行一个一个订单就是一组组的时序数据，告知着你每天的进出账，一个月的交易额。

#### 1.2 时序数据的特点

* measurement: 度量的数据集，类似于关系数据库中的表格
* point：数据点，类似于传统数据库的row
* timestamp：时间戳，表示数据采集的时间点（UTC）
* tag：

## ![UTOOLS1577352847474.png](https://gsh456-gallery.oss-cn-hangzhou.aliyuncs.com/UTOOLS1577352847474.png)

metrics 指标数据和events 区别，看他们是不是按时采样

metrics 按时生成

metrics

1. Regular data(metrics)
2. 时间分布均匀可以进行 forecasting
3. Example：monitoring

Irregular data(Events)

1. unpredicatable intervals
2. still in temporal order
3. Example：user clicks

influxDb 默认按照七天一个分片（autogen）

influx 删除策略是按照 分片进行，分片中的所有数据过期才把分片进行删除。

系统 默认分片是取决于数据保留时间。例如保留时长《2天：1小时

2天《保留时间《6个月：1天，保留六个月以上：7天

过期数据的处理1.丢弃2.降采样（down-sampling）

分片时长选择

​ 长分片： 1. 多时段查询处理的数据量会放大

​ 2.整体性能较好：数据冗余少，压缩率高

​ 短分片：

1. 灵活、易管理、删除分片，增量备份
2. 更多的分片，索引和元数据的存储和管理

influx官方分片建议

1. 分片时长：最长典型查询时间范围的两倍
2. 单个分片的数据要不要过少（>10w），也不要过多
3. 分片中单个时间线的数据量>1k
4. backfilling（填充历史数据）：选择长分片

Schema设计

​ tagk、tagv要简短

​ tag和field

​ tag有索引，而field没有

​ tag是制度穿，field支持int，float

​ 选择tag 1.经常要查询的元数据2.需要groupBy

​ 选择field：1.需要函数只算，2.非字符串

注意注意时间线的（series）膨胀（影响内存使用和性能的主要因素）

不要在measurement名称中嵌入数据：使用tag

influxQL 技巧

1. 查询尽量指定时间范围，利用数据分片减少数据访问量。
2. 使用where条件做过滤，限制时间线的数量。
3. 尽量避免 select \* 。
4. 使用子查询，突破InfluxQL语法限制。
   1. 函数嵌套，进部分函数支持嵌套，count(DISTINCT))
   2. 二次过滤
   3.

### 7常用命令：

#### 1）database相关

`show databases` 查看所有数据库（当前用户）

`create database <database_name>` 创建数据库

`drop database <database_name>` 删除数据库

`use database_name` 使用数据库

#### 2）measurement相关

​ `use <database_name>` 切换数据库

​ `show measurements` 查看当前数据的所有表格

​ `drop measurement <measurement>` 删除表

​ `SHOW TAG VALUES WITH KEY = "uuid"` 获取按uuid

#### 3）user

`show users` 显示用户 `create user “username” with password ‘password’` 创建用户 `create user “username” with password ‘password’ with all privileges` 创建管理员权限的用户 `drop user 'username'` 删除用户 `SET PASSWORD FOR admin ='password'`

### 8基本查询

​ influxDb的基本的查询语句和关系数据库查询语法类似，但是远远没有关系数据库的语法强大。

#### 1）select & where

​ 基本查询语句，可用使用 where设定查询条件 and 连接更多查询条件

语法

```sql
SELECT * FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

例子

```sql
select * from "jvm_memory_used" where time>='2019-12-23' and time < '2019-12-25' limit 10 tz('Asia/Shanghai')
```

#### 2）多表查询

​ influxDb虽然支持多表查询，但是功能较弱，

例子

```sql
SELECT * FROM "jvm_classes_loaded","jvm_classes_unloaded" WHERE time > now() - 5m
```

#### 3）limit

​ 限制查询数量，返回当前排序的10条数据，用于限制返回数据的数量。

语法：

```sql
SELECT COUNT(<field_key>) FROM <measurement_name> [WHERE <stuff>]  limit <N>
```

这里的N 既为限制返回的数量。该语法可以配合group by 等使用，详看group by

#### 4）null

​ influxDb判断字段是否为空和其他数据库略有不同

​ 语法：

```sql
SELECT * FROM <measurement_name> where <field_key> != ''
```

​ 这里 influxDb 才用的是 `where field_key !=''` 进行判断的

​ 例子

```sql
SELECT * FROM "http_server_requests"   where ip != '' limit 100 tz('Asia/Shanghai')
```

​ 查询请求表中 ip字段不为空的数据。

#### 5）tz('Asia/Shanghai')

​ 时区矫正操作，influxDb默认查询的time字段使用的是UTC默认的时区，暂时未查询到设置默认时区的方法，只能每个查询最后加上 `tz('Asia/Shanghai')`进行时区转换 。

```sql
SELECT * FROM "http_server_requests"   where ip != '' limit 100 tz('Asia/Shanghai')
```

#### 6）order by 排序

​ `select * from CPU_ALL limit 10` 查询表格的十条数据

​ `select max(*) from "jvm_memory_used"` 查询表中的最大值

#### 7）now() 当前时间

​ 当前日期，可做限制条件在 where 后面使用，但是无法在 select后使用

​ `select * from "jvm_memory_used" where "uuid" =~ /192.168.3.11:7001/` 查询uuid为 指定字符串的数据，注意字段用 双引号，等于用 `=~` 后面的值用，`/`用把字符串包裹。

[参考链接](https://www.linuxdaxue.com/influxdb-study-series-manual.html])

### 9高级查询

#### 1）group by

#### 2）slimit

用于限制分组的数量，例如 group by 返回的分组数量有点多，就可以指定取前几个分组的数据。

#### 3）fill()

​ 一般用在group by 的后面，用于数据的填充或者过滤，一般的用法有四个

1. fill(null) 默认，如果无数据就填充为空
2. fill(0) 没有数据用0填充
3. fill(none) 没有数据过滤
4. fill(linear) 无数据的内容，根据上下条数据自动计算，可以让 grafana的曲线更平滑。

### 10 聚合类函数

InfluxDB提供了很多的有用的函数，本文及接下来几篇文章就来给大家介绍下这些常用的函数。

#### 1） count()函数

​ 返回一个（field）字段中的非空值的数量。 ​ 语法 ：

```sql
SELECT COUNT(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
>SELECT COUNT(water_level) FROM h2o_feet
name: h2o_feet
--------------
time                           count
1970-01-01T00:00:00Z     15258
```

说明 water\_level这个字段在 h2o\_feet表中共有15258条数据。

注意：InfluxDB中的函数如果没有指定时间的话，会默认以 epoch 0 (`1970-01-01T00:00:00Z`) 作为时间。

可以在where 中加入时间条件，如下：

```sql
> SELECT COUNT(water_level) FROM h2o_feet WHERE time >= '2015-08-18T00:00:00Z' AND time < '2015-09-18T17:00:00Z' GROUP BY time(4d)
name: h2o_feet
--------------
time                           count
2015-08-17T00:00:00Z     1440
2015-08-21T00:00:00Z     1920
2015-08-25T00:00:00Z     1920
2015-08-29T00:00:00Z     1920
2015-09-02T00:00:00Z     1915
2015-09-06T00:00:00Z     1920
2015-09-10T00:00:00Z     1920
2015-09-14T00:00:00Z     1920
2015-09-18T00:00:00Z     335
```

这样结果中会包含时间结果。

#### 2）DISTINCT()函数

返回一个字段（field）的唯一值。

语法：

```sql
SELECT DISTINCT(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例

```sql
> SELECT DISTINCT("level description") FROM h2o_feet
name: h2o_feet
--------------
time                           distinct
1970-01-01T00:00:00Z     between 6 and 9 feet
1970-01-01T00:00:00Z     below 3 feet
1970-01-01T00:00:00Z     between 3 and 6 feet
1970-01-01T00:00:00Z     at or greater than 9 feet
```

这个例子显示level description这个字段共有四个值，然后将其显示了出来，时间为默认时间。

#### 3）MEAN() 函数

返回一个字段（field）中的值的算术平均值（平均值）。字段类型必须是长整型或float64。

语法格式：

```sql
SELECT MEAN(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例

```sql
> SELECT MEAN(water_level) FROM h2o_feet
name: h2o_feet
--------------
time                           mean
1970-01-01T00:00:00Z     4.286791371454075
```

说明water\_level字段的平均值为`4.286791371454075`

\`\`时间为默认时间，当然，你也可以加入where条件。

#### 4）MEDIAN()函数

从单个字段（field）中的排序值返回中间值（中位数）。字段值的类型必须是长整型或float64格式。

语法：

```sql
SELECT MEDIAN(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例

```sql
> SELECT MEDIAN(water_level) from h2o_feet
name: h2o_feet
--------------
time                           median
1970-01-01T00:00:00Z     4.124
```

说明表中 water\_level字段的中位数是 4.124

#### 5）SPREAD()函数

返回字段的最小值和最大值之间的差值。数据的类型必须是长整型或float64。

语法：

```sql
SELECT SPREAD(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例

```sql
> SELECT SPREAD(water_level) FROM h2o_feet
name: h2o_feet
--------------
time                            spread
1970-01-01T00:00:00Z      10.574
```

#### 6）SUM()函数

返回一个字段中的所有值的和。字段的类型必须是长整型或float64。

语法：

```sql
SELECT SUM(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例：

```sql
> SELECT SUM(water_level) FROM h2o_feet
name: h2o_feet
--------------
time                           sum
1970-01-01T00:00:00Z     67777.66900000002
```

此语句计算出了 h2o\_feet表中 所有 water\_level 字段的和。

### 11选择类函数

#### 1）TOP()函数

作用：返回一个字段中最大的N个值，字段类型必须是长整型或float64类型。

语法：

```sql
SELECT TOP( <field_key>[,<tag_key(s)>],<N> )[,<tag_key(s)>|<field_key(s)>] [INTO_clause] FROM_clause [WHERE_clause] [GROUP_BY_clause] [ORDER_BY_clause] [LIMIT_clause] [OFFSET_clause] [SLIMIT_clause] [SOFFSET_clause]
```

使用示例

```sql
> SELECT TOP("water_level",3) FROM "h2o_feet"

name: h2o_feet
time                   top
----                   ---
2015-08-29T07:18:00Z   9.957
2015-08-29T07:24:00Z   9.964
2015-08-29T07:30:00Z   9.954
```

这个例子返回表中 water\_level字段中最大的三个值。

#### 2）BOTTOM()函数

作用：返回一个字段中最小的N个值。字段类型必须是长整型或float64类型。

语法：

```sql
SELECT BOTTOM(<field_key>[,<tag_keys>],<N>)[,<tag_keys>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

使用示例

```sql
> SELECT BOTTOM(water_level,3) FROM h2o_feet
name: h2o_feet
--------------
time                           bottom
2015-08-29T14:30:00Z     -0.61
2015-08-29T14:36:00Z     -0.591
2015-08-30T15:18:00Z     -0.594
```

这个例子返回表中 water\_level字段中最小的三个值。

也可将关联tag放在一起查询，但如果tag值少于N的值，则返回的值的个数只会取tag中字段值少的那个。

如下所示：

```sql
> SELECT BOTTOM(water_level,location,3) FROM h2o_feet
name: h2o_feet
--------------
time                           bottom     location
2015-08-29T10:36:00Z     -0.243     santa_monica
2015-08-29T14:30:00Z     -0.61      coyote_creek
```

语句取最小的三个值，然而结果只返回了2个值，因为 location 这个tag只有 两个取值。

#### 3）FIRST()函数

作用：返回一个字段中最老的取值。

语法：

```sql
SELECT FIRST(<field_key>)[,<tag_key(s)>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT FIRST(water_level) FROM h2o_feet WHERE location = 'santa_monica'
name: h2o_feet
--------------
time                           first
2015-08-18T00:00:00Z     2.064
```

这个语句返回了 在 location为santa\_monica条件下，最旧的那个water\_level字段的取值和时间。

#### 4）LAST()函数

作用：返回一个字段中最新的取值。

语法：

```sql
SELECT LAST(<field_key>)[,<tag_key(s)>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT LAST(water_level),location FROM h2o_feet WHERE time >= '2015-08-18T00:42:00Z' and time <= '2015-08-18T00:54:00Z'
name: h2o_feet
--------------
time                           last      location
2015-08-18T00:54:00Z     6.982     coyote_creek
```

#### 5）MAX()函数

作用：返回一个字段中的最大值。该字段类型必须是长整型，float64，或布尔类型。

语法：

```sql
SELECT MAX(<field_key>)[,<tag_key(s)>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT MAX(water_level),location FROM h2o_feet
name: h2o_feet
--------------
time                           max       location
2015-08-29T07:24:00Z     9.964     coyote_creek
```

#### 6）MIN()函数

作用：返回一个字段中的最小值。该字段类型必须是长整型，float64，或布尔类型。

语法：

```sql
SELECT MIN(<field_key>)[,<tag_key(s)>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT MIN(water_level),location FROM h2o_feet
name: h2o_feet
--------------
time                          min       location
2015-08-29T14:30:00Z    -0.61     coyote_creek
```

#### 7）PERCENTILE()函数

作用：返回排序值排位为N的百分值。字段的类型必须是长整型或float64。

百分值是介于100到0之间的整数或浮点数，包括100。

语法：

```sql
SELECT PERCENTILE(<field_key>, <N>)[,<tag_key(s)>] FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT PERCENTILE(water_level,5),location FROM h2o_feet
name: h2o_feet
--------------
time                      percentile     location
2015-08-28T12:06:00Z      1.122             santa_monica
```

就是将water\_level字段按照不同的location求百分比，然后取第五位数据。

### 12变换类函数

#### 1）DERIVATIVE()函数

作用：返回一个字段在一个series中的变化率。

InfluxDB会计算按照时间进行排序的字段值之间的[差异](https://www.linuxdaxue.com/tag/%E5%B7%AE%E5%BC%82/)，并将这些结果转化为单位变化率。其中，单位可以指定，默认为1s。

语法：

```sql
SELECT DERIVATIVE(<field_key>, [<unit>]) FROM <measurement_name> [WHERE <stuff>]
```

其中，`unit`取值可以为以下几种：

```sql
u --microseconds
s --seconds
m --minutes
h --hours
d --days
w --weeks
```

DERIVATIVE()函数还可以在GROUP BY time()的条件下与聚合函数嵌套使用，格式如下：

```sql
SELECT DERIVATIVE(AGGREGATION_FUNCTION(<field_key>),[<unit>]) FROM <measurement_name> WHERE <stuff> GROUP BY time(<aggregation_interval>)
```

示例：

假设location = santa\_monica 条件下数据有以下几条：

```sql
name: h2o_feet
--------------
time                           water_level
2015-08-18T00:00:00Z     2.064
2015-08-18T00:06:00Z     2.116
2015-08-18T00:12:00Z     2.028
2015-08-18T00:18:00Z     2.126
2015-08-18T00:24:00Z     2.041
2015-08-18T00:30:00Z     2.051
```

计算每一秒的变化率：

```sql
> SELECT DERIVATIVE(water_level) FROM h2o_feet WHERE location = 'santa_monica' LIMIT 5
name: h2o_feet
--------------
time                           derivative
2015-08-18T00:06:00Z     0.00014444444444444457
2015-08-18T00:12:00Z     -0.00024444444444444465
2015-08-18T00:18:00Z     0.0002722222222222218
2015-08-18T00:24:00Z     -0.000236111111111111
2015-08-18T00:30:00Z     2.777777777777842e-05
```

第一行数据的计算公式为`(2.116 - 2.064) / (360s / 1s)`

计算每六分钟的变化率

```sql
> SELECT DERIVATIVE(water_level,6m) FROM h2o_feet WHERE location = 'santa_monica' LIMIT 5
name: h2o_feet
--------------
time                           derivative
2015-08-18T00:06:00Z     0.052000000000000046
2015-08-18T00:12:00Z     -0.08800000000000008
2015-08-18T00:18:00Z     0.09799999999999986
2015-08-18T00:24:00Z     -0.08499999999999996
2015-08-18T00:30:00Z     0.010000000000000231
```

第一行数据的计算过程如下：`(2.116 - 2.064) / (6m / 6m)`

计算每12分钟的变化率：

```sql
> SELECT DERIVATIVE(water_level,12m) FROM h2o_feet WHERE location = 'santa_monica' LIMIT 5
name: h2o_feet
--------------
time                           derivative
2015-08-18T00:06:00Z     0.10400000000000009
2015-08-18T00:12:00Z     -0.17600000000000016
2015-08-18T00:18:00Z     0.19599999999999973
2015-08-18T00:24:00Z     -0.16999999999999993
2015-08-18T00:30:00Z     0.020000000000000462
```

第一行数据计算过程为：`(2.116 - 2.064 / (6m / 12m)`

计算每12分钟最大值的变化率

```sql
> SELECT DERIVATIVE(MAX(water_level)) FROM h2o_feet WHERE location = 'santa_monica' AND time >= '2015-08-18T00:00:00Z' AND time < '2015-08-18T00:36:00Z' GROUP BY time(12m)
name: h2o_feet
--------------
time                           derivative
2015-08-18T00:12:00Z     0.009999999999999787
2015-08-18T00:24:00Z     -0.07499999999999973
```

这个函数功能非常多，也非常复杂，更多对于此功能的详细解释请看官网：[https://docs.influxdata.com/influxdb/v0.13/query\_language/functions/#derivative](https://www.linuxdaxue.com/wp-content/themes/template/inc/go.php?url=https://docs.influxdata.com/influxdb/v0.13/query_language/functions/#derivative)

#### 2）DIFFERENCE()函数

作用：返回一个字段中连续的时间值之间的差异。字段类型必须是长整型或float64。

最基本的语法：

```sql
SELECT DIFFERENCE(<field_key>) FROM <measurement_name> [WHERE <stuff>]
```

与GROUP BY time()以及其他嵌套函数一起使用的语法格式：

```sql
SELECT DIFFERENCE(<function>(<field_key>)) FROM <measurement_name> WHERE <stuff> GROUP BY time(<time_interval>)
```

其中，函数可以包含以下几个：

```sql
COUNT()`, `MEAN()`, `MEDIAN()`,`SUM()`, `FIRST()`, `LAST()`, `MIN()`, `MAX()`, 和 `PERCENTILE()。
```

使用示例

例子中使用的源数据如下所示：

```sql
> SELECT water_level FROM h2o_feet WHERE location='santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:36:00Z'
name: h2o_feet
--------------
time                            water_level
2015-08-18T00:00:00Z      2.064
2015-08-18T00:06:00Z      2.116
2015-08-18T00:12:00Z      2.028
2015-08-18T00:18:00Z      2.126
2015-08-18T00:24:00Z      2.041
2015-08-18T00:30:00Z      2.051
2015-08-18T00:36:00Z      2.067
```

计算`water_level`间的差异：

```sql
> SELECT DIFFERENCE(water_level) FROM h2o_feet WHERE location='santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:36:00Z'
name: h2o_feet
--------------
time                            difference
2015-08-18T00:06:00Z      0.052000000000000046
2015-08-18T00:12:00Z      -0.08800000000000008
2015-08-18T00:18:00Z      0.09799999999999986
2015-08-18T00:24:00Z      -0.08499999999999996
2015-08-18T00:30:00Z      0.010000000000000231
2015-08-18T00:36:00Z      0.016000000000000014
```

[数据类型](https://www.linuxdaxue.com/tag/%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B/)都为float类型。

#### 3）ELAPSED()函数

作用：返回一个字段在连续的时间间隔间的差异，间隔单位可选，默认为1纳秒。

单位可选项如下图：

![l2kDcF.png](https://s2.ax1x.com/2020/01/08/l2kDcF.png)

语法：

```sql
SELECT ELAPSED(<field_key>, <unit>) FROM <measurement_name> [WHERE <stuff>]
```

示例：

计算h2o\_feet字段在纳秒间隔下的差异。

```sql
> SELECT ELAPSED(water_level) FROM h2o_feet WHERE location = 'santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:24:00Z'
name: h2o_feet
--------------
time                            elapsed
2015-08-18T00:06:00Z      360000000000
2015-08-18T00:12:00Z      360000000000
2015-08-18T00:18:00Z      360000000000
2015-08-18T00:24:00Z      360000000000
```

在一分钟间隔下的差异率：

```sql
> SELECT ELAPSED(water_level,1m) FROM h2o_feet WHERE location = 'santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:24:00Z'
name: h2o_feet
--------------
time                            elapsed
2015-08-18T00:06:00Z      6
2015-08-18T00:12:00Z      6
2015-08-18T00:18:00Z      6
2015-08-18T00:24:00Z      6
```

注意：如果设置的时间间隔比字段数据间的时间间隔更大时，则函数会返回0，如下所示：

```sql
> SELECT ELAPSED(water_level,1h) FROM h2o_feet WHERE location = 'santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:24:00Z'
name: h2o_feet
--------------
time                            elapsed
2015-08-18T00:06:00Z      0
2015-08-18T00:12:00Z      0
2015-08-18T00:18:00Z      0
2015-08-18T00:24:00Z      0
```

#### 4）MOVING\_AVERAGE()函数

作用：返回一个连续字段值的移动平均值，字段类型必须是长整形或者float64类型。

语法：

基本语法

```sql
SELECT MOVING_AVERAGE(<field_key>,<window>) FROM <measurement_name> [WHERE <stuff>]
```

与其他函数和GROUP BY time()语句一起使用时的语法

```sql
SELECT MOVING_AVERAGE(<function>(<field_key>),<window>) FROM <measurement_name> WHERE <stuff> GROUP BY time(<time_interval>)
```

此函数可以和以下函数一起使用：

```sql
COUNT()`, `MEAN()`,`MEDIAN()`, `SUM()`, `FIRST()`, `LAST()`, `MIN()`, `MAX()`, and `PERCENTILE().
```

示例：

```sql
> SELECT water_level FROM h2o_feet WHERE location = 'santa_monica' AND time >= '2015-08-18T00:00:00Z' and time <= '2015-08-18T00:36:00Z'
name: h2o_feet
--------------
time                            water_level
2015-08-18T00:00:00Z      2.064
2015-08-18T00:06:00Z      2.116
2015-08-18T00:12:00Z      2.028
2015-08-18T00:18:00Z      2.126
2015-08-18T00:24:00Z      2.041
2015-08-18T00:30:00Z      2.051
2015-08-18T00:36:00Z      2.067
```

#### 5）NON\_NEGATIVE\_DERIVATIVE()函数

作用：返回在一个series中的一个字段中值的变化的非负速率。

语法：

```sql
SELECT NON_NEGATIVE_DERIVATIVE(<field_key>, [<unit>]) FROM <measurement_name> [WHERE <stuff>]
```

其中unit取值可以为以下几个：

[![image](https://www.linuxdaxue.com/wp-content/uploads/2016/07/image_thumb-9.png)](https://www.linuxdaxue.com/wp-content/uploads/2016/07/image-9.png)

与聚合类函数放在一起使用时的语法如下所示：

```sql
SELECT NON_NEGATIVE_DERIVATIVE(AGGREGATION_FUNCTION(<field_key>),[<unit>]) FROM <measurement_name> WHERE <stuff> GROUP BY time(<aggregation_interval>)
```

此函数示例请参阅：[DERIVATIVE()](https://www.linuxdaxue.com/influxdb-study-influxdb-transformations-funcitons.html#title-0)\`\`函数

#### 6）STDDEV()函数

作用：返回一个字段中的值的标准偏差。值的类型必须是长整型或float64类型。

语法：

```sql
SELECT STDDEV(<field_key>) FROM <measurement_name> [WHERE <stuff>] [GROUP BY <stuff>]
```

示例：

```sql
> SELECT STDDEV(water_level) FROM h2o_feet
name: h2o_feet
--------------
time                           stddev
1970-01-01T00:00:00Z     2.279144584196145
```

示例2：

```sql
> SELECT STDDEV(water_level) FROM h2o_feet WHERE time >= '2015-08-18T00:00:00Z' and time < '2015-09-18T12:06:00Z' GROUP BY time(1w), location
name: h2o_feet
tags: location = coyote_creek
time                           stddev
----                           ------
2015-08-13T00:00:00Z     2.2437263080193985
2015-08-20T00:00:00Z     2.121276150144719
2015-08-27T00:00:00Z     3.0416122170786215
2015-09-03T00:00:00Z     2.5348065025435207
2015-09-10T00:00:00Z     2.584003954882673
2015-09-17T00:00:00Z     2.2587514836274414

name: h2o_feet
tags: location = santa_monica
time                           stddev
----                           ------
2015-08-13T00:00:00Z     1.11156344587553
2015-08-20T00:00:00Z     1.0909849279082366
2015-08-27T00:00:00Z     1.9870116180096962
2015-09-03T00:00:00Z     1.3516778450902067
2015-09-10T00:00:00Z     1.4960573811500588
2015-09-17T00:00:00Z     1.075701669442093
```
