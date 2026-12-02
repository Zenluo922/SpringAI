# 01 - Spring AI 入门：从 HelloWorld 到多模型流式输出（SAA-01 / ChatModel / 04-流式）

> 学习日期：2026-11-30 ｜ 对应课程集数：06~26 集 ｜ 自己写的模块：SAA-01HelloWorld、SAA-ChatModel、SAA-04StreamOutput
> 主线一句话：**会调大模型（01）→ 会优雅地调（ChatClient）→ 会边生成边吐字（SSE 流式）→ 会同时驾驭两家模型（多模型共存 + 协议兼容）**

---

## 〇、白话总览：今天到底学了什么

把大模型 API 想象成一家高级餐厅：

- **调用三件套**是入桌凭证：API Key（会员卡）、模型名（点的菜）、baseUrl（餐厅地址）
- **ChatModel** 是后厨裸灶台：能炒出菜，但每道菜都要自己点火、颠勺、装盘
- **ChatClient** 是带服务员的点菜体验：`.prompt().user().call().content()` 一路点到底，服务员替你跑腿
- **SSE 流式**是涮火锅：不用等厨师做完一整桌（阻塞 3 秒憋全文），涮一片吃一片（生成一段推一段）
- **多模型共存**是同一个包间既能点川菜又能点粤菜：后厨（协议）不同，点菜方式（ChatModel 接口）相同

---

## 一、调用三件套：大模型世界的"酒店入住"

**场景**：调任何一家大模型 API，配置里永远绕不开三个东西。

**思路**（比喻：入住酒店）：

| 三件套 | 比喻 | 咱们的值 |
|--------|------|---------|
| API Key | 房卡（证明你是付费客人） | 环境变量 `aliQwen-api` 里的 sk-xxx |
| 模型名 | 房间号（住哪间） | qwen-plus / deepseek-v3 |
| baseUrl | 酒店地址（去哪家店） | 默认 `https://dashscope.aliyuncs.com`（阿里 DashScope） |

**代码**（application.properties 标准三件套 + 编码三行）：

```properties
server.port=8004
server.servlet.encoding.enabled=true
server.servlet.encoding.force=true
server.servlet.encoding.charset=UTF-8

spring.ai.dashscope.api-key=${aliQwen-api}
spring.ai.dashscope.chat.options.model=qwen-plus
# base-url 不配 = 走官方默认，勿改第三方中转地址（11-30 实测第三方站会让请求纯挂死）
```

**小贴士**：
1. **Key 为什么放环境变量**：明文进代码/配置/git = 谁拿到 sk- 谁就能烧你的额度。泄露后的排查成本远高于配置一次环境变量的成本
2. **setx / IDEA 里设完必须重启 IDEA**——环境变量只对新进程生效，这就是"配置了还报错"的经典案例
3. **换模型 = 只改模型名一行**，代码零改动——这句话在第五节会被实战检验（deepseek 那一战）

**小总结**：三件套配齐 → starter 自动装配出 `ChatModel` / `ChatClient.Builder` 等 Bean → 业务代码只管注入使用。**配不上三件套，Bean 都不会出生。**

---

## 二、开发 5 步骤：以后加 AI 功能的固定套路

建 Module → 改 POM → 写 YML → 主启动 → 配置类 / Controller

以后往黑马点评里加 AI 模块（D4 搬运日）就是这五步的肌肉记忆：新建 ai 模块 → 引 dashscope starter → 三件套配置 → 主启动 → ChatClient 调用。**套路不变，变的只是业务。**

---

## 三、ChatModel vs ChatClient：发动机 vs 整车

**场景**：同样是"问大模型一句话"，为什么要有两个东西？

**思路**：

| | ChatModel | ChatClient |
|---|-----------|------------|
| 定位 | 底层统一模型接口（发动机） | 屏蔽样板代码的门面（整车） |
| 调用 | `.call(msg)` 直接吐结果 | `.prompt().user(msg).call().content()` 链式点菜 |
| 注入 | 自动装配，直接 `@Resource` | **自动装配给的是 `ChatClient.Builder`（造车流水线），不是成品车**——不能直接 @Autowired |

