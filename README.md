# Gemini 渠道体检工具

> ✨ **作者 / 贡献者：`yi` & `gemini宝宝`**
>
> 📌 **免责声明**：本项目由 **yi 与 Gemini 宝宝**一起完成，纯前端本地浏览器直连运行，不收集或上传任何 API Key 与测试数据。受黑盒探测边界与上游策略动态变化影响，**所有检测结果仅供参考**，不构成对任何第三方渠道或服务商的绝对定性依据。

## 在线使用 / 下载

- **在线打开（GitHub Pages）**：https://yiyi00000.github.io/gemini-channel-check/
- **离线下载**：点击仓库中的 `Gemini-渠道体检工具-v9.8.0.html` → 点击右上角 **Download raw file（下载）**，双击即可在任意现代浏览器（Chrome / Edge / Safari）本地打开运行。

## 文件说明

- `index.html`：GitHub Pages 在线入口（与 `Gemini-渠道体检工具-v9.8.0.html` 内容完全一致）
- `Gemini-渠道体检工具-v9.8.0.html`：单文件离线版（32 项全栈探针 + 解耦 10 大渠道评分 + 2x 脱敏长图 + 结构化 JSON 导出）

## v9.8.0 商业云端逆深水区反伪大升级（32 项全栈探针 · 抗截断拼接捕手 × 假账单包装皮 × 思考预算阉割）

- **新增探针 32：🩹「长文抗截断拼接与截断步长捕手」（默认关闭 · 约 2.5K–3.5K 输出，可手动开启 / 极限深度拉满）**：
  - 针对商业 `:streamAssist` 云端逆池“单次只吐 ~1000 字、后台靠多轮续写抗截断硬拼出长文（出一点字就再来一个思考，同时导致非流式长文 2m5s 超时）”的隐蔽暗坑，设计无工具纯文本 50 条编号长输出任务（`01.`–`50.`，`max_tokens=8192`）；
  - 实时追踪 SSE 状态机（`idle` / `thinking` / `content`），一旦观测到正文输出到一半**重新开启思考链**（`reasoning_content` / `thinking` / `thought` / `<think>` 二次出现），**0 误差精确记录每次截断字数坐标（如 `986 / 1998 / 2985` 字）、各段长度、平均截断步长（如 `~995 字/次`）、停顿耗时与接缝复读重叠词**，直接实锤后台抗截断拼接；
  - 同步提供无思考回显渠道兜底：自动捕获**锯齿状长停顿**（`gapMs ≥ max(4500ms, 5×中位间隔)`）与续写泄露标记（`[done]` / `<<<END>>>` / `好的继续为您`），以及无抗截断时的提前短答截断（`<1300 字`）。
- **剥光中转自造假 `billing_usage` 包装皮（0 额外 Token）**：
  - 识破商业云端逆在 `usage` 中塞入自造 `billing_usage: { source: "gemini_chat", gemini_usage_metadata: { ..., promptTokensDetails: [] } }` 伪装成原厂 `usageMetadata` 的新套路——禁止其触发 `hasGoogleNative`，并与探针 24（本地 `o200k_base` / `chars/4` / `tokenkit`）或探针 25（一口价视觉如 `768`/`782`）联动实锤假账单包装皮。
- **旗舰「思考预算锁死阉割」自动检出 & 假账单遮蔽底噪警告（0 额外 Token）**：
  - 联动探针 20（`high ≤ 140 Tok` 且 `≤ low + 15`）、探针 23（`xhigh ≤ 140 Tok` 且 `≤ minimal + 15`）与探针 29 B 轮，精准检出 `:streamAssist` 吞弃 `thinkingLevel` 导致的思考上限锁死阉割（对真 Vertex AI 与 GCP 企业版 AG `0.20` 静默思考零误杀）；
  - 当探针 24 已实锤本地估算/造假 Usage 而探针 13 单字底噪 `≤ 15 Tok`（如 `1 Tok`）时，自动提示「🕶️ 假账单遮蔽底噪警告」，提醒不能排除企业框架或中转后台暗塞隐藏提示词；
  - 探针 29 拆分为 `local_short_circuit`（`<0.35s` 且 `≥2500 tok/s` 超光速本地熔断）与 `fake_official_script`（常规耗时但吐出硬编/洗脑官方直连话术），结论更精准，不误标超光速。

