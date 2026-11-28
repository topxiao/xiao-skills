# 系统化调试、跨会话恢复与漂移处理

仅在测试失败/异常阻塞、发现工件与代码冲突，或执行 `/xiao-flow 继续 [change-name]` 恢复流程时按需加载。

## 1. 系统化调试（Systematic Debugging）

遇到测试失败、构建报错或异常行为时，严禁盲目猜改代码连续重试超过 2 次，必须按以下 6 步建立证据链：

1. **稳定复现**：记录最小输入、复现命令、实际输出与预期输出。
2. **建立假设**：阅读完整报错栈与紧邻上下游代码，列出 2–3 个最可能的根因假设，优先排查离现场最近的数据流与边界条件。
3. **单变量区分实验**：每次只改一个变量（或加精确观测断言）验证或淘汰假设，不把多个猜测混在一起改。
4. **锁定根因**：说明问题为何发生、为何排除相邻表象。
5. **先补回归测试再修复**：先补写覆盖该故障的失败测试（若原测试未覆盖），再实施最小根因修复。
6. **回归复验**：重跑原失败测试、当前 Task 验证命令及关联模块测试。

**调试红线**：严禁删断言、放宽预期、加 `skip / only`、吞异常或篡改已批准场景来伪造绿灯。确属外部环境缺失或需求自相矛盾时，标为 `status: blocked` 交用户裁决。

## 2. 跨会话恢复（`/xiao-flow 继续 [change-name]`）

### 第一步：定位目标变更

1. 用户指定了 `change-name` 时，直接在变更根（`openspec/changes/` 或默认 `docs/changes/`）下查找。
2. 未指定名称时，扫描变更根下（排除 `archive/` 与隐藏目录）所有子目录的 `design.md`：
   - 仅 **1 个**未完成变更（`status` 为 `active` 或 `blocked`）时直接选中；
   - **多个**候选时列出各自名称、`mode`、`stage` 与 `status` 请用户选择，**绝不按时间或字母顺序猜测**；
   - 活跃目录不存在但 `archive/` 下已有同名归档时，报告已归档完成（若用户明确要求补做 scoped commit，核对范围后仅协助精确提交）。

### 第二步：证据优先判定恢复点

`design.md` frontmatter 只是线索，**必须与实际文件内容和 Git 工作树证据交叉核验**，从最早缺少退出证据的阶段恢复：

1. 读取 `design.md`、`specs/`（若有）和 `plan.md`（若有）；Git 可用时运行 `git status --short` 与 `git diff --stat` 对照 `base_commit` 与 `initial_dirty_paths`，绝不自动 `stash / reset` 或清理半成品代码。
2. 按序判定真实阶段：
   - `status: cancelled` → 说明已取消，仅在用户明确要求重启时改回 `active` 并重过当前门禁。
   - `status: blocked` → 展示阻塞时的具体失败或冲突记录，等用户决定修复、缩范围或取消。
   - `design.md` 章节缺失、`approved_at` 为空或缺少 `WHEN/THEN` 场景 → 加载 `stage-1-design-spec.md` 回 **Stage 1（`design`）**。
   - 设计已批准但无有效 `plan.md`（或含占位符、存在未绑定 Scenario） → 加载 `stage-2-plan.md` 回 **Stage 2（`plan`）**。
   - `plan.md` 存在 `- [~] Task complete` 或 `- [ ] Task complete` → 加载 `stage-3-execute.md` 回 **Stage 3（`execute`）**：保留工作树半成品，优先续做 `[~]` 任务，重跑定向测试与只读双审后才标 `[x]`；已 `[x]` 且代码无冲突的前序任务不重做。
   - `plan.md` 全部任务均为 `- [x] Task complete` → 加载 `stage-4-verify-archive.md` 进入 **Stage 4（`verify`）** 执行本轮新鲜验证门。

## 3. 漂移与外部并发修改处理

| 异常情况 | 处理规则 |
|---|---|
| 实现期间 `design.md` 目标/范围/方案或 `specs/` 场景被修改 | **规范漂移**：立即暂停，展示具体差异，评估对 `plan.md` 与已写代码的影响，重获确认后再继续 |
| `plan.md` 的 Task 范围、依赖、文件路径或 Scenario 映射被改动 | **计划漂移**：暂停并回 Stage 2 复核确认（仅更新 `Task complete` 状态与 `Evidence` 属正常进度，不算漂移） |
| Stage 4 验证通过后、归档或 commit 前发现代码/规范再次变化 | **验证失效**：重跑 Stage 4 新鲜验证门，不得沿用变动前结论直接归档 |
| 工作树出现既不在 `initial_dirty_paths` 也不在 `plan.md` 的外部修改 | 报告涉及文件；正交无重叠时可隔离继续并在提交时排除，修改同一文件时暂停交用户处理 |
| Git 在当前环境不可用 | 记 `base_commit: UNKNOWN`，关闭 Worktree 隔离，并在验证报告中注明范围核查仅基于 `plan.md` 清单 |