**代码对照**（V1 自己造车 vs V2 车间统一造好）：

```java
// V1：构造器里自己 build（每个控制器造一次）
public ChatClientController(ChatModel dashScopeChatModel) {
    this.dashScopechatClient = ChatClient.builder(dashScopeChatModel).build();
}

// V2：配置类里定义成 Bean，谁要谁注入（车间统一造，单例复用）——推荐
@Bean(name = "qwenChatClient")
public ChatClient qwenChatclient(@Qualifier("qwen") ChatModel qwen) {
    return ChatClient.builder(qwen)
            .defaultOptions(ChatOptions.builder().model(QWEN_MODEL).build())
            .build();
}
```

**小贴士**（今天实战踩到的注入机制）：
- `@Resource` 先 **byName**（按字段名找 bean）→ 找不到再 **byType** 兜底。字段名和 bean 方法名不一致时靠兜底能跑，但机制要懂
- `@Autowired` 是 **byType + @Qualifier** 指定名字
- 这一对是 Spring 八股高频题，今天无意中实战了一遍

**小总结**：简单场景 `ChatModel.call()` 够用；要链式编排、带默认配置、多处复用 → `ChatClient` bean 化。

---

## 四、SSE 流式：AI 回答为什么要一个字一个字蹦

**场景**：`/chatmodel/dochat` 等了 3 秒憋出全文；`/stream/charflux2` 却是一个字一个字往外蹦（打字机）。

**思路**：
- 后端：`chatModel.stream(question)` 返回 **`Flux<String>`** —— 0~N 个元素的响应式流，模型生成一段推一段，不攒整篇
- HTTP 层：这就是 **SSE**（Server-Sent Events，`text/event-stream`）——基于普通 HTTP 的单向服务端推送
- 前端：`EventSource` 监听，收到一段渲染一段 = 打字机效果

**为什么不用 WebSocket**（面试高频，四句讲清）：
1. AI 回答是**纯单向**推送（服务端→客户端），WebSocket 的双向能力用不上
2. SSE 就在普通 HTTP 上，**天然过网关/代理/CDN**，不用升级协议
3. 实现简单：返回 `Flux<String>` 就完事，不需要心跳、握手、断线重连那套
4. 需要双向（如语音打断、协作编辑）才轮到 WebSocket

**代码**（controller 侧的全部）：

```java
@GetMapping("/stream/charflux2")
public Flux<String> chatflux2(@RequestParam(name = "question", defaultValue = "你是谁") String question) {
    return qwenChatModel.stream(question);
}
```

**小贴士**：课程自带的 `static/index.html` 里的接口路径要和自己写的对齐——对不上的过程本身就是理解 SSE 请求方式的过程。

**小总结**：`stream()` + `Flux<String>` + SSE = 打字机三件套，这就是黑马点评 AI 模块"功能 3"的原型。

---

## 五、多模型共存与 deepseek 协议坑（今天最硬核的一战）

**场景**：一套系统同时用 qwen（自家）和 deepseek（第三方）。

**思路**：每个模型一个 `ChatModel` bean，`@Resource(name = "...")` 按名字注入，controller 对接口编程。

**战斗复盘**（完整还原，这是今天最值钱的面试素材）：

1. **现象**：`/stream/charflux1`（deepseek）500；`/stream/charflux2`（qwen）流式输出完美。两个 bean 代码结构一字不差，只有模型名不同
2. **排查链**：
   - 代码与课程原版逐字对照 → 无差异，排除自己抄错
   - curl 第三方协议路径 → 都是 401 快速响应，站点活着，排除网络
   - **反编译 `spring-ai-alibaba-core-1.0.0.2.jar`** → 全 jar 只有 `https://dashscope.aliyuncs.com` 原生端点，连 `compatible-mode` 字符串都不存在
3. **根因**：DashScope SDK 只会说**原生协议**；原生协议只服务 **Qwen 系模型**；DeepSeek 这类第三方模型在百炼上**只通过 OpenAI 兼容端点（compatible-mode）提供**。课程是 2025-07 录的，当时原生协议还认 deepseek-v3，现在不认了——**课程代码会过时，这是"版本警告"的活案例**
4. **修复**：deepseek bean 换 `OpenAiChatModel`（Spring AI 的 OpenAI 协议实现）指向 compatible-mode：

