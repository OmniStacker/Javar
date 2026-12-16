# 设计一个 Redis分布式锁需要考虑哪些关键问题？

**<font style="color:rgb(38, 38, 38);">摘要：</font>**<font style="color:rgb(38, 38, 38);"> 在分布式系统中，保证共享资源在并发访问下的数据一致性至关重要，而分布式锁是实现这一目标的核心工具。Redis因其高性能和丰富的原子操作，成为实现分布式锁的首选方案。然而，一个看似简单的</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">SETNX</font></code><font style="color:rgb(38, 38, 38);">背后，却隐藏着死锁、锁误删、单点故障等一系列“陷阱”。本文将系统性地剖析设计一个生产级Redis分布式锁必须面对的五大关键问题，并提供经过实战检验的最佳解决方案。</font>

#### **<font style="color:rgb(38, 38, 38);">引言：设计分布式锁，你需要回答这五个问题</font>**

<font style="color:rgb(38, 38, 38);">在着手实现一个分布式锁之前，我们必须首先直面其固有的复杂性。一个健壮的锁，必须能够优雅地处理各种异常情况。这不仅仅是关于“加锁”和“解锁”，更是关于在整个分布式环境下，锁的生命周期管理、高可用性保障以及操作的原子性。</font>

![1762955872386-8d212e15-5f00-4caa-8513-efcbdca1893d.png](./img/VpPiXZ5FTW33eZxF/1762955872386-8d212e15-5f00-4caa-8513-efcbdca1893d-871292.png)

<font style="color:rgb(38, 38, 38);">上图直观地展示了我们在设计Redis分布式锁时需要解决的五个核心问题：</font>

1. **<font style="color:rgb(38, 38, 38);">死锁问题</font>**<font style="color:rgb(38, 38, 38);">：如果持有锁的客户端崩溃了怎么办？</font>
2. **<font style="color:rgb(38, 38, 38);">锁误删问题</font>**<font style="color:rgb(38, 38, 38);">：如何确保一个线程不会释放另一个线程的锁？</font>
3. **<font style="color:rgb(38, 38, 38);">单点故障问题</font>**<font style="color:rgb(38, 38, 38);">：如果Redis实例本身宕机了怎么办？</font>
4. **<font style="color:rgb(38, 38, 38);">不可重入问题</font>**<font style="color:rgb(38, 38, 38);">：同一线程在持有锁的情况下，能否再次获取该锁？</font>
5. **<font style="color:rgb(38, 38, 38);">原子性问题</font>**<font style="color:rgb(38, 38, 38);">：如何保证加锁和解锁过程中的多个操作不被中断？</font>

<font style="color:rgb(38, 38, 38);">接下来，我们将逐一深入探讨这些问题，并给出相应的解决方案。</font>

***

### **<font style="color:rgb(38, 38, 38);">一、死锁问题：永不释放的枷锁</font>**

<font style="color:rgb(38, 38, 38);">最基础的死锁场景源于客户端的异常退出。当一个线程成功获取锁之后，但在执行</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">finally</font></code><font style="color:rgb(38, 38, 38);">块中的解锁逻辑前发生崩溃，这个锁将永远无法被释放，导致其他所有等待该锁的线程陷入无限期的等待。</font>

![1762955881089-ae57737b-8aea-42cb-a01b-c03623dadd59.png](./img/VpPiXZ5FTW33eZxF/1762955881089-ae57737b-8aea-42cb-a01b-c03623dadd59-588968.png)

<font style="color:rgb(38, 38, 38);">如图所示，在异常流程中，解锁步骤永远不会被执行。为了解决这个问题，我们必须为锁引入一个“生命周期”的概念，即</font>**<font style="color:rgb(38, 38, 38);">设置过期时间</font>**<font style="color:rgb(38, 38, 38);">。通过在加锁时为key设置一个超时时间（TTL），我们可以保证即使客户端崩溃，锁也能在预设的时间后被Redis自动删除，从而避免永久死锁。</font>

**<font style="color:rgb(38, 38, 38);">解决方案：</font>**

