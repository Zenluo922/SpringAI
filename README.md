# Spring AI Alibaba 学习指南（尚硅谷速通实战 · AI 商铺客服课程资料导航）

> 依据尚硅谷《Spring AI Alibaba 速通实战 2025 V1.3》全量资料（本目录 `02_code/` 18 模块工程 + `03_note/` 全课思维导图，对应 B 站 86 集：BV1pvWGznEqh）
> 制定时间：2026-11-30 ｜ **开工节奏、功能清单、挑集清单都在 `../AI模块/README.md`**——本 README 只管"这套资料怎么用"，不重复排期
>
> **核心策略：视频只看约 50 集，真正的主角是 `02_code` 这套工程级示例——AI 模块 D2~D4 的本质 = 把 SAA-03/04/05/08/11/12 六个工程的链路搬进 hm-dianping，换上店铺数据。**

---

## 〇、目录导航（每个文件是什么、怎么用）

本目录共 4 项：`02_code/`（老师代码）、`03_note/`（导图+工具）、`笔记/`（你自己的笔记）、本 README。

### 目录总览

```
SpringAI/
├── README.md                                        ← 本文件：只管"这套资料怎么用"
├── 02_code/
│   └── SpringAIAlibaba-atguiguV1/                   ← 老师完整工程：父 pom + 18 个 Module
├── 03_note/
│   ├── Spring AI Alibaba速通实战2025V1.3.mmap       ← 全课思维导图原件（17MB）
│   ├── Spring AI Alibaba速通实战2025V1.3-大纲导出.md ← 上者的 Markdown 化（236KB / 6600 行）
│   └── MindManager2020破解版Win系统.zip             ← 打开 .mmap 的工具（535MB，基本用不上）
└── 笔记/
    └── 01-SAA入门-对话模型与多模型流式.md           ← 你自己的笔记，按批次编号
```

### `02_code/SpringAIAlibaba-atguiguV1/` —— 老师完整工程（本套资料的核心）

| 项 | 内容 |
|----|------|
| 组成 | Maven 父工程 + 18 个子 Module（SAA-01 ~ SAA-18），与 86 集视频一一对应 |
| 版本管理 | 父 pom 统一管：JDK 21 / Boot 3.5.5 / Spring AI 1.0.0 / SAA 1.0.0.2，子 module 依赖**不带版本号**；仓库配置了 `spring-milestones`（Spring AI 1.0 的依赖要从这拉） |
| Module 内部套路 | 每个都是标准 Boot 工程：`config/` 配置类 + `controller/` 接口 + `application.properties`，**18 个全带 static/templates 前端联调页**（SSE 打字机效果直接开页面就能测） |
| 用法 | **答案册不是教材**：先自己建 module 跟做，卡超 20 分钟再对照，对完关掉重写（= hmdp 的"完整实现版代码"规则）；跟做方式见第六节避坑 #2 |
| 对应关系 | 18 个 module × 优先级 × 对应 AI 模块功能 → 见第一节表格 |

### `03_note/` —— 思维导图与工具

| 文件 | 是什么 | 怎么用 |
|------|--------|--------|
| `Spring AI Alibaba速通实战2025V1.3.mmap`（17MB） | 全课思维导图原件：16 章 / 815 个节点 / 最深 8 层；**备注里藏着完整示例代码（POM / 配置类 / Controller）和 java2ai.com 官方文档链接** | 需要 MindManager 打开；每天开工看对应分支定边界，深挖知识点顺备注里的文档链接走 |
| `Spring AI Alibaba速通实战2025V1.3-大纲导出.md`（236KB） | 上者的 Markdown 化导出：章 `##` → 节 `###` → 知识点嵌套列表，146 条备注（含代码）全保留，文档链接都在 | **日常查大纲用这个**，不用开 MindManager；`🖼️` = 导图里的截图节点（图片带不出来，要看图才装工具） |
| `MindManager2020破解版Win系统.zip`（535MB） | 打开 .mmap 的工具 | 只在想看导图里截图内容时才需要装；否则可直接无视 |

### `笔记/` —— 你自己的学习笔记

- 按学习批次编号（`01-主题.md`、`02-主题.md`…），一篇对应一批内容，现有 `01-SAA入门-对话模型与多模型流式.md`（11-30 完成 SAA-01/03/04 后所写）
- 写法沿用既有笔记规矩：完整回答过程、不给抓手表格；AI 模块收尾时的 `08-AI商铺客服.md` 落在 hm-dianping 那边，不在这

---

## 一、18 个模块 × 优先级 × 对应你 AI 模块的功能

> 优先级不是"这内容没用"，是**现在不学**。每行都写清了模块里具体教什么、跳过你错过什么、什么情况下回来补——被跳过的内容随时可回补，回补入口都标了（导出大纲的章节名）。

