# 面试被怼 “UUID 精通”？分布式 ID 生成 5 大方案 + 避坑指南，从踩雷到落地

<font style="color:rgba(0, 0, 0, 0.85) !important;">面试官盯着简历上 “精通分布式 ID 生成，用 UUID 支撑千万级订单系统” 的字样，抬眼就是三连暴击：“上线半个月订单 ID 撞车，用户付两次钱咋解释？100 万数据后查询从 0.2 秒飙到 0.8 秒，问题在哪？大促每秒 5 万 ID 生成超时，UUID 性能坑咋破？”</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">你慌了 ——UUID 不是全球唯一吗？咋会出这么多问题？其实，分布式 ID 生成远非 “选个 UUID” 那么简单，从碰撞风险到性能损耗，从分布式兼容到容灾兜底，每个环节都藏着能让你凌晨删数据的坑。今天就从 UUID 的 “翻车现场” 说起，拆透 5 种主流方案，再给你一份避坑清单，下次面试再聊 ID 生成，让面试官点头说 “懂行”。</font>

## <font style="color:rgb(0, 0, 0);">一、先踩透 UUID 的坑：别再被 “全球唯一” 骗了</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">很多人觉得 “UUID = 绝对唯一 + 高可用”，但实际项目里，UUID 的坑能让你踩得怀疑人生。先搞懂 UUID 的本质：它是 128 位数字，通常以 36 位字符串形式存在（如</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">550e8400-e29b-41d4-a716-446655440000</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">），常用版本是 v1 和 v4，问题全在这俩版本里。</font>

![1758203284753-c4a1471a-3d78-4e20-8631-99b74b41895c.png](./img/vKBVPtzvtBeGtAWB/1758203284753-c4a1471a-3d78-4e20-8631-99b74b41895c-390813.png)

### <font style="color:rgb(0, 0, 0);">1. 坑 1：“理论唯一”≠“实际不撞”，随机数种子是隐形炸弹</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">UUID v4 靠 “纯随机数” 生成，官方宣称 “碰撞概率比中两次五百万 + 被雷劈三次还低”，但</font>**<font style="color:rgb(0, 0, 0) !important;">第三方库(</font>\*\*\*\*<font style="color:rgba(0, 0, 0, 0.85);">非官方的</font>**<code>**<font style="color:rgb(0, 0, 0);">java.util.UUID</font>**</code>**<font style="color:rgb(0, 0, 0) !important;">)的 bug 会把概率拉满</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">。</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">我见过一个团队踩过这坑：用某语言的 UUID 库生成订单 ID，高并发下每秒生成 3000 个 ID，三个月后突然发现重复订单 —— 查源码才知道，该库的随机数种子依赖系统时间，毫秒级内生成的 ID 种子相同，导致高频重复。等发现时，数据库里已堆积 2000 多条重复 ID 的脏数据，团队熬夜删数据、补订单，还赔了用户退款差价。</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">UUID v1 更坑：靠 “时间戳 + MAC 地址” 生成，MAC 地址会暴露服务器硬件信息（比如黑客能通过 ID 反推服务器 IP），直接踩了安全红线，金融、电商场景根本不敢用。</font>

### <font style="color:rgb(0, 0, 0);">2. 坑 2：性能差到离谱，字符串是 “隐形性能杀手”</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">你以为 UUID 生成快？实测数据说话：在 Java 环境下，生成 100 万条 ID，UUID v4 需要 128 毫秒，而雪花算法仅需 19 毫秒，</font>**<font style="color:rgb(0, 0, 0) !important;">速度差 7 倍</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">！</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">更致命的是数据库性能：UUID 是 36 位字符串，而雪花算法是 64 位数字。InnoDB 索引对字符串的处理效率远低于数字 —— 字符串索引需要逐字符比较，数字只需数值对比，</font>**<font style="color:rgb(0, 0, 0) !important;">相同数据量下，字符串索引查询速度慢 30% 以上</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">。</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">我维护过一个订单表：用 UUID 当主键，数据量到 100 万时，单条订单查询耗时从 0.2 秒涨到 0.8 秒；换成自增 ID 后，查询直接降到 0.1 秒。原因很简单：UUID 是随机无序的，新 ID 可能比旧 ID 小，InnoDB 会频繁触发 “页分裂”（调整索引结构），时间长了索引碎片化，性能自然崩了。</font>

