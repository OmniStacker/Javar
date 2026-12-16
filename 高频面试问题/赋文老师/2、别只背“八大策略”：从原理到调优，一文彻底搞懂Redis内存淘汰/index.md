# 2、别只背“八大策略”：从原理到调优，一文彻底搞懂 Redis 内存淘汰

### **<font style="color:rgba(6, 8, 31, 0.88);">面试官的核心考核意图</font>**

<font style="color:rgba(6, 8, 31, 0.88);">“兄弟们，面试 Redis 被问到内存淘汰，你是不是只会干巴巴地背那‘八大策略’？”</font>

<font style="color:rgba(6, 8, 31, 0.88);">如果你的回答仅止于此，那么在面试官眼中，这最多只能算是个及格分。真正的技术专家，需要展现的是对底层原理的深刻洞见、对业务场景的权衡能力，以及解决实际问题的实战经验。</font>

<font style="color:rgba(6, 8, 31, 0.88);">今天，我们就用一篇文章，带你从</font><font style="color:rgba(6, 8, 31, 0.88);"> </font>**<font style="color:rgba(6, 8, 31, 0.88);">原理、选型、再到监控调优</font>**<font style="color:rgba(6, 8, 31, 0.88);">，把 Redis 内存淘汰这个问题彻底打透，让你在面试官面前，真正秀出技术深度。</font>

### **<font style="color:rgba(6, 8, 31, 0.88);">一、面试官的真实意图：他想听到什么？</font>**

<font style="color:rgba(6, 8, 31, 0.88);">当面试官抛出这个问题时，他期待的绝不是一个简单的名词列表。他试图通过这个问题，探查你四个层面的能力：</font>

1. **<font style="color:rgba(6, 8, 31, 0.88);">原理深度</font>**<font style="color:rgba(6, 8, 31, 0.88);">：你是否清楚淘汰机制何时被触发？内在的算法（如 LRU、LFU）是如何工作的？</font>
2. **<font style="color:rgba(6, 8, 31, 0.88);">选型能力</font>**<font style="color:rgba(6, 8, 31, 0.88);">：你是否能结合不同的业务场景，做出合理的技术选型？</font>
3. **<font style="color:rgba(6, 8, 31, 0.88);">实战经验</font>**<font style="color:rgba(6, 8, 31, 0.88);">：你是否了解相关的监控指标？遇到过类似大 Key 淘汰阻塞的问题吗？如何解决？</font>
4. **<font style="color:rgba(6, 8, 31, 0.88);">知识体系</font>**<font style="color:rgba(6, 8, 31, 0.88);">：你是否能将内存淘汰与 Redis 的其他机制（如</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">lazy-free</font></code><font style="color:rgba(6, 8, 31, 0.88);">）关联起来？</font>

![1758204384371-8f4bf69f-7458-43c5-af9a-70c59152fe60.png](./img/fag8fl8x3sObn3Wx/1758204384371-8f4bf69f-7458-43c5-af9a-70c59152fe60-114617.png)

### **<font style="color:rgba(6, 8, 31, 0.88);">二、Why：触发机制是一切的起点</font>**

<font style="color:rgba(6, 8, 31, 0.88);">一个高水平的回答，应该从“Why”开始，即讲清淘汰机制的触发前提。</font>

<font style="color:rgba(6, 8, 31, 0.88);">整个过程非常清晰，可以概括为“三部曲”：</font>

