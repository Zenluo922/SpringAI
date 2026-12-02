# 02 - 提示词与模板：四大角色、消息对象、PromptTemplate（SAA-04Prompt）

> 学习日期：2026-12-01 ｜ 对应课程集数：27~40 集 ｜ 自己写的模块：SAA-04Prompt（课程编号 SAA-05Prompt + SAA-06PromptTemplate 两章合一）
> 主线一句话：**system 圈地盘（角色设定）→ Message 对象手动装 Prompt（底层姿势）→ PromptTemplate 填空题（模板复用）**

---

## 〇、白话总览：这章到底学了什么

把一次大模型调用想象成剧组拍戏：

- **system** 是导演开会定规矩：「你演法医，只演法医的戏，不是法医的台词一律不接」——模型的人设和能力边界
- **user** 是观众点单：「给我演一段验尸」——用户的提问
- **assistant** 是演员已经说过的台词——历史回答（多轮对话时出现）
- **tool** 是道具间递话筒的工具人——工具调用的结果（本章只认识，Tool Calling 章再用）
- **PromptTemplate** 是剧本模板：「讲一个关于{topic}的故事」，三个空填三个值，一模板多用

一句话：**上一章会"调"模型了，这一章会"指挥"模型了。**

---

## 一、角色设定：法律助手（拒答兜底的雏形）

**场景**：模型什么都会答 = 什么都可能瞎编。让它只回答法律问题，圈外一律「无可奉告」——这就是黑马点评 AI 客服「功能 5 拒答兜底」的原型。

**思路**：一次 prompt 由 system（规矩）+ user（问题）组成，ChatClient 链式写法一行一个角色。

**我的代码**（逐行注释）：

```java
@GetMapping("/prompt/chat")
public Flux<String> chat(@RequestParam(name = "question", defaultValue = "介绍下火锅") String question) {
    // ↑ 显式 @RequestParam：参数名写死，不依赖编译器 -parameters 标志（这个坑见第五节战斗复盘）
    return qwenChatClient.prompt()          // 开一个空的 prompt 构建器（不直接传字符串，为了能分段加角色）
            .system("你只是一个法律助手，只回答法律问题，其他问题回复无可奉告")
            // ↑ system 角色：圈定人设和能力边界。模型每次生成都会"看着"这条规矩说话
            .user(question)                 // user 角色：用户真正的问题
            .stream()                       // 流式调用（SSE，上一章的知识）
            .content();                     // 从 Flux<ChatResponse> 里只提取文本 → Flux<String>
}
```

**实测效果**：问「红烧肉怎么做」→「无可奉告。如果您有法律相关的问题，欢迎您提问。」——圈外问题被规矩拦住了。

**小贴士**：`system()` 里写的不是"建议"而是**硬约束的前半段**。光有它还不够稳（模型偶尔还是漏），生产级拒答 = system 规矩 + 检索不到时明确指示回复固定话术，第五篇笔记的 RAG 拒答是完整版。

**小总结**：`system` 决定"你是谁、你只会什么"，`user` 决定"这次要什么"。这两个角色是所有 AI 应用的地基，黑马点评客服的拒答兜底就是从这行代码进化来的。

---

## 二、手动构造消息对象：Message 装进 Prompt（底层姿势）

**场景**：链式写法（`.system().user()`）是语法糖。底层真正的结构是：**一次请求 = 一个 Prompt 对象 = 若干 Message 的集合**。这一节拆开糖纸看里面。

**思路**：`SystemMessage`、`UserMessage` 各自 new 出来 → 组装成 `Prompt` → 交给 `ChatModel.stream(prompt)`。返回的不再是提炼好的 `Flux<String>`，而是**完整的 `Flux<ChatResponse>`**。

**我的代码**（逐行注释）：

```java
@GetMapping("/prompt/chat2")
public Flux<ChatResponse> chat2(@RequestParam(name = "question", defaultValue = "介绍下火锅") String question) {
    SystemMessage systemMessage = new SystemMessage("你是一个讲故事的助手，每个故事控制在300字左右");
    // ↑ 系统消息：消息对象版的"导演规矩"，和 .system("...") 一个东西的两种形态

    UserMessage userMessage = new UserMessage(question);
    // ↑ 用户消息：把问题包成消息对象

    Prompt prompt = new Prompt(userMessage, systemMessage);
    // ↑ 关键一步：多个 Message 装进一个 Prompt——这才是发给模型的真实结构
    //   （变参写法；消息多时用 new Prompt(List.of(sysMessage, userMessage))）

    return qwenChatModel.stream(prompt);
    // ↑ ChatModel 直接吃 Prompt，返回 Flux<ChatResponse>
    //   注意：是 ChatResponse 不是 String——每个元素是"完整的一帧响应"，文本只是其中一个字段
}
```