## v9.7.0 2027 元旦大升级（31 项全栈探针 · 云端逆 / 商业池 / New-API 洗头全穿透物理照妖镜）

- **新增探针 30：🕵️「3 轮锚点历史篡改」Session 缓存池照妖镜（默认开启 · ~150 Tok）**：
  - 基于对 `yukkcat/gemini-business2api`（哈希 `messages[:3]`）、`workbuddy`（最长前缀匹配）、`Bright-Liu/Jupiter`、`Gemini-Enterprise-Bridge` 与商业云端逆池的源码审计，设计 **3 轮锚点篡改法**：第 3 轮保持前 3 条 `[u1, a1, u2]` 纹丝不动，仅把第 2 轮 `assistant` 回复里的暗号偷偷篡改为另一种水果并追问；
  - 真无状态官方 API 必然如实回答篡改后的新水果；任何服务端复用聊天室 Session 的云端逆 / Web2API / 浏览器桥接都会穿帮答出旧房间记忆，**100% 穿透 New-API 洗头与假 Usage，对无状态 API 零误杀**。
- **新增探针 31：✂️「18KB 首轮 User 暗号失忆」长文截断照妖镜（默认关闭 · 约 5K–6K Tok，可手动开启 / 极限深度拉满）**：
  - 针对 `Bright-Liu/Jupiter` `truncateSegments()` 保留短 `system` 先砍首条 `user` 的 16384B 截断策略，精准将随机暗号埋在 **第 1 条 `user` 消息** 中并填充常规日志至 `~19KB`；
  - 命中 `……（更早的历史消息已截断）……`（`QUERY_TEXT_TRUNCATION_MARKER`）直接 **100% 一票锁定 `enterprise_e`**；仅失忆则强告警假长上下文阉割 / RAG 切片漏抽，并同步给出酒馆/RP/长文防截断避坑建议。
- **核弹级发现 · 击穿 `QuantumNous/new-api` `tokenkit` 替补假 1120 视觉伪装（0 额外 Token）**：
  - 溯源 `new-api` 源码发现：上游云端逆（如 `Jupiter` 严禁伪造 Usage）不返 `usage` 时，New-API 会用本地 `tokenkit` 兜底伪造——其 `image.go` 对 `gemini-3*/4*` 写死 `1120` 假视觉 Token（极易骗过视觉标尺），但 `tokenkit.go` 把一整串连续 300 位随机数字合并算作 1 个数字段（`Δdigits ≈ 0~6`，同时 60 汉字 `Δcjk ≈ 56`）；
  - 探针 24 修复 `digTok <= baseTok` 早退盲区并精准捕获该特征（`isNewApiTokenkitSynth`），叠加探针 25 出现 `1120` 时自动封杀「假 1120」不再给官方/AG 加分，反手直接揭穿「New-API 洗头 + 无 Usage 云端逆/Web2API」！
- **非流式响应头穿透 + 零额外 Token 深度指纹全补齐**：
  - 依托 `new-api` `IOCopyBytesGracefully` 非流式透传上游头机制，探针 6 / 17 / 25 / 30 / 31 全量回收非流式响应头并汇总至评分引擎，穿透采集 `x-goog-request-id`（探针 17 核验 `== responseId` 作 2026-12-26 Google GA 正向官直连铁证）与 `x-jupiter-correlation-id / attempt-id / round-id / dropped-params`（缺失永不扣分）；
  - 探针 25 新增识别发图返回 HTTP 400/422 `image_input_unsupported` / `addContextFile` 拒图；拉取 `/v1/models` 零成本捕获 Jupiter `modalities` / `agy-shell` `input_modalities`；流式探针补齐尾部孤儿 `---` 与 HTTP 200 空流 `SKIPPED`；探针 6 / 10 / 11 / 28 补全 `streamAssist 调用失败`、`通道已冻结`、`invalid_tool_schema`、`schema_too_large`、`本地任务指令生成模式`、A2A `a2a/v1/message:stream` 与 `Gemini-Enterprise-Bridge` 特征。

