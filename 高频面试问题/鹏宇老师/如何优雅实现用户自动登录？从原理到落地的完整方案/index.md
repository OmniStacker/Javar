# 如何优雅实现用户自动登录？从原理到落地的完整方案

# <font style="color:rgb(0, 0, 0);">面试官问：怎么实现用户的自动登录？</font>

<font style="color:rgb(0, 0, 0);">在后端面试中，“如何实现用户自动登录” 是高频考点 —— 它不仅考验对客户端存储、服务端校验的理解，更能看出开发者对 “性能” 与 “安全” 的平衡能力。本文结合实际落地经验，从核心定义、架构设计、流程拆解到关键技术，带你彻底搞懂自动登录的实现逻辑。</font>

## <font style="color:rgb(0, 0, 0);">一、先搞懂：什么是自动登录？为什么需要它？</font>

<font style="color:rgb(0, 0, 0);">自动登录的本质，是让系统 “记住已验证的用户身份”，在用户后续访问时跳过 “输入账号密码” 的步骤，直接恢复登录状态。它的核心价值体现在三个维度：</font>

### <font style="color:rgb(0, 0, 0);">1. 用户体验优化：告别重复操作</font>

<font style="color:rgb(0, 0, 0);">想象一下：每天打开外卖 APP、购物软件，都要重新输入手机号 + 验证码 / 密码 —— 这种 “重复劳动” 会极大降低用户耐心。自动登录让用户 “一次验证，多端复用”，像打开常用软件一样自然。</font>

### <font style="color:rgb(0, 0, 0);">2. 状态持久化：突破 “会话临时限制”</font>

<font style="color:rgb(0, 0, 0);">传统的 Session 登录依赖服务器内存存储，一旦服务器重启、用户关闭浏览器，Session 就会失效。自动登录通过 “持久化存储身份标识”，让登录状态突破 “临时会话” 限制，哪怕间隔几天再访问，系统仍能识别用户。</font>

### <font style="color:rgb(0, 0, 0);">3. 即时访问：提升用户留存</font>

<font style="color:rgb(0, 0, 0);">对工具类、内容类产品（如笔记 APP、视频平台），“即时访问” 是留存关键 —— 用户想查看内容时，若需先登录，可能直接放弃。自动登录让用户 “打开即能用”，降低流失率。</font>

![1758720238159-8e96ea58-a654-4598-bba1-33f491cb52bc.png](./img/XgtZSGwBOwSb3Sog/1758720238159-8e96ea58-a654-4598-bba1-33f491cb52bc-860001.png)

## <font style="color:rgb(0, 0, 0);">二、核心方案：Cookie + Token 三层存储架构</font>

<font style="color:rgb(0, 0, 0);">实现自动登录的核心思路是 “安全存储身份标识 + 高效验证”，主流方案是</font><font style="color:rgb(0, 0, 0);"> </font>**<font style="color:rgb(0, 0, 0) !important;">“Cookie 客户端存储 + Token 身份标识 + Redis + 数据库服务端双存储”</font>**<font style="color:rgb(0, 0, 0);">，也就是 “三层存储架构”，三者分工明确、互相兜底：</font>

| **<font style="color:rgb(0, 0, 0) !important;">存储层级</font>** | **<font style="color:rgb(0, 0, 0) !important;">载体</font>** | **<font style="color:rgb(0, 0, 0) !important;">核心作用</font>** | **<font style="color:rgb(0, 0, 0) !important;">关键配置</font>** |
| :--- | :--- | :--- | :--- |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">客户端</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">Cookie</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">自动携带 Token，无需用户手动操作</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">有效期 7 天，Path=/（全站生效）</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">服务端 1</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">Redis</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">快速校验 Token 有效性，提升查询性能</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">与 Cookie 同有效期，Key=login\_token\_xxx</font> |
| <font style="color:rgba(0, 0, 0, 0.85) !important;">服务端 2</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">数据库</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">兜底存储 Token 与用户关联关系，防止 Redis 宕机</font> | <font style="color:rgba(0, 0, 0, 0.85) !important;">记录 Token、用户 ID、过期时间</font> |

