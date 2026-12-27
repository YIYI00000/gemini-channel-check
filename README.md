# Gemini 渠道体检工具

> ✨ **作者 / 贡献者：`yi` & `gemini宝宝`**
>
> 📌 **免责声明**：本项目由 **yi 与 Gemini 宝宝**一起完成，纯前端本地浏览器直连运行，不收集或上传任何 API Key 与测试数据。受黑盒探测边界与上游策略动态变化影响，**所有检测结果仅供参考**，不构成对任何第三方渠道或服务商的绝对定性依据。

## 在线使用 / 下载

- **在线打开（GitHub Pages）**：https://yiyi00000.github.io/gemini-channel-check/
- **离线下载**：点击仓库中的 `Gemini-渠道体检工具-v9.0.2.html` → 点击右上角 **Download raw file（下载）**，双击即可在任意现代浏览器（Chrome / Edge / Safari）本地打开运行。

## 文件说明

- `index.html`：GitHub Pages 在线入口（与 `Gemini-渠道体检工具-v9.0.2.html` 内容完全一致）
- `Gemini-渠道体检工具-v9.0.2.html`：单文件离线版（23 项全栈探针 + Gemini 4 元素 DNA 矩阵 + 2x 脱敏长图 + 结构化 JSON 导出）

## v9.0.2 主要更新

- **探针 3 软自报幻觉跨探针反证**：结合知识截止时间线、探针 13 隔字/倒序还原、探针 22 原生思维链自证与探针 23 DNA 吻合，命中 ≥2 项硬证据时自动排除旧型号署名幻觉，不再覆写 Layer 1 真实渠道血统。
- **探针 2 块间时序遥测**：新增 `chunkTimes`、`distinctContentReads` 与 `medianGapMs`，区分「隐藏思考后的高速真流式」与「单帧瞬吐假流式」。
- **探针 10 报错指纹顺序校准**：独立归类地区受限报错（不再将掉区 AIS 官 Key 误锁 AG）；将 Vertex / AIS / Anthropic 具体上游指纹提至 `gateway_masked` 之前；收紧 Copilot 规则避免 `content_filter` 误锁。
- **探针 23 / 20 / 13 精度升级**：探针 23 改用同构等难度控制变量题且对 Helium 校验真实跨档思考分化；探针 20 对齐 low/high 约束条数；探针 13 同步纳入倒序还原降级检测。
- **Layer 2 一票定锤透明化**：锁定时保留全渠道原始计分与理由明细，并新增异构混池铁证冲突预警。
- **工程健壮性与结构化导出**：全链路单请求与流式读流超时保护（HTTP 408 自动重试）、补全探针 14/17/18/22/23 自动重试、加固 `escapeHtml` 引号转义，并在导出 JSON 中新增 `streamDiagnostics` / `chunkLens` / `chunkTimes` 等结构化字段。

## 致谢

由 **yi** 与 **gemini宝宝** 一起完成，欢迎自取使用～