1. **<font style="color:rgba(6, 8, 31, 0.88);">设定上限</font>**<font style="color:rgba(6, 8, 31, 0.88);">：你必须在 Redis 配置文件中通过</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">maxmemory</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">参数，为内存的使用量画下了一条“红线”。如果该值为0，则表示不限制内存，淘汰机制永远不会被激活。</font>
2. **<font style="color:rgba(6, 8, 31, 0.88);">执行写命令</font>**<font style="color:rgba(6, 8, 31, 0.88);">：当客户端执行一个写命令（如</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">SET</font></code><font style="color:rgba(6, 8, 31, 0.88);">,</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">LPUSH</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">等），导致 Redis 的内存占用即将冲破这条“红线”时，淘汰机制便被触发。</font>
3. **<font style="color:rgba(6, 8, 31, 0.88);">执行淘汰</font>**<font style="color:rgba(6, 8, 31, 0.88);">：Redis 会立刻根据预设的</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">maxmemory-policy</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">策略，开始寻找并删除一个（或多个）“倒霉”的 Key，以释放空间。</font>

<font style="color:rgba(6, 8, 31, 0.88);">这里有一个至关重要的注意事项：如果根据当前策略</font>**<font style="color:rgba(6, 8, 31, 0.88);">无法找到任何可供淘汰的 Key</font>**<font style="color:rgba(6, 8, 31, 0.88);">（例如，在</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">volatile-lru</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">策略下，所有 Key 都没有设置过期时间），Redis 将拒绝执行此次写命令，并向客户端返回一个 OOM (Out Of Memory) 错误。这正是默认策略</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">noeviction</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">的行为。</font>

![1758204455200-c73b688a-3bb3-4b06-bd55-3f70f551032a.png](./img/fag8fl8x3sObn3Wx/1758204455200-c73b688a-3bb3-4b06-bd55-3f70f551032a-316814.png)

### **<font style="color:rgba(6, 8, 31, 0.88);">三、What：巧记八大策略</font>**

<font style="color:rgba(6, 8, 31, 0.88);">讲清楚了触发机制，我们再来看“What”——这八大策略。死记硬背效率低下，通过</font>**<font style="color:rgba(6, 8, 31, 0.88);">两个维度</font>**<font style="color:rgba(6, 8, 31, 0.88);">进行分类，可以瞬间理清逻辑。</font>

**<font style="color:rgba(6, 8, 31, 0.88);">第一个维度：淘汰范围</font>**

* <code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">allkeys-*</font>**</code>**<font style="color:rgba(6, 8, 31, 0.88);"> </font>\*\*\*\*<font style="color:rgba(6, 8, 31, 0.88);">系列</font>**<font style="color:rgba(6, 8, 31, 0.88);">：从</font>**<font style="color:rgba(6, 8, 31, 0.88);">所有的 Key</font>**<font style="color:rgba(6, 8, 31, 0.88);">中进行淘汰。这适用于将 Redis 作为</font>**<font style="color:rgba(6, 8, 31, 0.88);">纯缓存</font>**<font style="color:rgba(6, 8, 31, 0.88);">的场景，所有存入的数据都可以被视为待淘汰的候选者。</font>
* <code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">volatile-*</font>**</code>**<font style="color:rgba(6, 8, 31, 0.88);"> </font>\*\*\*\*<font style="color:rgba(6, 8, 31, 0.88);">系列</font>**<font style="color:rgba(6, 8, 31, 0.88);">：仅从</font>**<font style="color:rgba(6, 8, 31, 0.88);">设置了过期时间（TTL）的 Key</font>**<font style="color:rgba(6, 8, 31, 0.88);">中进行淘汰。这非常适合</font>**<font style="color:rgba(6, 8, 31, 0.88);">混合数据</font>**<font style="color:rgba(6, 8, 31, 0.88);">的场景，你可以将一部分需要持久化的核心数据（不设置TTL）和另一部分作为缓存的临时数据（设置TTL）共同存放在一个 Redis 实例中。</font>

**<font style="color:rgba(6, 8, 31, 0.88);">第二个维度：淘汰算法</font>**