* **<font style="color:rgb(38, 38, 38);">原子化加锁与设置过期时间</font>**<font style="color:rgb(38, 38, 38);">：绝对不能使用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">SETNX</font></code><font style="color:rgb(38, 38, 38);">和</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">EXPIRE</font></code><font style="color:rgb(38, 38, 38);">两个独立的命令，因为在这两个命令之间可能发生宕机，导致</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">EXPIRE</font></code><font style="color:rgb(38, 38, 38);">未被执行。正确的做法是使用一条原子命令：</font>

```lua
SET lock_key unique_value NX EX 30
```

<font style="color:rgb(38, 38, 38);">这条命令保证了“加锁”和“设置30秒过期”这两个操作的原子性。</font>

* **<font style="color:rgb(38, 38, 38);">“看门狗”（Watchdog）机制</font>**<font style="color:rgb(38, 38, 38);">：如果业务执行时间超过了锁的过期时间怎么办？这时锁会自动释放，其他线程会进入，导致并发问题。成熟的框架如Redisson引入了“看门狗”机制。它会在客户端获取锁后，启动一个后台线程，在锁的过期时间到达前，自动为锁“续期”，直到业务执行完毕、客户端主动释放锁为止。这极大地提升了锁在处理耗时任务时的可靠性。</font>

***

### **<font style="color:rgb(38, 38, 38);">二、锁误删问题：谁动了我的锁？</font>**

<font style="color:rgb(38, 38, 38);">引入过期时间解决了死锁，但又带来了新的问题：锁的误删。设想一个场景：线程A获取锁（30秒过期），但业务执行了35秒。在第30秒时，锁被自动释放，此时线程B获取了该锁。当线程A在第35秒执行完毕去解锁时，它删除的将是线程B持有的锁，从而引发混乱。</font>

![1762955889038-a2adf4e9-4393-427b-8d62-43ff58e71881.png](./img/VpPiXZ5FTW33eZxF/1762955889038-a2adf4e9-4393-427b-8d62-43ff58e71881-979308.png)

<font style="color:rgb(38, 38, 38);">这个问题的根源在于，解锁操作缺乏\*\*“所有权”\*\*校验。线程A并不知道它要删除的锁早已不属于它。</font>

**<font style="color:rgb(38, 38, 38);">解决方案：</font>**

* **<font style="color:rgb(38, 38, 38);">设置唯一标识</font>**<font style="color:rgb(38, 38, 38);">：在加锁时，我们将一个唯一的ID（例如</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">UUID:线程ID</font></code><font style="color:rgb(38, 38, 38);">）作为key的value。这个ID代表了锁的持有者。</font>
* **<font style="color:rgb(38, 38, 38);">使用Lua脚本原子化解锁</font>**<font style="color:rgb(38, 38, 38);">：解锁时，不能简单地使用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">DEL</font></code><font style="color:rgb(38, 38, 38);">命令。我们必须使用Lua脚本，将“获取锁的value”、“判断value是否与自己的唯一ID相等”和“如果相等则删除锁”这三个步骤捆绑成一个原子操作。</font>

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
  return redis.call('del', KEYS[1])
else
  return 0
