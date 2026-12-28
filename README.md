# Gemini 渠道体检工具

> ✨ **作者 / 贡献者：`yi` & `gemini宝宝`**
>
> 📌 **免责声明**：本项目由 **yi 与 Gemini 宝宝**一起完成，纯前端本地浏览器直连运行，不收集或上传任何 API Key 与测试数据。受黑盒探测边界与上游策略动态变化影响，**所有检测结果仅供参考**，不构成对任何第三方渠道或服务商的绝对定性依据。

## 在线使用 / 下载

- **在线打开（GitHub Pages）**：https://yiyi00000.github.io/gemini-channel-check/
- **离线下载**：点击仓库中的 `Gemini-渠道体检工具-v9.2.0.html` → 点击右上角 **Download raw file（下载）**，双击即可在任意现代浏览器（Chrome / Edge / Safari）本地打开运行。

## 文件说明

- `index.html`：GitHub Pages 在线入口（与 `Gemini-渠道体检工具-v9.2.0.html` 内容完全一致）
- `Gemini-渠道体检工具-v9.2.0.html`：单文件离线版（27 项全栈探针 + 解耦 10 大渠道评分 + 2x 脱敏长图 + 结构化 JSON 导出）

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
