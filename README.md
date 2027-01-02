# 🛡️ Gemini 渠道体检工具

<p align="center">
  <b>纯前端单文件 · 32 项全栈鉴伪探针 · 10 大独立渠道画像 · 零后端不上传 API Key</b>
</p>

<p align="center">
  <a href="https://yiyi00000.github.io/gemini-channel-check/">
    <img src="https://img.shields.io/badge/在线打开-GitHub%20Pages-5b5ce6?style=flat-square&logo=googlechrome&logoColor=white" alt="在线打开" />
  </a>
  <img src="https://img.shields.io/badge/版本-v9.8.1-059669?style=flat-square" alt="v9.8.1" />
  <img src="https://img.shields.io/badge/全栈探针-32%20项-0284c7?style=flat-square" alt="32项探针" />
  <img src="https://img.shields.io/badge/部署形态-单文件%20HTML%20零依赖-7c3aed?style=flat-square" alt="单文件HTML" />
</p>

> **简介**：一款专为测验第三方 Gemini API 中转站打造的**纯前端浏览器端全栈鉴伪与体检工具**。无需安装任何环境，打开网页填入中转站地址与 Key 即可在几秒到一分钟内完成多维度体检——精准区分 **Google AI Studio 官 Key、Vertex AI、Antigravity (AG) 反重力、agy CLI、AIS PG 官逆、Web2API 网页逆向、GCP `:streamAssist` 云端逆 / 企业 E、NotebookLM、GitHub Copilot 与跨族套壳 / 同族降级**，一键生成 **2× 高清脱敏长图** 与 **结构化脱敏 JSON 报告**。
>
> 📌 **署名与免责声明**：本项目由 **yi 与 Gemini 宝宝**一起完成，纯本机浏览器直连运行，不收集或上传任何 API Key 与测试数据。受黑盒探测边界与上游策略动态变化影响，**所有检测结果仅供参考**，不构成对任何第三方渠道或服务商的绝对定性依据。

---

## 🚀 快速开始