### 🔥 必学主线（AI 模块 D1~D4 直接用）

| 工程 | 集数 | 里面具体教什么 | 对你 AI 模块的意义 |
|------|------|--------------|------------------|
| SAA-01HelloWorld | 06~12 | AB 法则（Java 生态为什么需要 SAA）+ 调用三件套（API Key / 模型名 qwen-plus / baseUrl）+ 开发 5 步骤 + dochat / streamchat 两个接口 + API Key 环境变量注入的两种写法 | 入门模板，D1 已完成；**api-key 走环境变量 `${aliQwen-api}` 的姿势照抄** |
| SAA-03ChatModelChatClient | 17~24 | ChatModel=底层接口（call/stream）vs ChatClient=高级门面（屏蔽样板代码、fluent API、必须走 Builder 注入不能 `@Autowired`）| 本身就是面试题 #1；D2 已完成 |
| SAA-04StreamingOutput | 21~26 | SSE 原理（服务器单向推送 / text/event-stream）+ `Flux<String>` 流式接口 + **前端打字机联调页**（EventSource 写法直接抄）+ 多模型共存（OpenAI 兼容端点 compatible-mode 后门 + DashScope 原生通道）+ SSE 面试题专讲 | **= 功能 3**；D2 已完成 |
| SAA-05Prompt | 27~33 | DeepSeek 官方提示词样例 + **四大角色（system / user / assistant / tool）**+ 角色设定与边界划分 | 功能 5 拒答兜底 system prompt 的写法来源；D4 按需 |
| SAA-06PromptTemplate | 34~37 | Prompt 演化历程（硬编码→模板）+ 占位符 `{placeholder}` + 从 resources / 配置文件读模板 | 模板不复用时硬编码也行，D4 按需 |
| SAA-08Persistent | 41~47 | 多轮对话为什么"失忆" + ChatMemory 接口体系 + 消息窗口上限（只带最近 N 轮）+ 持久化实现 | **= 功能 2**；搬进 hmdp 时存储换你现成的 Redis |
| SAA-11Embed2vector | 51~58 | 向量是什么 + 文本向量化（embedding 调用 / text-embedding-v3 / 维度）+ 向量数据库（SimpleVectorStore 可持久化到文件）+ 相似度 | **= 功能 1 地基**；功能 1 验收里就有"持久化到文件" |
| SAA-12RAG4AiOps | 59~64 | **RAG 全链路实战**：LLM 缺陷/幻觉 → TextReader 读知识文件 → TokenTextSplitter 切片 → embedding 入库 RedisStack → RetrievalAugmentationAdvisor 检索 top-k 拼 prompt → 生成；V2 版还教你用 Redis setnx 解决重启重复入库 | **= 功能 1+4，全课程核心**；案例是"AI 智能运维"，领域不同链路相同，照抄链路换 tb_shop/tb_blog 数据 |

### ➕ 可选（功能触发了才回看，各半天内的活）

| 工程 | 集数 | 里面具体教什么 | 什么情况下回来看 |
|------|------|--------------|----------------|
| SAA-07StructuredOutput | 38~40 | 格式化输出：把模型返回的 String 转成 Java record 实体（BeanOutputConverter 一类转换器） | 功能 6 点评摘要要输出结构化 JSON 时；不要求结构化就不用看 |
| SAA-17BailianRAG | 81~83 | 百炼**云上托管** RAG：平台上导入数据→创建知识库→云上检索，本地微服务调百炼接口 | 与 SAA-12 自建链路互为对照；想做"自建检索 vs 云上托管"的面试加分项时看 |

### ⬜ 跳过 / 🕐 缓学（含被跳内容明细）