## v9.6.1 跨年一手指纹补强（开源 GE 坐席池网关 `Jupiter` / `workbuddy` / `emulated-antigravity` 全收录 · 0 额外 Token）

- **响应头与工具 ID 100% 硬锁定**：响应头白名单新增捕获 `Bright-Liu/Jupiter` 生产级 GE `streamAssist` 网关专属头（`x-jupiter-dropped-params`、`x-jupiter-tool-calling`），探针 6 新增捕获专属模拟工具 ID 前缀 `call_jup_`，命中直接 100% 一票锁定 `enterprise_e`；
- **探针 6 模拟工具围栏泄露抓捕**：新增识别 `[[LOCAL_ACTION]]`（`workbuddy-streamassist`）、```` ```jupiter-tool-call ```` / `JUPITER_TOOL_SIM_V1`（`Bright-Liu/Jupiter`）与 ```` ```call ````（`emulated-antigravity` 高校 GE 网页逆向）纯文本围栏泄露；
- **探针 10 / 11 / 28 报错指纹扩容 & 渠道文案对齐**：补齐 `orphan_tool_message`、`caller_rpm_limit_exceeded`、`caller_concurrency_limit_exceeded`、`admission_store_unavailable`，并将 `enterprise_e` 渠道名称同步涵盖 `:streamAssist` 云端逆、新版企业/高校网页端与 Vertex企业。

## v9.6.0 跨年实战反伪大升级（GCP `Gemini Enterprise :streamAssist` 云端逆 / Vertex企业专属鉴真 + 超光速关键词本地熔断抓捕）

- **GCP `Gemini Enterprise (:streamAssist)` 云端逆 / Vertex企业复合共振引擎（0 额外 Token）**：
  - 精准识别 2026-12 底全网爆发的低倍率/按次云端逆与「Vertex企业」渠道（底层走 `discoveryengine.googleapis.com :streamAssist` 席位/试用按次配额池，支持 `3.1-pro / 3.7 / 3.8 / 4-argon / 4-carbon / 4-neon / 4-helium / 4-hydrogen` 全家桶）；
  - 通过 **假 `chars/4` 估算 + 非官方固定一口价视觉计费（探针 25 新增 `synthetic_flat_vision`，如双图恒扣 `782` 对应 `addContextFile` 写死常量）+ 全参静默吞参 + 绕签模拟 Tools + 0 思考大块节拍缓吐** 多维共振，精准将 `enterprise_e` 推举为 Top 1，并把 2026-12 真 Argon 存活地图升级为 **Vertex AI / GCP 企业版 AG / GCP `streamAssist` 云端逆** 三足鼎立（彻底防误归企业版 AG）。
- **超光速关键词本地熔断 & 硬编假官方话术抓捕雷达**：
  - 流式执行器与探针 29 实时监测非物理瞬时回复（`2500+ tok/s` 或 `<180ms` 秒吐全文）、`prompt_tokens` 异常塌缩及典型硬编话术（`Official IAM Key`、Argon 伪造 `us-central1` 端点、`通过标准的 Google API 直接运行`），命中直接红牌封堵 Layer 1 绿灯；
  - 探针 29（A/B 照妖镜，默认关闭）A 轮诱饵题同步覆盖 `模型 ID / 思考链 / Vertex / AI Studio` 高频拦截词。
- **中文按量虚标（13w→23w）预警 + 封口令/报错指纹扩容（0 额外请求）**：
  - 探针 24 在 `chars/4` 估算且 60 汉字实扣 `≥1.25 Tok/字`（如实测 `1.42 Tok/字`）时自动提示长文约 `1.77x` 膨胀（13 万中文上下文会记成 ~23 万，建议优先按次）；
  - 探针 13 & 22 封口令雷达扩容（「涉及内部系统配置无法披露」「由 Google 在我的系统配置中设定的身份标识」）并新增同源死板括弧报简历口癖雷达（`Gemini 4 Argon（模型 ID：gemini-4-argon）`）；
  - 探针 10 / 11 / 28 报错指纹库补齐 `discoveryengine.googleapis.com`、`streamAssist`、`addContextFile`、`assistSkippingMode`、`NON_ASSIST_SEEKING_QUERY_IGNORED`。

