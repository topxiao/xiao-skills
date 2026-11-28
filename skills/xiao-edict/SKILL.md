---
name: xiao-edict
description: "基于三省六部制分权制衡的自包含编排与封驳审查工作流，支持朝议/政事堂/翰林/门下独审四模式、中书五花判事、门下新鲜眼盲审、尚书六部挂印 TDD 与跨端异构联审。调用 /xiao-edict 或要求三省六部、门下封驳、翰林直办及断点恢复时激活。"
license: MIT
compatibility: Works across Claude Code, OpenAI Codex, and Google Antigravity (AGY); requires Markdown file access, with graceful degradation when Git or subagents are unavailable
metadata:
  author: "Xiao"
  version: "1.0.0"
  generatedBy: "xiao-edict"
---

# XiaoEdict（三省六部制分权编排工作流）

零外部依赖的纯 Markdown 分权开发与封驳审查工作流，不依赖外部网关、脚本或隐藏 JSON。**制度入骨、行文务实**：仅借“三省（中书·门下·尚书）+ 六部 + 翰林”界定权责隔离与门禁契约，**严禁输出“吾皇万岁、微臣惶恐”等古装戏腔寒暄**；所有代码标识符与文件名一律使用纯正英文。

## 全局制度铁律

- **起草者不得自审过堂**：`court` / `council` 模式下，中书省方案呈请用户御批前，必须经**门下省独立只读上下文（Fresh-context）盲审封驳**，严禁同一上下文“自拟自夸”。
- **执行者不得自证结案**：六部子代理严禁修改 `edict.md`、`dispatch.md` 或 `docs/canon/`；每个任务须经未参与编码的**门下×刑部只读双审**，最终须经主流程**尚书省本轮新鲜命令终验**方可归档。
- **真相源正交唯一**：`docs/canon/<domain>.md`（弘文馆）存长期现行典章；`edict.md` 存旨意、五花判事、验收条陈、门下封驳录与状态机（`hanlin` 内联唯一任务）；`dispatch.md` 存多任务派部单与进度。
- **现场与实证红线**：写操作前必读作用域内 `CLAUDE.md`、`AGENTS.md`、`GEMINI.md`；既有脏文件（`initial_dirty_paths`）绝不覆盖、`stash`、`reset` 或擅自提交；归档前禁止 `git commit`；严禁推测代实测或落盘密钥。

## 朝制弹性模式（防“小事会审”空耗 Token）

| 模式 | 适用边界 | 流转路径与制度差异 |
|---|---|---|
| **`court`（朝议制）** | 跨模块、新架构、公共契约演进或高危/未知风险 | `1.中书拟旨+门下封驳 [御批] → 2.尚书派部 [御批] → 3.六部分波TDD+双审 → 4.尚书终验+归档 [御批]` |
| **`council`（政事堂）** | 2–3 个同模块中低风险任务，边界清晰 | `1.拟旨+派部同堂+门下封驳 [一次御批] ──→ 3.六部分波TDD+双审 → 4.尚书终验+归档 [御批]` |
| **`hanlin`（翰林直办）** | 1 个独立低风险微调/修 Bug | `1.单文件精简条陈+内联任务 [确认] ─────→ 3.内联TDD+冷眼自审 → 4.尚书终验+归档 [御批]`（免建 `dispatch.md`） |
| **`fengbo`（门下独审）** | `/xiao-edict 封驳 [目标]` 审现有 PR/Diff/方案 | 仅运行门下六维封驳尺 + 刑部安全勘验，出具《门下封驳勘验疏》（支持跨工具异构联审），不改业务代码 |

涉及数据库迁移、认证鉴权/安全、公开 API 破坏性变更、资金账务、CI/CD 或生产设施时强制走 **`court`**。途中风险或任务超限时仅允许按 `hanlin → council → court` 单向升格并补齐门禁。

## 跨宿主子代理映射（Claude Code / Codex / AGY）

- **Claude Code**：只读盲审与复审派 `Agent` / `Task` 只读子代理（不传起草辩护过程）；执行期同波最多 3 个并行子代理。
- **Antigravity (AGY)**：盲审与复审派 `invoke_subagent`（优先 `research` 只读代理）；执行期派 `self` 子代理（无文件交集或 `share` 隔离）。
- **Codex / 无子代理宿主**：优先用原生子代理；不可用时切换冷眼核查清单并按波串行执行，或配合跨终端 `/xiao-edict 封驳` 异构联审。

## 前置路由与按需加载

1. 读项目规则并调查相关源码；纯问答无需改文件时直接作答结束，不建案卷。
2. `/xiao-edict 封驳 [目标]` 直接加载第一阶执行只读勘验；`/xiao-edict 继续 [edict-name]` 加载恢复手册。
3. 记录 Git `HEAD`（`UNBORN` / `UNKNOWN`）与 `initial_dirty_paths`；默认案卷根为 `docs/`（`docs/canon/`、`docs/edicts/<edict-name>/`、`docs/edicts/archive/`），拟定英文 kebab-case `edict-name`（重名先询问）。
4. **渐进式按需加载**（每次仅读当前阶段手册；唯独 `council` 首阶同堂拟单时联读第一、二阶，`hanlin` 未升格时免读第二阶）：

| 阶段与场景 | 按需读取 |
|---|---|
| 第一阶：中书拟旨、门下六维盲审封驳、御批、`hanlin` 内联立卷或 `封驳` 独审 | `references/stage-1-zhongshu-menxia.md` |
| 第二阶：`court` / `council` 尚书省六部挂印红线与零占位符 `dispatch.md` 编制 | `references/stage-2-shangshu-dispatch.md` |
| 第三阶：六部分波并发 TDD、门下×刑部只读双审与按需 Worktree 隔离 | `references/stage-3-liubu-execute.md` |
| 第四阶：尚书省本轮新鲜终验门、弘文馆典章合入与秘书省归档提交 | `references/stage-4-shangshu-archive.md` |
| 刑部六步缉凶调试、`/xiao-edict 继续` 断点恢复、异构联审与漂移处置 | `references/recovery-and-inquest.md` |