## <font style="color:rgb(0, 0, 0);">二、分布式 ID 生成 5 大方案：按场景对号入座，避开所有坑</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">UUID 不能用，那该选啥？5 种方案，从原理到实操细节，帮你精准选型。</font>

### <font style="color:rgb(0, 0, 0);">方案 1：数据库自增 ID—— 小系统 “懒人首选”</font>

**<font style="color:rgb(0, 0, 0) !important;">核心原理</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：建表时给 ID 字段加</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">AUTO_INCREMENT</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">，插入数据时数据库自动生成唯一 ID（从 1 开始递增），比如用户表</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">id</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">字段，插一条涨一条，无需额外代码。</font>

#### <font style="color:rgb(0, 0, 0);">实操细节 & 避坑点</font>

* **<font style="color:rgb(0, 0, 0) !important;">分库分表防重复</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：单库自增没问题，多库分表会重复（比如表 1 和表 2 都从 1 开始自增）。解决方案是 “步长自增”：给每个分表配置不同起始值和步长，比如表 1 从 1 开始、步长 2（1,3,5...），表 2 从 2 开始、步长 2（2,4,6...），确保 ID 不重复。</font>
* **<font style="color:rgb(0, 0, 0) !important;">防敏感信息泄露</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：自增 ID 是连续的（比如订单 ID 从 10086 涨到 10186，竞争对手能算出你一天卖 100 单）。解决办法：给 ID 加随机前缀，比如 10086→2340010086（前缀 “234” 是固定随机数），既保留有序性，又隐藏真实订单量。</font>

#### <font style="color:rgb(0, 0, 0);">优缺点 & 适用场景</font>

| **<font style="color:rgb(0, 0, 0) !important;">优点</font>** | **<font style="color:rgb(0, 0, 0) !important;">缺点</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">实现简单，无额外依赖</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">分布式分表需手动配置步长</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">小系统（公司 OA、小型 CRM）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">索引性能优（数字有序）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">并发高时数据库成瓶颈</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">低并发（QPS<1000）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">支持 ID 连续查询</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">连续 ID 泄露业务数据</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">无需跨库扩展的场景</font> |

### <font style="color:rgb(0, 0, 0);">方案 2：雪花算法（Snowflake）—— 高并发 “扛把子”</font>

**<font style="color:rgb(0, 0, 0) !important;">核心原理</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：Twitter 开源的分布式 ID 算法，用 64 位长整型（BIGINT）拆分为 3 部分，确保全局唯一且有序：</font>

* <font style="color:rgba(0, 0, 0, 0.85) !important;">41 位时间戳：记录毫秒级时间（从自定义起始时间开始算），可支撑 69 年（</font><code><font style="color:rgb(0, 0, 0);">2^41 / 1000 / 60 / 60 / 24 / 365 ≈ 69</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">）；</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">10 位机器 ID：标识不同服务器（</font><code><font style="color:rgb(0, 0, 0);">2^10=1024</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">，支持 1024 台机器集群）；</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">12 位序列号：同一毫秒内生成的 ID 序号（</font><code><font style="color:rgb(0, 0, 0);">2^12=4096</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">，单台机器每秒可生成 409.6 万 ID）。</font>

![1758285593696-30989c26-3991-4bce-bd9c-599a1ea789cd.png](./img/vKBVPtzvtBeGtAWB/1758285593696-30989c26-3991-4bce-bd9c-599a1ea789cd-067484.png)

#### <font style="color:rgb(0, 0, 0);">实操细节 & 避坑点</font>