```java
@Bean(name = "deepseek")
public ChatModel deepseek() {
    return OpenAiChatModel.builder()
            .openAiApi(OpenAiApi.builder()
                    .baseUrl("https://dashscope.aliyuncs.com/compatible-mode")
                    .apiKey(System.getenv("aliQwen-api"))
                    .build())
            .defaultOptions(OpenAiChatOptions.builder().model(DEEPSEEK_MODEL).build())
            .build();
}
```

5. **升华**（写进简历/面试的话术）：
   - deepseek 现在是 `OpenAiChatModel`，qwen 是 `DashScopeChatModel`——**两个完全不同的实现类**，controller 注入的全是 `ChatModel` 接口，**业务代码零改动**
   - 这就是"面向接口的多模型共存" + "协议兼容"：Spring AI 的抽象层把厂商差异吃掉了
   - 一句话回答"为什么用 Spring AI 不裸调 HTTP"：**换模型/换协议只动配置和实现类，业务层永远稳定**

**小贴士**：遇到"课程代码原样跑不通"，排查顺序：① 环境/版本变了什么 ② 依赖里到底支持什么（看 jar 常量）③ 再怀疑自己。**先信证据，再信课程。**

**小总结**：多模型共存 = 每模型一个 bean + 接口注入；第三方模型 = OpenAI 兼容端点。这两个结论直接复用到黑马点评 AI 模块。

---

## 六、今日踩坑清单（5 个坑 = 5 个素材）

| # | 坑 | 现象 | 根因 | 一句话防坑 |
|---|----|------|------|-----------|
| 1 | Initializr 默认挂 Boot 4.2 | 模块父工程错、依赖不兼容、没有 web | Initializr 永远选最新版 | 建模块用 New Module → Maven，parent 手动指回本工程 |
| 2 | 主启动类在 Initializr 子包 | controller 扫不到、ChatModel 注入失败启动崩 | 组件扫描 = 主类所在包及子包 | 主类放 `com.atguigu.study` 根包 |
| 3 | Controller 忘贴 `@RestController` | 接口全 404，代码看着都对 | 不注册为 Web Bean，@GetMapping 不生效 | 写完接口先摸一下类头有没有注解 |
| 4 | `@Value` 丢了 `${}` | 注入的是字面量字符串当 key | 语法 | 占位符必带 `${}`；IDEA 会灰字警告，别无视 |
| 5 | deepseek 走原生协议 500 | qwen 正常 deepseek 挂 | 第三方模型只走 compatible-mode | 见第五节战斗复盘 |

> 另有一条工程经验：IDEA 运行配置记录的是**完整类名**，类挪包后旧配置会 `ClassNotFoundException`——右键新类重新 Run，删旧配置。

---

## 七、重点面试题（完整回答过程，口述过关清单）

> 每题按「一句话开场 → 分点展开 → 结合自己项目 → 一句话收尾」写出了完整能背的回答过程。背的不是答案本身，是这条回答路线——面试时顺着讲就行。

### 第 1 题：ChatModel 和 ChatClient 的区别？

**完整回答：**

这两个是 Spring AI 里调大模型的两个层次，我用"发动机和整车"来理解它们的关系。

先说 **ChatModel**：它是底层的统一模型接口，定义了 `call()` 同步调用和 `stream()` 流式调用两个核心动作，把各家厂商 SDK 的差异屏蔽掉了。它能干活，但属于"裸灶台"——每次调用都要自己组装参数、自己处理返回值，样板代码多。

再说 **ChatClient**：它是基于 ChatModel 的门面封装，提供链式 API，`.prompt().user("问题").call().content()` 一路点到底，参数组装、结果提取都替你做了，像"整车配好了司机"。

这里有个容易被追问的细节：**Spring AI 自动装配时，ChatModel 可以直接注入，但 ChatClient 给你的是 `ChatClient.Builder`，不是成品**——Spring 不知道你想配什么默认模型、默认参数，所以只给造车流水线，车要自己 build。我的做法是在配置类里 build 成 `@Bean`，设好 defaultOptions，全局单例复用，而不是每个 Controller 自己 build 一遍。