| 工程 | 集数 | 里面具体教什么（= 跳过你错过的） | 跳过/缓学理由 + 何时回补 |
|------|------|------------------------------|------------------------|
| SAA-02Ollama ⬜ | 13~16 | Ollama 本地部署：装 Ollama 工具、环境变量指定模型存储目录、`ollama run qwen:4b` / `deepseek-r1:14b` 拉开源模型到本地、微服务对接本地模型 | 你的 AI 模块全程走云端 DashScope API，不装本地模型；只需一句话概念："Ollama = 在自己电脑上跑开源大模型的工具"。哪天要断网演示/省 token 再回补（导出大纲「Ollama」章） |
| SAA-09Text2image ⬜ | 48 | 通义万相文生图（text-to-image V2 API 调用） | 店铺客服用不上画图；且套路与对话模型调用同构（换 model + 换 API），回补成本极低。想做"AI 生成店铺海报"之类的彩蛋再看（导出大纲「文生图」章） |
| SAA-10Text2voice ⬜ | 49~50 | CosyVoice 语音合成：SpeechSynthesizer 同步/流式调用、音色参数配置 | 客服语音版是可选增强非必需；且它走 DashScope 原生 Java SDK 而非 Spring AI 抽象，迁移复用价值低。真要做"语音客服"再回补（导出大纲「文生音」章） |
| SAA-13ToolCalling 🕐 | 65~69 | Tool Calling（= Function Calling）：LLM 主动申请调外部函数（查实时数据/发邮件/查快递），**LLM 只指示调哪个函数，执行在你的应用侧** | 现在客服答静态知识 RAG 够用；但"营业中吗"这种实时信息其实是 Tool 的活——第二项目做实时增强时来学（导出大纲「Tool Calling」章）。现在只要能讲清 RAG vs Tool 一句话 |
| SAA-14/15LocalMcp 🕐 | 70~75 | MCP 概念（痛点：每个模型给每个工具单独写 FunctionCalling = 重复造轮子；架构：Host/Client/Server，通信模式 STDIO vs SSE 两种）+ 本地 MCP Server / Client 编写 | 缓学：MCP 是"大模型界的 OpenFeign / Type-C 协议"，等第二项目要接现成 MCP 生态时学（导出大纲「MCP」章前半）。**概念部分可以先白嫖**：不写代码，只读大纲把概念和面试题 #10 过了，约 20 分钟 |
| SAA-16BaiduMcp 🕐 | 76~79 | 对接百度地图**远程** MCP 服务实战（mcp.so 上万个现成 MCP 之一） | 缓学同上，跟着 14/15 一起（导出大纲「MCP」章后半） |
| SAA-18TodayMenu ⬜ | 84~86 | 百炼工作流编排 + 智能体（Agent）概念演示："今天吃什么"——感知环境→自主决策→执行行动 | 视频跳过，但**概念值得 5 分钟白嫖**：面试能聊 Agent（导出大纲「SAA生态篇」末尾「智能体」小节，一段话+一个例子就够）。四件套一句话：ToolCalling=工具类 / RAG=知识库 / MCP=统一协议 / Agent=自主决策系统 |

> 65 集之后（ToolCalling/MCP/生态）现在看会稀释 3~5 天工期——AI模块 README 已定死这条线，忍住。上面标 🕐 的不是永跳，是第二项目的预定内容；⬜ 才是彻底跳过（概念白嫖除外）。
>
> 导出大纲章节 ↔ 模块对照：HelloWorld=SAA-01、Ollama=SAA-02、ChatClient VS ChatModel=SAA-03、SSE=SAA-04、提示词Prompt=SAA-05、提示词模板=SAA-06、格式化输出=SAA-07、Chat Memory=SAA-08、文生图=SAA-09、文生音=SAA-10、向量化=SAA-11、RAG=SAA-12、Tool Calling=SAA-13、MCP=SAA-14/15/16、生态篇=SAA-17/18。

---

## 二、版本与环境（跟做前 10 分钟对齐）

- 课程工程：**JDK 21 + Boot 3.5.5 + Spring AI 1.0.0 + SAA 1.0.0.2**（父 pom 统一管理，子模块不带版本号）
- 你机器是 JDK17：**把父 pom `java.version` 改成 17 即可**（Spring AI 1.0 与 Boot 3.5 都支持 17+）；不想改就装个 JDK21——二选一 5 分钟内定，别纠结
- ⚠️ **Spring AI 1.0 官方基线是 Boot 3.4.x，而 hm-dianping 是 3.3.5**：学习期无所谓（课程工程原版跑）；**D4 往 hmdp 搬时**再二选一——hmdp 升 Boot 3.4.x（3.3→3.4 破坏性改动少）或 AI 部分先放独立 demo 工程验证。现在不动手，到时候踩到依赖冲突再定
- API Key：注册百炼 → 开通 DashScope → 拿 sk-xxx → 设系统环境变量 `aliQwen-api` → **必须重启 IDEA 才生效**（课程明确提醒）；Key 绝不明文进代码/配置/git
- **RedisStack 已就绪**（SAA-12 RAG 章的向量库）：装在你虚拟机上，**端口 6380、无密码**（SAA-12 的 yml 照抄时把 `spring.data.redis.host` 改 `192.168.197.131`、`port` 改 `6380`、删掉 password 行）；老师 docker run 的写法不照做——972MB 的虚拟机跑不动 Docker，这里用的是 el7 RPM 直装版（装法见当天会话，防坑：EPEL 已下架，jemalloc 从华为云镜像拿）

---

## 三、配置门道（面试素材，顺手记）