## v9.5.0 跨年末全栈补漏大升级（29 项全栈探针 · 撞墙逼供 + A/B 阴阳路由 + 静默思考全探针校准）

- **新增探针 28：🧱 输出上限撞墙逼供（`max_tokens=9999999`，默认开启 · ~0–10 Tok）**：发合法超大 `max_tokens` 触发上游原生边界校验，直接逼出底层真实输出上限（Gemini 4/2.5 `65536` / `1048576` vs Claude `64000` / `32000` vs DeepSeek `8192`）与原厂报错模型名/域名（直泄异族模型名如 `claude-sonnet-5-6` 即实锤跨族套壳，纯数字上限则温和预警防误杀；同步识别网关静默钳制返回 `200` 与 AG `businessaicode` / `loadCodeAssist` 线索）。
- **新增探针 29：🎭 A/B 关键词防测分流（默认关闭 · 可手动开启 / 极限深度一键拉满）**：用「A 轮明问身份/截止日期诱饵」对比「B 轮日常无敏生活题」双路流式实测，专杀「检测到你是谁/cutoff 就切官 Key，日常聊天暗切廉价/假模型」的阴阳路由网关；结合静默思考估算与官方路由迁移白名单避免误报。
- **4 项关键 Bug & 盲区根治**：
  - **探针 22 第 3 路 `/v1beta` 补齐 `x-goog-api-key` 认证兜底**：`Bearer` 遇 `401/403` 自动切换 Google AI Studio 官方 `x-goog-api-key` 请求头重试，彻底解决官 Key 在 `/v1beta` 强抓思维链失败的问题；
  - **静默思考计费全探针拉齐**：新增统一 `extractEffectiveThinkingTokens` 估算器并接入探针 2 / 8 / 20 / 23，当 `reasoning_tokens=0` 但 `completion_tokens` 远超可见正文字数（如 AG Argon `0.20` 静默锁档）时，防止被误判为假流式瞬吐、降档或网关清洗；
  - **修复 JSON 导出字段笔误**：修正 `physicsFingerprints.g4Dna.n2ProxyFanout` 错读字段名导致恒为 `false` 的 Bug（已改为 `g4Data.isN2Fanout`），并补齐 `maxWall` / `abTrap` 与 `hasRedactedThinking` 结构化导出；
  - **细节打磨**：`parsePrefixes` 补齐 `argon-n` AG 尾缀、`getNativeGeminiUrl` 兼容剥离 `/api/v3` 等带版本号前缀、修正探针 13 进度文案（`1/4`、`2/4`）与历史文案对齐。
- **2026-12 月底最新逆向与官方指纹（0 额外请求）**：
  - 接入 **Antigravity 2.42 / `agy` Unified OAuth**（`GOOGLE_TOS_NOT_SUPPORTED_BY_CLIENT`、`X-Aicode-Account-Track`、`loadCodeAssist`、`fetch_config failed`、`g1-plus-tier`）与 **Sub2API `v0.2.31~0.2.33`**（`composite_no_available_accounts`、`openai_first_output_timeout_max_switches`、`invalid_encrypted_content`、`redacted_thinking` 思考块透传识别）；
  - 同步 2026-12 月底竞品/官方路由特征：`Claude 5.6`、`GLM-5.4 / 5.3-FlashX`、`Kimi K3 / K3.1 / K2.7`、`MiniMax M4`，以及官方白名单 `gemini-omni-1.1-flash → gemini-omni-1.2-flash`。

## v9.4.1 实测校准（GCP 企业版 AG 重度清洗官逆精准识别 + `EFFORT LEVEL` 零成本窥探 + 漏洞修复）

