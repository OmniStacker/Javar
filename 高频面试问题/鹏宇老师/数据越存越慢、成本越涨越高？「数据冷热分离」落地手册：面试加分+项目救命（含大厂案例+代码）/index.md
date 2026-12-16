# 数据越存越慢、成本越涨越高？「数据冷热分离」落地手册：面试加分 + 项目救命（含大厂案例 + 代码）

<font style="color:rgb(0, 0, 0);">在业务爆发期，你是否遇到过这样的困境：</font>

* <font style="color:rgb(0, 0, 0);">热库（MySQL）里堆了 3 年的历史订单，查询响应从 100ms 飙到 500ms；</font>
* <font style="color:rgb(0, 0, 0);">SSD 存储成本居高不下，明明 80% 的数据半年没被访问过，却还占着高价资源；</font>
* <font style="color:rgb(0, 0, 0);">金融合规要求留存 5 年交易日志，直接存热库会拖垮核心业务……</font>

<font style="color:rgb(0, 0, 0);">这些问题的核心解法，正是「数据冷热分离」—— 不仅是面试高频考点，更是中大型系统的 “性能优化 + 成本控制” 双引擎。本文结合实战方案、可落地代码和典型案例，把冷热分离从原理讲到实操，看完就能应用到项目中。</font>

## <font style="color:rgb(0, 0, 0);">一、先搞懂：什么是数据冷热分离？（附生活类比）</font>

<font style="color:rgb(0, 0, 0);">数据冷热分离的本质，是 **“按需分配存储资源”**：根据数据的「访问频率」和「业务重要性」，将数据分为 “热”“冷” 两类，存储到不同性能的介质中，平衡性能、成本与业务需求。</font>

### <font style="color:rgb(0, 0, 0);">1. 冷热数据核心区别</font>

| **<font style="color:rgb(0, 0, 0) !important;">维度</font>** | **<font style="color:rgb(0, 0, 0) !important;">热数据</font>** | **<font style="color:rgb(0, 0, 0) !important;">冷数据</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">访问频率</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">高（日均 10 + 次，如实时订单）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">低（月均 1 次以内，如历史账单）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">响应要求</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">毫秒级（核心业务不能卡）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">分钟 / 小时级（非实时查询可接受）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">数据变更</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">频繁（如用户余额、商品库存）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">基本不变（如归档日志、旧订单）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">存储介质</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">SSD / 内存（高性能、高成本）</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">HDD / 对象存储（低成本、大容量）</font> |

### <font style="color:rgb(0, 0, 0);">2. 生活类比：理解更直观</font>

<font style="color:rgb(0, 0, 0);">这个逻辑在日常生活中随处可见，不用死记硬背：</font>

* <font style="color:rgb(0, 0, 0);">邮件系统：近期工作邮件放收件箱（热），1 年前的邮件归档到历史文件夹（冷）；</font>
* <font style="color:rgb(0, 0, 0);">家居收纳：常用的餐具放厨房台面（热），换季的被子塞衣柜顶层（冷）；</font>
* <font style="color:rgb(0, 0, 0);">图书馆：热门畅销书放入口显眼区（热），老旧工具书存地下室书架（冷）。</font>

![1761902618783-3c0c1a35-605d-452a-a22e-a817d384929e.png](./img/Hu3lwreh16CT56wD/1761902618783-3c0c1a35-605d-452a-a22e-a817d384929e-747439.png)

## <font style="color:rgb(0, 0, 0);">二、为什么必须做冷热分离？3 个核心价值（附数据支撑）</font>

<font style="color:rgb(0, 0, 0);">不是所有系统都需要做冷热分离 —— 当数据量达到「百万级」且持续增长，或核心接口响应超 200ms 时，它就从 “可选项” 变成 “必选项”，核心价值体现在 3 个维度：</font>

### <font style="color:rgb(0, 0, 0);">1. 成本维度：砍掉 50%-70% 的存储开销</font>

<font style="color:rgb(0, 0, 0);">热数据依赖的 SSD 单价约 1.5 元 / GB，而冷数据用的 HDD 或对象存储（如阿里云 OBS）单价仅 0.3-0.5 元 / GB。</font><font style="color:rgb(0, 0, 0);">以一个日均产生 10 万订单的电商为例：</font>