* **<font style="color:rgb(0, 0, 0) !important;">时钟回拨问题（最致命）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：服务器时钟突然回拨（比如 NTP 同步时时间跳回 300 毫秒），会导致生成重复 ID。解决方案：</font>
  1. <font style="color:rgba(0, 0, 0, 0.85) !important;">记录每台机器最后一次生成 ID 的时间戳；</font>
  2. <font style="color:rgba(0, 0, 0, 0.85) !important;">若当前时间戳 < 最后一次时间戳，说明发生回拨，暂停生成 ID，等待时钟追上最后一次时间戳（比如回拨 300 毫秒，就等 300 毫秒再生成）；</font>
  3. <font style="color:rgba(0, 0, 0, 0.85) !important;">若回拨时间超过阈值（比如 1 秒），直接报错，避免长时间阻塞。</font>
* **<font style="color:rgb(0, 0, 0) !important;">机器 ID 分配</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：手动给每台机器配 ID 容易出错，可用 ZooKeeper 自动分配 —— 机器启动时向 ZooKeeper 申请唯一 ID（如节点</font><code><font style="color:rgb(0, 0, 0);">/snowflake/machineId/</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">下的自增节点），退出时释放 ID，支持动态扩容。</font>

#### <font style="color:rgb(0, 0, 0);">优缺点 & 适用场景</font>

| **<font style="color:rgb(0, 0, 0) !important;">优点</font>** | **<font style="color:rgb(0, 0, 0) !important;">缺点</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">高性能（内存生成，无 IO）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">依赖服务器时钟，需处理回拨</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">分布式高并发（电商大促）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">支持 1024 台机器集群</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">需手动配置起始时间（避免到期）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">高 QPS（QPS>1 万）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">ID 有序，索引友好</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">不兼容旧 UUID 系统</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">分库分表场景</font> |

### <font style="color:rgb(0, 0, 0);">方案 3：美团 Leaf——“开箱即用” 的工业级方案</font>

**<font style="color:rgb(0, 0, 0) !important;">核心原理</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：美团开源的分布式 ID 生成框架，基于雪花算法优化，支持两种模式：</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">雪花模式（解决时钟回拨）和号段模式（降低数据库依赖）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">，适合中大型系统。</font>

#### <font style="color:rgb(0, 0, 0);">两种模式详解</font>

1. **<font style="color:rgb(0, 0, 0) !important;">号段模式（性能优先）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">原理：提前从数据库拿一段 ID（比如 “1-1000”）存到内存，业务生成 ID 时直接从内存取，用完后再去数据库拿下一段（“1001-2000”）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">优势：减少数据库访问（内存生成），即使数据库宕机，内存里的号段仍能支撑一段时间，容灾性强；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">注意：服务器宕机时，未用完的号段会丢失（比如 “1-1000” 只用了 500 个，宕机后重启拿 “1001-2000”），ID 会断号，但大部分业务（如订单）不关心连续性，可接受。</font>
2. **<font style="color:rgb(0, 0, 0) !important;">雪花模式（可靠优先）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">优化点：机器 ID 由 ZooKeeper 自动分配，无需手动配置；时钟回拨时，短回拨（<5 毫秒）等待，长回拨（>5 毫秒）直接报错，避免重复；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">性能：单机 QPS 达 10 万 +，集群 QPS 达 100 万 +，满足大促需求。</font>

#### <font style="color:rgb(0, 0, 0);">优缺点 & 适用场景</font>

| **<font style="color:rgb(0, 0, 0) !important;">优点</font>** | **<font style="color:rgb(0, 0, 0) !important;">缺点</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">开箱即用，支持两种模式</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">号段模式会断号</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">中大型分布式系统</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">容灾性强（数据库宕机可用）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">依赖 ZooKeeper（雪花模式）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">电商、支付、物流等核心业务</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">自带监控（号段剩余报警）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">部署成本比雪花算法高</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">需高可用 + 高并发场景</font> |

### <font style="color:rgb(0, 0, 0);">方案 4：UUID v7——UUID 的 “救赎版”</font>

**<font style="color:rgb(0, 0, 0) !important;">核心原理</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：针对 UUID v4 的无序问题优化，在 128 位 ID 中加入时间戳：</font>