**老师代码对照**（`/prompt/chat3`，在 chat2 基础上手动提取文本——经典对照）：

```java
return deepseekChatModel.stream(prompt)
        .map(response -> response.getResults().get(0).getOutput().getText());
// ↑ map 逐帧提取：response.getResults() 是这帧的候选列表（一般取第 0 个）
//   .getOutput() 是 AssistantMessage，.getText() 才是文本
//   ——这三层剥洋葱，就是 .stream().content() 帮你干掉的全部样板代码
```

**面试要点埋在这**：`Flux<String>` 和 `Flux<ChatResponse>` 的区别 = 「框架帮你提取了文本」vs「你自己拿到完整响应对象」。追问"content() 底层干了什么"，答案就是老师 chat3 这一行的 map。

**小总结**：链式写法是给业务用的，Message/Prompt 对象是给理解用的。面试说得出「Prompt = Message 的集合」，就比只会链式调用的人高一档。

---

## 三、PromptTemplate：把提示词变成填空题

**场景**：同一个提示词骨架要换着用——「讲一个关于{topic}的故事，以{format}格式输出，字数{wordCount}左右」，topic 换一百次，骨架不动。硬编码意味着改一次抄一次。

**思路**：占位符模板 + 参数 Map → `create()` 渲染成完整 Prompt。

**我的代码**（逐行注释）：

```java
@GetMapping("/prompttemplate/chat")
public Flux<String> chat(@RequestParam(name = "topic", defaultValue = "Java") String topic,
                         @RequestParam(name = "output_format", defaultValue = "html") String output_format,
                         @RequestParam(name = "wordCount", defaultValue = "200") String wordCount) {
    // ↑ 三个参数都给默认值，对应老师测试地址 ?topic=java&output_format=html&wordCount=200

    PromptTemplate promptTemplate = new PromptTemplate("" +
            "讲一个关于{topic}的故事" +      // 占位符必须带变量名 {topic}——不能写空 {}！
            "并以{output_format}格式输出，" + // Spring AI 1.0 默认渲染器是 StringTemplate(ST4)，
            "字数在{wordCount}左右");         // 空占位符 {} 会在渲染时直接抛错（我踩过，编译能过运行炸）

    Prompt prompt = promptTemplate.create(Map.of(
            // ↑ create(Map)：把 Map 里的值填进对应名字的占位符，产出渲染好的 Prompt
            //   Map.of(k1,v1,k2,v2,...) 交替成对建新 Map——我误写成 Map.copyOf(六了个String) 编译爆红：
            //   copyOf 是"复制一个已存在的 Map"，根本不接收交替键值对
            "topic", topic,
            "output_format", output_format,
            "wordCount", wordCount));
    return qwenChatClient.prompt(prompt).stream().content();
    // ↑ 渲染好的 Prompt 喂给 ChatClient，后面照旧流式输出
}
```

**老师代码对照**（同章进阶两式，值得知道存在）：

```java
// 式1：模板放 resources/prompttemplate/atguigu-template.txt 文件里（模板和代码分离，运营可改）
@Value("classpath:/prompttemplate/atguigu-template.txt")
private org.springframework.core.io.Resource userTemplate;
Prompt prompt = new PromptTemplate(userTemplate).create(Map.of("topic", topic, ...));

// 式2：SystemPromptTemplate 单独渲染系统消息，再和用户消息拼成一个 Prompt（角色+模板结合）
Message sysMessage = new SystemPromptTemplate("你是{systemTopic}助手，只回答{systemTopic}其它无可奉告")
        .createMessage(Map.of("systemTopic", sysTopic));
Message userMessage = new PromptTemplate("解释一下{userTopic}").createMessage(Map.of("userTopic", userTopic));
Prompt prompt = new Prompt(List.of(sysMessage, userMessage));  // 多 Message 组合
```