**什么时候用哪个**：一句话的简单场景 ChatModel 直接 call 就够；要带默认配置、多处复用、链式编排，就 ChatClient bean 化。我项目里多模型场景用的就是配置类 bean 的方案。

---

### 第 2 题：SSE 流式输出的原理？为什么不用 WebSocket？

**完整回答：**

先说场景：大模型生成一篇回答要好几秒，如果走普通同步 HTTP，用户就得对着白屏干等 3 秒。流式输出让模型**生成一段就推一段**，前端渲染出打字机效果，体验完全不同。

原理上分三层讲：

- **模型层**：`chatModel.stream(question)` 返回 `Flux<String>`，这是一个 0~N 个元素的响应式流，模型每生成一段就往流里发布一个元素，不攒整篇；
- **HTTP 层**：Spring 把这个 Flux 以 **SSE（Server-Sent Events）** 格式写回，Content-Type 是 `text/event-stream`——SSE 是基于普通 HTTP 的**单向服务端推送**协议，不需要升级协议；
- **前端层**：用浏览器原生的 `EventSource` 监听，`onmessage` 收到一段就渲染一段，打字机效果就出来了。

**为什么不用 WebSocket**，我总结四句话：

1. AI 回答是**纯单向**推送（服务端→客户端），WebSocket 的双向能力根本用不上，杀鸡用了牛刀；
2. SSE 就跑在普通 HTTP 上，**天然过网关、代理、CDN**，不用处理协议升级；WebSocket在很多中间层会被拦；
3. 实现成本低：后端返回个 Flux 就完事，不需要握手、心跳、断线重连那一套；
4. 真出现双向需求（语音对话要打断、协作编辑）才轮到 WebSocket。

我黑马点评项目里的 AI 客服就是按 SSE + Flux 这个方案做的。

---

### 第 3 题：`Flux<String>` 是什么？和 `List<String>` 本质区别在哪？

**完整回答：**

`Flux` 是 Project Reactor 的响应式流类型，代表一个 **0~N 个元素的异步序列**——元素可能还没产生，会随着时间一个个被发布出来。

和 `List<String>` 的本质区别，我从三个维度对比：

| 维度 | List<String> | Flux<String> |
|------|--------------|--------------|
| 时间性 | 同步阻塞，**全部数据就绪才返回** | 异步，**元素随产生随发布** |
| 消费方式 | 一口气拿到全量再处理 | 边发布边消费，来一段处理一段 |
| 内存 | 整篇攒在内存里 | 不攒整篇，流水线式流动 |

放在 AI 场景里这个区别特别直观：`call()` 返回 String 是"厨师做完一整桌才上菜"；`stream()` 返回 Flux 是"涮火锅，涮一片吃一片"——模型每生成一段 token，Flux 就发布一个元素，HTTP 层立刻推给浏览器。**这就是流式输出能"一个字一个字蹦"的底层原因。**

---

### 第 4 题：一套系统怎么同时用多个大模型，怎么设计的？

**完整回答：**

我的方案是三步：**每模型一个 bean → 按名字注入 → 面向接口编程**。

1. 配置类里给每个模型定义一个 `ChatModel` 类型的 `@Bean`，方法名就是 bean 名，比如 `qwen` 和 `deepseek`；
2. Controller 注入时用 `@Resource(name = "qwen")` 或 `@Autowired + @Qualifier("qwen")` 明确指定要哪个 bean；
3. 关键点：**字段类型声明的是 `ChatModel` 接口，不是具体实现类**——Controller 只对接口编程，底层实现随便换。

我项目里这一点是被实战检验过的：qwen 底层是 `DashScopeChatModel`，deepseek 底层是 `OpenAiChatModel`，**两个完全不同的实现类**，但 Controller 注入的都是 `ChatModel` 接口，业务代码一行没改。结构上就是：

```
Controller ──依赖──> ChatModel 接口
                        ↑            ↑
                 DashScopeChatModel  OpenAiChatModel
                    (qwen bean)       (deepseek bean)
```

收尾一句：**接口抽象 + 多 bean + 按名注入，就是多模型共存的全部秘密**，Spring AI 的抽象层把厂商差异吃掉了。