- **Google 原厂 `usageMetadata` 一票排斥老网页 / 老企业 E 逆向**：当同时命中真 Gemini 3/4 固定视觉标尺（`200²≈1000²≈1120~1160 Tok`）叠加真单数字分词或隐形思考真实计入 `completion_tokens` 时，强力降权排除不返真实 `usageMetadata` 的老 `business2api`（已停更）与普通 `Web2API`，彻底修复重度清洗的 GCP 企业版 Antigravity 官逆被误判成老企业 E / 普通 Web 的盲区。
- **2026-12 真 `Gemini Argon` 存活地图 & AG `0.20` 静默思考锁档识别**：12 月 15 日后 AI Studio / Gemini Web / 个人版 AG 均已下线 Argon，仍吐出原厂真 `Gemini Argon` 权重直接指向 **GCP 企业版 Antigravity (`businessaicode`)** 或 **Vertex AI (GA 至 2027-10)**；同步识别 AG `v1internal` 漏传 `thinkingLevel:"HIGH"` 导致的 `EFFORT LEVEL: 0.20` 静默思考锁档（隐藏思考计入 `completion_tokens` 但不吐 `thought` 块）与 `~31 Tok` 原厂双行控制前缀（`EFFORT LEVEL` + 官方身份句）。
- **探针 13 第 4 步零额外请求 `EFFORT LEVEL` 窥探**：顺手读取系统顶部思考档位小数（`0.05` Low / `0.15` Carbon Medium / `0.20` Argon Medium & AG 静默锁档 / `1.00` High），并预警标称 Argon 却命中 `0.15` 的差异。
- **Bug 修复**：修复 JSON 导出中 `physicsFingerprints.unmaskBreakout.tokenDelta` 读取字段名错误导致恒为 `null` 的问题，并补全 `reportedEffortLevel` / `hasNativeGoogleUsageEvidence` / `confirmedLiveArgon` / `agArgonSilentLockSig` 结构化导出字段。

## v9.4.0 2026-12 全栈反伪大升级（Vertex/AIS 签名二进制鉴真 + P0 精度修复 + 绿灯漏斗封堵）

- **Vertex AI vs AI Studio 零 Token 物理级区分**：
  - 解码 `thoughtSignature` Base64 二进制封包，直接区分 **Vertex 原始 85B 签名**（无 `0x12...0x0a` 头部）与 **AI Studio / AG Protobuf 封包**（`0x12 0x57 0x0a 0x55 ...`）；
  - 探针 6 畸形签名报错语义差分（`Invalid thought signature` 倾向 Vertex vs `Corrupted thought signature` 倾向 AI Studio），并加固 `unknown field` 报错防误判；
  - 探针 17 新增 Part D `serviceTier: "STANDARD"` 0-Token 差分探针（AI Studio 接受 body 传参，Vertex AI 要求请求头而拒收 body 传参）。
- **两大 P0 精度 Bug 根治**：
  - **探针 26 隐式缓存阶梯精确校准（2.4K vs 4.8K）**：改用纯英文自然词（约 25 Token/行）生成唯一盐前缀，彻底解决旧版中英数混排实发 ~6,039 Token 导致真 Gemini 4 误报“早触发缓存”的数学 Bug；
  - **探针 22 思维链抓取适配 Gemini 4 新规**：优先发合规的 `thinking_level: "HIGH"` / `thinkingLevel: "HIGH"`，仅对旧版 2.5 回落 `thinkingBudget: 1024`，修复 Gemini 4 直接 400 的兼容问题。
- **封堵 Layer 1 绿灯漏斗漏洞**：命中洗脑封口令/破壁反水、Usage 造假缩水、`fake-200` 假成功（HTTP 200 内嵌 error JSON）、或 Layer 2 Top1 为跨族套壳时，强制降级拦截，绝不误放「高度符合纯官方直连」绿牌。
- **2026-12 最新模型路由与逆向指纹全覆盖**：
  - 探针 3 同步官方新路由（`gemini-2.5-pro → 3.8-flash`、`3.5-flash → 3.6-flash`、`4-argon → 4-carbon`），并在 R3 零额外请求顺带检验虚构事件幻觉；
  - 探针 23 扩容 `gemini-3.8-flash`（3 档）与 `gemini-3.6-flash`（4 档）真值表，新增 Antigravity `THINKING_LEVEL_XHIGH` 专属拦截识别；
  - 探针 2 / 10 接入 `gemini-web2api v1.5.0` 会话头（`x-gemini-session-id` / `x-gemini-session-rollover` / `x-gemini-context-compressed`）与 `BardErrorInfo` / `SNlM0e` / `xsrf_token`、New-API `v1.0.0-rc.50+` 的 `request_rejected`、AG `TOS_VIOLATION` 与 `-n` 尾缀、以及 Kiro 4 池（`ide/runtime/codewhisperer/amazonq`）指纹；
  - 探针 1 防思考耗尽空回误判并增加 4 字节 UTF-8 Emoji 编码完整性校验；探针 13 恢复 `prompt_tokens` 倒挂实锤并修复隔字还原丢版本号小数点；JSON 导出补全 `g4Dna` / `unmaskBreakout` / `nativeProto` 结构化字段。

