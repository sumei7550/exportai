# ExportAI 开发复盘与标准 SOP

更新时间：2026-12-29
适用范围：ExportAI Chrome Extension 的需求、实现、验证、发布和交接

## 1. 目的与依据

本文把项目至今有证据的故障、修复和未完成风险转成后续可照做的流程。项目产品范围以 [`ExportAI_产品规划方案.md`](./ExportAI_产品规划方案.md) 为准，工程约束以仓库根目录 `AGENTS.md` 为准。

复盘内容来自仓库阶段报告和已查看的 ExportAI 项目聊天。聊天是历史证据，可能比当前代码和报告早；遇到状态冲突时，不直接沿用聊天结论，先以当前代码、最新带日期的阶段报告和可复现证据重新确认。

## 2. 复盘结论

1. 最大的重复风险是把“代码写了”“fixture 通过”“完整用户链路通过”“真实平台通过”“发布验收通过”混成一个完成状态。
2. 长对话采集、PDF 字体和第三方 DOM 都依赖真实页面行为，fixture 只能覆盖可控样本，不能代表外部页面稳定。
3. 项目已有有价值的阶段记录，但不同时间的 handoff 互相过期，造成同一问题在聊天和文档里状态不同。
4. 后续每次工作都要从 Git 基线和当前证据开始；变更范围、阶段、验收标准、残留问题要在开始前写清楚，结束时按证据逐条报告。

## 3. 已踩过的坑、处理结果与预防措施