---

### 第 5 题：你说你接了 DeepSeek，具体是怎么调通的？（独家实战，最值钱）

**完整回答（讲排查故事，这是别人背不走的素材）：**

这个问题我讲真实的排查过程。背景是一套系统里 qwen 和 deepseek 两个模型共存，两个 bean 代码结构一字不差，只有模型名不同。

**现象**：deepseek 的流式接口直接 500，qwen 的接口却完美输出。同样的代码，一个活一个挂。

**排查分三步走**：

1. **先排除自己抄错**：和课程原版代码逐字对照，无差异——排除人为错误；
2. **再排除网络问题**：curl 直接打第三方协议路径，返回 401 快速响应——401 说明端点是活的、网络是通的，只是鉴权层，排除网络挂死；
3. **最后查依赖本身**：我反编译了 `spring-ai-alibaba-core-1.0.0.2.jar`，发现整个 jar 里只有 `https://dashscope.aliyuncs.com` 这一个原生端点，**连 compatible-mode 这个字符串都不存在**——证据说明这个 SDK 压根不支持我要的路径。

**根因**：DashScope 的 SDK 只会说**原生协议**，而原生协议只服务 **Qwen 系模型**；DeepSeek 这类第三方模型在阿里百炼平台上**只通过 OpenAI 兼容端点（compatible-mode）提供**。课程是 2025 年 7 月录的，当时原生协议还认 deepseek-v3，后来平台下线了这条路——**课程代码过时了，不是我的问题**。

**修复**：deepseek 的 bean 换成 Spring AI 的 `OpenAiChatModel`，把 `OpenAiApi` 的 baseUrl 指向 `https://dashscope.aliyuncs.com/compatible-mode`，apiKey 用同一个环境变量——用 OpenAI 协议去说百炼听得懂的话。改完 Controller 一行没动，流式输出正常。

**收尾升华**：这件事给我的工程经验是"遇到课程代码原样跑不通，排查顺序是：① 环境/版本变了什么 → ② 依赖里到底支持什么（看 jar 常量）→ ③ 最后才怀疑自己。**先信证据，再信课程。**"

---

### 第 6 题：为什么用 Spring AI，而不直接裸调大模型 HTTP API？

**完整回答：**

先说裸调 HTTP 的痛点：每家厂商协议都不一样——请求体 JSON 格式不同、鉴权方式不同、流式的返回格式也不同。裸调意味着我自己拼报文、自己解析流、处理重试和超时，换一家模型基本重写一遍。

Spring AI 在中间加了一层抽象，价值有三点：

1. **统一接口**：所有模型都是 `ChatModel`，`call()`/`stream()` 两个动作走天下，Prompt、ChatOptions 都是结构化对象，不用手拼 JSON；
2. **starter 自动装配**：配好三件套，`ChatModel`、`ChatClient.Builder` 这些 Bean 直接注入就用，配置和代码解耦；
3. **换模型/换协议的成本降到最低**：换模型只改配置里的模型名一行；换协议只换配置类的实现 Bean，**业务层永远稳定**。

第三点我有个真实案例背书：我接 DeepSeek 时发现 DashScope 原生协议不再支持它，解决办法就是把 deepseek 那个 bean 从 `DashScopeChatModel` 换成 `OpenAiChatModel` 指向兼容端点——**两个实现类完全不同，Controller 业务代码零改动**。这就是抽象层的价值：厂商的差异被接口吃掉了。

---

### 第 7 题：API Key 为什么放环境变量，不能写配置文件里吗？

**完整回答：**

核心是**泄露成本不对称**。

sk- 开头的 API Key 等于钱包：明文写进代码、配置文件，一旦提交 git，**就算后续删掉，git 历史里也还在**，仓库公开或泄露的那一刻，谁拿到 key 谁就能烧我的额度——模型按 token 计费，被刷起来是真金白银的损失。而环境变量的配置成本只有一次，泄露风险低得多。所以我在 application.properties 里写的是 `spring.ai.dashscope.api-key=${aliQwen-api}`，占位符引用环境变量。