<font style="color:rgb(0, 0, 0);">为什么需要三层？举个例子：</font>

* <font style="color:rgb(0, 0, 0);">若只存 Cookie + 数据库：每次验证都要查数据库（磁盘存储），高并发场景下会严重拖慢速度；</font>
* <font style="color:rgb(0, 0, 0);">若只存 Cookie+Redis：Redis 宕机后，所有自动登录都会失效，用户体验崩溃；</font>
* <font style="color:rgb(0, 0, 0);">三层存储既保证了 “快速验证”（Redis），又有 “兜底备份”（数据库），还能 “自动携带”（Cookie），兼顾性能与稳定性。</font>

![1758720259333-f97b8876-1744-44dd-89aa-b8f7427857e8.png](./img/XgtZSGwBOwSb3Sog/1758720259333-f97b8876-1744-44dd-89aa-b8f7427857e8-066319.png)

## <font style="color:rgb(0, 0, 0);">三、两大核心流程：从首次登录到自动验证</font>

<font style="color:rgb(0, 0, 0);">自动登录分为 “首次登录（身份标识生成与存储）” 和 “后续访问（身份验证）” 两个阶段，每个阶段的步骤环环相扣，缺一不可。</font>

### <font style="color:rgb(0, 0, 0);">阶段 1：首次登录 —— 生成并存储身份标识</font>

<font style="color:rgb(0, 0, 0);">用户首次勾选 “自动登录” 并提交账号密码时，系统会完成 “验证 - 生成 Token - 多端存储” 的全流程，具体步骤如下：</font>

1. **<font style="color:rgb(0, 0, 0) !important;">用户操作</font>**<font style="color:rgb(0, 0, 0);">：输入账号（手机号 / 用户名）、密码，勾选 “下次自动登录” 选项，点击登录按钮；</font>
2. **<font style="color:rgb(0, 0, 0) !important;">服务端验证</font>**<font style="color:rgb(0, 0, 0);">：后端接收请求，对比数据库中的用户密码（注：生产环境需用 BCrypt 等算法加密存储密码，不可明文），验证通过进入下一步；</font>
3. **<font style="color:rgb(0, 0, 0) !important;">生成 JWT Token</font>**<font style="color:rgb(0, 0, 0);">：用 JWT（JSON Web Token）生成唯一身份标识，Token 中包含</font>**<font style="color:rgb(0, 0, 0) !important;">用户 ID、过期时间、签名信息</font>**<font style="color:rgb(0, 0, 0);">（防止篡改），例如：</font>
   * <font style="color:rgb(0, 0, 0);">Payload（负载）：</font><code><font style="color:rgb(0, 0, 0);">{"userId":12345,"exp":1720000000}</font></code><font style="color:rgb(0, 0, 0);">（exp 为过期时间戳）；</font>
   * <font style="color:rgb(0, 0, 0);">签名：用服务器密钥（如</font><code><font style="color:rgb(0, 0, 0);">xxx_secret_key</font></code><font style="color:rgb(0, 0, 0);">）对 Token 加密，确保传输过程中不被篡改；</font>
4. **<font style="color:rgb(0, 0, 0) !important;">服务端双存储</font>**<font style="color:rgb(0, 0, 0);">：</font>
   * <font style="color:rgb(0, 0, 0);">把 Token 存入 Redis：Key 设为</font><code><font style="color:rgb(0, 0, 0);">login_token_12345</font></code><font style="color:rgb(0, 0, 0);">（用户 ID 关联），有效期 7 天，方便后续快速查询；</font>
   * <font style="color:rgb(0, 0, 0);">把 Token 存入数据库：记录</font><code><font style="color:rgb(0, 0, 0);">token、userId、expireTime</font></code><font style="color:rgb(0, 0, 0);">，作为 Redis 宕机后的兜底验证依据；</font>