* <font style="color:rgb(0, 0, 0);">热数据（3 个月内订单）约 900 万条，占 100GB，用 SSD 成本 150 元；</font>
* <font style="color:rgb(0, 0, 0);">冷数据（3 个月前订单）约 2700 万条，占 300GB，用 HDD 成本 90 元；</font><font style="color:rgb(0, 0, 0);">若不分离，全部用 SSD 需 600 元，</font>**<font style="color:rgb(0, 0, 0) !important;">分离后直接省 75% 成本</font>**<font style="color:rgb(0, 0, 0);">。</font>

### <font style="color:rgb(0, 0, 0);">2. 性能维度：核心接口响应提速 30%+</font>

<font style="color:rgb(0, 0, 0);">热库（如 MySQL）的缓存资源（如 Buffer Pool）是有限的，若被冷数据占用，会导致热数据查询命中率下降。</font><font style="color:rgb(0, 0, 0);">某支付系统优化前：热库混存 1 年数据，缓存命中率 65%，支付接口响应 280ms；</font><font style="color:rgb(0, 0, 0);">优化后：热库只存 3 个月数据，缓存命中率 92%，支付接口响应降至 120ms，</font>**<font style="color:rgb(0, 0, 0) !important;">提速 57%</font>**<font style="color:rgb(0, 0, 0);">。</font>

### <font style="color:rgb(0, 0, 0);">3. 业务维度：满足合规 + 支撑数据增长</font>

* <font style="color:rgb(0, 0, 0);">合规需求：金融、电商等行业需留存历史数据（如《支付业务管理办法》要求订单存 5 年），冷存储可实现 “长期留存不影响热库性能”；</font>
* <font style="color:rgb(0, 0, 0);">扩展性：冷数据用高扩展存储（如 HDFS），热库无需频繁扩容，应对 10 倍数据增长也无需重构架构。</font>

![1761902674842-344d2f80-fdf5-4040-9f43-f1744df175d0.png](./img/Hu3lwreh16CT56wD/1761902674842-344d2f80-fdf5-4040-9f43-f1744df175d0-441525.png)

## <font style="color:rgb(0, 0, 0);">三、怎么区分冷热数据？2 个核心维度 + 判断逻辑代码</font>

<font style="color:rgb(0, 0, 0);">区分冷热数据是落地的第一步，不能凭感觉，需基于「可量化的指标」，核心有 2 个维度：</font>

### <font style="color:rgb(0, 0, 0);">1. 维度 1：时间维度（最常用，适合 “越老越冷门” 的数据）</font>

**<font style="color:rgb(0, 0, 0) !important;">判断规则</font>**<font style="color:rgb(0, 0, 0);">：按数据创建 / 更新时间划分，如 “1 年内为热数据，1 年以上为冷数据”。</font>**<font style="color:rgb(0, 0, 0) !important;">适用场景</font>**<font style="color:rgb(0, 0, 0);">：订单、日志、交易记录等 —— 时间越久，访问概率越低。</font>

#### <font style="color:rgb(0, 0, 0);">伪代码：时间维度判断逻辑</font>

```java
/**
 * 时间维度判断：是否为冷数据
 * @param dataCreateTime 数据创建时间（毫秒时间戳）
 * @return true=冷数据，false=热数据
 */
public boolean isColdDataByTime(long dataCreateTime) {
    // 定义冷数据阈值：1年（365天*24小时*3600秒*1000毫秒）
    long coldDataThreshold = 365L * 24 * 3600 * 1000;
    // 当前时间 - 数据创建时间 > 阈值 → 冷数据
    return System.currentTimeMillis() - dataCreateTime > coldDataThreshold;
}
```

### <font style="color:rgb(0, 0, 0);">2. 维度 2：访问频率维度（适合 “热门度决定访问量” 的数据）</font>

**<font style="color:rgb(0, 0, 0) !important;">判断规则</font>**<font style="color:rgb(0, 0, 0);">：按近 N 天的访问次数划分，如 “近 30 天访问≥5 次为热数据，否则为冷数据”。</font>**<font style="color:rgb(0, 0, 0) !important;">适用场景</font>**<font style="color:rgb(0, 0, 0);">：商品、内容、用户资料等 —— 热门商品访问多，冷门商品访问少。</font>

#### <font style="color:rgb(0, 0, 0);">伪代码：访问频率维度判断逻辑</font>

