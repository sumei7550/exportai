# ExportAI 项目交接（2026-12-29）

## 交接结论

- 仓库：`main`，检查时与 `origin/main` 同步，HEAD 为 `afdbf58`（2026-09-04，`fix: remove remote PDFObject code from MV3 bundle`）。检查前工作区干净。
- 代码已包含 ChatGPT Adapter、Markdown / JSON / PDF 导出与 Popup 导出流程；这不等于 v1.0 全平台验收完成。
- 现存阶段记录称 PDF 核心、结构化内容、预览、下载、模板和 Popup 流程已实现并通过各阶段自动化验证；Real Browser Validation 仍标为待做。
- 当前可见的 Adapter 实现只有 ChatGPT。Claude、Gemini 的 v1.0 支持要求仍在 PRD 中，不能据现有材料宣称已完成。
- ChatGPT 极长虚拟滚动会话的完整采集稳定性列为已知限制并延期到 v1.1。
- PDF 质量分析记录过中文乱码 / `(cid:0)`、消息层级、分页、图片 fallback 等问题。与“核心实现完成”并不冲突：实现与单测完成不代表真实样本的质量和浏览器链路验收完成。

## 推荐导出备份的聊天记录

已通过 Codex 聊天索引核对到两条置顶的 ExportAI 聊天；下面列出确切标题与建议备份主题。索引可读标题和部分内容，但不代表已导出聊天附件；请人工导出原始记录并保留附件。优先保留决策、失败证据和未结事项，不必备份纯重复的代码生成往返。

| 优先级 | 搜索主题 / 识别内容 | 为什么要备份 | 建议同时保存 |
|---|---|---|---|
| P0 | **《AI Exporter竞品复刻》**（置顶） | 含旧版完整交接总结，记录 jsPDF 选型、CJK 字体风险，以及 ChatGPT 不同滚动位置 message count 不一致的 ISSUE-001 根因和当时修复边界；用于追溯问题演变 | 对照最新的 `docs/Phase_6_4_Real_Browser_Validation_Issues.md`、`docs/Phase_6_PDF_Implementation_Progress_Archive.md`；重点保留原始复现和 Chrome 证据 |
| P0 | **《AI Exporter竞品复刻上下文》**（置顶） | 是另一条 ExportAI 项目上下文/竞品讨论记录；建议先导出作为决策来源，再与本仓库 PRD 核对，避免误把竞品观察当成需求 | 相关截图、竞品分析结论、用户明确的产品边界；不要复制竞品品牌或受保护素材 |
| P0 | PRD、产品范围、架构边界、Phase 顺序、验收规则 | 后续任务的产品事实源，防止扩范围或跳阶段 | `docs/ExportAI_产品规划方案.md`、`AGENTS.md` |
| P0 | PDF 引擎可行性：pdfmake callback hang、jsPDF 选择、CJK 字体与 TTF subset 决策 | 记录关键技术决策、已排除方案和真实 Chrome 证据 | `docs/Phase_6_Engine_Reevaluation.md`、`docs/Phase_6_0_1_jsPDF_Feasibility_Report.md`、`docs/Phase_6_0_1_CJK_Strategy_Review.md` |
| P0 | PDF 当前真实输出问题：乱码 / `(cid:0)`、PDF 对照、消息层级 / 分页 / 字体分析 | 这是下一轮 PDF 修复入口；对话中的原始 PDF、截图与可复现会话可能不在 Git | `docs/Phase_6_5_PDF_Quality_Analysis.md`、`docs/PDF-001-B_True_CJK_Bold_Font_Analysis.md`、`docs/PDF-002*` 及源 PDF / 截图 |
| P0 | Phase 6.4 真实浏览器未验证项、popup timing、collection scroll UX | 记录当前未完成的真实用户链路及明确限制 | `docs/Phase_6_4_Real_Browser_Validation_Issues.md`、Chrome 版本、页面状态、录屏 / 控制台证据 |
| P1 | ChatGPT structured-content 真实 DOM 兼容修复（math、CodeMirror、表格等） | 可帮助平台页面变化时快速定位 parser/adapter 层 | `docs/Structured_Content_Compatibility_Validation_Report.md`、fixture 和真实页面样本 |
| P1 | Markdown / JSON 完整链路与 500-message 验证 | 可用于导出回归和 schema 契约追溯 | `docs/Phase_4_Markdown_Exporter_Report.md`、`docs/Phase_5_Validation_Report.md` |
| P1 | 版本发布、Chrome Web Store、隐私政策及远程资源移除 | 维护已发布版本与隐私承诺 | 对应提交说明、商店材料、隐私政策及发布包校验记录 |

备份时尽量导出完整聊天（含时间顺序、工具调用结果、报错与附件），命名为 `日期_主题_决策或问题`。聊天里若有会话正文、token、cookie 或真实用户数据，先移除敏感内容再存到共享位置；项目要求不保存不必要的会话副本。

## 当前进度与下一步