5. **<font style="color:rgb(0, 0, 0) !important;">客户端存储</font>**<font style="color:rgb(0, 0, 0);">：后端通过响应头将 Token 写入 Cookie，设置</font><code><font style="color:rgb(0, 0, 0);">Max-Age=604800</font></code><font style="color:rgb(0, 0, 0);">（7 天秒数）、</font><code><font style="color:rgb(0, 0, 0);">Path=/</font></code><font style="color:rgb(0, 0, 0);">（全站请求自动携带），浏览器接收后自动保存 Cookie；</font>
6. **<font style="color:rgb(0, 0, 0) !important;">响应结果</font>**<font style="color:rgb(0, 0, 0);">：返回 “登录成功”，跳转首页，首次登录流程结束。</font>

![1758720282257-1ce228f9-46d5-4378-b67f-2d80fa108ff3.png](./img/XgtZSGwBOwSb3Sog/1758720282257-1ce228f9-46d5-4378-b67f-2d80fa108ff3-345548.png)

### <font style="color:rgb(0, 0, 0);">阶段 2：自动登录 —— 无感知身份验证</font>

<font style="color:rgb(0, 0, 0);">用户下次打开 APP / 网站时，无需手动操作，系统会自动完成验证，步骤如下：</font>

1. **<font style="color:rgb(0, 0, 0) !important;">自动携带 Cookie</font>**<font style="color:rgb(0, 0, 0);">：用户访问任意页面（如首页），浏览器会自动携带包含 Token 的 Cookie，发送请求到后端；</font>
2. **<font style="color:rgb(0, 0, 0) !important;">提取 Token</font>**<font style="color:rgb(0, 0, 0);">：后端从请求头的 Cookie 中提取 Token，判断 Token 是否存在 —— 若不存在，返回 “请登录”；</font>
3. **<font style="color:rgb(0, 0, 0) !important;">双重验证</font>**<font style="color:rgb(0, 0, 0);">：</font>
   * <font style="color:rgb(0, 0, 0);">第一步：Redis 验证。查询 Redis 中是否存在该 Token，且未过期 —— 若不存在 / 已过期，返回 “自动登录失败”;</font>
   * <font style="color:rgb(0, 0, 0);">第二步：数据库验证。查询数据库中该 Token 是否有效（未过期、与用户 ID 匹配）—— 若无效，返回 “自动登录失败”；</font>
4. **<font style="color:rgb(0, 0, 0) !important;">恢复登录状态</font>**<font style="color:rgb(0, 0, 0);">：双重验证通过后，后端生成当前会话（如设置 Session、ThreadLocal 存储用户信息），返回首页并携带登录状态；</font>
5. **<font style="color:rgb(0, 0, 0) !important;">失败处理</font>**<font style="color:rgb(0, 0, 0);">：若任一验证失败，清除无效 Cookie，跳转登录页，提示 “请重新登录”。</font>

![1758720302866-34ea2304-8c8f-45db-9466-059711e770d8.png](./img/XgtZSGwBOwSb3Sog/1758720302866-34ea2304-8c8f-45db-9466-059711e770d8-321857.png)

## <font style="color:rgb(0, 0, 0);">四、六大关键技术：支撑自动登录的基石</font>

<font style="color:rgb(0, 0, 0);">自动登录的稳定性、安全性，依赖于以下六大技术点的落地，也是面试官常追问的细节：</font>

### <font style="color:rgb(0, 0, 0);">1. JWT Token：安全的身份标识</font>