这里还有个我亲手踩过的生效机制坑：**Windows `setx` 或 IDEA 里设置完环境变量，必须重启 IDEA 才生效**——因为环境变量只对新启动的进程可见，IDEA 和它启动的 JVM 都是老进程，拿不到新值。这就是"明明配置了还报 401"的经典案例。

收尾补充一句企业视角：生产环境会更进一步，用 Nacos 配置中心或云厂商 KMS 做密钥管理，支持轮换和权限隔离；个人项目环境变量是够用且正确的起点。

---

### 第 8 题：`@Resource` 和 `@Autowired` 的区别？

**完整回答：**

先分别说机制，再说两者混用时的行为差异。

**`@Autowired` 是 Spring 自己的注解，走 byType**：先按类型在容器里找 bean；类型唯一的直接注入；同类型有多个候选时报错，需要配 `@Qualifier("beanName")` 按名字筛选；还可以 `required = false` 允许容器里没有。

**`@Resource` 是 JDK 的标准注解（JSR-250），走先 byName 后 byType**：先拿**字段名**当 bean 名去找；找到了直接注入；找不到才退回按类型找，类型也唯一就兜底成功。

两者行为差异最典型的情况就是**字段名 ≠ bean 名**的时候：`@Resource` 会 byName 失败，然后靠 byType 兜底——如果同类型 bean 只有一个，照样能跑，但这就**埋了个隐形依赖**：哪天容器里多出一个同类型 bean，兜底逻辑直接报错。所以我的实践原则是：**按名字精确注入就写明白**，要么 `@Resource(name = "xxx")`，要么 `@Autowired + @Qualifier`，不给兜底留模糊空间。

这个我是实战中撞上的：多模型共存场景里 qwen、deepseek 两个 `ChatModel` bean 同类型并存，字段名和 bean 方法名不一致时就是靠 byType 兜底跑起来的——机制懂了之后，我把注入都改成了显式指定名字。

---

### 第 9 题：Spring Boot 的组件扫描规则是什么？

**完整回答：**

规则一句话：**`@SpringBootApplication` 自带 `@ComponentScan`，默认扫描主启动类所在包及其所有子包**。主类所在包就是扫描根，包外的类一概不扫。

这个规则我踩过真实的坑：用 Initializr 建模块时，主启动类被自动放到了一个子包里，而我的 Controller 在另一个包下——结果组件扫描扫不到 Controller，不注册为 Web Bean，`@GetMapping` 全部不生效，而且 ChatModel 注入失败直接**启动崩**。代码看着全对，就是扫不到。

解决方案就是把主类放回根包（比如 `com.atguigu.study`），让所有业务代码都在它的子包里。如果确实有包结构之外的类要扫，也可以在 `@SpringBootApplication` 上显式指定 `scanBasePackages`，但这属于补救手段，规范做法还是**主类放根包**。

收尾一句：组件扫描是自动装配的地基——扫不到的类，注解写得再对也不生效。

---

### 第 10 题：调用一个大模型 API，最少要配置哪几样东西？（30 秒版）

**完整回答：**

三件套：**API Key、模型名、baseUrl**。我打个比方——住酒店：

1. **API Key 是房卡**：证明你是付费客人，负责鉴权和计费，一般是 sk- 开头的字符串，从各模型的开放平台申请；
2. **模型名是房间号**：指定这次调用用哪个模型，比如 qwen-plus、deepseek-v3。**换模型本质上就是改这一行配置，代码零改动**；
3. **baseUrl 是酒店地址**：API 端点。不配就走 SDK 官方默认地址，注意别乱改成第三方中转地址——我实测过配了中转地址后请求直接挂死。

三件套配齐之后，starter 的自动装配才会生成 `ChatModel`、`ChatClient.Builder` 这些 Bean——**配不上三件套，Bean 都不会出生**，业务代码注入直接失败。

---

## 八、明日衔接

- 课程线：接着看 **41~47 集 ChatMemory**（多轮对话持久化 = 黑马点评 AI 模块功能 2）
- 注意：今天三个模块都还**没接前端打字机联调**（index.html 路径对齐），明天 ChatMemory 做完可以一起联调一次
- 收工检验对照 `SpringAI/README.md` 第五节清单打勾