```java
/**
 * 访问频率维度判断：是否为冷数据
 * @param dataId 数据ID（如商品ID）
 * @param days 统计天数（如30天）
 * @param minVisitCount 热数据最小访问次数（如5次）
 * @return true=冷数据，false=热数据
 */
public boolean isColdDataByVisit(String dataId, int days, int minVisitCount) {
    // 从访问日志表查询近N天的访问次数（实际需走缓存，避免查库）
    long visitCount = visitLogDao.countVisit(dataId, days);
    // 访问次数 < 阈值 → 冷数据
    return visitCount < minVisitCount;
}
```

### <font style="color:rgb(0, 0, 0);">3. 注意：避免 “一刀切”</font>

<font style="color:rgb(0, 0, 0);">实际项目中可结合两个维度，比如：</font>

* <font style="color:rgb(0, 0, 0);">新数据（3 个月内）：即使访问少，也暂存热库（防止突然变热门）；</font>
* <font style="color:rgb(0, 0, 0);">旧数据（1 年以上）：无论访问次数，直接归为冷数据。</font>

![1761902695468-230ac5be-9952-48a4-b14c-26eccd75d8c2.png](./img/Hu3lwreh16CT56wD/1761902695468-230ac5be-9952-48a4-b14c-26eccd75d8c2-570337.png)

## <font style="color:rgb(0, 0, 0);">四、4 种冷数据迁移方案：优缺点 + 代码示例（附选型建议）</font>

<font style="color:rgb(0, 0, 0);">区分完冷热数据，核心是 “怎么把冷数据从热库迁移到冷库”。4 种主流方案各有优劣，需结合场景选型：</font>

### <font style="color:rgb(0, 0, 0);">方案 1：业务层代码方案（侵入性强，尽量不用）</font>

**<font style="color:rgb(0, 0, 0) !important;">核心逻辑</font>**<font style="color:rgb(0, 0, 0);">：在数据写操作（新增 / 更新）时，嵌入冷热判断逻辑，直接决定存热库还是冷库。</font>

#### <font style="color:rgb(0, 0, 0);">伪代码：业务层嵌入判断</font>

```java
/**
 * 订单创建接口（业务层嵌入冷热分离逻辑）
 */
@Service
public class OrderService {
    @Autowired
    private HotOrderDao hotOrderDao; // 热库订单DAO
    @Autowired
    private ColdOrderDao coldOrderDao; // 冷库订单DAO

    public void createOrder(OrderDTO orderDTO) {
        // 1. 业务逻辑：创建订单（如计算金额、扣库存）
        // ...

        // 2. 嵌入冷热判断（按时间维度：未来3个月内为热数据）
        boolean isCold = isColdDataByTime(orderDTO.getCreateTime());
        if (isCold) {
            // 冷数据：存冷库
            coldOrderDao.insert(orderDTO);
        } else {
            // 热数据：存热库
            hotOrderDao.insert(orderDTO);
        }
    }
}
```

**<font style="color:rgb(0, 0, 0) !important;">优缺点</font>**<font style="color:rgb(0, 0, 0);">：</font>

* <font style="color:rgb(0, 0, 0);">优点：实时性高（写入时直接分类）；</font>
* <font style="color:rgb(0, 0, 0);">缺点：① 侵入核心业务代码，改 bug 风险高；② 数据不写就不触发判断（冷数据躺热库）；③ 拖慢业务接口响应。</font>

**<font style="color:rgb(0, 0, 0) !important;">选型建议</font>**<font style="color:rgb(0, 0, 0);">：仅用于 “数据必须实时分类，且无替代方案” 的极端场景（如金融实时交易），日常尽量不用。</font>

### <font style="color:rgb(0, 0, 0);">方案 2：任务调度方案（中小厂首选，性价比高）</font>

**<font style="color:rgb(0, 0, 0) !important;">核心逻辑</font>**<font style="color:rgb(0, 0, 0);">：用分布式定时任务（如 XXL-Job、Quartz）在业务低峰期（如凌晨 2 点）扫描热库，批量迁移冷数据。</font>

#### <font style="color:rgb(0, 0, 0);">实战代码：XXL-Job 定时迁移任务</font>

