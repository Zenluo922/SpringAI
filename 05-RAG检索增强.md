# 05 - RAG 检索增强生成：全课程核心（SAA-07Rag4AiOps）

> 学习日期：2026-12-02 ｜ 对应课程集数：59~64 集 ｜ 自己写的模块：SAA-07Rag4AiOps（端口 8008）
> 主线一句话：**LLM 会瞎编（幻觉）→ RAG 让它开卷考试（先查资料再回答）→ 查重靠 setnx → 拒答靠 system + 检索兜底**

---

## 〇、白话总览：RAG 是什么

把大模型想象成一个**闭卷考试的考生**：

- 他只读过训练时的教材（知识截止到某天），**你不给他资料，他靠印象答题 → 容易编**（幻觉）
- **RAG = 允许翻书**：先按题目去书架（向量库）找到最相关的那几页（相似度检索），把这几页内容**夹进考卷**（拼进 prompt），再让考生作答
- 考生还是那个考生（模型没变），**变的是考卷上多了参考资料**

一句话拆解 RAG 全称：**Retrieval（先检索）Augmented（把检索结果增强进）Generation（生成过程）**。

**LLM 的三大缺陷**（RAG 存在的理由，导图原话）：
1. 知识不是实时的，不具备知识更新
2. 不知道你私有的领域/业务知识（黑马点评的店铺信息它当然没见过）
3. 会生成看似合理实则错误的信息（幻觉：已读乱回 / 已读不回 / 似是而非）

---

## 一、灌库：InitVectorDatabaseConfig V1 → V2（我的代码逐行注释）

**场景**：应用启动时，把知识库文件（ops.txt 错误码全集）自动灌进向量库。V1 直灌版有个致命坑：**每次重启都重复灌一遍**（向量库里堆一份数据 N 份拷贝）——老师原话"无法去重复版"。V2 用 Redis setnx 按文件指纹去重。

**我的代码（V2 最终版，逐行注释）**：

```java
@Autowired
private VectorStore vectorStore;        // ↑ 向量库（自动装配，RedisStack 的）

@Autowired
private RedisTemplate<String, String> redisTemplate;
// ↑ 给 setnx 用的 RedisTemplate（序列化配置见第三节 RedisConfig）

@Value("classpath:ops.txt")
private Resource opsFile;
// ↑ @Value 注入 classpath 资源：Spring 把 ops.txt 包装成 Resource 对象注入进来

@PostConstruct
public void init() {
    // ↑ Bean 初始化完成后自动执行——启动即灌库，业务无感

    TextReader textReader = new TextReader(opsFile);
    // ↑ ① 读取：把文件读成 Document 列表（TextReader 还会往 metadata 里塞 source=文件名——V2 的关键）
    textReader.setCharset(Charset.defaultCharset());
    // ↑ 编码：文件里是中文，不设编码读出来就是乱码

    List<Document> list = new TokenTextSplitter().transform(textReader.read());
    // ↑ ② 切片：把长文档切成小片（按 token 数切）
    //    为什么要切：a) embedding 模型对单条输入长度有限制
    //              b) 切片越细，检索越精准——返回的是"相关的那几条"而不是整本文档
    //    transform() = 读 → 切，一条流水线，返回切片后的 Document 列表

    /* vectorStore.add(list); */
    // ↑ V1 直灌版就这一行：启动 → 灌库。重启一次灌一次，向量库里 N 份重复数据（老师注释掉的正是它）

    String sourceMetadata = (String) textReader.getCustomMetadata().get("source");
    // ↑ V2 第一步：取文件指纹的原料——TextReader 自动放进 metadata 的 source（文件名 classpath*:ops.txt）

    String textHash = SecureUtil.md5(sourceMetadata);
    // ↑ V2 第二步：hutool 算 MD5——同一文件算出的指纹恒定，内容没变指纹就不变

    String redisKey = "vector-xxx" + textHash;
    // ↑ V2 第三步：拼去重钥匙。注意老师原版是 "vector-xxx:" + hash（带冒号），
    //   我丢了冒号——功能等价（只要每次拼法一致就行），但冒号是 Redis key 的分层惯例，别学我

    Boolean retFlag = redisTemplate.opsForValue().setIfAbsent(redisKey, "1");
    // ↑ V2 第四步：SETNX——key 不存在才写入并返回 true；已存在返回 false
    //   "第一次见这个文件吗？"——是则占坑返回 true，否则 false

    System.out.println("****retFlag:" + retFlag);

    if (Boolean.TRUE.equals(retFlag)) {
        vectorStore.add(list);
        // ↑ true = 首次见，灌库
    } else {
        System.out.println("-----向量初始化数据已经加载过，请不要重复操作");
        // ↑ false = 灌过了，跳过。用 Boolean.TRUE.equals 而不是直接 == true 是防 null 的规范写法
    }
}
```