* **<font style="color:rgb(0, 0, 0) !important;">核心作用</font>**<font style="color:rgb(0, 0, 0);">：生成不可篡改的身份标识，避免明文传输用户信息（如直接在 Cookie 中存用户 ID）；</font>
* **<font style="color:rgb(0, 0, 0) !important;">关键设计</font>**<font style="color:rgb(0, 0, 0);">：</font>
  * <font style="color:rgb(0, 0, 0);">过期时间：与 Cookie、Redis 保持一致（如 7 天），防止 Token 永久有效；</font>
  * <font style="color:rgb(0, 0, 0);">签名密钥：服务器私有密钥，不可泄露（若泄露，攻击者可伪造 Token）；</font>
  * <font style="color:rgb(0, 0, 0);">避免敏感信息：Token 中只存用户 ID、过期时间等非敏感数据，不存密码、手机号。</font>

### <font style="color:rgb(0, 0, 0);">2. Redis 缓存：提升验证性能</font>

* **<font style="color:rgb(0, 0, 0) !important;">性能优势</font>**<font style="color:rgb(0, 0, 0);">：Redis 是内存数据库，查询速度比 MySQL 快 100 + 倍（Redis 响应时间≈0.1ms，MySQL≈10ms），高并发场景下能扛住每秒几万次验证请求；</font>
* **<font style="color:rgb(0, 0, 0) !important;">过期机制</font>**<font style="color:rgb(0, 0, 0);">：Redis 支持 “键过期自动删除”，无需手动写定时任务清理过期 Token，减少维护成本。</font>

### <font style="color:rgb(0, 0, 0);">3. Cookie 机制：无感知携带</font>

* **<font style="color:rgb(0, 0, 0) !important;">自动携带</font>**<font style="color:rgb(0, 0, 0);">：浏览器会对同一域名下的请求自动携带 Cookie，无需前端代码干预，实现 “无感知验证”；</font>
* **<font style="color:rgb(0, 0, 0) !important;">安全配置</font>**<font style="color:rgb(0, 0, 0);">：</font>
  * <code><font style="color:rgb(0, 0, 0);">HttpOnly=true</font></code><font style="color:rgb(0, 0, 0);">：禁止前端 JS 读取 Cookie，防止 XSS 攻击窃取 Token；</font>
  * <code><font style="color:rgb(0, 0, 0);">Secure=true</font></code><font style="color:rgb(0, 0, 0);">：仅在 HTTPS 协议下传输 Cookie，避免 HTTP 明文传输被拦截。</font>

### <font style="color:rgb(0, 0, 0);">4. 双重验证：兼顾性能与安全</font>

* **<font style="color:rgb(0, 0, 0) !important;">验证逻辑</font>**<font style="color:rgb(0, 0, 0);">：先查 Redis（快），再查数据库（稳）—— 正常场景下 99% 的请求会命中 Redis，只有 Redis 宕机时才用数据库兜底；</font>
* **<font style="color:rgb(0, 0, 0) !important;">防篡改</font>**<font style="color:rgb(0, 0, 0);">：即使攻击者伪造了 Token，Redis 和数据库中都无记录，验证仍会失败，提升安全性。</font>

### <font style="color:rgb(0, 0, 0);">5. 过期机制：避免永久有效风险</font>

* **<font style="color:rgb(0, 0, 0) !important;">统一有效期</font>**<font style="color:rgb(0, 0, 0);">：Cookie、Redis、数据库的 Token 有效期必须一致（如 7 天），避免 “Cookie 未过期但 Redis 已失效” 的矛盾；</font>
* **<font style="color:rgb(0, 0, 0) !important;">主动失效</font>**<font style="color:rgb(0, 0, 0);">：用户登出时，需同步删除 Cookie、Redis 中的 Token，数据库中标记 Token 为 “已失效”，防止登出后 Token 仍被使用。</font>

### <font style="color:rgb(0, 0, 0);">6. 安全防护：抵御常见攻击</font>