* **<font style="color:rgba(6, 8, 31, 0.88);">LRU (Least Recently Used)</font>**<font style="color:rgba(6, 8, 31, 0.88);">：淘汰</font>**<font style="color:rgba(6, 8, 31, 0.88);">最近最少使用</font>**<font style="color:rgba(6, 8, 31, 0.88);">的 Key。这是最经典的缓存淘汰算法。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">LFU (Least Frequently Used)</font>**<font style="color:rgba(6, 8, 31, 0.88);">：淘汰</font>**<font style="color:rgba(6, 8, 31, 0.88);">最不经常使用</font>**<font style="color:rgba(6, 8, 31, 0.88);">的 Key。这是 Redis 4.0 引入的策略，相比 LRU，它更能保护那些被长期、高频访问的“真·热点数据”，不易被偶然的批量访问“污染”。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">Random</font>**<font style="color:rgba(6, 8, 31, 0.88);">：随机淘汰。简单粗暴，CPU开销最小，但牺牲了缓存命中率的科学性。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">TTL</font>**<font style="color:rgba(6, 8, 31, 0.88);">：在</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">volatile-ttl</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">策略中独有，专门淘汰那些</font>**<font style="color:rgba(6, 8, 31, 0.88);">剩余存活时间最短</font>**<font style="color:rgba(6, 8, 31, 0.88);">的 Key。</font>

![1758204486858-5b70ed35-a608-40c2-8a4c-d7912c25bca3.png](./img/fag8fl8x3sObn3Wx/1758204486858-5b70ed35-a608-40c2-8a4c-d7912c25bca3-907336.png)![1758204522821-017061bd-f176-4148-8f8a-b0bbf351c1f3.png](./img/fag8fl8x3sObn3Wx/1758204522821-017061bd-f176-4148-8f8a-b0bbf351c1f3-864678.png)

### **<font style="color:rgba(6, 8, 31, 0.88);">四、How：场景驱动的技术选型</font>**

<font style="color:rgba(6, 8, 31, 0.88);">理解了策略，接下来就是最能体现你实战经验的“How”——到底该怎么选？</font>

<font style="color:rgba(6, 8, 31, 0.88);">记住这个简单的决策口诀：</font>

* **<font style="color:rgba(6, 8, 31, 0.88);">纯缓存场景</font>**<font style="color:rgba(6, 8, 31, 0.88);">：如果你的 Redis 完全用作缓存，数据没了可以从后端数据库再加载，那么</font>**<font style="color:rgba(6, 8, 31, 0.88);">首选</font>\*\*\*\*<font style="color:rgba(6, 8, 31, 0.88);"> </font>**<code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">allkeys-lfu</font>**</code><font style="color:rgba(6, 8, 31, 0.88);">。如果你的 Redis 版本低于 4.0，那么</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">allkeys-lru</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">是一个稳妥的备选方案。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">混合数据场景</font>**<font style="color:rgba(6, 8, 31, 0.88);">：如果你既有需要持久化的数据，又有缓存数据，那么就使用</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">volatile-lfu</font>**</code>**<font style="color:rgba(6, 8, 31, 0.88);"> </font>****<font style="color:rgba(6, 8, 31, 0.88);">或</font>****<font style="color:rgba(6, 8, 31, 0.88);"> </font>**<code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">volatile-lru</font>**</code><font style="color:rgba(6, 8, 31, 0.88);">。但此时必须牢记一个前提：</font>**<font style="color:rgba(6, 8, 31, 0.88);">一定要给你需要作为缓存的数据设置上 TTL！</font>**<font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">否则，淘汰机制将无的放矢，最终导致 OOM。</font>

![1758204599570-8163158b-4992-4e8b-a457-5a31b6621912.png](./img/fag8fl8x3sObn3Wx/1758204599570-8163158b-4992-4e8b-a457-5a31b6621912-457866.png)

### **<font style="color:rgba(6, 8, 31, 0.88);">五、Ops：用数据说话的监控与调优</font>**

<font style="color:rgba(6, 8, 31, 0.88);">选择了策略，如何验证其效果？这就进入了运维监控（Ops）环节，也是你展现专业度的绝佳机会。通过</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">INFO</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">命令，我们可以获取 Redis 的“体检报告”，其中有两个指标是必须死死盯住的。</font>