**实测效果**：第一次启动 retFlag=true 灌库；重启 retFlag=false 跳过——向量库里的数据永远是同一条，不再翻倍。

**老师代码对照**：逻辑完全同构（读 → 切 → md5 → setnx → 条件 add），差异三点：① 老师 RedisTemplate 泛型是 `<String,String>`，我用 `<String,Object>` 也行（setIfAbsent 都收 Object 值）；② 老师有 `AbstractVectorStoreBuilder` 的多余 import（无实义）；③ redisKey 老师带冒号。**这段代码是我逐行理解后自己敲的，不是照抄**——所以那行少了冒号，反而说明是我写的。

---

## 二、问答：RagController（我的代码逐行注释）

**场景**：用户输入一个错误编码（如 `00000`），系统从向量库检索相关解释拼进 prompt，模型据此回答；检索不到的编码（如乱编的 `Q9999`）→ 拒答。

**我的代码**（逐行注释）：

```java
@Resource(name = "qwenChatClient")
private ChatClient chatClient;   // ↑ 生成端：用 qwen（多模型配置里的 bean）
@Resource
private VectorStore vectorStore; // ↑ 检索端：向量库

@GetMapping("/rag4aiops")
public Flux<String> rag(@RequestParam(name = "msg", defaultValue = "00000") String msg) {
    String systemInfo = """
            你是一个运维工程师，按照给出的编码给出对应故障解释，否则回复找不到信息。
            """;
    // ↑ system prompt 双重职责：①圈定人设（运维工程师）②拒答兜底（检索不到就回复找不到信息）
    //   这是 Prompt 模块"法律助手"的进化版：光有规矩不够，还要检索兜底配合

    RetrievalAugmentationAdvisor advisor = RetrievalAugmentationAdvisor.builder()
            .documentRetriever(VectorStoreDocumentRetriever.builder()
                    .vectorStore(vectorStore)   // ↑ 检索器：告诉 advisor 去 RedisStack 里查
                    .build())
            .build();
    // ↑ RAG 的灵魂：一个 advisor（拦截器）——
    //   请求前自动执行：把 user 消息向量化 → 相似度检索 → 把检索到的原文拼进 prompt
    //   模型拿到的实际输入 = system + [检索到的资料] + 用户问题
    //   "检索增强"的"增强"就发生在这，业务代码一行不用写

    return chatClient
            .prompt()
            .system(systemInfo)      // ① 规矩和边界
            .user(msg)               // ② 用户问题（触发检索）
            .advisors(advisor)       // ③ 挂上 RAG 拦截链
            .stream()                // ④ 流式输出（打字机）
            .content();              // ⑤ 提取文本
}
```

**老师代码对照**：完全同构（advisor 构建 + 五连链式），我的差异只有显式 `@RequestParam` 和默认值。**RAG 问答的业务代码就这么多——复杂度全在 advisor 背后和灌库阶段。**

---

## 三、RedisConfig：去重钥匙要"看得见"（我的代码逐行注释）

```java
@Bean
public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory redisConnectionFactory) {
    RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
    redisTemplate.setConnectionFactory(redisConnectionFactory);  // 挂上连接工厂（连接池管家）

    redisTemplate.setKeySerializer(new StringRedisSerializer());
    // ↑ key 用字符串序列化：存进去就是明文 "vector-xxx:abc123..."
    //   默认是 JDK 序列化 → key 变成 \xac\xed... 乱码，RedisInsight 里没法核对
    redisTemplate.setValueSerializer(new GenericJackson2JsonRedisSerializer()); // value 用 JSON
    redisTemplate.setHashKeySerializer(new StringRedisSerializer());
    redisTemplate.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());

    redisTemplate.afterPropertiesSet();  // 补默认值并标记初始化（保险丝习惯，Spring 生命周期也会调它）
    return redisTemplate;
}
```