* **<font style="color:rgb(0, 0, 0) !important;">防 Token 伪造</font>**<font style="color:rgb(0, 0, 0);">：JWT 签名机制确保 Token 无法篡改，攻击者无法通过修改用户 ID 伪造身份；</font>
* **<font style="color:rgb(0, 0, 0) !important;">防 Cookie 窃取</font>**<font style="color:rgb(0, 0, 0);">：通过</font><code><font style="color:rgb(0, 0, 0);">HttpOnly、Secure</font></code><font style="color:rgb(0, 0, 0);">配置，减少 XSS、中间人攻击风险；</font>
* **<font style="color:rgb(0, 0, 0) !important;">Token 随机化</font>**<font style="color:rgb(0, 0, 0);">：每次自动登录成功后，可重新生成 Token 并更新存储（Token 刷新机制），降低旧 Token 被窃取后的风险。</font>

![1758720337736-29ee5108-87a3-43b6-bf91-28b6994f0726.png](./img/XgtZSGwBOwSb3Sog/1758720337736-29ee5108-87a3-43b6-bf91-28b6994f0726-218282.png)

## <font style="color:rgb(0, 0, 0);">五、面试官视角：高频追问与应答</font>

<font style="color:rgb(0, 0, 0);">掌握上述内容后，还需应对面试官的延伸提问，以下是常见问题及应答思路：</font>

### <font style="color:rgb(0, 0, 0);">1. 为什么不用 Session 实现自动登录？</font>

<font style="color:rgb(0, 0, 0);">答：Session 依赖服务器内存存储，有三个缺陷：</font>

* <font style="color:rgb(0, 0, 0);">性能差：高并发场景下，内存占用过高，服务器重启后 Session 失效；</font>
* <font style="color:rgb(0, 0, 0);">分布式问题：多台服务器部署时，Session 无法共享（需额外做 Session 集群 / Redis 存储 Session）；</font>
* <font style="color:rgb(0, 0, 0);">有效期短：默认 Session 有效期短（如 30 分钟），无法满足 “7 天自动登录” 的需求。</font><font style="color:rgb(0, 0, 0);">而 Token+Cookie 方案无状态、可分布式部署、支持长期有效期，更适合自动登录。</font>

### <font style="color:rgb(0, 0, 0);">2. Redis 宕机后，自动登录会失效吗？</font>

<font style="color:rgb(0, 0, 0);">答：不会完全失效。Redis 宕机后，系统会自动降级到数据库验证 —— 虽然查询速度会变慢，但用户仍能正常自动登录，不会直接跳转登录页。待 Redis 恢复后，可通过数据库同步 Token 到 Redis，恢复性能。</font>

### <font style="color:rgb(0, 0, 0);">3. 如何防止 “Token 被盗用”？</font>

<font style="color:rgb(0, 0, 0);">答：可从三方面优化：</font>

* <font style="color:rgb(0, 0, 0);">短期 Token + 刷新机制：将自动登录的 Token 拆分为 “短期访问 Token（1 小时）+ 长期刷新 Token（7 天）”，访问 Token 过期后用刷新 Token 重新生成，减少被盗用后的风险；</font>
* <font style="color:rgb(0, 0, 0);">IP 绑定：在 Token 中记录用户首次登录的 IP，后续验证时对比 IP，若不一致则要求重新验证；</font>
* <font style="color:rgb(0, 0, 0);">设备绑定：记录用户的设备信息（如浏览器 UA、手机型号），陌生设备登录时触发二次验证（如短信验证码）。</font>

## <font style="color:rgb(0, 0, 0);">总结</font>

<font style="color:rgb(0, 0, 0);">自动登录的核心是 “在安全、性能、用户体验之间找平衡”—— 通过 “Cookie+Token+Redis + 数据库” 的组合，实现 “无感知携带、快速验证、安全兜底” 的目标。从首次登录的 Token 生成，到后续访问的双重验证，每个步骤都需兼顾 “性能不拖慢、安全不泄露、体验不中断”，这也是后端开发中 “工程化思维” 的典型体现。掌握这套方案，不仅能应对面试，更能直接落地到实际项目中。</font>

## <font style="color:rgb(0, 0, 0);">关键代码：</font>