![1758204689405-5cdbc24d-b34c-4e0e-803d-c222a20a3ee1.png](./img/fag8fl8x3sObn3Wx/1758204689405-5cdbc24d-b34c-4e0e-803d-c222a20a3ee1-305850.png)

#### **<font style="color:rgba(6, 8, 31, 0.88);">核心指标（一）：内存碎片率 </font>**<code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">mem_fragmentation_ratio</font>**</code>

* **<font style="color:rgba(6, 8, 31, 0.88);">定义</font>**<font style="color:rgba(6, 8, 31, 0.88);">：</font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">操作系统实际分配给 Redis 的内存 (used_memory_rss)</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">除以</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">Redis 自身逻辑上占用的内存 (used_memory)</font></code><font style="color:rgba(6, 8, 31, 0.88);">。通俗地讲，就是</font>**<font style="color:rgba(6, 8, 31, 0.88);">你跟系统要了多少地，和你实际盖了多少房</font>**<font style="color:rgba(6, 8, 31, 0.88);">的比值。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">指标解读</font>**<font style="color:rgba(6, 8, 31, 0.88);">：</font>
  * **<font style="color:rgba(6, 8, 31, 0.88);">健康范围 (1 ~ 1.5)</font>**<font style="color:rgba(6, 8, 31, 0.88);">：比值略大于1是正常的，代表内存分配本身存在少量开销和碎片。</font>
  * **<font style="color:rgba(6, 8, 31, 0.88);">警告区 (> 1.5)</font>**<font style="color:rgba(6, 8, 31, 0.88);">：说明内存碎片过多，你的“地盘”里全是无法利用的“坑”，导致严重的内存浪费，需要警惕。</font>
  * **<font style="color:rgba(6, 8, 31, 0.88);">危险区 (< 1)</font>**<font style="color:rgba(6, 8, 31, 0.88);">：这是</font>**<font style="color:rgba(6, 8, 31, 0.88);">最危险的信号</font>**<font style="color:rgba(6, 8, 31, 0.88);">！它意味着 Redis 需要的内存比操作系统给的物理内存还多，系统已经开始使用硬盘作为虚拟内存（Swap）。这对 Redis 来说是</font>**<font style="color:rgba(6, 8, 31, 0.88);">致命的性能杀手</font>**<font style="color:rgba(6, 8, 31, 0.88);">，响应速度会急剧下降，必须立即处理。</font>

![1758204724943-4df697c9-b5de-4068-91a6-1e4ed28ee3a0.png](./img/fag8fl8x3sObn3Wx/1758204724943-4df697c9-b5de-4068-91a6-1e4ed28ee3a0-925233.png)

#### **<font style="color:rgba(6, 8, 31, 0.88);">核心指标（二）：缓存命中率</font>**

* **<font style="color:rgba(6, 8, 31, 0.88);">定义</font>**<font style="color:rgba(6, 8, 31, 0.88);">：</font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">命中次数 (keyspace_hits)</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">除以</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">总请求次数 (hits + misses)</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">的比例。</font>
* **<font style="color:rgba(6, 8, 31, 0.88);">指标解读</font>**<font style="color:rgba(6, 8, 31, 0.88);">：</font>
  * <font style="color:rgba(6, 8, 31, 0.88);">这个值没有绝对标准，但对于一个健康的缓存系统，我们通常期望</font>**<font style="color:rgba(6, 8, 31, 0.88);">命中率至少在 80% 以上，优秀的情况下应达到 95% 甚至更高</font>**<font style="color:rgba(6, 8, 31, 0.88);">。</font>
  * <font style="color:rgba(6, 8, 31, 0.88);">如果命中率长期低于 80%，则说明你的缓存系统可能“形同虚设”。大量的请求直接穿透到后端数据库，不仅拖慢了应用响应，更给数据库带来了巨大的压力，随时有被压垮的风险。此时，你需要立即审视你的淘汰策略、内存容量或业务逻辑是否存在问题。</font>

