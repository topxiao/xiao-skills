# 刑部六步缉凶、断点恢复、异构联审与漂移处置

仅在测试/构建阻塞、执行 `/xiao-edict 继续 [edict-name]` 恢复，或跨工具异构联审与漂移冲突时加载。

## 1. 刑部六步缉凶（Systematic Debugging）

遇测试失败、构建报错或异常回归时，**严禁盲猜连续试错超过 2 次**，必须按六步建立证据链：

1. **复现现场**：记录最小复现命令、输入、实际报错栈与预期输出。
2. **列疑建假**：阅读报错点紧邻上下游代码与近期 diff，列出 2–3 个可证伪假设，优先排查离现场最近的数据边界与状态流。
3. **单变量对质**：每次仅改一个变量或加一处精确观测以证实/淘汰假设，严禁多处猜测混改。
4. **锁定真凶**：用代码事实说明故障成因及排除相邻表象的依据。
5. **先补红灯再修复**：若原测试未覆盖该故障，先补失败回归测试，再实施最小根因修复。
6. **全量复核**：重跑原失败用例、当前 Task `Verification` 及关联模块测试。

**刑律红线**：严禁删断言、放宽预期、加 `skip / xfail / only`、空 `catch` 吞异常或篡改已批 `edict.md` 条陈伪造绿灯。确属外部环境缺失或需求自相矛盾时，置 `status: blocked` 交用户裁决。

## 2. 跨会话断点恢复（`/xiao-edict 继续 [edict-name]`）

1. **寻档定位**：指定 `edict-name` 时查 `docs/edicts/<edict-name>/edict.md`；未指定时扫描 `docs/edicts/`（排除 `archive/` 与隐藏目录）：仅 **1 个**未结案卷（`active` / `blocked`）时直接选中；**多个**时列出名称、`mode`、`stage`、`status` 请用户选择，**绝不按时间猜测**；仅 `archive/` 下有同名归档时报告已结案。
2. **证据优先定阶**（frontmatter 与实际文件及 `git status --short` / `git diff --stat` 交叉核验，绝不自动 `stash / reset` 半成品）：
   - `status: cancelled` → 告知已废止，仅在用户明令重启时改回 `active` 并重过当前门禁。
   - `status: blocked` → 展示具体阻塞记录（2 轮封驳分歧、双审熔断或终验失败），待用户定夺。
   - `edict.md` 缺章节、缺 `WHEN/THEN`，或 `court / council` 下 `fengbo_verdict` 既非 `approved` 也非 `overridden` → 加载 `stage-1-zhongshu-menxia.md` 回 **第一阶**。
   - `approved_at` 为空 → 展示案卷摘要请用户补行批准。
   - `court / council` 已批准但缺有效 `dispatch.md`（或含占位符、漏绑 Scenario） → 加载 `stage-2-shangshu-dispatch.md` 回 **第二阶**。
   - 任务源（`dispatch.md` 或 `hanlin` 内联任务）存在 `[~]` 或 `[ ]` → 加载 `stage-3-liubu-execute.md` 回 **第三阶**：保留工作树半成品优先续做 `[~]`，重测并过只读双审后标 `[x]`；前序已 `[x]` 且代码无冲突的任务不重做。
   - 全部任务均已 `[x]` → 加载 `stage-4-shangshu-archive.md` 进入 **第四阶** 执行本轮新鲜终验。

## 3. 异构朝堂联审（Claude Code × Codex × AGY 交叉封驳）

- **挂起待审或二次覆审**：主工具拟旨时用户说“待外部封驳”则停在 `stage: menxia_review (pending)` 落盘；即便本地已审过，也可随时在另一工具（如 Codex）对同一路径运行 `/xiao-edict 封驳 docs/edicts/<edict-name>/edict.md` 追加异构《门下封驳录》并覆写 `fengbo_verdict`（`approved` 或 `vetoed`）。
- **接力续办**：回主工具执行 `/xiao-edict 继续 <edict-name>`，`vetoed` 则吸收异构意见修订，`approved` 则直接呈请御批或进入执行。

## 4. 漂移与环境降级处置

| 异常情形 | 处置规则 |
|---|---|
| 执行期 `edict.md` 目标、疆界或 `Scenario` 被修改 | **敕令漂移**：立即暂停，评估影响；涉及契约变更须重过门下核验与用户确认并同步更新任务单 |
| 任务源的 Task 范围、`Files` 边界或依赖被改动 | **符契漂移**：暂停并回第二阶（`hanlin` 回第一阶）复核确认；仅更新 `Task complete` 与 `Evidence` 属正常进度 |
| 第四阶终验后、归档或 commit 前代码/案卷再次变动 | **终验失效**：重跑第四阶本轮全量新鲜验证，严禁沿用旧结论直接归档 |
| 工作树出现既不在 `initial_dirty_paths` 也不在任务单的外部修改 | 报告涉及文件；无交集时隔离继续并在提交时排除，同一文件冲突时暂停交用户处理 |
| 当前目录非 Git 仓库或 Git 不可用 | 置 `base_commit: UNKNOWN`，关闭 Worktree 隔离，终验疏注明范围核对仅基于任务单文件清单 |