**小贴士**：
1. 占位符名字和 Map 的 key 必须一一对应，多填不报错、少填渲染时报错
2. 想要 key 带 `custom-prefix:` 这种冒号结尾的效果，配置里就要把值写成带冒号的（前缀是直接字符串拼接，不自动加分隔符）——这个规律在 RAG 模块的 prefix 上同样适用
3. 模板进配置文件 = 提示词工程和代码工程解耦，改提示词不用发版——企业里都是这么干的

**小总结**：硬编码提示词 → 模板占位符 → 模板文件化，三步进化。黑马点评客服的 RAG system prompt 就适合文件化放管。

---

## 四、战斗复盘：一次 500 挖出 `-parameters` 编译标志（本章最硬核素材）

**现象**：`chat(String question)` 参数啥注解都没写，接口一访问就 500，堆栈是 `Name for argument of type [java.lang.String] not specified... Ensure that the compiler uses the '-parameters' flag`。

**排查与根因**（完整链路，背下来就是面试素材）：
1. Spring MVC 绑定 `?question=xxx` 到参数，需要**知道参数名叫 question**——裸参数没有注解，名字只能从编译后的 class 文件里反射读
2. 老师工程能跑是因为**老师的父 pom 显式配了 maven-compiler-plugin 的 `-parameters`**（编译时把参数名写进 class）；我们自写父 pom 只有 BOM 导入，没这配置
3. 更深一层：Spring Boot 官方 parent 默认帮你加 `-parameters`，用「BOM 导入 + 自写父 pom」等于放弃这层照顾；且 Spring Framework 6.1 起删除了从调试信息推断参数名的兜底逻辑——**没得商量了**
4. 双保险修复：父 pom 补 `maven-compiler-plugin` 的 `<parameters>true</parameters>`（治本，所有模块受益）+ 接口参数显式写 `@RequestParam(name="question", defaultValue=...)`（治标，不依赖编译器）

**小贴士**：这也解释了为什么 StreamOutput 模块从没炸过——它每个参数都写了显式 `@RequestParam(name=...)`。**显式注解不是啰嗦，是免疫编译环境的差异。**

---

## 五、本章踩坑清单

| # | 坑 | 现象 | 根因 | 一句话防坑 |
|---|----|------|------|-----------|
| 1 | 裸参数访问 500 | `Name for argument not specified` | 编译缺 `-parameters`（Spring 6.1 移除兜底） | 显式 `@RequestParam(name=...)`，父 pom 补 parameters=true |
| 2 | `Map.copyOf` 编译爆红 | 六个 String 传不进去 | copyOf 复制已有 Map，of 才是交替键值对 | 分不清就想「of=造新的，copyOf=抄旧的」 |
| 3 | 空占位符 `{}` | 编译能过，一请求就渲染报错 | ST4 渲染器不认空占位符 | 占位符必须带变量名 `{topic}` |
| 4 | 复制模块忘改端口/名字 | 两模块端口冲突、日志名字错 | 复制粘贴残留 | 建完先改 port + spring.application.name |
| 5 | index.html 还连旧端点 | 页面发送必报错 | 复制来的前端没跟着改 | 改 controller 记得改 static 页面的 URL |

---

## 六、重点面试题（完整回答过程）

### 第 1 题：提示词的四大角色是什么？各自的职责？

**完整回答：**

提示词体系里有四种角色消息，我用剧组来类比：**system 是导演**，在开拍前定规矩——人设、能力边界、输出格式，模型全程"看着"这条规矩生成，它是控制模型行为的最高优先级；**user 是观众**，代表用户的提问输入；**assistant 是演员的历史台词**，多轮对话时把模型之前的回答作为上下文回传，模型才能"记得"前面聊过什么；**tool 是道具间**，工具调用的结果通过它回传给模型，这是 Tool Calling 场景用的。

在我的项目里最常用的是前两个的组合：比如我的法律助手接口，system 写「你只是一个法律助手，只回答法律问题，其他问题回复无可奉告」，user 传用户问题——问红烧肉怎么做它就回「无可奉告」。这个 system 角色就是后来 RAG 拒答兜底的地基。

收尾：记住职责划分——**system 管人设和边界，user 管输入，assistant 管历史，tool 管工具结果**。

### 第 2 题：system prompt 的作用？怎么做一个拒答兜底？