![1758204752179-90fd57aa-6954-4f06-a1ec-eb523eb21c1d.png](./img/fag8fl8x3sObn3Wx/1758204752179-90fd57aa-6954-4f06-a1ec-eb523eb21c1d-239592.png)

### **<font style="color:rgba(6, 8, 31, 0.88);">面试加分项：规避大 Key 淘汰的“天坑”</font>**

<font style="color:rgba(6, 8, 31, 0.88);">最后，再分享一个面试必杀技。</font>

<font style="color:rgba(6, 8, 31, 0.88);">当面试官追问：“如果淘汰一个包含数百万元素的 Hash 或 Zset，会发生什么？”</font>

<font style="color:rgba(6, 8, 31, 0.88);">标准答案是：“会导致 Redis 主线程发生长时间阻塞，服务在几秒钟内都无法响应任何其他请求。”</font>

<font style="color:rgba(6, 8, 31, 0.88);">紧接着，你需要立刻给出解决方案：“可以通过开启</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code>**<font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">lazyfree-lazy-eviction yes</font>**</code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">这个配置来解决。开启后，当需要淘汰大 Key 时，Redis 会将真正的删除操作交由一个后台线程去异步执行，从而完美避免主线程阻塞。”</font>

<font style="color:rgba(6, 8, 31, 0.88);">这样一套“发现问题 -> 分析原因 -> 解决问题”的组合拳打出来，面试官自然会明白，你不是一个只会纸上谈兵的理论派。\ </font>![1758204771474-21098436-9583-4af7-bb82-f4137cc4b93e.png](./img/fag8fl8x3sObn3Wx/1758204771474-21098436-9583-4af7-bb82-f4137cc4b93e-683039.png)

***

### **<font style="color:rgba(6, 8, 31, 0.88);">总结</font>**

<font style="color:rgba(6, 8, 31, 0.88);">现在，我们来回顾一下回答 Redis 内存淘汰问题的高手思路：</font>

1. **<font style="color:rgba(6, 8, 31, 0.88);">Why</font>**<font style="color:rgba(6, 8, 31, 0.88);">：从</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">maxmemory</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">和写命令的触发机制讲起，定下专业基调。</font>
2. **<font style="color:rgba(6, 8, 31, 0.88);">What</font>**<font style="color:rgba(6, 8, 31, 0.88);">：用分类法清晰地讲透八大策略，并突出 LFU 的优势。</font>
3. **<font style="color:rgba(6, 8, 31, 0.88);">How</font>**<font style="color:rgba(6, 8, 31, 0.88);">：给出明确的、基于业务场景的选型建议。</font>
4. **<font style="color:rgba(6, 8, 31, 0.88);">Ops</font>**<font style="color:rgba(6, 8, 31, 0.88);">：最后落到运维监控，讲明白</font>**<font style="color:rgba(6, 8, 31, 0.88);">内存碎片率</font>**<font style="color:rgba(6, 8, 31, 0.88);">和</font>**<font style="color:rgba(6, 8, 31, 0.88);">缓存命中率</font>**<font style="color:rgba(6, 8, 31, 0.88);">这两个核心指标，并给出</font><font style="color:rgba(6, 8, 31, 0.88);"> </font><code><font style="color:rgba(6, 8, 31, 0.88);background-color:rgba(175, 184, 193, 0.2);">lazy-free</font></code><font style="color:rgba(6, 8, 31, 0.88);"> </font><font style="color:rgba(6, 8, 31, 0.88);">这样的实战调优大招。</font>

<font style="color:rgba(6, 8, 31, 0.88);">掌握了这套逻辑，你不仅能从容应对面试，更能让你在实际工作中对 Redis 的使用得心应手。</font>