```java
package com.example.autologin.controller;

import com.example.autologin.entity.User;
import com.example.autologin.service.UserService;
import com.example.autologin.utils.JWTUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.web.bind.annotation.*;

import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.util.Objects;
import java.util.concurrent.TimeUnit;

/**
 * 登录控制器
 * 处理用户登录、自动登录和登出请求
 */
@RestController
public class LoginController {

    // 注入用户服务
    @Autowired
    private UserService userService;

    // 注入Redis模板，用于操作Redis
    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    /**
     * 用户登录接口
     * @param loginUser 包含用户名和密码的用户对象
     * @param response HTTP响应对象，用于设置Cookie
     * @return 登录结果
     */
    @PostMapping("/login")
    public String login(@RequestBody User loginUser, HttpServletResponse response) {
        // 1. 根据用户名查询数据库中的用户信息
        User user = userService.queryUserByName(loginUser.getUsername());

        // 2. 验证用户是否存在以及密码是否正确
        if (user != null && user.getPassword().equals(loginUser.getPassword())) {
            // 3. 生成JWT Token
            String token = JWTUtils.generateToken(user);

            // 4. 更新用户的Token信息并保存到数据库
            user.setToken(token);
            userService.save(user);

            // 5. 将Token存储到Redis，设置7天有效期
            // Redis的key格式：login_token_xxx，value为用户ID
            stringRedisTemplate.opsForValue()
            .set("login_token_" + token, 
                 user.getId().toString(), 
                 7, TimeUnit.DAYS); // 7天有效期

            // 6. 创建Cookie并设置Token
            Cookie cookie = new Cookie("token", token);
            cookie.setPath("/"); // 设置Cookie在全站范围内有效
            cookie.setMaxAge(7 * 24 * 60 * 60); // 设置Cookie有效期为7天
            cookie.setHttpOnly(true); // 防止JavaScript读取Cookie，增强安全性
            // cookie.setSecure(true); // 生产环境中应启用HTTPS并设置为true
            response.addCookie(cookie);

            return "登录成功，已为您开启自动登录";
        } else {
            return "用户名或密码错误";
        }
    }

    /**
     * 自动登录接口
     * @param request HTTP请求对象，用于获取Cookie
     * @return 自动登录结果
     */
    @GetMapping("/autoLogin")
    public String autoLogin(HttpServletRequest request) {
        // 1. 从请求中获取所有Cookie
        Cookie[] cookies = request.getCookies();
        if (Objects.isNull(cookies)) {
            return "自动登录失败：未找到Cookie";
        }

        // 2. 遍历Cookie，查找名为"token"的Cookie
        for (Cookie cookie : cookies) {
            if ("token".equals(cookie.getName())) {
                String token = cookie.getValue();

                // 3. 验证Token格式是否有效
                if (!JWTUtils.validateToken(token)) {
                    return "自动登录失败：Token无效";
                }
                
                // 4. 先从Redis中验证Token是否存在（快速验证）
                String userId = stringRedisTemplate.opsForValue().get("login_token_" + token);
                if (userId == null) {
                    return "自动登录失败：Token已过期";
                }
                
                // 5. 从数据库中查询Token对应的用户（兜底验证）
                User user = userService.queryByToken(token);
                
                // 6. 双重验证通过，自动登录成功
                if (Objects.nonNull(user) && user.getId().toString().equals(userId)) {
                    return "自动登录成功，欢迎回来：" + user.getNickname();
                }
            }
        }
        
        return "自动登录失败：未找到有效的Token";
    }

    /**
     * 用户登出接口
     * @param request HTTP请求对象，用于获取Cookie
     * @param response HTTP响应对象，用于清除Cookie
     * @return 登出结果
     */
    @GetMapping("/logout")
    public String logout(HttpServletRequest request, HttpServletResponse response) {
        // 1. 获取所有Cookie
        Cookie[] cookies = request.getCookies();
        if (Objects.nonNull(cookies)) {
            for (Cookie cookie : cookies) {
                if ("token".equals(cookie.getName())) {
                    String token = cookie.getValue();
                    
                    // 2. 从Redis中删除Token
                    stringRedisTemplate.delete("login_token_" + token);
                    
                    // 3. 从数据库中清除用户的Token
                    User user = userService.queryByToken(token);
                    if (Objects.nonNull(user)) {
                        userService.clearToken(user.getId());
                    }
                    
                    // 4. 清除客户端Cookie
                    cookie.setValue(null);
                    cookie.setPath("/");
                    cookie.setMaxAge(0); // 设置为0表示立即删除
                    response.addCookie(cookie);
                    
                    return "登出成功，已清除自动登录状态";
                }
            }
        }
        
        return "登出成功";
    }
}

```