* <font style="color:rgba(0, 0, 0, 0.85) !important;">前 48 位：毫秒级时间戳（从 1970-01-01 开始），确保 ID 按时间有序；</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">后 80 位：随机数（保证唯一性）；</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">格式：兼容 UUID v4（36 位字符串），可直接替换旧系统的 UUID。</font>

#### <font style="color:rgb(0, 0, 0);">实操细节 & 避坑点</font>

* **<font style="color:rgb(0, 0, 0) !important;">语言支持</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：Java JDK17 及以下不原生支持 UUID v7，需用第三方库（如</font><code><font style="color:rgb(0, 0, 0);">com.fasterxml.uuid:java-uuid-generator:4.0.1</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">）；</font>
* **<font style="color:rgb(0, 0, 0) !important;">性能上限</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：虽比 v4 有序，但仍是字符串，生成速度和索引性能不如雪花算法（实测生成 100 万 ID 需 80 毫秒，比雪花算法慢 4 倍）。</font>

#### <font style="color:rgb(0, 0, 0);">优缺点 & 适用场景</font>

| **<font style="color:rgb(0, 0, 0) !important;">优点</font>** | **<font style="color:rgb(0, 0, 0) !important;">缺点</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">兼容旧 UUID 系统</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">性能不如数字型 ID</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">需兼容旧 UUID 架构的系统</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">按时间有序，减少页分裂</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">部分语言需第三方库</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">中低并发（QPS<5000）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">无需额外依赖</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">字符串存储占用空间大</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">不想重构旧 ID 逻辑的场景</font> |

### <font style="color:rgb(0, 0, 0);">方案 5：Redis 自增 ID——“有 Redis 就用它”</font>

**<font style="color:rgb(0, 0, 0) !important;">核心原理</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：利用 Redis 的</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">INCR</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">命令（原子性自增）生成 ID，比如定义键</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">order:id</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">，每次调用</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">INCR order:id</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">，返回的结果就是唯一 ID（从 1 开始递增）。</font>

#### <font style="color:rgb(0, 0, 0);">实操细节 & 避坑点</font>

* **<font style="color:rgb(0, 0, 0) !important;">高可用保障</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：Redis 单点故障会导致 ID 生成不可用，需部署主从集群 + 哨兵模式，确保 Redis 宕机时自动切换；</font>
* **<font style="color:rgb(0, 0, 0) !important;">持久化防丢失</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：开启 AOF（Append Only File）+ RDB（快照）持久化，避免 Redis 重启后 ID 重置（比如</font><code><font style="color:rgb(0, 0, 0);">order:id</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">涨到 10 万，重启后变回 1）；</font>
* **<font style="color:rgb(0, 0, 0) !important;">性能优化</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：高并发时可批量生成 ID（比如一次</font><code><font style="color:rgb(0, 0, 0);">INCRBY order:id 1000</font></code><font style="color:rgba(0, 0, 0, 0.85) !important;">拿 1000 个 ID 存内存，减少 Redis 访问）。</font>

#### <font style="color:rgb(0, 0, 0);">优缺点 & 适用场景</font>

| **<font style="color:rgb(0, 0, 0) !important;">优点</font>** | **<font style="color:rgb(0, 0, 0) !important;">缺点</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">实现简单（1 行命令）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">依赖 Redis 高可用集群</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">已部署 Redis 的系统</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">原子性强，无重复</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">性能不如雪花算法（有网络 IO）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">中高并发</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">支持跨服务共享</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">持久化配置复杂</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">需跨服务生成统一 ID 的场景</font> |

## <font style="color:rgb(0, 0, 0);">三、分布式 ID 选型指南：3 步搞定，不踩坑</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">不用再纠结 “选哪个”，按以下 3 步对号入座：</font>