**为什么必须有它**：setnx 去重的 key 要在 RedisInsight 里肉眼核对（排查"到底灌没灌过"）。不配序列化，key 是乱码，去重逻辑"能用但没法验证"——工程上等于盲飞。

---

## 四、战斗复盘：vectorStore Bean 消失案（本章最硬核素材）

**现象**：启动报 `Field vectorStore required a bean of type 'VectorStore' that could not be found`——上一轮还正常启动的自动装配 Bean，改了几行 pom 后消失了。

**排查**：开 `--debug` 启动看**条件评估报告**，实锤：

```
RedisVectorStoreAutoConfiguration:
   Did not match:
      - @ConditionalOnBean (types: JedisConnectionFactory) did not find any beans
```

**根因链**：Redis 向量库的自动装配条件是**容器里必须存在 Jedis 版连接工厂**；而 `spring-boot-starter-data-redis` 默认带的是 **Lettuce** 客户端 → 没有 JedisConnectionFactory → 自动装配整体退避 → vectorStore 没了。之前能跑纯属巧合——误加的 memory-redis 依赖传递带进了 jedis 撑着，撤掉它就现形了。

**修复**：data-redis 排除 lettuce-core + 显式引入 jedis → JedisConnectionConfiguration 生效 → JedisConnectionFactory 出现 → 向量库装配成功。

**升华**（面试可讲）：这道题的通用方法论是 **Spring Boot 自动装配排障三板斧**——① 看 Bean 缺失先想 `@ConditionalOnXXX` 哪个条件没满足；② `--debug` 启动直接看条件评估报告（哪条 matched / did not match 一目了然）；③ 依赖在传递链上变化（加/撤一个 starter）可能悄悄改变 classpath，让某个条件从满足变不满足。**"之前能跑现在不能跑"，先 diff 依赖，再怀疑代码。**

---

## 五、实测记录（2026-12-02 全链路真机验证）

| 步骤 | 操作 | 结果 |
|------|------|------|
| 首次启动 | `@PostConstruct` 灌库（真实调用 text-embedding-v3） | retFlag=true，`rag-index` 建成，`rag-prefix*` key 入库 |
| 检索命中 | `/rag4aiops?msg=00000` | 返回「系统OK正确执行后的返回」——ops.txt 原文，**RAG 命中** |
| 拒答兜底 | `/rag4aiops?msg=Q9999`（乱编编码） | 「找不到信息。」——**没有瞎编** |
| V2 去重 | 重启服务 | retFlag=false，跳过灌库，key 数量不变 |

---

## 六、本章踩坑清单

| # | 坑 | 现象 | 根因 | 一句话防坑 |
|---|----|------|------|-----------|
| 1 | vectorStore Bean 消失 | 启动报 required a bean ... not found | data-redis 默认 Lettuce，向量库要求 JedisConnectionFactory | data-redis 排除 lettuce 换 jedis（见第四节复盘） |
| 2 | memory-redis 误依赖 | 掩盖了 #1，撤掉后现形 | 传递依赖悄悄改变 classpath | "之前能跑现在不能跑"先 diff 依赖 |
| 3 | V1 重复灌库 | 重启 N 次数据翻倍 | 启动无条件 add | V2 setnx 按文件 md5 去重 |
| 4 | redisKey 丢冒号 | `vector-xxxabc...` 挤一起 | 手敲漏了老师版的 `:` | Redis key 分层用冒号是惯例 |
| 5 | 终端里返回值乱码 | Git Bash 显示乱码 | 终端 GBK vs 流式 UTF-8，显示问题 | 浏览器验证，或换 Windows Terminal |

---

## 七、面试题（完整回答过程）

### 第 1 题：讲一下 RAG 的完整流程？（必考，白板能画）

**完整回答：**

RAG 分两个阶段，我拿自己项目（智能运维问答）过一遍完整链路。