```java
/**
 * XXL-Job定时任务：迁移热库冷数据到冷库
 */
@XxlJob("coldDataMigrationJob")
public void coldDataMigration() throws Exception {
    XxlJobLogger.log("冷数据迁移任务开始执行");

    // 1. 分页扫描热库订单表（按时间维度：1年以上为冷数据）
    long pageNum = 1;
    long pageSize = 1000;
    while (true) {
        // 查询热库中1年以上的订单（分页避免内存溢出）
        List<OrderDO> coldOrderList = hotOrderDao.listColdOrders(
            System.currentTimeMillis() - 365L*24*3600*1000,
            pageNum,
            pageSize
        );
        if (CollectionUtils.isEmpty(coldOrderList)) {
            break; // 无数据，退出循环
        }

        // 2. 批量迁移到冷库
        coldOrderDao.batchInsert(coldOrderList);

        // 3. 批量删除热库冷数据（或标记为“已迁移”）
        hotOrderDao.batchDelete(coldOrderList.stream()
            .map(OrderDO::getId)
            .collect(Collectors.toList()));

        XxlJobLogger.log("迁移完成第{}页，共{}条数据", pageNum, coldOrderList.size());
        pageNum++;
    }

    XxlJobLogger.log("冷数据迁移任务执行结束");
}
```

**<font style="color:rgb(0, 0, 0) !important;">优缺点</font>**<font style="color:rgb(0, 0, 0);">：</font>

* <font style="color:rgb(0, 0, 0);">优点：① 非侵入（不改业务代码）；② 适合时间维度迁移；③ 中小厂技术栈匹配（XXL-Job 部署简单）；</font>
* <font style="color:rgb(0, 0, 0);">缺点：① 迁移非实时（有延迟，如凌晨迁前一天的冷数据）；② 大数据量扫描可能占用热库资源。</font>

**<font style="color:rgb(0, 0, 0) !important;">选型建议</font>**<font style="color:rgb(0, 0, 0);">：中小厂首选，尤其适合订单、日志等 “时间维度” 冷数据。</font>

### <font style="color:rgb(0, 0, 0);">方案 3：binlog 监听方案（零侵入，适合访问频率维度）</font>

**<font style="color:rgb(0, 0, 0) !important;">核心逻辑</font>**<font style="color:rgb(0, 0, 0);">：用 Canal 监听热库 binlog 日志（数据库变更记录），解析出变更数据后判断是否为冷数据，触发迁移。</font>

#### <font style="color:rgb(0, 0, 0);">实战步骤：</font>

1. **<font style="color:rgb(0, 0, 0) !important;">Canal 配置</font>**<font style="color:rgb(0, 0, 0);">：监听热库</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">order</font></code><font style="color:rgb(0, 0, 0);">表的 binlog（仅关注</font><code><font style="color:rgba(0, 0, 0, 0.85) !important;">update</font></code><font style="color:rgb(0, 0, 0);">事件，因新增数据默认是热数据）；</font>

```xml
<!-- canal/conf/example/instance.properties -->
# 监听的数据库表（热库订单表）
canal.instance.filter.regex=test\\.order
# 仅监听update事件（新增数据暂存热库，更新时再判断）
canal.instance.filter.event=update
```

2. **<font style="color:rgb(0, 0, 0) !important;">Canal 客户端处理逻辑</font>**<font style="color:rgba(0, 0, 0, 0.85);">：</font>

```java
/**
 * Canal客户端：监听binlog，迁移冷数据
 */
@Component
public class CanalColdDataHandler implements EntryHandler<OrderDO> {
    @Autowired
    private ColdOrderDao coldOrderDao;
    @Autowired
    private HotOrderDao hotOrderDao;

    // 监听order表的update事件
    @Override
    public void update(OrderDO before, OrderDO after) {
        // 判断更新后的数据是否为冷数据（按访问频率：近30天访问≤1次）
        boolean isCold = isColdDataByVisit(after.getId(), 30, 1);
        if (isCold) {
            // 迁移到冷库
            coldOrderDao.insert(after);
            // 删除热库数据
            hotOrderDao.deleteById(after.getId());
            log.info("binlog监听：订单{}已迁移到冷库", after.getId());
        }
    }

    // 新增/删除事件暂不处理（新增存热库，删除同步删冷库）
    @Override public void insert(OrderDO after) {}
    @Override public void delete(OrderDO before) {}
}
```

**<font style="color:rgb(0, 0, 0) !important;">优缺点</font>**<font style="color:rgb(0, 0, 0);">：</font>