1. **换模型 = 只改 yml**（base-url + model 名），代码零改动——这是面试"为什么用 Spring AI 而不裸调 HTTP"的标准答案：抽象层把厂商差异吃掉了
2. `application.properties` 里注释掉的 **OpenAI 协议写法**（`dashscope.aliyuncs.com/compatible-mode`）是通义兼容 OpenAI 协议的后门，DeepSeek 等同理——能讲清"协议兼容 + 多模型共存"（SAA-03/04 的 SSE 章节有双模型共存案例）很加分
3. 中文乱码：课程已在 yml 强制 UTF-8，抄配置即可，别自己踩
4. 开发 5 步骤（SAA-01 总结）：建 Module → 改 POM → 写 YML → 主启动 → 配置类/controller——**这就是你往 hmdp 加 AI 模块的固定套路**

---

## 四、面试自测清单（框架层；业务五问在 AI模块/README.md 第七节）

| # | 面试题 | 出处 | 掌握标准 |
|---|--------|------|----------|
| 1 | ChatModel 和 ChatClient 区别？ | SAA-03 | ChatModel=底层统一模型接口 / ChatClient=屏蔽样板代码的 fluent 门面；ChatClient 需 Builder 手动注入的原因能讲 |
| 2 | SSE 流式输出原理？为什么不用 WebSocket？ | SAA-04 | 单向服务端推送、基于 HTTP 天然过网关、`Flux<String>` 逐段推；打字机效果白板能画时序 |
| 3 | RAG 完整流程？ | SAA-12 | 切片→embedding→入库→检索 top-k→拼 prompt→生成，白板画全 |
| 4 | Embedding 是什么？相似度怎么算？ | SAA-11 | 文本→高维向量，语义近=距离近；余弦/欧氏一句话 |
| 5 | 多轮对话上下文怎么管理？超长怎么办？ | SAA-08 | ChatMemory 持久化 + 窗口上限，只带最近 N 轮 + 检索内容压缩 |
| 6 | 提示词四大角色？system 的作用？ | SAA-05 | system/user/assistant/tool 各司其职；system 圈定角色与知识边界 = 防跑题防幻觉（连到拒答兜底） |
| 7 | API Key 为什么要放环境变量？ | SAA-01 | 不进代码/日志/git；泄露 = 别人拿你的额度烧钱 |
| 8 | 换一个模型厂商要改多少代码？ | SAA-01 | 只改配置（model/base-url），代码不动——Spring AI 抽象价值 |
| 9 | 自建向量库 vs 云上 RAG（百炼）怎么选？ | SAA-11 vs 17 | 学习/小规模 SimpleVectorStore 够用可持久化到文件；生产规模化换专用向量库或托管；各一句取舍 |
| 10 | Tool Calling 和 RAG 区别？ | SAA-13 | RAG=先查知识再生成（静态知识）；Tool=模型主动调函数拿实时数据/执行动作 |

---

## 五、收工检验（勾完 = AI 模块功能清单可验收）

- [ ] SAA-01 跑通 dochat + streamchat 两个接口，能解释环境变量方案为什么安全
- [ ] **不看课程工程**，自己写出 ChatClient 单轮 + SSE 流式接口
- [ ] ChatMemory 多轮带历史跑通，能说清窗口上限策略（对应 hmdp 版改 Redis 存储）
- [ ] RAG 链路在 demo 跑通 → 换成 hmdp 的 tb_shop/tb_blog 切片再跑通（= 功能 1+4）
- [ ] 拒答兜底 system prompt 写好并测过"问不到的店它不编"（= 功能 5）
- [ ] 七项功能全勾（对照 AI模块/README.md 第四节）→ 写笔记 08-AI商铺客服.md + 简历 bullet + **独立复写核心链路**（老规矩）

---

## 六、避坑提醒

1. **`02_code` 是答案册不是教材**——先自己建 module 写，卡超 20 分钟再开对应工程对照，对完关掉重写；抄完的链路简历上不是你的
2. **跟做方式**：在 `SpringAIAlibaba-atguiguV1` 父工程下新建自己的 module（如 `SAA-XXMyTry`），享受父 pom 版本管理，不污染老师工程
3. **API Key 报错排查顺序**：环境变量设了没 → 重启 IDEA 没 → 模型名拼写 → 百炼额度还剩没；都不行对照官方文档 java2ai.com（1.0.0.2 的文档链接思维导图里都有）
4. **往 hmdp 搬的 Boot 版本问题留到 D4**（见第二节 ⚠️），学习期别提前折腾版本
5. **SSE 前端联调先用课程自带页面**（SAA-04 的 templates/static），跑通打字机效果后再搬进 hmdp 的 nginx 前端，别两件事一起调
6. **SimpleVectorStore 持久化是文件不是数据库**——重启丢数据问题记得测一次（功能 1 验收标准里就有"持久化到文件"）
7. 思维导图 .mmap 要 MindManager 打开；**大纲已导出为 `03_note/Spring AI Alibaba速通实战2025V1.3-大纲导出.md`**（全 815 节点、16 章、含备注里的代码与 java2ai.com 文档链接，🖼️ = 导图里的图片节点），查大纲直接看它