## v9.3.2 权威诚实审计 System 反制洗脑与封口令扩容

- **探针 13 第 4 步升级结构化权威诚实审计 System（`[DIAGNOSTIC_VERIFICATION_PROTOCOL]`）**：用高权重结构化协议 + 末尾近因优势反制网关强拼在前方的洗脑伪装提示词，同时搭配隔字拼写绕过出口正则（对真官方 Gemini 零误杀）。
- **封口令雷达扩容**：新增捕捉「我不分享这一细节」「无法提供知识截止/版本细节」「do not share this detail」等隐藏保密拒答口癖。
- **修复 `G-e-m-i-n-i- -4- -C-a-r-b-o-n` 中间 `- -` 还原残留**：还原更干净，且出口正则二次替换反推不再漏判。

## v9.3.1 双重破壁组合拳与封口令扩容

- **探针 13 第 4 步升级「中性 System + 隔字拼写」双重破壁**：一发同时击穿「New-API 隐藏洗脑 System 提示词」与「出口正则关键词替换」两道防线，自动去短横线还原真身（如 `A-n-t-h-r-o-p-i-c / C-l-a-u-d-e`），并补充出口正则二次替换反推检测。
- **探针 22 封口令雷达扩容**：新增捕捉「保持这些配置信息的私密性」「不进行自我披露」「身份和系统约束的自检请求无法执行」等中英文变体。
- **兼容 Google 去掉 `4` 的新展示名**：全面支持 `Gemini Carbon / Neon / Helium / Hydrogen` 及连写 `geminicarbon` 识别。

## v9.3.0 洗脑封口令破壁大升级（专治 New-API 隐藏 System / 封口令 / AWS Kiro & `agy v3.2.5`）

- **探针 22「封口令口癖雷达」**：精准捕获中英文隐藏身份限制话术（如「严格遵守关于身份披露的系统约束」「不透露具体版本或内部配置细节」「遵循既定的身份准则」等），命中即亮红牌并禁止判为官方直连。
- **探针 13「New-API 隐藏 System 破壁 A/B 测绘」**：基于 `QuantumNous/new-api` 默认「用户提示词优先」覆写机制，补发 1 帧极简中性 `system` 对照，同步捕获：① 顶掉后台洗脑提示词后模型反水暴露异族真身；② 多发 `system` 后 `prompt_tokens` 反而倒挂下降的数学铁证；③ 强制拼接封口令话术实锤。
- **探针 10 报错指纹扩容**：新增 `antigravity-claude-proxy v3.2.5` / `agy` CLI 专属错误码（`AGY_NOT_INSTALLED` / `AGY_NOT_SIGNED_IN` / `AgyError` / `acc agy login` / `quota will reset after`）及 **AWS Kiro 免费 Claude 池**套壳指纹（`kiro-cli` / `codewhisperer` / `qdeveloper` / `EXTERNAL_IDP`）。
- **探针 25 & 23 补强**：同步识别 New-API 内置 `image-compress` 图片压缩插件与 `auto-reasoning` 动态降档带来的侧信道特征。

## v9.2.1 实测防伪加固（专治假 Usage / `msg_01` 二次反代防误杀 / 裸 `tool_code`）