**完整回答：**

system prompt 的本质是**给模型划能力边界**。模型默认"什么都会答"，什么都答就意味着领域外的问题它会瞎编（幻觉）。system 把它圈在领域内：圈外的问题按固定话术拒绝。

我项目里的实现分两步进化：第一版是法律助手，system 写死「只回答法律问题，其他问题回复无可奉告」，实测问做菜它真的回无可奉告——但这是"纯规矩"版，完全靠模型自觉。第二版进化在 RAG 里：system 写「按照给出的编码给出对应故障解释，**否则回复找不到信息**」——规矩 + 知识库检索双保险，检索不到相关内容的编码，模型按指令统一回复"找不到信息"。我实测问一个乱编的编码 Q9999，它老老实实回了"找不到信息"，没有瞎编。

收尾：拒答兜底 = **system 圈边界 + 知识库检索兜底**，两道锁。这也是 AI 应用防幻觉的第一道防线，比事后过滤成本低得多。

### 第 3 题：`Flux<String>` 和 `Flux<ChatResponse>` 有什么区别？content() 做了什么？

**完整回答：**

`Flux<ChatResponse>` 是模型流式返回的**原始形态**：每个元素是一帧完整响应，里面有 results 列表、每条 result 里有 output（AssistantMessage），文本藏在 `getResults().get(0).getOutput().getText()` 三层里面。

`Flux<String>` 是**框架提取后的形态**：`.stream().content()` 帮你把每帧剥洋葱取出文本，业务代码只拿到纯净的字符串流。

我在学习时特意写过手动版做对照：`deepseekChatModel.stream(prompt).map(r -> r.getResults().get(0).getOutput().getText())`——这一行 map 就是 content() 的全部秘密。面试这么答：**content() = map 提取文本的语法糖，知道糖纸底下是什么，才敢说自己懂流式**。顺带一提，需要拿完整响应（比如要看 token 用量、finishReason）时就得用 ChatResponse 形态自己 map。

### 第 4 题：PromptTemplate 解决什么问题？占位符怎么工作的？

**完整回答：**

PromptTemplate 解决的是**提示词复用**问题。没有模板时，换个主题就要重抄一遍整段提示词，改一处漏一处；模板把"不变的结构"和"变的参数"分离——骨架里挖坑 `{topic}`，运行时用 Map 填坑。

工作原理：Spring AI 1.0 默认用 StringTemplate 渲染器，`new PromptTemplate("讲一个关于{topic}的故事")` 建模板，`create(Map.of("topic", "Java"))` 时渲染器把 `{topic}` 替换成 Java，产出完整 Prompt。参数名和占位符名字一一对应。

两个我踩过的细节：一是占位符必须带变量名，空占位符 `{}` 编译能过、渲染时直接报错；二是填坑用的 Map 要用 `Map.of`（交替键值对建新 Map），我误写成 `Map.copyOf`（复制已有 Map）直接编译爆红。

结合项目说一句：黑马点评客服的知识库提示词就用这个思路做文件化模板——提示词改版不用动 Java 代码。

### 第 5 题：接口参数不加 @RequestParam 也能绑定请求参数，原理是什么？有什么坑？

**完整回答：**

Spring MVC 对裸参数的处理：不加注解时，框架按"参数名 = 请求参数名"尝试绑定，参数名从 class 文件里通过反射读取。这依赖编译时带了 **`-parameters` 标志**——javac 默认不把参数名写进 class 文件，必须显式开启。

坑就在这：Spring Boot 官方 parent 默认帮你开了这个标志，但我们工程是「BOM 导入 + 自写父 pom」，等于放弃了这层照顾；而且 Spring Framework 6.1 起删掉了从调试信息推断参数名的兜底逻辑——没有标志就真的拿不到参数名，运行时直接抛 `IllegalArgumentException`。

我踩的完整链条是：照老师的裸参数写法抄过来 → 老师能跑我不能跑 → 排查发现老师父 pom 显式配了 `-parameters` 而我们的没有 → 双保险修复：父 pom 补编译参数（治本），同时接口参数显式写 `@RequestParam(name = "xxx")`（治标，从此不依赖编译环境）。

收尾一句话：**显式注解不是啰嗦，是把代码对编译环境的依赖降到零**——这也解释了为什么团队规范一般都要求写全注解。