| 领域 | 证据状态 | 交接判断 |
|---|---|---|
| Phase 1–5 | 阶段报告记为完成，Phase 5 报告包含 ChatGPT 真实 Chrome JSON 导出记录 | 自动化和阶段记录完整；重新改动前先跑当前验证，而不是假设历史结果仍适用 |
| ChatGPT 结构化内容兼容 | 报告称修复并验证 math / code 等内容 | 有报告证据；第三方页面可能变化，需在要交付时再做真实页面验证 |
| PDF 核心、block、table、image / math fallback、preview / download、template | 进度归档记为实现完成，各阶段测试记录通过 | 实现进度完成；真实 Chrome 全链路和 PDF 质量验收仍未闭环 |
| Popup / export flow | Phase 6.4 标记 Implementation Complete | 真实浏览器验证清单未关闭 |
| ChatGPT 超长采集 | 已知限制，延期 v1.1 | 不应标为完整支持；需验证不同初始滚动位置、顶部加载稳定和恢复行为 |
| Claude / Gemini | 当前 `src/adapters` 盘点只看到 ChatGPT | PRD 目标缺口，仍待实现和 fixture + real-browser 验证 |

建议的下一工作项：

1. 先确认本轮交付目标是“v1.0 真实验收补齐”还是“v1.1 开发”；不要把归档中的 implementation complete 当成 release acceptance。
2. 对当前 PDF 构建做真实 Chrome MV3 端到端验证：Popup 点击、消息链路、预览 / 下载、Default / Dark、处理中 / 成功 / 失败 UI。
3. 对 PDF 质量报告里的 P0 中文字体 / Unicode 问题先用相同输入复现，留下导出 PDF、文本搜索与复制结果；修复后再验中文正文、表格、数学 fallback。
4. 按 PRD 核对 Claude、Gemini 缺口；如目标是完成 v1.0，不能略过这两平台的 adapter 和真实页面验证。
5. 把超长 ChatGPT 虚拟滚动采集作为单独已知限制或 v1.1 工作项，明确不完整时的用户反馈。

## 已遇到的问题与处理

| 问题 | 处理 / 已知结论 | 仍需做什么 |
|---|---|---|
| pdfmake 在 MV3 中 `getBase64()` / `getBuffer()` / `getBlob()` 回调不返回，存在 hang | 通过引擎重评估改选 jsPDF；阶段报告记录 Chrome MV3 / CJK subset smoke test 通过 | 不要恢复 pdfmake 路径；若改引擎需重新做 MV3、字体、CSP 和性能 feasibility gate |
| CJK 字体转换 / subset 可能造成 Unicode 映射异常 | 决策为 TrueType source + subset + jsPDF；不走 OTF→TTF 转换；阶段 feasibility 记录中文显示、搜索、复制通过 | PDF 质量报告之后仍记录乱码 / `(cid:0)`；必须以当前生产代码和真实导出复现，不能只引用早期 feasibility 结果 |
| ChatGPT 页面 DOM 结构变化导致结构化内容丢失 | Adapter / block parser 做局部语义 DOM 兼容；兼容性报告记录 math source 与 CodeMirror 路径 | 关注页面变更；fixture 不能替代真实页面验证 |
| ChatGPT 虚拟滚动 / 动态加载导致超长对话采集不完整 | 已记录为已知限制，延期到 v1.1；识别、身份合并和顺序冲突有阶段性处理 | 改善顶部加载完成检测、稳定等待、不同初始滚动位置的一致性与不完整恢复 |
| PDF 消息边界、分页、image / math fallback 可读性不足 | 质量分析定位到 renderer / layout / font 层，建议先字体，再消息层级 / block / pagination | 尚无本次检查时的最新真实 PDF 证据；优先复现并按报告验收 |
| 文档之间的进度状态过期冲突 | `Phase_6_Handoff.md` 仍写 B2、集成未开始；后续 Progress Archive 已记后续实现完成 | 以带日期的最新证据为准，并维护单一 handoff；不要继续照旧 handoff 开工 |

## 下次避免重复踩坑

- 每次交接写明基线 commit、工作区状态、日期、证据来源和“实现 / 自动化 / 真实浏览器 / 发布验收”四种状态，避免把它们混为一个“完成”。
- 旧 handoff 只作为历史材料；新阶段状态更新时同步更新索引或置顶交接文档，并注明覆盖了哪些旧结论。
- 每个平台 adapter 都要同时保留 fixture 与真实浏览器证据；记录平台、页面类型、初始滚动位置、消息数、导出文件及失败位置。
- PDF 质量问题附同一份输入的导出文件、截图、文本抽取 / 搜索 / 复制检查，确保前后对比可复现。
- 技术选型先做最小 feasibility gate；保存失败症状、环境、根因、决策和被否决方案，后续避免重复试错。
- 按 PRD 顺序推进。每阶段只做该阶段目标；阶段收尾报告测试命令和结果，真实环境检查单独列出，未验证明确标 pending。
- 恢复工作先检查 `git status`、HEAD 和变更，再读 PRD、最新阶段报告、issue 清单；不要 reset 或覆盖未确认的工作。

## 关键资料入口

- 产品要求：`docs/ExportAI_产品规划方案.md`
- 当前架构与执行约束：`AGENTS.md`
- PDF 阶段实现归档：`docs/Phase_6_PDF_Implementation_Progress_Archive.md`
- 真实浏览器 issue：`docs/Phase_6_4_Real_Browser_Validation_Issues.md`
- PDF 质量分析：`docs/Phase_6_5_PDF_Quality_Analysis.md`
- ChatGPT 结构化内容兼容：`docs/Structured_Content_Compatibility_Validation_Report.md`
- 已过期的早期 PDF handoff（仅历史参考）：`docs/Phase_6_Handoff.md`

## 验证说明

本交接基于仓库文件、Git 状态和历史报告整理；本次没有运行测试、构建或 Chrome 实测，因此不把历史报告中的结果表述为本次重新验证结果。