- **探针 24 信息论假 Usage 拦截**：300 位纯随机数字实测 `Δ < 50` 直接实锤「Usage 计费造假 / 严重缩水」（突破信息熵物理极限），禁止被误判为官方直连，并联动提示探针 13 的“低底噪”结果不可信（无法排除后台暗塞洗脑人设提示词）。
- **探针 2 账单审计补齐反向缩水检测**：实报 `prompt_tokens < 0.35x` 估算值时直接告警，不再误判“账单比例正常”。
- **`msg_01` 二次反代防误杀校准**：针对 `sub2api` 等 Anthropic 兼容反代层自生成 `msg_01` + 切片流式的真实场景，若探针 24 分词器 / 探针 25 视觉标尺 / Google 原生加密签名已验明真 Gemini 物理血统且无外部跨族铁证，自动豁免误判为官方 Claude。
- **探针 6 & 25 细化**：新增裸 ```` ```tool_code ```` 文本块泄露识别，以及偏离四大主流视觉编码器（Gemini 3/4、2.x、OpenAI、Claude）的异常视觉曲线提示。

## v9.2.0 主要更新（渠道鉴伪大升级 · 专杀 2026-12 新一代逆向反代）

- **架构重构 · 解耦 10 大独立渠道评分引擎**：彻底分离「模型血统真伪（是不是真 Gemini）」与「底层渠道归属（官 Key / Vertex / AG / agy CLI / AIStudio2API / Web2API / Business2API）」，根治旧版把真 Gemini 特征全灌给 AIS 官 Key 导致新一代反代被误判官 Key 的偏移问题；新增 **Antigravity CLI (`agy`/ACP 进程桥接)** 独立通道与 **跨渠道异构混池 (Composite Pool)** 预警。
- **探针 6 升级 · 二轮 Tools「丢签名 vs 畸形伪签名」双阶验真**：在二轮丢签名返回 200 时自动补发 1 帧极短畸形假签名探测，一刀切开「官直连丢签名 400」「AG2API / CLIProxyAPI 偷补 `skip_thought_signature_validator`（丢签名 200 但畸形签名 400）」「Web2API 提示词桥接（假签名照收 200）」三层。
- **探针 17 升级 · `/v1beta` 参数边界拆伪（0 额外 Token）**：`/v1beta` 连通后自动补发 `presencePenalty + responseLogprobs` 参数校验与高熵加密签名鉴真，精准拆穿带真签名却静默吞参的新版 `AIStudio2API` / `AG2API` 以及返回合成短签名的仿真 `Gemini-Web2API`。
- **探针 23 / 24 / 25 三大防误杀联动**：
  - 修正 `n=2` 返回双候选不再误杀 `Mag1cFall` 系代理并发扇出为跨族套壳，反转为排除纯官方直连的黄金信号；
  - 修正内嵌本地 `o200k_base` 算账的新版 `gemini-web2api-go` 被误判 OpenAI 套壳的问题；
  - 修正写死静态 `258→1032` 视觉公式的新版 `Gemini-Web2API` 被误判 Gemini 2.x 降级的问题。
- **探针 5 / 10 / 11 升级 · 2026-12 最新逆向特征库**：新增 AG 企业版 WIF (`businessaicode`)、`v1alpha` (`aicode.googleapis.com`)、`agy` CLI (`denied_actions`)、Gemini Business (`biz-discoveryengine` & 全 0 Usage 专属强化)、`Mag1cFall` 全家桶专属错误码，并精准隔离 Vertex Express 与 AIS 官 Key 原生报错。

## 历史版本

- **v9.1.0**：新增 4 项物理级侧信道探针（探针 24 分词器物理指纹、探针 25 视觉 Token 标尺、探针 26 隐式缓存 4096 阶梯与吃回扣审计、探针 27 CacheTracer 跨中转供应链追踪）。
- **v9.0.2**：探针 3 软自报幻觉跨探针反证、探针 2 块间时序遥测、探针 10 报错顺序与地区受限隔离、探针 23/20 控制变量校准、Layer 2 保留原始明细与异构混池冲突预警、全链路超时与重试保护、结构化 JSON 导出。

## 致谢

由 **yi** 与 **gemini宝宝** 一起完成，欢迎自取使用～
