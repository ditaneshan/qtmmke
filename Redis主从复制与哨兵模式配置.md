**分布式锁的实现方案：基于 Redis 与 Zookeeper**

在分布式系统中，锁的核心目标不是“防并发”这么简单，而是保证多个实例对同一资源的访问具备互斥性、可恢复性和可控的超时机制。实践中，Redis 和 Zookeeper 是最常见的两类方案：前者追求高性能，后者强调强一致与有序性。

Redis 实现分布式锁的关键在于“原子加锁 + 安全解锁”。通常使用 `SET key value NX PX ttl` 一次性完成“仅当不存在时写入”和过期时间设置，避免死锁。加锁时的 `value` 必须是唯一标识，比如 UUID 或线程 ID；解锁时不能直接 `DEL`，而要先校验持有者身份，再删除，防止误删别人的锁。生产中建议使用 Lua 脚本保证校验与删除的原子性。

```java
public boolean tryLock(String key, String requestId, long ttlMillis) {
    Boolean success = redisTemplate.opsForValue()
        .setIfAbsent(key, requestId, ttlMillis, TimeUnit.MILLISECONDS);
    return Boolean.TRUE.equals(success);
}

public void unlock(String key, String requestId) {
    String lua =
        "if redis.call('get', KEYS[1]) == ARGV[1] then " +
        "return redis.call('del', KEYS[1]) else return 0 end";
    redisTemplate.execute(
        new DefaultRedisScript<>(lua, Long.class),
        Collections.singletonList(key),
        requestId
    );
}
```

Zookeeper 的实现思路则更偏“排队式锁”。客户端在指定目录下创建临时顺序节点，序号最小的节点获得锁，其他节点监听前一个节点的删除事件，按顺序竞争。由于临时节点依赖会话存在，一旦客户端宕机或连接断开，节点会自动删除，因此天然具备释放锁能力。它的优点是公平性更好、可靠性更强，但性能通常低于 Redis，适合对一致性要求更高的场景。

实际选型时可以这样判断：如果业务更看重吞吐、响应速度，例如库存扣减、秒杀限流，优先考虑 Redis；如果业务更看重严格顺序、强一致，例如任务调度、配置变更串行处理，Zookeeper 更合适。无论哪种方案，都要注意锁粒度尽量小、持锁时间尽量短，并配合重试退避、超时控制和监控告警，避免锁竞争放大系统抖动。

**相关技术资源与扩展阅读**
- https://main-ayx-app.com.cn
- https://about-ayx-app.com.cn
- https://index-ayx-app.com.cn
