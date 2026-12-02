# 03 - ChatMemory：多轮对话记忆与 Redis 持久化（SAA-05Persistent）

> 学习日期：2026-12-01 ｜ 对应课程集数：41~47 集 ｜ 自己写的模块：SAA-05Persistent（端口 8006）
> 主线一句话：**大模型是金鱼（每次请求都是新的）→ ChatMemory 是笔记本 → 窗口上限是"只记最近 10 页" → Redis 持久化是笔记本抄进保险柜**

---

## 〇、白话总览：为什么模型没有记性

HTTP 请求是无状态的，大模型 API 更是**金鱼**——你问「我叫什么」，它每次都是第一次见你。所谓的"多轮对话"，本质是**每次请求把历史消息重新拼进 prompt 发过去**，模型才能"接着说"。

那历史消息存哪、存多少、谁来拼？三个问题三个组件：

| 问题 | 组件 | 比喻 |
|------|------|------|
| 历史存哪（内存/数据库） | `ChatMemoryRepository` | 笔记本用哪种纸 |
| 存多少条（防超长） | `MessageWindowChatMemory(maxMessages=10)` | 笔记本只记最近 10 页 |
| 谁来拼进请求 | `MessageChatMemoryAdvisor`（顾问） | 开会前帮你翻笔记本的秘书 |
| 按谁隔离会话 | `CONVERSATION_ID` 参数 | 每人一本笔记本的编号 |

---

## 一、记忆三件套的组装（我的配置类逐行注释）

**场景**：多轮对话要"重启不丢、按人隔离、只带最近几轮"。老师原版是 localhost 无密码 Redis，我的 Redis 在虚拟机 192.168.197.131:6379 带密码——配置要适配。

**我的代码**（`SaaLLMConfig` 的记忆部分，逐行注释）：

```java
@Bean(name = "qwenChatClient")
public ChatClient qwenChatclient(@Qualifier("qwen") ChatModel qwen,
                                 RedisChatMemoryRepository redisChatMemoryRepository) {
    // ↑ 注入 RedisChatMemoryRepository：ChatMemory 的 Redis 存储实现（SAA memory-redis starter 提供）
    //   另一个注入参数 qwen 是本类定义的 ChatModel bean（多模型老约定）

    MessageWindowChatMemory windowChatMemory = MessageWindowChatMemory.builder()
            .chatMemoryRepository(redisChatMemoryRepository)
            // ↑ 历史消息存到 Redis（默认实现是内存版 InMemoryChatMemory，重启就丢）
            .maxMessages(10)
            // ↑ 窗口上限：只保留最近 10 条消息（user+assistant 各算一条）
            //   防两件事：上下文超长报错、token 费用失控
            .build();

    return ChatClient.builder(qwen)
            .defaultOptions(ChatOptions.builder().model(QWEN_MODEL).build())
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(windowChatMemory).build())
            // ↑ 记忆顾问：挂为默认 advisor 后，这个 client 的每次请求自动走记忆流程——
            //   请求前：按会话 ID 从 Redis 拉历史消息，拼在 user 消息前面
            //   响应后：把本轮 user 提问 + assistant 回答写回 Redis
            //   业务代码完全无感，这就是 advisor 拦截链的威力
            .build();
}
```

**老师代码对照**：几乎同款，差异两点——① 老师本地 Redis 无密码，builder 只填 host/port；我的 RedisMemoryConfig 多传一个 `.password()`（适配虚拟机 Redis）；② 老师把 deepseekChatClient 留成了无记忆版的家庭作业（我也保持原样留白）。

**RedisMemoryConfig 逐行**（密码适配是我的差异点）：

```java
@Bean
public RedisChatMemoryRepository redisChatMemoryRepository() {
    return RedisChatMemoryRepository.builder()
                .host(host)        // @Value 注入 spring.data.redis.host
                .port(port)        // @Value 注入端口
                .password(password) // 老师版本没有这一行——他的 Redis 无密码，我的虚拟机 Redis 要 123321
                .build();
}
```

---

## 二、Controller：会话隔离的钥匙 CONVERSATION_ID（我的代码逐行注释）

```java
@GetMapping("/chatmemory/chat")
public String chat(@RequestParam(name = "msg", defaultValue = "你是谁") String msg,
                   @RequestParam(name = "userId", defaultValue = "user1") String userId) {
    // ↑ 两个入参：msg 是问题，userId 是会话身份——同一 userId 的多轮对话共享记忆

    return qwenChatClient.prompt(msg)
            .advisors(new Consumer<ChatClient.AdvisorSpec>() {
                @Override
                public void accept(ChatClient.AdvisorSpec advisorSpec) {
                    advisorSpec.param(CONVERSATION_ID, userId);
                    // ↑ 给本次请求传参数：会话 ID = userId
                    //   MessageChatMemoryAdvisor 拿到它，才知道去 Redis 拉"谁"的笔记本
                    //   这里是老师注释版的匿名内部类写法；等价 lambda：
                    //   .advisors(spec -> spec.param(CONVERSATION_ID, userId))
                }
            })
            .call()      // 同步调用（记忆场景一般不用流式，一次拿完整回答）
            .content();  // 提取文本
}
```

**小贴士**：`CONVERSATION_ID` 是 `ChatMemory` 接口里的常量（值为 `"conversationId"`），本质是给 advisor 传参的约定 key。不传它，advisor 用默认会话——所有人共用一本笔记本，串台。

**实测四步**（2026-12-01 全过）：
1. `user1` 说「我叫小明，喜欢打篮球」→ 正常回复
2. `user1` 问「我叫什么」→ **「你叫小明，你的爱好是打篮球」**——记忆生效
3. `user2` 问同样问题 → 「您并没有告诉我您的名字」——**会话隔离生效**
4. **杀进程重启**再问 → 依然答出小明——**Redis 持久化生效**（InMemory 版做不到的）

