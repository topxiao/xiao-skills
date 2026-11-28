# Stage 4: 新鲜证据验证、长期规范合入与归档提交

仅在所有计划任务完成并进入 `stage: verify` 时加载。

## 1. 新鲜证据验证门（Verify Gate）

宣称完成或进入归档前，**本轮必须亲手重新运行并核对完整命令输出，严禁用子代理历史输出或“应该通过”代替**：

1. **进度与范围对账**：
   - 确认 `plan.md` 所有 `### Task N` 均为 `- [x] Task complete`，无遗留 `[ ]` 或 `[~]`，且全部 Scenario 均在 `Evidence` 中可追踪。
   - Git 可用时运行 `git status --short`、`git diff --stat` 与 `git diff --check`，排查尾随空白、冲突标记、调试残留、`TODO` 或硬编码密钥。
   - 核对 Git 边界：`base_commit` 为有效 hash 时运行 `git log --oneline <base_commit>..HEAD` 确认无未授权提前 commit（若有则如实报告精确范围，不自动 `reset`）；确认 `initial_dirty_paths` 未被篡改。
2. **本轮全量新鲜运行**：一次性执行项目规则、`plan.md` 和仓库配置要求的测试、typecheck、lint 及 build 命令。
3. **输出标准验证报告**：

```text
已运行：<exact command> → <exit code & concise result>
未运行：<exact command or check> → <客观原因，如缺外部环境或需人工 UI 操作>
失败：<exact command or scenario> → <失败摘要与当前阻塞原因>
场景覆盖：<capability S1.1 ...> → <对应的测试名称或验证证据>
```

4. **门禁判定**：
   - **存在任何「失败」项或未覆盖场景**：将 `design.md` 标为 `status: blocked` 并暂停——实现问题回 Stage 3，计划遗漏回 Stage 2，需求变更回 Stage 1；严禁带失败归档。
   - **「失败」为空且场景全覆盖**：向用户展示验证报告，询问归档方式：
     - `1. 归档 + commit` — 合入长期规范、移动归档目录，并执行精确范围 `git commit`
     - `2. 只归档` — 合入长期规范并移动归档目录，不执行 `git commit`

## 2. 长期规范合入与目录归档（顺序固定）

用户选择后严格按序执行，**确保文档终态在移动与提交前一次性就绪，杜绝二次修改**：

1. **合入长期主规范库（Living Specs Sync）**：
   - 若 `<change-dir>/specs/` 目录存在，逐个 capability 合入长期主规范（默认 `docs/specs/<capability>.md`；沿用 `openspec/` 时为 `openspec/specs/<capability>/spec.md`）；无 `specs/` 目录时跳过此步。
   - 主规范尚不存在时按以下干净结构创建；已存在时将 `ADDED` 追加、`MODIFIED` 按编号替换、`REMOVED` 移除：

```markdown
# Spec: <capability>

## Overview
<一两句话概述该能力模块的职责与边界>

## Requirements

### Requirement: R1 <需求简述>
...
```

   - 合入后的长期主规范只保留现行有效的 `Requirement` 与 `Scenario`，**不得残留 `ADDED / MODIFIED / REMOVED` 增量标题或删除记录**。
2. **写入 `design.md` 终态（不写 commit hash）**：
   - 将活跃目录内 `design.md` frontmatter 更新为 `stage: completed`、`status: completed`（**切勿写入或事后回填 commit hash**，避免引发第二次提交）。
3. **移动归档并核验**：
   - 将 `<changes-root>/<change-name>/` 整体移至 `<archive_path>`（默认 `docs/changes/archive/YYYY-MM-DD-<change-name>/`；沿用 `openspec/` 时为 `openspec/changes/archive/YYYY-MM-DD-<change-name>/`）。
   - 核验 `<archive_path>` 存在且原活跃目录已移除；未成功时停止排查，不得继续 commit。

选择 **`2. 只归档`** 时至此结束并输出完成摘要。

## 3. 精确范围提交（仅当选 `1. 归档 + commit`）

1. **构造白名单路径**：收集本 change 精确拥有的产品源码、测试、配置、同步后的长期主规范文件、`<archive_path>`（及移动前若曾被 Git 跟踪的原路径），默认排除 `initial_dirty_paths` 与无关未跟踪文件（若与 `initial_dirty_paths` 同一文件存在不可拆分交集，暂停请用户决定）。
2. **精确暂存与预检**：执行 `git add -- <精确路径...>`（**严禁 `git add .` / `git add -A` / `git commit -a`**），运行 `git diff --cached --stat` 与 `git diff --cached --check` 确认暂存区纯净。
3. **提交与核验**：按项目规范执行 `git commit`，运行 `git show --stat --oneline -1` 与 `git status -s` 核验。若因 hook 失败，修复后仅重试精确 commit，不重复归档。

## 4. 完成汇报

```text
XiaoFlow 完成。
- Change: <change-name> (<mode>)
- 归档路径: <archive_path>
- 同步主规范: <更新的长期 specs 路径列表 或 无契约变更>
- Commit: <实际 commit hash>（或：只归档未 commit）
- 保留的用户既有修改: <initial_dirty_paths 或 none>
```
