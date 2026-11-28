# Stage 3: 分波并发 TDD、只读双审与按需隔离

仅在进入 `stage: execute` 时加载。宿主不支持子代理或处于 `Mini` 模式时，自动退化为主会话串行执行相同的单任务 TDD 与双审闭环。

## 1. 波次调度与状态独占规则

1. **构建依赖与文件图**（`Standard / Fast`）：解析 `plan.md` 全部 `### Task N` 的 `Depends on`、`Files`（合并 `Create / Modify / Test`）及状态：
   - 存在 `- [~] Task complete`（上次中断遗留）时，优先检查工作树半成品修改并续做。
   - **就绪条件**：前置 `Depends on` 的所有 Task 均已达到 `- [x] Task complete`。
   - **分波规则**：同一波次内各就绪 Task 的 `Files` 集合两两不相交，同波并发数 ≤ **3 个**，且各自的定向验证命令互不抢占端口/数据库/全局状态；文件有交集的就绪任务顺延下一波，或按第 4 节启用 Worktree 隔离。
2. **主流程独占写 `plan.md`（防并发竞态铁律）**：
   - 派发某波前，由**主流程**统一将该波 Task 改为 `- [~] Task complete`。
   - **实现子代理与评审子代理严禁修改 `design.md`、`specs/` 或 `plan.md`**，严禁运行 `git commit / stash / reset` 或触碰 `initial_dirty_paths`。
   - 同波子代理并发派发，待该波全部实现与只读评审通过后，由**主流程**统一改为 `- [x] Task complete` 并填入单行 `Evidence:`，再调度下一波。

## 2. 单个 Task 的实现闭环（TDD + 命名规范）

向实现子代理提供完整上下文（Task 原文、前置依赖改动摘要、关联 Scenario、项目规则），严格按 TDD 执行：

1. **红灯（Red）**：按关联 Scenario 编写或更新测试，运行确认其因目标行为缺失而失败（纯配置/文档无单测任务按 `Verification` 做基线检查）。
2. **绿灯（Green）**：编写使测试通过的最小代码实现，不顺手重构无关文件，不扩充未批准功能。
3. **重构与定向验证（Refactor & Verify）**：消除局部重复，重跑本 Task 的 `Verification` 命令及必要静态检查，确保本轮全绿。
4. **标识符与测试命名规范**：
   - 类、函数、方法、变量、文件名一律使用见名知意的英文标识符，遵循项目既有风格，**严禁出现中文或中英混拼标识符**。
   - 中文场景映射为英文测试名（沿用项目既有风格；无先例时用 `method_scenario_expected`），中文语义写入注释或断言消息。
5. **返回摘要**：返回实际改动文件清单、执行的测试命令与退出码摘要、以及边界发现。

## 3. 独立只读新鲜眼双审

每个 Task 实现完成后，派发**未参与该任务编码的只读评审子代理**（主会话串行回退时切换审视视角逐项核查，并在 `Evidence` 注明“会话内自审”）：

- **审查输入（防止新建文件漏审）**：
  - Task 定义与关联的 `WHEN/THEN` Scenario 原文；
  - 已跟踪文件的差异：`git diff -- <Modify 与已跟踪 Test 文件...>`；
  - **新建未跟踪文件（`Create` 及新建 `Test` 文件）的完整内容**（归档提交前不执行 `git add`，裸 `git diff` 对未跟踪新文件输出为空，必须直接读取新文件全文或运行 `git diff --no-index -- /dev/null <file>`）。
- **两项独立结论**：
  1. **需求符合性**：关联 Scenario 的前置、操作与预期结果是否全部实现并有真实测试断言证明？有无越界改动？
  2. **代码质量与回归**：是否仅改动声明的 `Files`？英文命名、异常边界、类型与安全约束是否稳妥？
- **打回与熔断**：未通过时将具体问题发回实现子代理修复，重跑定向验证后复审，最多循环 **2 轮**。2 轮仍未解决则保留 `- [~] Task complete`，将 `design.md` 标为 `status: blocked`，停止后续波次并向用户报告。测试卡壳时按需读取 `references/debugging-and-recovery.md`。

## 4. 按需 Worktree 隔离（仅重叠任务确需并行时）

仅当文件重叠的任务确需并行或用户要求隔离，且 `base_commit` 非 `UNBORN` / `UNKNOWN` 时启用：

1. 创建临时树：`git worktree add "$(mktemp -d)/task-<N>" -b xiao-flow/<change-name>/task-<N>`。
2. **同步未提交前置基线**：将主树中本 change 前序波次已产生的未提交修改与新增文件（排除 `initial_dirty_paths`）同步至该 worktree，确保前置依赖完整，记录同步后的基线状态。
3. **精确导出与三方合并**：测试通过后，在 worktree 内仅执行 `git -C <wt> add -- <Task Files...>`（**严禁 `git add -A`**），导出相对于步骤 2 基线的补丁并在项目根执行 `git apply --3way` 合并回主树（不 commit），再在主树完成只读评审与定向复验。
4. **清理与冲突回退**：立即执行 `git worktree remove --force <wt>` 并删除临时分支（不触碰其他 worktree）。若 `--3way` 冲突则清理后回主树串行重做。

## 5. 阶段衔接

当 `plan.md` 所有任务均达到 `- [x] Task complete` 且无遗留 `[~]` 后，无需重复单跑测试或停顿，直接将 `design.md` 的 `stage` 更新为 `verify`，读取 `references/stage-4-verify-archive.md` 执行全量新鲜验证门。
