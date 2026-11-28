---
name: xiao-flow
description: "自包含的分阶段规格驱动开发与子代理并发编排工作流，内置长期增量规范（Living Specs）、多方案设计权衡、零占位符 TDD 计划、分波并发实现、只读新鲜眼双审与新鲜验证归档。用户显式调用 /xiao-flow，或要求按 Xiao 流程完成需求澄清、规范设计、计划拆分、并发 TDD、验证、恢复或归档时激活。"
license: MIT
compatibility: Requires Markdown file access; Git and host subagent tools are recommended (gracefully degrades when unavailable)
metadata:
  author: "Xiao"
  version: "5.0.0"
  generatedBy: "xiao-flow"
---

# XiaoFlow

零外部依赖的纯 Markdown 规格驱动开发与并发编排工作流，不依赖外部 CLI、其他 Skill、脚本或 JSON 状态文件。

## 全局不变量

- 写操作前先读取当前目录及目标作用域内的 `CLAUDE.md`、`AGENTS.md` 和项目规则。
- 未经用户批准不得跳过应有的审批门；归档提交前禁止执行 `git commit`。
- 真相源正交唯一：`design.md` 存动机、范围、设计决策与阶段状态；`specs/` 存增量需求与 `WHEN/THEN` 场景；`plan.md` 存唯一任务定义、依赖与执行进度。
- 启动前既有修改（`initial_dirty_paths`）属于用户，不覆盖、不 stash、不 reset、不清理、不擅自纳入提交。
- 子代理严禁修改 `design.md`、`specs/` 或 `plan.md`；`plan.md` 进度仅由主流程统一更新，杜绝并发写冲突。
- 测试、评审与验证只接受本轮新鲜命令输出，不用旧日志、推测或 checkbox 代替证据；不写入密钥、Token 或客户数据。

## 模式与 4 阶段路径

```text
Standard：1. 设计与增量规范 [确认] → 2. 实施计划 [确认] → 3. 分波 TDD 与双审 → 4. 新鲜验证与归档 [确认]
Fast：    1. 设计与增量规范 [确认] → 2. 自动计划 ───────→ 3. 分波 TDD 与双审 → 4. 新鲜验证与归档 [确认]
Mini：    1. 精简设计与场景 [确认] → 2. 单任务计划 ─────→ 3. 内联 TDD 与双审 → 4. 新鲜验证与归档 [确认]
```

| 模式 | 适用边界 | 核心差异 |
|---|---|---|
| **Standard** | 跨模块、新功能、架构调整或风险不明 | 多方案权衡 + 独立 `specs/` + 分波并发；设计门、计划门、归档门三道把关 |
| **Fast** | 2–3 个同模块低风险任务 | 保留独立 `specs/` 与分波双审；设计获批后自动生成计划并连跑至验证报告 |
| **Mini** | 1 个低风险、可独立验证的任务 | 单方案设计（无契约变更时场景内联、免建 `specs/`），主会话串行完成单任务 TDD |

涉及数据库迁移、认证授权/安全、公开 API、CI/CD、基础设施、生产发布，或无法明确变更文件与验证方式时，强制用 `Standard`。途中任务增多或风险上升时，只允许按 `mini → fast → standard` 单向升级并补齐审批门。

## 前置路由

1. 读取项目规则并调查相关源码、测试与配置；若澄清后无需改代码或文档（纯问答），直接给结论结束，不建目录。
2. 记录当前 Git `HEAD`（`UNBORN` / `UNKNOWN`）与启动前脏文件 `initial_dirty_paths`。
3. 探测规范根：仓库已有 `openspec/` 时自动沿用 `openspec/`；否则默认用 `docs/`（主规范库 `docs/specs/`，变更目录 `docs/changes/<change-name>/`）。
4. 提议 kebab-case `change-name`（重名冲突先询问，绝不覆盖）：新建变更加载 Stage 1；`/xiao-flow 继续 [change-name]` 加载恢复规则。

## 按需加载

每次只读取当前阶段对应的 1 份文件，切换阶段后再读下一份：

| 场景 | 按需读取 |
|---|---|
| Stage 1：澄清权衡、`design.md` 与增量规范编写 | `references/stage-1-design-spec.md` |
| Stage 2：`plan.md` 实施计划或 `Mini` 单任务生成 | `references/stage-2-plan.md` |
| Stage 3：分波并发 TDD、只读新鲜眼双审、Worktree 隔离 | `references/stage-3-execute.md` |
| Stage 4：新鲜证据验证门、合入长期 `specs/`、归档与提交 | `references/stage-4-verify-archive.md` |
| 测试失败调试阻塞、漂移冲突或 `/xiao-flow 继续` 恢复 | `references/debugging-and-recovery.md` |

## 会话节奏示例

```text
用户：/xiao-flow 为订单导出增加异步任务与权限校验
助手：调查代码并澄清边界 → 对比 2 套方案并推荐 → 写入 design.md 与 specs/order-export.md，批准设计？
用户：批准
助手：写入 4 个零占位符 TDD 任务至 plan.md（含依赖、精确文件与关联 Scenario），批准计划？（Fast/Mini 免此停顿）
用户：批准
助手：分波并发实现 + 新鲜眼只读双审 → 全量新鲜验证报告 → 选 1.归档+commit 还是 2.只归档？
```