* <font style="color:rgb(0, 0, 0);">优点：① 零侵入（不碰业务代码）；② 适合访问频率维度迁移；</font>
* <font style="color:rgb(0, 0, 0);">缺点：① 依赖数据变更（长期不更新的冷数据迁不走）；② 需额外部署 Canal，运维成本略高。</font>

**<font style="color:rgb(0, 0, 0) !important;">选型建议</font>**<font style="color:rgb(0, 0, 0);">：大厂常用，适合商品、用户资料等 “访问频率维度” 冷数据。</font>

### <font style="color:rgb(0, 0, 0);">方案 4：DBA 人工方案（一次性冷启动，搭配自动方案用）</font>

**<font style="color:rgb(0, 0, 0) !important;">核心逻辑</font>**<font style="color:rgb(0, 0, 0);">：系统初期积累的历史冷数据，由 DBA 写 SQL/ETL 脚本批量迁移，后续用定时任务或 binlog 方案自动化。</font>

#### <font style="color:rgb(0, 0, 0);">示例 SQL 脚本：批量迁移历史冷数据</font>

```sql
-- 1. 批量插入热库冷数据到冷库（1年以上订单）
INSERT INTO cold_order (id, order_no, amount, create_time)
SELECT id, order_no, amount, create_time
FROM hot_order
WHERE create_time < DATE_SUB(NOW(), INTERVAL 1 YEAR);

-- 2. 批量删除热库冷数据
DELETE FROM hot_order
WHERE create_time < DATE_SUB(NOW(), INTERVAL 1 YEAR);
```

**<font style="color:rgb(0, 0, 0) !important;">优缺点</font>**<font style="color:rgb(0, 0, 0);">：</font>

* <font style="color:rgb(0, 0, 0);">优点：① 快准狠（一次性处理大量历史数据）；② 适合系统冷启动；</font>
* <font style="color:rgb(0, 0, 0);">缺点：① 无法自动化（每次需人工执行）；② 风险高（需 DBA 严格校验数据一致性）。</font>

**<font style="color:rgb(0, 0, 0) !important;">选型建议</font>**<font style="color:rgb(0, 0, 0);">：仅用于 “系统初期冷启动”，后续必须搭配定时任务或 binlog 方案实现自动化。</font>

### <font style="color:rgb(0, 0, 0);">4 种方案选型总结</font>

| **<font style="color:rgb(0, 0, 0) !important;">方案类型</font>** | **<font style="color:rgb(0, 0, 0) !important;">核心场景</font>** | **<font style="color:rgb(0, 0, 0) !important;">侵入性</font>** | **<font style="color:rgb(0, 0, 0) !important;">推荐度（中小厂 / 大厂）</font>** |
| :--- | :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">业务层代码</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">极端实时场景</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">强</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">★☆☆☆☆ / ★☆☆☆☆</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">任务调度</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">时间维度 + 中小厂</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">无</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">★★★★★ / ★★★☆☆</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">binlog 监听</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">访问频率维度 + 大厂</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">无</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">★★☆☆☆ / ★★★★★</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">DBA 人工</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">初期冷启动</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">无</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">★★★☆☆ / ★★★☆☆</font> |

![1761902762979-af4284c2-8368-40ec-bd4c-56c462e116df.png](./img/Hu3lwreh16CT56wD/1761902762979-af4284c2-8368-40ec-bd4c-56c462e116df-548638.png)

## <font style="color:rgb(0, 0, 0);">五、进阶：组合方案（中间表 + 定时任务 + binlog）—— 解决单一方案痛点</font>

<font style="color:rgb(0, 0, 0);">单一方案总有短板，实际项目中常用「中间表 + 定时任务 + binlog 监听」的组合方案，实现 “判断与执行解耦”“全场景覆盖”。</font>

### <font style="color:rgb(0, 0, 0);">1. 方案核心流程</font>

![1761902797781-8c257c49-5ca1-4234-a7cd-b503311e11a6.png](./img/Hu3lwreh16CT56wD/1761902797781-8c257c49-5ca1-4234-a7cd-b503311e11a6-875558.png)