| 坑 / 影响 | 根因或触发条件 | 已做处理 / 当前结论 | 后续预防 |
|---|---|---|---|
| pdfmake 生成 PDF 卡住，Chrome UI 无响应 | 大型 OTF 字体转 Base64 造成内存膨胀；另有 Chrome MV3 下 `getBase64` / `getBuffer` / `getBlob` callback 不返回的隔离验证记录。两种故障不能混成单一根因 | 做过内存和调用链调查，隔离实验定位 callback hang；后续引擎重评估选择 jsPDF，淘汰 pdfmake | 更换 PDF 引擎前先做最小 MV3 feasibility gate；分开记录内存压力、CSP、API callback 和输出有效性。不要先把整套产品接入再验证引擎 |
| 字体 subset 或格式转换引入中文乱码、`(cid:0)`，搜索复制也可能不可靠 | 字体 cmap / Unicode 映射、字形覆盖、normal/bold 注册以及不同 Block 字体路径都可能影响输出；小样本通过不代表任意用户内容完整 | 选定 TrueType TTF → subset → jsPDF embedding；早期 Chrome feasibility 报告记录中文显示、搜索、复制通过。后续 PDF 质量分析又记录真实输出有乱码和 `(cid:0)`，因此“字体问题完全解决”不能成立 | 用同一份真实样本验证中文可见、Ctrl+F、复制、表格、代码注释、数学 fallback；保存 PDF 和截图。任何字体生成步骤变化后重新跑整套检查 |
| ChatGPT 虚拟滚动下消息数量随滚动位置变化 | Adapter 读到的是当前挂载 DOM 窗口；滚动和动态加载时 DOM 不代表整段会话 | 阶段记录有消息身份收集、缓存 alias merge、顺序冲突处理和诊断框架；当前 issue 文档仍将极长会话完整性列为已知限制并延期 v1.1 | 固定长会话在顶部 / 中部 / 底部分别采集并比对 ID、顺序和数量；记录滚动体验、加载稳定判据和 incomplete warning。未证明全量一致前不得称完整采集已修复 |
| ChatGPT 结构内容被污染或丢失：Math 不成块、代码语言混入正文、代码换行丢失、列表有多余空白 | 页面语义藏在 `data-math-source`、CodeMirror `.cm-line` 和包装节点中；外层 `textContent` 会混入 toolbar 或格式空白 | Adapter / Block Parser 局部修复；结构兼容报告记录了数学 source、代码语言与行边界、列表边缘空白处理，并记录 fixture 和真实 Chrome 验证通过 | selector 至少有语义属性 / DOM 结构 / fallback 组合；针对真实 DOM 存 fixture；只清理已证明有问题的边界，避免全局 trim 破坏正文和嵌套结构 |
| Popup 或提示已实现，但完整导出用户旅程仍可能断开 | 单测覆盖某个模块，没覆盖 Popup → extension message → content script → adapter/exporter → 下载/预览 → UI 状态 | Toast 生命周期、空会话反馈和 processing / success timing 在 issue 文档中标为完成实现；真实浏览器清单仍有待验项 | 每个功能按 UI 触发、Message Flow、业务逻辑、数据返回、UI 状态、真实环境六段验收；提供成功、空内容、失败三类路径证据 |
| fixture / 单测通过，被误报为外部平台 Adapter 完成 | fixture 不含真实脚本注入、权限、虚拟滚动、实际页面 DOM 和浏览器下载行为 | `AGENTS.md` 明确要求每个平台同时通过 Fixture Test 与 Real Browser Validation | 报告把自动化和真实浏览器分栏；真实验证没做或失败就写 PENDING / FAIL，写明失败点、环境和下一步 |
| 阶段文档互相冲突，handoff 指示执行已过期 | 旧 handoff 没在后续里程碑更新；聊天摘要也保留旧的 issue / phase 状态 | 仓库存在较旧 `Phase_6_Handoff.md` 和后续 progress archive；2026-12-29 新增交接文档记录了当前盘点与基线 | 只保留一个带更新时间的“当前状态入口”；旧文档标历史 / superseded，列出替代文档。交接正文必须带 commit、工作区状态和证据日期 |
| 只修 exporter，忽略上游统一 Conversation 的问题 | Adapter、Normalizer 和所有 exporter 共用同一条数据链；上游丢内容会同时影响 PDF / Markdown / JSON | 结构化内容问题归到 Adapter / Block Parser，导出器继续只消费统一模型 | 先沿 `DOM → Adapter → Normalizer → Conversation → Exporter → Download/UI` 定位首个错误边界；在边界处修复，避免复制平台逻辑进 exporter |
| 追竞品导致需求扩张或误用素材 | 把公开体验参考误当产品规格，或把竞品品牌、视觉、文案照搬 | `AGENTS.md` 指定 PRD 为 source of truth，并明确竞品只参考公开功能与流程 | 每项功能标注 PRD 授权位置；竞品只提炼一般流程需求，不复制品牌资产、代码、文案或私有 API |
| Windows patch / 文件锁 / 转义失败后重复重试，扩大风险 | 工具错误被误判成方案失败，重复补丁造成覆盖或不确定状态 | `AGENTS.md` 已规定补丁失败最多重试同类操作一次，再读全文件并切换 PowerShell / Node 写入 | 先检查原文件和工作区，判断工具、权限、锁或代码原因；只改必要范围；修改后看 diff 并验证 |
| 高风险配置未先读全文件或未看 diff 就改 | `manifest.json`、依赖、Vite、TypeScript 配置影响构建、权限和扩展行为 | 项目约束已要求先完整阅读配置，修改后检查 diff 并运行关联验证 | 配置变更单独说明目的、影响、权限变化和回滚点；避免为局部问题重写整个配置 |
| 为“调试方便”增加远程字体、上传、遥测或过宽权限 | 忘记 ExportAI 是 local-first / privacy-first 产品，聊天内容属于敏感数据 | 产品与 AGENTS 明确禁止未授权上传、云存储、telemetry、远程 executable code 和不必要权限 | code review 时检查权限 diff、网络调用、第三方资源、日志与错误信息；默认只在本地处理和保存 |

### 当前仍未闭环，不能当成已解决

- Claude / Gemini：当前仓库的 `src/adapters` 盘点只看到 ChatGPT Adapter，但 PRD 要求三平台。未实现并完成真实页面验证前，不能宣称 v1.0 全平台完成。
- ChatGPT 极长虚拟滚动会话：当前 issue 文档列为已知限制，完整性和滚动体验需要后续工作。
- PDF 真实质量：旧 feasibility 的中文通过记录与后续真实输出乱码记录同时存在。以当前构建、当前真实样本复验为准。
- Phase 6.4：实现报告为完成，但真实 Chrome 用户链路列表有待验证。实现完成不等于最终验收。

## 4. 标准 SOP

### A. 开始前：建立可审计基线