---

## 三、面试题（完整回答过程）

### 第 1 题：大模型 API 是无状态的，多轮对话的上下文是怎么实现的？

**完整回答：**

模型本身没有记忆——HTTP 无状态，每次请求对它都是全新的。所谓多轮对话，本质是**客户端维护历史消息，每次请求把历史重新拼进 prompt**：上轮的 user 提问、assistant 回答，加上本轮新问题，一起发过去，模型看着完整剧本"接着演"。

所以工程上的核心问题不是"模型怎么记"，而是"**历史消息谁来管、存哪、存多少**"。我项目里用 Spring AI 的 ChatMemory 体系三件套解决：`ChatMemoryRepository` 负责存储（我用的 Redis 实现，重启不丢）；`MessageWindowChatMemory` 负责裁剪（maxMessages=10，只保留最近十条防上下文超长）；`MessageChatMemoryAdvisor` 负责自动拼装（请求前拉历史拼进 prompt，响应后把新消息写回）。业务代码只管调用，全程无感。

收尾：一句话总结——**记忆不在模型里，在应用侧的存储里；框架的价值是把"存、裁、拼"三个动作自动化了。**

### 第 2 题：对话历史越来越长怎么办？

**完整回答：**

历史无限增长有两个恶果：超出模型的上下文窗口直接报错；即使没超，每轮都带全部历史，token 费用线性膨胀、响应变慢。

我的方案是**窗口滑动**：`MessageWindowChatMemory` 配 `maxMessages(10)`，只保留最近 10 条消息，更早的自动淘汰——像笔记本只记最近一页，翻篇就撕。

进阶话题（我了解但项目还没用到的）：窗口法会丢早期信息，如果业务需要"记得很久以前的事"，标准解法是**历史摘要压缩**（把被淘汰的老对话让模型总结成一段摘要存在 system 里）或者 **RAG 化记忆**（把历史对话也向量化入库，按当前问题检索相关历史）。我项目里是客服场景，最近几轮够用，窗口方案是性价比最高的选择。

收尾：先窗口兜底防爆炸，业务需要记忆深度再上摘要或检索——**不要一上来就过度设计**。

### 第 3 题：为什么选 Redis 做记忆持久化？有哪些方案？

**完整回答：**

Spring AI 的 `ChatMemoryRepository` 接口有几个实现：`InMemoryChatMemoryRepository`（默认，内存 Map，重启全丢）、JDBC 实现（存关系库）、以及阿里 SAA 提供的 Redis 实现。

我的选型理由三个：一是**重启不丢**——实测杀进程重启后对话记忆还在，InMemory 版做不到；二是**天然匹配数据特征**——对话历史是"按会话 ID 读写、读多写少、允许过期"的小数据，正是 Redis 的主场，而且我给客服场景配了 maxMessages=10 的窗口，数据量极小；三是**零额外成本**——我的项目本身就有 Redis（黑马点评全靠它），不引入新组件。

选型上对比一下：JDBC 方案适合需要"永久审计对话记录"的场景（客服质检），Redis 方案适合"会话期记忆"场景。我的客服就是后者——用户关了会话，记忆过期就过期了。

收尾：**技术选型看数据特征和现有设施，不追新**——手里已经有 Redis，就不用为个记忆再引一个存储。

### 第 4 题：多个用户同时对话，记忆怎么隔离？

**完整回答：**

靠**会话 ID** 隔离。Spring AI 里历史消息按 `CONVERSATION_ID` 这个 key 存取，我在 controller 里把 `userId` 作为会话 ID 传给 advisor：`advisors(spec -> spec.param(CONVERSATION_ID, userId))`。

这样同一个 userId 的多轮对话共享一份记忆（Redis 里同一个 key 下追加），不同 userId 各自独立。我实测过隔离性：user1 告诉模型"我叫小明"，换 user2 问"我叫什么"，模型答"您没告诉我"——因为 user2 的笔记本上根本没有这条。

工程细节两点：一是**会话 ID 别用全局默认值**，不传的话所有人共用一本笔记本，直接串台；二是 web 场景这个 ID 一般取自登录态（用户 ID）或前端生成的会话 UUID，我学习阶段用 userId 参数模拟，生产上从 token 里解出来。

### 第 5 题：Spring AI 的 Advisor 机制是什么？（进阶加分题）

**完整回答：**

Advisor 是 Spring AI 仿照 Spring AOP 做的**请求拦截链**：每个 advisor 可以在请求发出前（before）和响应返回后（after）两个时机介入，按顺序串成链。

`MessageChatMemoryAdvisor` 就是典型应用：请求前它按会话 ID 从 Redis 拉出历史消息，插到本次 prompt 的消息列表前面；拿到模型响应后，它再把本轮的 user 提问和 assistant 回答写回 Redis。业务代码对此完全无感——我只写 `.prompt(msg).call().content()`，记忆的存取全自动。

这个设计的好处和 AOP 一样：**横切关注点与业务解耦**。记忆、RAG 检索（RetrievalAugmentationAdvisor，我 RAG 模块用的）、敏感词过滤，都是 advisor——要新能力就往链上挂一个，业务代码零改动。我项目里 RAG 和记忆就是两个 advisor，谁要挂谁。

---

## 四、明日衔接

- 记忆版和普通版 client 的选择：**有状态的对话场景（客服）用记忆版，无状态的单问单答（向量化、生成）用普通版**——黑马点评客服是前者
- 下一章：向量化和向量数据库（功能 1 地基）——记忆解决"记得人"，检索解决"记得知识"
