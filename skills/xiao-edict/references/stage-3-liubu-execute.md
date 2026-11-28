# 第三阶：六部分波并发 TDD、门下×刑部双审与隔离

仅在进入 `stage: liubu_execute` 时加载。任务源在 `court / council` 为 `dispatch.md`，在 `hanlin` 为 `edict.md` 末尾的内联任务单。无子代理宿主或 `hanlin` 模式自动退化为主会话按相同红线串行执行。

## 1. 尚书省波次调度与任务单独占写规则

1. **波次编排**（`court` / `council`）：解析 `dispatch.md` 各 `### Task N` 的 `Depends on`、`Files` 全集与状态：
   - 存在遗留 `- [~] Task complete` 时，优先核查工作树半成品修改并续办。
   - **就绪与并发条件**：前置 `Depends on` 均达 `[x]`；同波就绪任务的 `Files` **两两互不相交**、并发数 **≤ 3**，且 `Verification` 互不争抢端口/锁/数据库；文件重叠任务顺延下一波（确需并行时按第 4 节启用 Worktree 隔离）。
2. **主流程独占更新进度（防并发竞态）**：
   - 派发前由**主流程**统一将该波任务置为 `- [~] Task complete`。
   - **执行与复审子代理严禁修改 `edict.md`、`dispatch.md` 或 `docs/canon/`**，严禁运行 `git commit / stash / reset` 或触碰 `initial_dirty_paths`。
   - 该波实现与只读双审全部通过后，由**主流程**统一置为 `- [x] Task complete` 并写入单行 `Evidence:`。

## 2. 六部执行闭环（挂印红线 + 严格 TDD）

向执行子代理下发 Task 原文、`Ministry Rules`、关联 `Decree & Scenario`、前置改动摘要与项目规则：

1. **红灯（Red）**：按 `WHEN/THEN` 编写或更新测试，运行 `Verification` 确认因新能力缺失而预期失败（纯配置/基建任务做变更前基线检查）。
2. **绿灯（Green）**：遵循 `Ministry Rules` 编写最小正交实现，**严禁越出 `Files` 清单顺手重构无关文件或扩充未批功能**。
3. **重构复核（Refactor）**：消除局部重复，重跑 `Verification` 及必要类型/静态检查至退出码为 `0`。
4. **纯英文标识符**：类、函数、变量、文件名与测试名**一律使用纯正英文**（沿用项目风格；无先例时用 `unit_scenario_expected`），中文语义仅写入注释或断言提示。
5. **返回摘要**：返回实际改动文件、红/绿命令与退出码摘要及边界发现。

## 3. 门下省 × 刑部：只读新鲜眼双审

每个 Task 回奏后，派发**未参与该任务编码的只读复审子代理**（`hanlin` 或无子代理宿主在主会话切换冷眼视角核查，于 `Evidence` 注明 `内联自审`）：

- **取证范围（严防漏审未跟踪新文件）**：Task 契约、`Ministry Rules` 与关联 `WHEN/THEN` 原文；已跟踪文件 `git diff -- <Modify 与已跟踪 Test...>`；**新建未跟踪文件全文**（裸 `git diff` 对未跟踪文件为空，必须直接读 `Create` 及新建 `Test` 全文，或跑 `git diff --no-index -- /dev/null <file>`）。
- **两道独立准驳线**：
  1. **门下审契约**：`WHEN/THEN` 是否全部兑现且有真实断言覆盖（非假阳性空测）？是否严守声明的 `Files` 边界？
  2. **刑部审法度**：是否遵守本任务 `Ministry Rules`？英文命名、异常处理、空值/并发边界与安全约束是否稳妥？
- **打回与熔断**：未通过时附文件行号发回修复并重测复审，单任务最多往返 **2 轮**。2 轮仍未过则保留 `[~]`，置 `edict.md` 为 `status: blocked` 停波呈报。遇疑难报错按需加载 `references/recovery-and-inquest.md`。

## 4. 工部按需 Worktree 隔离（仅重叠任务确需并行时）

仅当重叠任务确需并行且 `base_commit` 非 `UNBORN` / `UNKNOWN` 时启用：
1. 建临时树 `git worktree add "$(mktemp -d)/edict-task-<N>" -b xiao-edict/<edict-name>/task-<N>`，同步主树前序波次未提交改动与新文件（排除 `initial_dirty_paths`）并记录基线。
2. 测试通过后仅执行 `git -C <wt> add -- <Task Files...>`（严禁 `git add -A`），导出相对基线的补丁回主树 `git apply --3way`（不 commit），在主树完成双审与复测。
3. 立即 `git worktree remove --force <wt>` 并删临时分支；若合并冲突则清理后退回主树串行重做。

## 5. 移交尚书省终验

全部任务达 `- [x] Task complete` 且无遗留 `[~]` 后，直接更新 `edict.md` 的 `stage: shangshu_verify`，加载 `references/stage-4-shangshu-archive.md`。