1. 读根目录 `AGENTS.md`、PRD 相关章节、最新 phase report、当前 issue 列表和最近 handoff。
2. 检查 `git status --short --branch`、HEAD、分支和未提交文件。先确认现有更改归属，绝不直接 reset、checkout 或覆盖未知改动。
3. 对比聊天摘要、旧 handoff 和当前代码时，按时间与证据分层：当前代码 / 最新验证报告 / 旧报告 / 聊天记忆。任何有冲突的状态先标记待核实。
4. 写清本任务：PRD 授权、当前 phase、范围、明确不涉及的模块、成功标准、测试/真实环境要求、可能影响的配置与权限。
5. 若需求改变产品流程或 PRD 语义有歧义，先指出歧义并等产品方向；不通过技术便利性擅自改变用户流程。

### B. 设计：先找故障边界，再选最小改法

1. 画清数据路径：`Platform DOM → Adapter → Parser/Normalizer → Conversation → Exporter → Preview/Download/UI`。
2. 找到最早出现错误的边界。Adapter 问题留在 Adapter，通用清理留在 Normalizer，格式布局留在 exporter；不要让 exporter 检查平台 DOM。
3. 列出正常、空数据、部分数据、异常 DOM、长会话和失败路径；说明 warning 与 fallback 如何让用户看到内容缺失。
4. 引擎、字体、MV3 CSP、权限、构建工具等高风险变更先做最小 feasibility spike，再决定是否进入正式实现。
5. 给需要真实网页验证的功能预留用户链路证据计划：平台、页面类型、会话特征、初始滚动位置、操作步骤、预期结果和失败证据。

### C. 实现：小步提交可检查的代码

1. 先写/更新 focused fixture 和测试，再实现最小变更；边界数据结构使用明确 union 和窄类型，不以 `any` 隐藏问题。
2. 复用 unified Conversation 和集中类型；不在每个 exporter 重复平台处理逻辑。
3. 不静默吞错。将预期失败变成用户安全状态或结构化 warning；不得输出伪成功、空文件或伪造内容。
4. 处理页面 HTML、链接、图片 URL、文件名和会话内容时按不可信输入处理。
5. 修改配置前完整读取配置；patch 失败时只重复同类操作一次，之后切换方式并检查实际文件内容。
6. 每完成一个逻辑单元检查 diff，确认无无关重构、无意外权限、无远程内容传输、无敏感 payload 日志。

### D. 验证：把证据分成四级

每次报告明确标记以下状态，不得互相替代：

| 层级 | 要验证什么 | 证据示例 |
|---|---|---|
| 1. 局部自动化 | Parser / model / exporter 单元边界、warning、fallback | focused fixture tests |
| 2. 全仓质量 | 回归、严格类型、生产构建、diff | `npm test`、`npm run typecheck`、`npm run build`、`git diff --check`（按本次范围选择） |
| 3. 完整用户链路 | UI → message → 业务逻辑 → 数据 → 状态展示 | 成功、空数据、失败路径与下载 / 预览结果 |
| 4. 真实平台 / Chrome | 真页面注入、平台识别、实际 DOM、真实导出与文件 | 真实浏览器版本、页面条件、消息数、文件、截图/录屏/控制台记录 |

平台 Adapter 只有 fixture 和真实浏览器均通过才可以标完成。完整功能还必须走过用户链路。执行环境受阻时写清楚阻塞与证据，不得把历史结果冒充本次通过。

PDF 的实测最少包含：中文显示、搜索、复制；长文本和多页；表格分页/重复表头；Default / Dark；数学和图片 fallback；真实 Preview / Download 流程。若本任务只改局部，则说明哪些场景未覆盖。

### E. 阶段收尾：冻结范围并更新唯一状态

1. 停止扩展 scope，不顺手加未授权功能。
2. 逐条对照 phase acceptance criteria，标 PASS / FAIL / PENDING；注明“实现”“自动化”“真实浏览器”“发布验收”各自状态。
3. 记录 changed files、架构理由、命令及结果、真实环境证据、已知问题、回滚方法、下一步唯一建议。
4. 更新当前 handoff / issue 状态，淘汰过期说法，并注明本次更新替代了哪份旧记录。
5. 检查 `git status`，确认没有遗漏生成文件、敏感数据、临时 PDF、截图或无意改动。
6. 报告阶段是否通过；未通过时停在当前 phase，不进入下一阶段。

## 5. 问题记录模板