1. **<font style="color:rgb(0, 0, 0) !important;">定时任务</font>**<font style="color:rgb(0, 0, 0);">：凌晨扫描热库，判断冷数据，写入「冷数据迁移中间表」（标记 “待迁移”）；</font>
2. **<font style="color:rgb(0, 0, 0) !important;">binlog 监听</font>**<font style="color:rgb(0, 0, 0);">：Canal 监听中间表的新增事件，触发迁移服务；</font>
3. **<font style="color:rgb(0, 0, 0) !important;">迁移服务</font>**<font style="color:rgb(0, 0, 0);">：执行 “热库→冷库” 迁移，更新中间表状态为 “已完成”；</font>
4. **<font style="color:rgb(0, 0, 0) !important;">状态管理</font>**<font style="color:rgb(0, 0, 0);">：中间表记录任务状态（待迁移 / 迁移中 / 已完成 / 失败），支持重试。</font>

### <font style="color:rgb(0, 0, 0);">2. 核心组件实现</font>

#### <font style="color:rgb(0, 0, 0);">（1）中间表设计（MySQL）</font>

```sql
CREATE TABLE cold_data_migrate_task (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '任务ID',
    source_table VARCHAR(50) NOT NULL COMMENT '源表名（如hot_order）',
    data_id VARCHAR(32) NOT NULL COMMENT '数据ID（如订单ID）',
    target_table VARCHAR(50) NOT NULL COMMENT '目标表名（如cold_order）',
    status TINYINT NOT NULL DEFAULT 0 COMMENT '状态：0=待迁移，1=迁移中，2=已完成，3=失败',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    UNIQUE KEY uk_source_data (source_table, data_id) COMMENT '避免重复任务'
) COMMENT '冷数据迁移中间表';
```

#### <font style="color:rgb(0, 0, 0);">（2）定时任务：写入中间表</font>

```java
/**
 * 定时任务：扫描冷数据，写入中间表
 */
@XxlJob("coldDataScanJob")
public void coldDataScan() {
    // 1. 扫描热库订单表的冷数据（1年以上）
    List<OrderDO> coldOrderList = hotOrderDao.listColdOrders(
        System.currentTimeMillis() - 365L*24*3600*1000,
        1,
        10000
    );

    // 2. 批量写入中间表（避免重复任务）
    List<ColdDataMigrateTaskDO> taskList = coldOrderList.stream()
        .map(order -> {
            ColdDataMigrateTaskDO task = new ColdDataMigrateTaskDO();
            task.setSourceTable("hot_order");
            task.setDataId(order.getId().toString());
            task.setTargetTable("cold_order");
            task.setStatus(0); // 待迁移
            return task;
        })
        .collect(Collectors.toList());

    if (!CollectionUtils.isEmpty(taskList)) {
        migrateTaskDao.batchInsertIgnore(taskList); // 用INSERT IGNORE避免重复
        XxlJobLogger.log("写入中间表{}条迁移任务", taskList.size());
    }
}
```

#### <font style="color:rgb(0, 0, 0);">（3）Canal 监听中间表，触发迁移</font>

```java
/**
 * Canal监听中间表，执行迁移
 */
@Component
public class CanalMigrateTaskHandler implements EntryHandler<ColdDataMigrateTaskDO> {
    @Autowired
    private MigrateService migrateService;

    @Override
    public void insert(ColdDataMigrateTaskDO task) {
        if (task.getStatus() == 0) { // 仅处理“待迁移”任务
            try {
                // 执行迁移（热库→冷库）
                migrateService.doMigrate(task.getSourceTable(), task.getDataId(), task.getTargetTable());
                // 更新任务状态为“已完成”
                migrateTaskDao.updateStatus(task.getId(), 2);
            } catch (Exception e) {
                // 迁移失败，标记为“失败”（后续可重试）
                migrateTaskDao.updateStatus(task.getId(), 3);
                log.error("迁移任务{}失败", task.getId(), e);
            }
        }
    }

    @Override public void update(ColdDataMigrateTaskDO before, ColdDataMigrateTaskDO after) {}
    @Override public void delete(ColdDataMigrateTaskDO before) {}
}
```

#### <font style="color:rgb(0, 0, 0);">（4）迁移服务：核心逻辑</font>

