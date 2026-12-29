# Gemini 渠道体检工具

> ✨ **作者 / 贡献者：`yi` & `gemini宝宝`**
>
> 📌 **免责声明**：本项目由 **yi 与 Gemini 宝宝**一起完成，纯前端本地浏览器直连运行，不收集或上传任何 API Key 与测试数据。受黑盒探测边界与上游策略动态变化影响，**所有检测结果仅供参考**，不构成对任何第三方渠道或服务商的绝对定性依据。

## 在线使用 / 下载

- **在线打开（GitHub Pages）**：https://yiyi00000.github.io/gemini-channel-check/
- **离线下载**：点击仓库中的 `Gemini-渠道体检工具-v9.4.1.html` → 点击右上角 **Download raw file（下载）**，双击即可在任意现代浏览器（Chrome / Edge / Safari）本地打开运行。

## 文件说明

- `index.html`：GitHub Pages 在线入口（与 `Gemini-渠道体检工具-v9.4.1.html` 内容完全一致）
- `Gemini-渠道体检工具-v9.4.1.html`：单文件离线版（27 项全栈探针 + 解耦 10 大渠道评分 + 2x 脱敏长图 + 结构化 JSON 导出）

## v9.4.1 GitHub 上游源码实证加固与 8 项 P0/P1 漏洞修复

- **探针 26 & 27 隐式缓存前缀校准（根治低于 4096 门槛 P0 Bug）**：按实际每行 ~21 Token 重校 `buildUniqueCachePrefix`，并将探针 26 档 B 与探针 27 CacheTracer 提升至 ~5.0K，彻底避免旧版实发 ~3,995~4,080 Token 卡在或低于 Gemini 4 4096 隐式缓存线导致测不出缓存。
- **探针 13 子测 D `max_tokens` 扩容至 2048**：修复旧版仅给 160 Token 在默认思考模型上被思考链吃光导致正文空回、诚实审计破壁与封口令检测同时失灵的问题。
- **探针 17 对照 `googleapis/js-genai` 2026-12 最新源码重构 Vertex vs AI Studio 差分**：
  - 弃用已过时的 `body.serviceTier` 差分（新版 Vertex AI 亦已支持顶层 `serviceTier`，避免真 Vertex 被误加给 AI Studio）；
  - 升级为 **0 额外请求响应字段差分**（`usageMetadata.trafficType` Vertex 独占 vs `usageMetadata.serviceTier` AI Studio 独占）+ **Vertex 独占请求字段 `generationConfig.routingConfig` 边界差分**；
  - 修复 `getNativeGeminiUrl` 内部二次剥离导致 `/v1beta` 原模型名兜底失效的死代码 Bug。
- **`sub2api` `p:` 思考签名前缀防误杀 + `Gemini-Web2API` 32B SHA-256 合成签名精准识别**：对照 `Wei-Shaw/sub2api` 与 `Mag1cFall/Gemini-Web2API` 源码，自动剥离并标记 `p:` 前缀防止将真 Google 加密签名误杀为 Web2API，同时精准识别 32B/44ch SHA-256 哈希合成签名。
- **探针 22、Layer 1 判官、Usage 审计与导出 JSON 精修**：
  - 探针 22 路 3 补齐 `x-goog-api-key` 双鉴权头，路 1/2 遇 429/5xx 接入外层自动退避重试不再吞错空跑；
  - Layer 1 提升洗脑封口令 / 假 Usage / `fake-200` / Top1 跨族套壳红牌优先级，防止被产品端或 AG 标签截胡；
  - 修复 `analyzeUsage` 对纯英文输出误报 `chars/4` 估算，以及导出 JSON 的 `isN2Fanout` / `actualDelta` 字段名拼写 Bug。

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
