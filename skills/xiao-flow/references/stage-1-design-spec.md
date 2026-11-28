# Stage 1: 需求澄清、方案权衡与增量规范

仅在新建 change 或已批准的设计/规范发生变更时加载。

## 1. 调查与边界澄清

1. **代码与既有规范调查**：搜索并阅读相关源码、测试、配置，同时检查长期主规范库（默认 `docs/specs/<capability>.md`，沿用 `openspec/` 时为 `openspec/specs/<capability>/spec.md`）中是否已有受影响模块的现行规范。
2. **早退判断**：若确认为纯咨询问答、无需任何代码或文档变更，直接答复并结束，不创建变更目录。
3. **聚焦澄清**：用两三句话复述目标、边界和成功标准；对影响行为、接口、数据结构或异常边界的歧义，每次最多提 1–3 个聚焦问题（优先给选项并标推荐项），不靠臆测硬写。
4. **多方案权衡**：
   - `Standard`（或涉及跨模块、公共契约、状态模型取舍）：提出 2–3 套可行方案，简明对比复杂度、兼容性与风险并给出明确推荐。
   - `Fast` / `Mini`：边界清晰时直接采用最小可行方案，不为凑数编造备选方案。

## 2. 工件目录

默认目录结构（沿用 `openspec/` 时对应为 `openspec/changes/<change-name>/`，capability 规范置于 `specs/<capability>/spec.md`）：

```text
docs/changes/<change-name>/
├── design.md                 # 动机、范围、方案决策与恢复状态（必选）
├── specs/<capability>.md     # ADDED / MODIFIED / REMOVED 增量规范（有契约演进时必选；Mini 纯内部微调可省略）
└── plan.md                   # Stage 2 生成的唯一 TDD 执行计划
```

## 3. `design.md` 模板

```markdown
---
mode: standard # standard | fast | mini
stage: design # design | plan | execute | verify | completed
status: active # active | blocked | cancelled | completed
approved_at: null
base_commit: <commit-sha | UNBORN | UNKNOWN>
initial_dirty_paths: []
---

# <Change Title>

## Problem
## Goals
## Scope
## Non-goals
## Constraints
## Design and Trade-offs
## Decisions and Open Questions
```

章节要点：
- `Problem`：当前痛点与变更动机，一两句话说清。
- `Goals` / `Non-goals`：完成后可观察的结果，以及明确不做的内容以防范围蔓延。
- `Scope` / `Constraints`：涉及的 capability 与目录边界；技术、兼容性、性能或安全硬约束。
- `Design and Trade-offs`：选定方案的核心机制与接口/数据变化；做过多方案对比时简要记录未选方案及原因。
- `Decisions and Open Questions`：已拍板决策；获批前不得留有阻塞实现的未决问题。

## 4. 增量规范 `specs/<capability>.md` 模板

按能力模块（kebab-case，如 `user-auth`、`order-export`）编写相对于长期主规范库的增量变化，只使用以下三类二级标题（没有的类别省略）：

```markdown
# Delta Spec: <capability>

## ADDED Requirements

### Requirement: R4 <需求简述>
<一句话陈述系统必须满足的规范行为>

#### Scenario: S4.1 <正常路径或边界场景名>
- **WHEN** <前置条件与触发操作>
- **THEN** <可观察、可断言的预期结果>
- **AND** <补充预期结果，可选>

## MODIFIED Requirements

### Requirement: R2 <与主规范一致的需求名称>
<更新后的完整需求陈述>

#### Scenario: S2.1 <更新或新增后的完整验证场景>
- **WHEN** <前置条件与触发操作>
- **THEN** <预期结果>

## REMOVED Requirements

### Requirement: R3 <被移除的需求名称>
- **Reason**: <移除原因与替代路径>
```

编号与内联规则：
- **延续编号防冲突**：若长期主规范已存在，`ADDED` 需求从主规范现有最大 `R<N>` 之后递增续编（例如已有 `R1–R3`，新增从 `R4` 起编），`MODIFIED` 与 `REMOVED` 直接引用主规范既有 `R<N>`；主规范尚不存在时从 `R1` 起编。
- 每条 `ADDED` / `MODIFIED` Requirement 至少包含一个带 `WHEN` / `THEN` 的 `Scenario`（`S<N>.<M>`）。
- `Mini` 模式若未改变模块稳定契约，可不建 `specs/` 子目录，直接在 `design.md` 末尾加 `## Acceptance Scenarios` 按相同 `R1 / S1.1 (WHEN/THEN)` 格式写出唯一验收契约（归档时见无 `specs/` 目录即自动跳过主规范同步）。

## 5. 审批门与流转

自检无 `TODO/TBD`、范围与非目标清晰、所有需求均含可测试 `WHEN/THEN` 场景后，向用户汇报变更路径、模式、核心决策及 Scenario 清单，等待明确批准：

- 用户要求调整时，原地同步更新 `design.md` 与 `specs/`，不另存副本。
- 用户批准后，更新 `design.md` 的 `approved_at`：
  - `Standard`：更新 `stage: plan`，读取 `references/stage-2-plan.md` 编写 `plan.md` 并汇报等待计划审批。
  - `Fast` / `Mini`：更新 `stage: plan`，读取 `references/stage-2-plan.md` 生成 `plan.md` 后直接推进至 Stage 3（除非任务超限触发升级）。