**离线索引阶段**（灌库，发生在应用启动）：读知识库文件（ops.txt）→ `TokenTextSplitter` 按 token 切成小片 → 每片送 Embedding 模型（text-embedding-v3）转成 1024 维向量 → 原文+向量写入向量库（RedisStack）并建索引。我的工程里还加了一步去重：对文件名算 MD5，Redis setnx 判断灌没灌过，防止重启重复入库。

**在线检索阶段**（问答，每次请求）：用户输入错误编码 → 检索器把问题向量化 → 相似度检索取 topK 最相关的切片 → 检索结果自动拼进 prompt（system 规矩 + 检索到的资料 + 用户问题三段式）→ 交给对话模型生成答案 → 流式返回。

这两步在我代码里的落点：索引阶段是 `InitVectorDatabaseConfig` 的 `@PostConstruct`；检索阶段是 `RetrievalAugmentationAdvisor` 这个拦截器——业务 controller 只写链式调用，检索和拼接全自动。收尾一句话：**RAG = 离线建库 + 在线检索增强，模型还是那个模型，变的是考卷上多了参考资料。**

### 第 2 题：为什么用 RAG？直接问大模型、或者微调不行吗？

**完整回答：**

先看直接问的问题：模型的知识截止在训练日，我的知识库是私有数据（错误码规范），它压根没见过——不检索就靠幻觉编。实测过：问知识库里有的编码它答得准，问乱编的编码，没兜底时它真会编一个解释出来。

再看微调为什么不用：微调是把知识"烧进"模型参数——成本高（数据准备+训练资源）、周期长、知识一更新就得重训；而 RAG 的知识在**外部向量库里，更新知识=重新灌一次库，秒级生效，模型零改动**。还有一个工程理由：微调改的是模型行为，RAG 改的是输入上下文——后者**可解释可追溯**（答案出自哪条切片，能拿出来给用户看）。

我的选型结论：私有知识 + 知识会频繁更新 + 要求答案可溯源，三个条件全中，RAG 是标准答案。微调适合的场景是"改变模型的说话风格/领域语言习惯"，两者不冲突，企业里也常组合用。

### 第 3 题：什么是幻觉？你的项目里怎么缓解的？

**完整回答：**

幻觉是模型生成"看似合理实则错误"内容的现象，三种形态：已读乱回（编造）、已读不回（该答不答）、似是而非（半对半错，最危险）。

根源是模型按概率续写——训练数据里没有的知识，它也会**流畅地**输出一个高概率答案，流畅和正确是两回事。

我的项目里三道防线层层设防：**第一道，检索兜底**——答案基于检索到的知识库切片生成，模型从"凭记忆答"变成"照资料答"，幻觉的原料就没了；**第二道，system prompt 指令**——明确写"按照给出的编码给出对应故障解释，否则回复找不到信息"，把"不知道就说不知道"变成硬性指令；**第三道，实测验证**——问乱编的编码 Q9999，它回复"找不到信息"而没有编，兜底实测有效。

收尾：幻觉无法根除（概率模型的天性），工程上能做到的是**给它喂对资料 + 允许它说不知道**，把瞎编的概率压到可接受。

### 第 4 题：重复灌库问题怎么解决的？讲讲你的 setnx 方案。

**完整回答：**

问题是这样的：灌库写在 `@PostConstruct` 里，每次应用重启都执行一遍 `vectorStore.add()`——重启十次，向量库里同一份知识就有十份拷贝，检索时 topK 全是重复内容。

我的方案用 Redis 的 **SETNX 语义做"第一次"判断**：对知识库文件名算 MD5 作为文件指纹（`SecureUtil.md5`），拼出 key `"vector-xxx:" + hash`，启动时 `redisTemplate.opsForValue().setIfAbsent(redisKey, "1")`——setnx 只在 key 不存在时写入并返回 true。返回 true 说明第一次见这个文件，执行 `vectorStore.add()`；返回 false 说明灌过了，跳过。

选 MD5 当指纹的合理性：同一文件名算出的哈希恒定，"这个文件灌过没有"的判断稳定；setnx 的"判断+占坑"是原子操作，多实例同时启动也不会重复灌（都去抢同一个坑，只有一个成功）——这一点对将来多节点部署很重要。

细节上我还注意了 `Boolean.TRUE.equals(retFlag)` 防空指针的规范写法，以及 key 用 StringRedisSerializer 保证明文可核对——这套配置来自我项目里 RedisTemplate 序列化的标准做法。实测重启后 retFlag=false，向量库数据不再翻倍。

