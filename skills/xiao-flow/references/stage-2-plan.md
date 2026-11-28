# Stage 2: 零占位符实施计划

仅在 Stage 1 设计与增量规范已获批后加载。`plan.md` 是 `Standard / Fast / Mini` 统一的唯一任务定义、依赖编排与进度文件。

## 1. 计划前代码核实

编写 `plan.md` 前，完整重读已批准的 `design.md` 与 `specs/` 下所有增量规范，并用代码搜索核实真实的源码、测试文件、类型定义与调用方。未经实际读取确认前，不得臆造文件路径、函数签名或验证命令。

## 2. `plan.md` 统一格式

文件固定保存在 `<change-dir>/plan.md`：

```markdown
# <Change Title> Plan

### Task 1: <简明任务名>

**Depends on:** none
**Files:**
- Create: `<exact path>`
- Modify: `<exact path>`
- Test: `<exact path>`
**Scenarios:** `<capability>: S1.1, S1.2`
**Verification:** `<exact targeted test or check command>`

- [ ] Task complete
Evidence: pending
```

格式硬性约束：
- **标题稳定**：任务标题固定为 `### Task N: <title>`（`N` 从 1 递增整数），执行期间绝不在标题上加 `[x]`。
- **单一状态行**：`- [ ] Task complete` 是该任务的唯一状态标识——待执行为 `- [ ] Task complete`，波次执行中为 `- [~] Task complete`，定向测试与两轮审查全部通过后改为 `- [x] Task complete`，并在 `Evidence:` 用单行记录验证命令、结果摘要与审查结论。
- **路径显式分类**：`Files` 按 `Create` / `Modify` / `Test` 列出精确文件路径（不存在的类别省略），供 Stage 3 判断文件交集与新建未跟踪文件审查范围。
- **全量覆盖场景**：Stage 1 中所有 `ADDED / MODIFIED` Scenario（`S<N>.<M>`）必须至少被一个 Task 绑定；`REMOVED` 需求须有对应清理与回归任务。

## 3. 拆分原则与模式复核

- **内聚零占位符**：一个 Task 只负责一个可独立验证的行为或一组紧密耦合改动；严禁“完成开发”、“补充测试”等笼统大包，严禁 `TODO`、`TBD`、“视情况调整”等占位符。
- **并行友好**：无逻辑先后依赖的任务尽量减少文件交集，并在 `Depends on` 写明 `none` 或前置 `Task N`，便于 Stage 3 分波并发。
- **非代码任务兜底**：纯配置、文档等无法写单测的任务允许存在，但必须在 `Verification` 写明可观察检查命令或步骤，并在 `Evidence` 说明无单测原因。
- **模式升级复核**：
  - `Mini` 若需拆出超过 1 个 Task，按任务数与风险升级为 `Fast`（2–3 个同模块低风险任务）或 `Standard`（补走计划审批门），同步更新 `design.md` 的 `mode`。
  - `Fast` 若任务超过 3 个、跨模块或触及高风险边界，升级为 `Standard`，同步更新 `design.md` 的 `mode` 并停下等待计划审批。

## 4. 计划审批门与流转

自检所有 Scenario 均已绑定、无循环依赖、无占位符、验证命令可执行：

- **`Standard`**：向用户汇报 `plan.md` 路径、Task 总数、分波并发预览、变更文件与验证命令，等待明确批准；获批后更新 `design.md` 的 `approved_at` 与 `stage: execute`，读取 `references/stage-3-execute.md`。
- **`Fast` / `Mini`（未触发升级时）**：无需再次停顿，直接将 `design.md` 的 `stage` 更新为 `execute`，读取 `references/stage-3-execute.md` 开始执行。

计划生效后，任何对 Task 范围、依赖、文件路径或 Scenario 映射的修改均视为计划漂移，必须暂停并请用户确认。