```java
/**
 * 迁移服务：通用数据迁移逻辑
 */
@Service
public class MigrateService {
    @Autowired
    private JdbcTemplate jdbcTemplate;

    /**
     * 通用迁移方法
     * @param sourceTable 源表（热库）
     * @param dataId 数据ID
     * @param targetTable 目标表（冷库）
     */
    public void doMigrate(String sourceTable, String dataId, String targetTable) {
        // 1. 从热库查询数据（通用SQL，适配不同表）
        String selectSql = String.format("SELECT * FROM %s WHERE id = ?", sourceTable);
        Map<String, Object> dataMap = jdbcTemplate.queryForMap(selectSql, dataId);

        // 2. 插入到冷库（通用SQL，适配不同表）
        String columns = String.join(",", dataMap.keySet());
        String placeholders = String.join(",", Collections.nCopies(dataMap.size(), "?"));
        String insertSql = String.format("INSERT INTO %s (%s) VALUES (%s)", 
            targetTable, columns, placeholders);
        jdbcTemplate.update(insertSql, dataMap.values().toArray());

        // 3. 删除热库数据
        String deleteSql = String.format("DELETE FROM %s WHERE id = ?", sourceTable);
        jdbcTemplate.update(deleteSql, dataId);
    }
}
```

### <font style="color:rgb(0, 0, 0);">3. 组合方案优势</font>

* <font style="color:rgb(0, 0, 0);">解耦：定时任务管 “判断”，迁移服务管 “执行”，中间表管 “状态”；</font>
* <font style="color:rgb(0, 0, 0);">全场景覆盖：时间维度用定时任务触发，访问频率维度用 binlog 触发；</font>
* <font style="color:rgb(0, 0, 0);">高可靠：失败任务可重试，数据一致性有保障。</font>

## <font style="color:rgb(0, 0, 0);">六、冷数据存储方案选型：中小厂 vs 大厂</font>

<font style="color:rgb(0, 0, 0);">迁移完成后，冷数据存哪里？核心需求是「大容量、低成本、高可靠」，中小厂和大厂选型差异较大：</font>

### <font style="color:rgb(0, 0, 0);">1. 中小厂方案：MySQL/PostgreSQL（低成本，无技术栈切换）</font>

* <font style="color:rgb(0, 0, 0);">方案 1：同库分表 —— 在热库所在 MySQL 实例中，新增</font><code><font style="color:rgb(0, 0, 0);">cold_order</font></code><font style="color:rgb(0, 0, 0);">等冷数据表，简单直接；</font>
* <font style="color:rgb(0, 0, 0);">方案 2：独立冷库 —— 部署单独的 MySQL 实例存冷数据，避免影响热库性能。</font>
* <font style="color:rgb(0, 0, 0);">优势：无需学习新技术（DBA 熟悉 MySQL），运维成本低；</font>
* <font style="color:rgb(0, 0, 0);">局限：单实例存储容量有限（建议≤10TB），不适合超大规模冷数据。</font>

#### <font style="color:rgb(0, 0, 0);">示例：MySQL 冷数据表分表（按年份）</font>

```sql
-- 2023年冷订单表
CREATE TABLE cold_order_2023 (
    id BIGINT PRIMARY KEY,
    order_no VARCHAR(32) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    create_time DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 2024年冷订单表
CREATE TABLE cold_order_2024 (
    -- 同结构，按年份分表
);
```

### <font style="color:rgb(0, 0, 0);">2. 大厂方案：分布式存储（超大规模，高扩展）</font>

| **<font style="color:rgb(0, 0, 0) !important;">存储方案</font>** | **<font style="color:rgb(0, 0, 0) !important;">核心特性</font>** | **<font style="color:rgb(0, 0, 0) !important;">适用场景</font>** |
| :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">HBase</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">列存储、海量结构化数据、高扩展</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">千万级以上冷订单、用户行为日志</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">RocksDB</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">嵌入式、高压缩率、读写性能均衡</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">字节 / 阿里常用，适合高频写冷数据</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">Doris</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">兼容 OLAP 分析、支持聚合查询</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">冷数据需统计分析（如年度报表）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">Cassandra</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">分布式、高可用、多副本</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">跨地域冷数据存储（如跨境电商）</font> |

### <font style="color:rgb(0, 0, 0);">3. 高阶方案：TiDB 6.0+（同一集群实现冷热分离）</font>

<font style="color:rgb(0, 0, 0);">TiDB 支持「分区表 + 存储介质绑定」，无需跨集群迁移：</font>

* <font style="color:rgb(0, 0, 0);">热分区（3 个月内数据）：绑定 SSD，毫秒级响应；</font>
* <font style="color:rgb(0, 0, 0);">冷分区（3 个月前数据）：绑定 HDD，低成本存储。</font>

#### <font style="color:rgb(0, 0, 0);">示例：TiDB 分区表配置</font>