1. **<font style="color:rgb(0, 0, 0) !important;">看系统规模</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">小系统（QPS<1000，无分库分表）：选</font>**<font style="color:rgb(0, 0, 0) !important;">数据库自增 ID</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">，省事儿；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">中大型系统（QPS>1 万，分布式集群）：选</font>**<font style="color:rgb(0, 0, 0) !important;">美团 Leaf（雪花模式）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;"> </font><font style="color:rgba(0, 0, 0, 0.85) !important;">或</font>**<font style="color:rgb(0, 0, 0) !important;">雪花算法</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">。</font>
2. **<font style="color:rgb(0, 0, 0) !important;">看技术栈依赖</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">已用 Redis：选</font>**<font style="color:rgb(0, 0, 0) !important;">Redis 自增 ID</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">（无需额外引入组件）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">旧系统用 UUID：选</font>**<font style="color:rgb(0, 0, 0) !important;">UUID v7</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">（兼容现有逻辑）。</font>
3. **<font style="color:rgb(0, 0, 0) !important;">看业务需求</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">需 ID 连续（如票务系统）：选</font>**<font style="color:rgb(0, 0, 0) !important;">数据库自增 ID</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">（加随机前缀）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">需高可用容灾（如支付系统）：选</font>**<font style="color:rgb(0, 0, 0) !important;">美团 Leaf（号段模式）</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">（数据库宕机仍可用）。</font>

## <font style="color:rgb(0, 0, 0);">四、必避的 5 个致命坑：上线前必查</font>

1. **<font style="color:rgb(0, 0, 0) !important;">算好 ID 长度，别中途改字段</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">INT 类型自增最大 21 亿，用户量超 21 亿或订单量超 21 亿，必须用 BIGINT（最大 922 亿亿）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">雪花算法 41 位时间戳需自定义起始时间（比如从 2024-01-01 开始，而非 1970 年），避免 69 年有效期浪费。</font>
2. **<font style="color:rgb(0, 0, 0) !important;">加监控，别等出问题才发现</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">美团 Leaf 号段剩余量 < 10% 时报警（避免号段用完无法生成 ID）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">Redis 主从切换、雪花时钟回拨时触发通知（用 Prometheus+Grafana 监控）。</font>
3. **<font style="color:rgb(0, 0, 0) !important;">别暴露敏感信息</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">订单 ID、用户 ID 别用纯自增，加随机前缀（如 10086→23410086）或 Base64 编码（如 10086→MTAwODY=）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">避免 ID 包含 MAC 地址、服务器 IP（如 UUID v1）。</font>
4. **<font style="color:rgb(0, 0, 0) !important;">测碰撞，高并发下必验证</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">上线前用压测工具（如 JMeter）模拟每秒 10 万 ID 生成，跑 24 小时，检查是否有重复；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">多机器集群测试（比如 100 台机器同时生成 ID），验证分布式唯一性。</font>
5. **<font style="color:rgb(0, 0, 0) !important;">备预案，极端场景有兜底</font>**<font style="color:rgba(0, 0, 0, 0.85) !important;">：</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">雪花时钟回拨超阈值：临时切换到 Redis 自增 ID（提前做好切换逻辑）；</font>
   * <font style="color:rgba(0, 0, 0, 0.85) !important;">Redis 集群宕机：启用本地缓存的备用号段（如提前存 1 万条备用 ID）。</font>

## <font style="color:rgb(0, 0, 0);">最后：别再让 “精通” 变成面试坑</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">分布式 ID 生成，不是 “选个 UUID” 或 “抄个雪花算法” 就叫 “精通”。从 UUID 的碰撞风险到雪花算法的时钟回拨，从分库分表的 ID 分配到容灾兜底的预案，每个环节都需要结合业务场景、技术栈、性能需求综合考量。</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">下次简历上再写 “精通分布式 ID 生成”，先问自己：</font>

* <font style="color:rgba(0, 0, 0, 0.85) !important;">UUID 的 3 个坑我踩过吗？怎么解决的？</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">雪花算法时钟回拨的 3 种处理方案我清楚吗？</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">美团 Leaf 的号段模式和雪花模式区别是什么？</font>
* <font style="color:rgba(0, 0, 0, 0.85) !important;">上线前的碰撞测试、监控告警我做过吗？</font>

<font style="color:rgba(0, 0, 0, 0.85) !important;">把这些问题想透，再聊 ID 生成，才是真正的 “精通”。</font>