```java
package com.example.autologin.utils;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import com.example.autologin.entity.User;

import java.util.Date;
import java.util.HashMap;
import java.util.Map;

/**
 * JWT工具类
 * 用于生成、解析和验证JWT令牌
 */
public class JWTUtils {

    // 密钥，实际项目中应放在配置文件中，且定期更换
    private static final String SECRET_KEY = "your-secret-key-1234567890-abcdefghijklmnopqrstuvwxyz";

    // Token有效期：7天(单位：毫秒)
    private static final long EXPIRATION_TIME = 7 * 24 * 60 * 60 * 1000;

    /**
     * 生成JWT Token
     * @param user 用户信息
     * @return 生成的Token字符串
     */
    public static String generateToken(User user) {
        // 设置Token的payload部分
        Map<String, Object> claims = new HashMap<>();
        claims.put("userId", user.getId());       // 存储用户ID
        claims.put("username", user.getUsername()); // 存储用户名

        // 生成Token
        return Jwts.builder()
        .setClaims(claims)                   // 设置payload
        .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION_TIME)) // 设置过期时间
        .signWith(SignatureAlgorithm.HS512, SECRET_KEY) // 使用HS512算法签名
        .compact();                          // 生成最终Token
    }

    /**
     * 解析Token，获取用户ID
     * @param token JWT令牌
     * @return 用户ID
     */
    public static String parseToken(String token) {
        try {
            // 解析Token并获取payload中的userId
            Claims claims = Jwts.parser()
            .setSigningKey(SECRET_KEY)        // 使用相同的密钥验证签名
            .parseClaimsJws(token)            // 解析Token
            .getBody();                       // 获取payload部分

            return claims.get("userId", String.class); // 返回用户ID
        } catch (Exception e) {
            // Token无效或已过期时返回null
            return null;
        }
    }

    /**
     * 验证Token是否有效
     * @param token JWT令牌
     * @return true表示有效，false表示无效
     */
    public static boolean validateToken(String token) {
        try {
            // 尝试解析Token，如果解析成功且未过期，则有效
            Jwts.parser().setSigningKey(SECRET_KEY).parseClaimsJws(token);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
}

```

```java
package com.example.autologin.config;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.context.annotation.Configuration;

/**
 * MyBatis配置类
 * 配置Mapper接口扫描路径
 */
@Configuration
@MapperScan("com.example.autologin.mapper") // 指定Mapper接口所在的包路径
public class MyBatisConfig {
    // MyBatis的其他配置可以在这里添加
    // 如分页插件、类型转换器等
}

```

```java
package com.example.autologin.entity;

import lombok.Data;

/**
 * 用户实体类
 * 对应数据库中的user表
 */
@Data
public class User {
    private Long id;             // 用户ID
    private String username;     // 用户名
    private String password;     // 密码(实际项目中应存储加密后的密码)
    private String token;        // 登录令牌
    private String nickname;     // 昵称
    private String email;        // 邮箱
}

```