### 第 5 题："检索增强"到底增强了什么？业务代码为什么那么少？

**完整回答：**

增强的是**输入上下文**：模型收到的 prompt 从「system + 用户问题」变成「system + 检索到的知识切片 + 用户问题」。模型还是那个模型，但它是在"看着资料答题"，所以私有知识答得准、领域外敢拒答。

业务代码少是因为这套流程被封装成了 **Advisor 拦截链**：我挂一个 `RetrievalAugmentationAdvisor`，它在请求前自动做"问题向量化 → 相似度检索 → 结果拼 prompt"，在响应后什么都不做。这个设计和 Spring AOP 思想同源——检索是横切关注点，和业务解耦。所以 controller 里只有五连链式：`.prompt().system().user().advisors(advisor).stream().content()`。

对比裸写 RAG 的话：自己调 embedding、自己查向量库、自己拼字符串模板、自己管上下文——几十行样板代码。框架的价值就是把这条流水线标准化成一个 advisor，挂上就生效。我的多轮记忆（MessageChatMemoryAdvisor）和 RAG（RetrievalAugmentationAdvisor）就是同一个机制的两个 advisor，思路一脉相承。

### 第 6 题：RAG 和 Tool Calling 的区别？（第二项目预定知识点，一句话+展开）

**完整回答：**

一句话：**RAG 是"先查静态知识再回答"，Tool Calling 是"模型主动调函数拿实时数据或执行动作"**。

展开讲：RAG 检索的是**预先灌好的知识库**——知识是静态的，更新靠重新灌库；适合"错误码解释、店铺介绍"这种相对固定的内容。Tool Calling 是模型在对话中**动态决定调用某个函数**——比如查实时营业状态、查快递单号、发邮件——模型只负责"决定调哪个函数、传什么参数"，执行在你的应用代码里，结果再回给模型继续生成。

我项目里的分工就是这么设计的：客服回答"这家店的招牌菜是什么"走 RAG（知识库里查）；将来要回答"这家店现在营业吗"就得走 Tool Calling（实时查库）——静态知识检索和实时数据获取，是两种不同的工具。

### 第 7 题：文档为什么要切片？怎么切的？

**完整回答：**

切片解决两个问题：一是 **embedding 模型对单条输入长度有限制**，整本书塞不进去；二是**检索精度**——如果不切，检索的最小单位是整篇文档，返回来一大段里只有两行相关，其余全是噪音挤占 prompt；切片之后，检索能精准命中"相关的那几条"，prompt 干净、token 便宜。

我用的是 Spring AI 的 `TokenTextSplitter`，按 **token 数**切片（默认每片约 800 token，带重叠）——比按字符切的优势是尊重语义边界，不会把一句话拦腰斩断。参数可以调：文档结构化程度高就切细一点，检索更准；切片太细则单条信息不完整，模型可能拼不出完整答案——**切片粒度是 RAG 效果的第一调参点**。

我项目里的位置：`new TokenTextSplitter().transform(textReader.read())`——TextReader 读出的 Document 列表进去，切片后的列表出来，一行完成，然后才入库。

---

## 八、衔接黑马点评 AI 模块（搬运日清单）

课程线到此全部打通，搬运到 hm-dianping 时的对照关系：

| SAA 课程件 | 搬到黑马点评变成 |
|-----------|----------------|
| ops.txt 错误码知识库 | tb_shop 店铺介绍 / tb_blog 评价切片 |
| InitVectorDatabaseConfig（V2 setnx 去重） | 同款照搬，防每次重启重复灌店铺 |
| RagController（advisor + system 拒答） | 商铺智能客服问答接口 |
| SaaLLMConfig 多模型 | 客服主模型 qwen + 备选 deepseek |
| SSE 流式（01 篇） | 前端打字机对话体验 |
| ChatMemory + CONVERSATION_ID（03 篇） | 每个用户一通客服对话，Redis 存历史 |

**别忘了**：RAG 模块的 Boot 版本对齐问题（课程 3.5.5 vs hmdp 3.3.5）在搬运时二选一——升级 hmdp 或 AI 部分独立工程验证，别在学习期折腾。