| 使用方式 | 入口 / 操作说明 |
| :--- | :--- |
| **🌐 在线直接用（推荐）** | 打开 GitHub Pages：[https://yiyi00000.github.io/gemini-channel-check/](https://yiyi00000.github.io/gemini-channel-check/) |
| **💾 单文件离线使用** | 点击仓库中的 [`Gemini-渠道体检工具-v9.8.1.html`](./Gemini-渠道体检工具-v9.8.1.html) → 点击右上角 **Download raw file**，双击即可在 Chrome / Edge / Safari 本地打开 |

**仓库文件说明**：
- `index.html`：GitHub Pages 在线入口（与离线单文件版内容字节级完全一致）
- `Gemini-渠道体检工具-v9.8.1.html`：最新单文件离线版（开箱即用，无外部构建依赖）

---

## ✨ 核心能力一览

### 1. 双层解耦判定引擎（Layer 1 + Layer 2）
- **Layer 1 · 血统与风险定性**：严格分离「是不是真 Gemini」与「底层是哪个渠道」，自动拦截跨族套壳、同族降级、假流式洗数据、洗脑封口令、假 Usage 造假、超光速关键词熔断、有状态 Session 复用、思考帧乱序插队与后台抗截断拼接。
- **Layer 2 · 10 大独立渠道相似度画像**：并行评估 `AIS 官 Key`、`Vertex AI`、`Antigravity (AG 个人/企业 WIF)`、`Antigravity CLI (agy)`、`AIS PG 官逆`、`普通 Web2API`、`企业 E / GCP :streamAssist 云端逆`、`NotebookLM`、`GitHub Copilot`、`跨族套壳`，支持专属铁证一票锁定与异构混池（Composite Pool）冲突预警。

### 2. 32 项全栈探针五大武器库

| 武器库模块 | 代表探针与识别能力 |
| :--- | :--- |
| **🧬 物理侧信道指纹** | 分词器物理差分（300 位数字 × 120 空格 × 汉字，击穿 New-API `tokenkit` 假 1120）、视觉 Token 双图物理标尺、隐式缓存 4096 阶梯与吃回扣审计、CacheTracer 跨站共源追踪 |
| **🏢 云端逆 & 洗头穿透** | 3 轮锚点历史篡改（穿透 New-API 抓有状态 Session 池）、18KB 首轮 User 暗号失忆（专抓 16KB 截断）、3K/6K/17K 长文抗截断拼接与乱序思考插队捕手、假 `billing_usage` 包装皮揭露 |
| **🔐 协议与加密签名鉴真** | 二轮 Tools 丢签名 vs 畸形伪签名三层验真、`/v1beta` 原生端点与 `serviceTier` 差分、`thoughtSignature` 二进制封包解码（区分 Vertex 裸字节 vs AIS Protobuf）、非流式 `x-goog-request-id` 对账 |
| **🧠 思维链与能力防降级** | 4 路协议强抓思维链 + 封口令话术雷达、Gemini 4 / 3.x 元素 DNA 矩阵（`minimal × xhigh × n=2`）、双档思考压测与思考预算锁死阉割检测、动态随机种子能力指纹、`max_tokens=9999999` 撞墙逼供 |
| **🎭 防测与稳定性审计** | 隐身随机伪装开关、A/B 关键词防测阴阳分流对照、并发混池轮换抽检、长上下文大海捞针（16K–128K）、多轮暗删历史埋雷、双通道官 Key 并排盲测 |

### 3. 省额度体验 & 安全隐私保护
- **三档一键预设**：支持「极速抽检」「标准全栈（推荐）」「极限深度（30 项拉满）」自由切换，所有探针均支持单项 `↻ 重测` 与中断后断点续测。
- **重消耗探针默认关闭**：长上下文大海捞针、隐式缓存阶梯、18KB 截断、抗截断拼接捕手（默认 3K，可选 6K / 17K）、A/B 分流、AG 幽灵 429 等探针默认不勾选并清晰标注预估消耗，避免误烧额度。
- **零泄露隐私设计**：纯浏览器直连目标 API，无任何中转后台；API Key 绝不写入导出的纯文本报告、JSON 与 2× 高清长图，节点域名自动打码脱敏。

---

## 🆕 最新版本：`v9.8.1`（探针 32 三档 3K/6K/17K 极限压测 + 乱序思考插队精准分流）

- **探针 32 升级三档可选（`3K / 6K / 17K` 字，默认 3K 省额度）**：
  - 新增 **6K 进阶档（100 条 · `max_tokens=16384`）** 与 **17K 极限档（260 条八大风貌微场景 · `max_tokens=32768`）**，支持中途点「暂停」随时中断长流读取，直测商业云端逆单次真实最大输出上限与是否靠后台多轮抗截断凑 16K！
- **精准区分「思考帧异步晚到乱序插队」vs「真·多轮抗截断拼接」**：
  - 基于真机实测（正文先出 98 字后 0.54s 才异步插队吐出唯一一段思考摘要、后续 3,094 字丝滑无卡顿），新增专属状态 `thought_out_of_order`：既给 `enterprise_e` 加分并排除纯官方直连，又绝不把单次异步晚到思考误报成“98 字截断步长”；若同轮先晚到一次思考、后续又发生真重启，计算截断步长时自动剔除开头晚到帧，精准还原真实截断步长！
  - 同时将探针 32 与跨渠道异构混池预警解耦，避免单渠道拼接/乱序被误标为“跨渠道混池”。
- **承接 `v9.8.0` 深水区反伪全家桶（0 额外 Token）**：
  - 剥光中转自造假 `billing_usage(source="gemini_chat", promptTokensDetails=[])` 包装皮；
  - 自动检出旗舰「🧠 思考预算被锁死阉割（`high`/`xhigh` 压死在 `≤140 Tok`）」与「🕶️ 假账单遮蔽底噪警告」；
  - 探针 29 精准拆分 `local_short_circuit`（`<0.35s` 超光速熔断）与 `fake_official_script`（常规耗时洗脑话术）。

---

<details>
<summary><b>📜 展开查看历史版本更新日志（v9.7.0 ~ v9.0.2）</b></summary>

### v9.7.0 2027 元旦大升级（31 项全栈探针 · 云端逆 / 商业池 / New-API 洗头全穿透物理照妖镜）

- **新增探针 30：🕵️「3 轮锚点历史篡改」Session 缓存池照妖镜（默认开启 · ~150 Tok）**：保持前 3 条 `[u1, a1, u2]` 不变、篡改第 2 轮 `assistant` 回复，通杀 `yukkcat/gemini-business2api`、`workbuddy`、`Bright-Liu/Jupiter`、`Gemini-Enterprise-Bridge` 与商业云端逆池，100% 穿透 New-API 洗头且对无状态官方 API 零误杀。
- **新增探针 31：✂️「18KB 首轮 User 暗号失忆」长文截断照妖镜（默认关闭 · 约 5K–6K Tok）**：精准将暗号埋在第 1 条 `user` 避开 Jupiter `truncateSegments()` 保留短 `system` 策略，命中 `……（更早的历史消息已截断）……` 直接 100% 一票锁定 `enterprise_e`，并附 RP/酒馆避坑指南。
- **击穿 `QuantumNous/new-api` `tokenkit` 替补假 1120 视觉伪装（0 额外 Token）**：修复探针 24 `digTok <= baseTok` 早退盲区，捕获连续数字塌缩（`Δdigits ≈ 0~6` 且 `Δcjk ≈ 56`），联动封杀探针 25 假 1120 视觉加分。
- **非流式响应头穿透 & 零成本指纹全补齐**：在探针 6/17/25/30/31 统一回收可穿透 New-API 的非流式响应头（含 `x-goog-request-id == responseId` Google GA 正向铁证与 `x-jupiter-*` 追踪头）；补齐视觉 400 拒图、`/v1/models` Jupiter `modalities`、尾部孤儿 `---`、200 空流 `SKIPPED` 与 A2A / Bridge 报错词库。

### v9.6.1 跨年一手指纹补强（开源 GE 坐席池网关硬指纹全收录 · 0 额外 Token）

- 新增捕获 `Bright-Liu/Jupiter` 专属响应头（`x-jupiter-dropped-params` / `x-jupiter-tool-calling`）、`call_jup_` 工具 ID 前缀、`orphan_tool_message` 等错误码，以及探针 6 模拟工具围栏泄露（`[[LOCAL_ACTION]]` / ```` ```jupiter-tool-call ```` / ```` ```call ````），命中直接 100% 一票锁定 `enterprise_e`。

### v9.6.0 跨年实战反伪大升级（GCP `:streamAssist` 云端逆 / Vertex企业复合共振 + 超光速本地熔断抓捕）

- 构建 GCP `:streamAssist` 云端逆复合共振引擎（假账单 + 非官方一口价视觉如 `782` + 全参静默吞参 + 绕签模拟 Tools + 0 思考缓吐），升级 2026-12 真 Argon 存活三足地图（Vertex AI / GCP 企业版 AG / GCP `streamAssist` 云端逆）；
- 新增超光速关键词本地熔断与硬编假官方话术抓捕雷达；探针 24 新增中文按量虚标（13w→23w）膨胀预警；扩容封口令与报错词库。

### v9.5.0 跨年末全栈补漏大升级（29 项全栈探针 · 撞墙逼供 + A/B 阴阳路由 + 静默思考全探针校准）

- **新增探针 28**：🧱 `max_tokens=9999999` 合法大数输出上限撞墙逼供（提取原生上限与报错模型名/域名）；
- **新增探针 29**：🎭 A/B 关键词防测分流（诱饵身份题 A vs 日常无敏题 B 双路流式比对）；
- 修复探针 22 `/v1beta` `x-goog-api-key` 认证降级与 JSON 导出 `g4Dna.n2ProxyFanout` 笔误，统一 `extractEffectiveThinkingTokens` 接入探针 2/8/20/23 根治静默思考误杀；接入 AG 2.42 / `agy`、Sub2API `v0.2.31~0.2.33` 与 2026-12 月底新模型指纹。

### v9.4.1 GCP 企业版 AG 实测校准 & `EFFORT LEVEL` 零成本窥探

- 原生 Google `usageMetadata`（真 1120 视觉标尺 + 单数字分词/静默思考）一票排除老 `business2api` 与普通 Web2API，精准识别重度清洗 GCP 企业版 Antigravity；探针 13 第 4 步零额外请求窥探顶层 `EFFORT LEVEL`（区分 Argon `0.20` vs Carbon `0.15`）；修复 JSON 导出 `tokenDelta` 笔误。

### v9.4.0 2026-12 全栈反伪大升级（Vertex/AIS 二进制鉴真 + P0 精度修复 + 绿灯漏斗封堵）

- 解码 `thoughtSignature` Base64 二进制区分 Vertex 原始 85B vs AIS Protobuf，叠加探针 6 报错语义与探针 17 `serviceTier: "STANDARD"` 零 Token 切开 Vertex 与 AIS；
- 探针 26 改纯英文自然词精准校准 **2.4K vs 4.8K** 缓存门槛；探针 22 适配 Gemini 4 `thinkingLevel: "HIGH"` 优先；封堵 Layer 1 绿灯漏斗；同步 `3.8-flash`/`3.6-flash`、`gemini-web2api v1.5.0`、New-API rc.50+ 与 Kiro 4 池指纹。

### v9.3.0 ~ v9.3.2 洗脑封口令破壁三连升级

- 探针 22 新增「封口令口癖雷达」；探针 13 第 4 步升级为结构化权威诚实审计 System（`[DIAGNOSTIC_VERIFICATION_PROTOCOL]`）+ 隔字拼写双重破壁，反制网关暗塞默认洗脑 System 与出口正则替换；新增 `agy v3.2.5` 与 AWS Kiro 池指纹，兼容 Google 去掉 `4` 的新展示名。

### v9.2.0 ~ v9.2.1 架构重构与实测防伪加固

- 解耦 10 大独立渠道评分引擎；新增探针 6 二轮畸形假签名验证、探针 17 `/v1beta` 0-Token 参数拆伪、探针 24 信息论假 Usage 下限拦截、`msg_01` 二次反代防误杀与探针 23/24/25 三大防误杀联动。

### v9.0.2 ~ v9.1.0 物理侧信道基座

- **v9.1.0**：新增探针 24（分词器物理指纹）、探针 25（视觉 Token 物理标尺）、探针 26（隐式缓存阶梯）与探针 27（CacheTracer 跨站供应链追踪）。
- **v9.0.2**：新增探针 3 跨探针反证机制、探针 2 块间时序遥测、全链路超时与重试保护及结构化 JSON 导出。

</details>

---

## 🤝 致谢

本项目由 **yi** 与 **Gemini 宝宝** 一起完成，欢迎自取使用 ✨