```java
package com.example.autologin.mapper;

import com.example.autologin.entity.User;
import org.apache.ibatis.annotations.*;

/**
 * 用户Mapper接口
 * 使用MyBatis注解实现数据库操作
 */
@Mapper
public interface UserMapper {

    /**
     * 根据用户名查询用户
     * @param username 用户名
     * @return 用户信息
     */
    @Select("SELECT * FROM user WHERE username = #{username}")
    User findByUsername(@Param("username") String username);

    /**
     * 根据Token查询用户
     * @param token 登录令牌
     * @return 用户信息
     */
    @Select("SELECT * FROM user WHERE token = #{token}")
    User findByToken(@Param("token") String token);

    /**
     * 新增用户
     * @param user 用户信息
     */
    @Insert("INSERT INTO user (username, password, token, nickname, email) " +
            "VALUES (#{username}, #{password}, #{token}, #{nickname}, #{email})")
    @Options(useGeneratedKeys = true, keyProperty = "id") // 自动生成主键并赋值到id字段
    void insert(User user);

    /**
     * 更新用户信息
     * @param user 用户信息
     */
    @Update("UPDATE user SET username = #{username}, password = #{password}, " +
            "token = #{token}, nickname = #{nickname}, email = #{email} " +
            "WHERE id = #{id}")
    void update(User user);

    /**
     * 清除用户的Token
     * @param id 用户ID
     */
    @Update("UPDATE user SET token = NULL WHERE id = #{id}")
    void clearToken(@Param("id") Long id);
}

```

```java
package com.example.autologin.service;

import com.example.autologin.entity.User;

/**
 * 用户服务接口
 * 定义用户相关的业务操作
 */
public interface UserService {

    /**
     * 根据用户名查询用户
     * @param username 用户名
     * @return 用户信息
     */
    User queryUserByName(String username);

    /**
     * 根据Token查询用户
     * @param token 登录令牌
     * @return 用户信息
     */
    User queryByToken(String token);

    /**
     * 保存或更新用户信息
     * @param user 用户信息
     */
    void save(User user);

    /**
     * 清除用户的Token
     * @param id 用户ID
     */
    void clearToken(Long id);
}

```

```java
package com.example.autologin.service.impl;

import com.example.autologin.entity.User;
import com.example.autologin.mapper.UserMapper;
import com.example.autologin.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * 用户服务实现类
 * 实现用户相关的业务操作
 * 使用MyBatis进行数据库操作
 */
@Service
public class UserServiceImpl implements UserService {
    
    // 注入UserMapper，通过MyBatis操作数据库
    @Autowired
    private UserMapper userMapper;
    
    /**
     * 根据用户名查询用户
     * @param username 用户名
     * @return 用户信息，查询不到返回null
     */
    @Override
    public User queryUserByName(String username) {
        try {
            return userMapper.findByUsername(username);
        } catch (Exception e) {
            // 记录日志，实际项目中建议使用日志框架
            e.printStackTrace();
            return null;
        }
    }
    
    /**
     * 根据Token查询用户
     * @param token 登录令牌
     * @return 用户信息，查询不到返回null
     */
    @Override
    public User queryByToken(String token) {
        try {
            return userMapper.findByToken(token);
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
    
    /**
     * 保存或更新用户信息
     * 采用事务管理，确保数据一致性
     * @param user 用户信息
     */
    @Override
    @Transactional // 声明事务，确保操作的原子性
    public void save(User user) {
        if (user.getId() == null) {
            // 主键为空，执行新增操作
            userMapper.insert(user);
        } else {
            // 主键不为空，执行更新操作
            userMapper.update(user);
        }
    }

    /**
     * 清除用户的Token
     * 用于用户登出时
     * @param id 用户ID
     */
    @Override
    @Transactional
    public void clearToken(Long id) {
        userMapper.clearToken(id);
    }
}

```

<font style="color:rgba(0, 0, 0, 0.85);background-color:rgb(249, 250, 251);">使用时需要在</font><code><font style="color:rgba(0, 0, 0, 0.85);">pom.xml</font></code><font style="color:rgba(0, 0, 0, 0.85);background-color:rgb(249, 250, 251);">中添加相关依赖。</font>