每个真实问题用独立记录，避免只有聊天里有关键事实：

```md
### ISSUE-xxx：简短标题

- 状态：OPEN / ROOT CAUSE / IMPLEMENTED / AUTOMATION PASS / REAL BROWSER PASS / DEFERRED
- 优先级：P0 / P1 / P2
- 版本 / commit：
- 环境：Chrome、OS、平台页面类型、扩展构建信息
- 前置条件：
- 复现步骤：
- 预期：
- 实际：
- 证据：日志、截图、录屏、导出文件（去除敏感信息）
- 首个错误边界：DOM / Adapter / Normalizer / Model / Exporter / Message Flow / UI
- 根因：已确认事实与仍待验证假设分开写
- 修复：改动文件、范围和理由
- 自动化验证：命令与结果
- 真实环境验证：步骤与结果；未做必须写 PENDING
- 剩余限制 / 回滚：
- 下一步责任与入口：
```

## 6. 交接模板

```md
# 项目 / 阶段交接

- 日期与时区：
- 分支 / HEAD：
- 工作区状态：
- 产品版本 / 当前 Phase：
- PRD 授权范围：
- 已完成（分实现、自动化、完整链路、真实平台、发布验收）：
- 未完成 / 已知限制：
- 本次改动文件：
- 根因与决策（含被否方案）：
- 验证命令 / 结果：
- 真实环境 / 浏览器证据：
- 未验证项：
- 风险与隐私 / 权限影响：
- 下一步建议：
- 替代的旧 handoff / 冲突状态：
```

## 7. ExportAI 建议执行顺序

下一位开发者接手时建议按此顺序，不要跳到新功能：

1. 以当前 checkout 为基线，核对 `git status`、commit 和 phase 文档；优先统一过期 handoff 状态。
2. 由产品目标决定当前是补齐 v1.0 验收还是正式启动 v1.1，并明确 Claude / Gemini 是否在本轮范围。
3. 若补 v1.0：先完成 PRD 中缺失平台的实现和每个平台真实浏览器验证；同时关掉现有真实 Chrome 用户链路验收项。
4. 若启动 v1.1：先处理 ChatGPT 长虚拟滚动会话采集稳定性，并以顶部 / 中部 / 底部一致性和不完整 warning 为验收重点。
5. 对 PDF 乱码和 `(cid:0)` 用同一份真实数据复现，保存可比 PDF，再按字体覆盖、Unicode mapping 和各 renderer 字体路径定位；不要仅凭旧 feasibility PASS 关闭问题。
6. 每完成一个阶段更新本 SOP 引用的唯一状态入口，并按第 4 节收尾，不把 PENDING 留给下个阶段口头猜测。

## 8. 参考资料

- 产品要求：[`ExportAI_产品规划方案.md`](./ExportAI_产品规划方案.md)
- 工程 / 安全 / 阶段规则：仓库根目录 `AGENTS.md`
- PDF 引擎故障：[`Phase_6_0_Root_Cause_Analysis.md`](./Phase_6_0_Root_Cause_Analysis.md)、[`Phase_6_0_Engine_Hang_Investigation.md`](./Phase_6_0_Engine_Hang_Investigation.md)、[`Phase_6_Engine_Reevaluation.md`](./Phase_6_Engine_Reevaluation.md)
- PDF 阶段进度：[`Phase_6_PDF_Implementation_Progress_Archive.md`](./Phase_6_PDF_Implementation_Progress_Archive.md)
- PDF 真实质量问题：[`Phase_6_5_PDF_Quality_Analysis.md`](./Phase_6_5_PDF_Quality_Analysis.md)
- 真实浏览器问题：[`Phase_6_4_Real_Browser_Validation_Issues.md`](./Phase_6_4_Real_Browser_Validation_Issues.md)
- ChatGPT DOM 修复：[`Structured_Content_Compatibility_Validation_Report.md`](./Structured_Content_Compatibility_Validation_Report.md)
- 交接盘点：[`Project_Handoff_2026-12-29.md`](./Project_Handoff_2026-12-29.md)

## 本次文档变更说明

本次新增 SOP 文档；没有改业务代码、配置或测试，也没有运行测试、构建或 Chrome 实测。文中历史验证结果均引用已有报告，不代表本次重跑。