end
```

<font style="color:rgb(38, 38, 38);">通过这种“先校验、后删除”的原子化操作，我们确保了每个线程只能删除自己持有的锁。</font>

***

### **<font style="color:rgb(38, 38, 38);">三、单点故障问题：Redis自身难保</font>**

<font style="color:rgb(38, 38, 38);">到目前为止，我们所有的讨论都基于一个前提：Redis服务是可用的。但在生产环境中，任何单个实例都可能因为硬件故障、网络问题或进程崩溃而宕机。如果我们的锁服务完全依赖于一个单节点的Redis，那么它的可用性将成为整个系统的瓶颈。</font>

![1762955936578-27804fe8-7ae2-41cb-baf3-722a9964c099.png](./img/VpPiXZ5FTW33eZxF/1762955936578-27804fe8-7ae2-41cb-baf3-722a9964c099-009914.png)

<font style="color:rgb(38, 38, 38);">为了实现高可用，我们通常有两种选择：主从+哨兵模式和Redis Cluster集群模式。</font>

* **<font style="color:rgb(38, 38, 38);">主从+哨兵模式</font>**<font style="color:rgb(38, 38, 38);">：这种架构通过哨兵自动进行主备切换。但它的问题在于，写操作仍然全部集中在主节点，且主从复制是异步的。在主节点宕机、锁信息尚未同步到从节点时，可能会发生锁丢失。</font>
* **<font style="color:rgb(38, 38, 38);">Redis Cluster模式（推荐）</font>**<font style="color:rgb(38, 38, 38);">：这是官方推荐的集群方案。它通过将数据分片到16384个哈希槽中，并将槽位分布在多个主节点上，实现了真正的去中心化。每个主节点都可以处理读写请求。当某个主节点宕机时，只会影响其负责的一部分哈希槽，而不是整个服务。对于分布式锁而言，这意味着即使部分节点故障，其他节点上的锁服务依然可用，极大地提高了系统的容错能力和可用性。</font>

***

### **<font style="color:rgb(38, 38, 38);">四、不可重入问题：我被我自己锁住了</font>**

<font style="color:rgb(38, 38, 38);">在某些业务场景中，一个线程可能需要重复获取它已经持有的锁，例如在一个递归方法或者方法嵌套调用中。一个简单的、非重入的锁会导致线程在第二次尝试加锁时被自己阻塞，从而引发死锁。</font>

![1762955900824-3440de11-e0ff-4faa-838f-6520f6d636ab.png](./img/VpPiXZ5FTW33eZxF/1762955900824-3440de11-e0ff-4faa-838f-6520f6d636ab-824617.png)

<font style="color:rgb(38, 38, 38);">上图展示了一个典型的递归调用死锁场景。</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">businessMethod</font></code><font style="color:rgb(38, 38, 38);">获取锁后调用了</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">recursiveMethod</font></code><font style="color:rgb(38, 38, 38);">，后者再次尝试获取同一个锁，由于锁已被持有，导致调用被阻塞，永远无法返回。</font>

**<font style="color:rgb(38, 38, 38);">解决方案：</font>**

* **<font style="color:rgb(38, 38, 38);">使用Hash结构记录重入次数</font>**<font style="color:rgb(38, 38, 38);">：要实现可重入，我们需要让锁能够识别出“加锁的是同一个线程”，并记录重入的次数。我们可以使用Redis的Hash数据结构来存储锁信息。</font>
  * **<font style="color:rgb(38, 38, 38);">Key</font>**<font style="color:rgb(38, 38, 38);">:</font><font style="color:rgb(38, 38, 38);"> </font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">lock_key</font></code>
  * **<font style="color:rgb(38, 38, 38);">Field</font>**<font style="color:rgb(38, 38, 38);">:</font><font style="color:rgb(38, 38, 38);"> </font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">线程唯一ID</font></code>
  * **<font style="color:rgb(38, 38, 38);">Value</font>**<font style="color:rgb(38, 38, 38);">:</font><font style="color:rgb(38, 38, 38);"> </font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">重入次数</font></code>

<font style="color:rgb(38, 38, 38);">加锁逻辑变为：检查锁是否存在。如果不存在，则创建Hash并设置重入次数为1。如果存在，则判断Field是否为当前线程ID，如果是，则将重入次数加1（</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">HINCRBY</font></code><font style="color:rgb(38, 38, 38);">）；如果不是，则加锁失败。</font>

<font style="color:rgb(38, 38, 38);">解锁逻辑变为：将重入次数减1。如果减1后次数仍大于0，则表示锁还不能被释放；只有当次数减为0时，才真正删除这个Hash键。Redisson等成熟框架已经完美地实现了这套逻辑。</font>

***

### **<font style="color:rgb(38, 38, 38);">五、原子性问题：失之毫厘，谬以千里</font>**

<font style="color:rgb(38, 38, 38);">原子性是分布式锁的灵魂。任何“多步操作”的加锁或解锁过程，都存在被中断的风险，从而导致竞态条件。</font>

![1762955910941-6a0a2438-b76c-4d8f-817b-433c2c7b0656.png](./img/VpPiXZ5FTW33eZxF/1762955910941-6a0a2438-b76c-4d8f-817b-433c2c7b0656-573132.png)

**<font style="color:rgb(38, 38, 38);">典型的非原子错误操作包括：</font>**

1. **<font style="color:rgb(38, 38, 38);">加锁时</font>**<font style="color:rgb(38, 38, 38);">：使用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">EXISTS</font></code><font style="color:rgb(38, 38, 38);">判断是否存在，再用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">SET</font></code><font style="color:rgb(38, 38, 38);">设置值。在</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">EXISTS</font></code><font style="color:rgb(38, 38, 38);">和</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">SET</font></code><font style="color:rgb(38, 38, 38);">之间，另一个线程可能已经抢先设置了锁。</font>
2. **<font style="color:rgb(38, 38, 38);">解锁时</font>**<font style="color:rgb(38, 38, 38);">：使用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">GET</font></code><font style="color:rgb(38, 38, 38);">获取值判断，再用</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">DEL</font></code><font style="color:rgb(38, 38, 38);">删除。在</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">GET</font></code><font style="color:rgb(38, 38, 38);">和</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">DEL</font></code><font style="color:rgb(38, 38, 38);">之间，锁可能已经因超时而释放，并被另一个线程获取，导致误删。</font>

**<font style="color:rgb(38, 38, 38);">解决方案：</font>**

* **<font style="color:rgb(38, 38, 38);">拥抱原生原子命令</font>**<font style="color:rgb(38, 38, 38);">：Redis提供了强大的原生原子命令。对于加锁，</font><code><font style="color:rgb(38, 38, 38);background-color:rgba(175, 184, 193, 0.2);">SET lock_key value NX EX timeout</font></code><font style="color:rgb(38, 38, 38);">是无可替代的最佳选择，它在一条命令内完成了“判断是否存在”、“设置值”和“设置过期时间”三项任务。</font>
* **<font style="color:rgb(38, 38, 38);">利用Lua脚本封装逻辑</font>**<font style="color:rgb(38, 38, 38);">：对于原生命令无法覆盖的复杂逻辑（如校验所有权的解锁操作），Lua脚本是保证原子性的终极武器。Redis会以单线程模式执行整个Lua脚本，期间不会被任何其他命令打断，从而确保了操作的原子性。</font>

***

### **<font style="color:rgb(38, 38, 38);">总结：生产环境最佳实践</font>**

<font style="color:rgb(38, 38, 38);">经过对五大问题的剖析，我们可以总结出一套构建生产级Redis分布式锁的最佳实践。</font>

![1762955963889-9d31ad44-91b2-437d-a5e2-e30c42e35371.png](./img/VpPiXZ5FTW33eZxF/1762955963889-9d31ad44-91b2-437d-a5e2-e30c42e35371-641625.png)

<font style="color:rgb(38, 38, 38);">上表清晰地汇总了每个问题的核心原因与最佳解决方案。在实际工程中，我们强烈建议遵循以下“三板斧”原则：</font>

1. **<font style="color:rgb(38, 38, 38);">框架选型</font>**<font style="color:rgb(38, 38, 38);">：优先使用</font>**<font style="color:rgb(38, 38, 38);">Redisson</font>**<font style="color:rgb(38, 38, 38);">等成熟的开源框架。它们已经封装了对上述所有问题的解决方案，包括看门狗、可重入、Lua脚本等，可以让我们避免重复造轮子，将精力聚焦于业务逻辑。</font>
2. **<font style="color:rgb(38, 38, 38);">集群方案</font>**<font style="color:rgb(38, 38, 38);">：部署</font>**<font style="color:rgb(38, 38, 38);">Redis Cluster</font>**<font style="color:rgb(38, 38, 38);">（至少3主3从）来保证锁服务的高可用性和水平扩展能力。</font>
3. **<font style="color:rgb(38, 38, 38);">监控告警</font>**<font style="color:rgb(38, 38, 38);">：建立完善的监控体系，实时关注锁的</font>**<font style="color:rgb(38, 38, 38);">获取成功率、平均耗时、Redis集群健康状态</font>**<font style="color:rgb(38, 38, 38);">等关键指标，并在出现异常时及时告警。</font>

<font style="color:rgb(38, 38, 38);">通过遵循以上原则，我们便可以构建一个既健壮又高效的分布式锁服务，为我们的分布式系统保驾护航。</font>