```sql
CREATE TABLE order (
    id BIGINT PRIMARY KEY,
    order_no VARCHAR(32) NOT NULL,
    create_time DATETIME NOT NULL
)
-- 按时间分区
PARTITION BY RANGE (TO_DAYS(create_time)) (
    -- 热分区：2024年1-3月（SSD）
    PARTITION p202401 VALUES LESS THAN (TO_DAYS('2024-04-01')) 
        STORAGE POLICY = 'ssd_policy',
    -- 冷分区：2023年10-12月（HDD）
    PARTITION p202310 VALUES LESS THAN (TO_DAYS('2024-01-01')) 
        STORAGE POLICY = 'hdd_policy'
);
```

![1761902828805-4ea75e69-a6ce-442c-980c-38490f64fc4f.png](./img/Hu3lwreh16CT56wD/1761902828805-4ea75e69-a6ce-442c-980c-38490f64fc4f-968201.png)

## <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">七、实战案例：2 个真实项目的冷热分离落地</font>

### <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">案例 1：电商订单系统（中小厂）</font>

* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">背景：日均 10 万订单，热库 MySQL 存 1 年数据，查询响应超 500ms，存储成本每月 2 万；</font>
* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">方案：</font>
  1. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">按时间维度区分：3 个月内为热数据（存 MySQL SSD），3 个月前为冷数据（存 MySQL HDD）；</font>
  2. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">迁移方案：XXL-Job 凌晨批量迁移，中间表记录状态；</font>
* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">效果：热库查询响应降至 120ms，存储成本每月 8 千（省 60%）。</font>

### <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">案例 2：字节财经支付业务（大厂）</font>

* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">背景：金融级支付订单需存 5 年，热库 TiDB 存储压力大，全量查询耗时超 10 秒；</font>
* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">方案：</font>
  1. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">迁移流程：热库（TiDB SSD）→ 归档表（TiDB HDD）→ RocksDB（冷存储）；</font>
  2. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">监听方案：binlog 监听支付订单更新，访问频率≤1 次 / 月则迁移；</font>
* <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">效果：热库存储压力降低 70%，全量查询通过 “热库 + 冷库联邦查询” 降至 3 秒内。</font>

<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">此处插入 PPT 中 “案例分享” 页图片</font>

## <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">八、面试考点总结：面试官真正想知道的 3 件事</font>

<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">当面试官问 “怎么做数据冷热分离”，不是考你背概念，而是想确认：</font>

1. **<font style="color:rgb(0, 0, 0) !important;background-color:rgba(0, 0, 0, 0);">你懂业务痛点</font>**<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">：能否说出 “热库性能下降、存储成本高” 等实际问题，而非只说 “优化性能”；</font>
2. **<font style="color:rgb(0, 0, 0) !important;background-color:rgba(0, 0, 0, 0);">你会选型决策</font>**<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">：能否根据场景选方案（时间维度用定时任务，访问频率用 binlog）；</font>
3. **<font style="color:rgb(0, 0, 0) !important;background-color:rgba(0, 0, 0, 0);">你能落地避坑</font>**<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">：能否考虑 “数据一致性、迁移失败重试、跨库查询兼容” 等细节。</font>

<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">记住：</font>**<font style="color:rgb(0, 0, 0) !important;background-color:rgba(0, 0, 0, 0);">冷热分离不是技术炫技，而是 “业务痛点驱动的成本与性能平衡方案”</font>**<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">。</font>

## <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">九、最后：落地建议</font>

1. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">从小场景切入：先迁移非核心数据（如日志），验证方案后再迁移核心数据（如订单）；</font>
2. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">优先用组合方案：定时任务 + 中间表 + binlog，覆盖全场景且低风险；</font>
3. <font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">监控不可少：新增 “冷数据迁移成功率”“热库冷数据占比” 等指标，及时发现问题。</font>

<font style="color:rgb(0, 0, 0);background-color:rgba(0, 0, 0, 0);">按照本文的方案，你可以快速在项目中落地冷热分离，既解决性能问题，又控制成本 —— 下次面试官再问，你就能自信地从原理讲到代码了！</font>

![1761902851530-78055b51-c2b9-4964-aabb-a178cc77cef3.png](./img/Hu3lwreh16CT56wD/1761902851530-78055b51-c2b9-4964-aabb-a178cc77cef3-969886.png)
