# 第四阶：尚书省终验、弘文馆典章合入与秘书省归档

仅在所有计划任务完成、进入 `stage: shangshu_verify` 时加载。

## 1. 尚书省新鲜证据终验门（Fresh Verification Gate）

宣称完工或归档前，**主流程必须在本轮亲手重跑全量验证命令并核对原始输出，严禁采信子代理历史摘要或“理应通过”**：

1. **案卷与边界对账**：
   - 核查任务源（`dispatch.md` 或 `hanlin` 的 `edict.md` 内联任务）全部为 `- [x] Task complete`，无遗留 `[ ] / [~]`，且 `edict.md` 所有 `Scenario` 均在 `Evidence` 中可追踪。
   - Git 可用时运行 `git status --short`、`git diff --stat` 与 `git diff --check`，排查冲突标记、尾随空白、调试残留、`TODO` 或硬编码密钥。
   - `base_commit` 有效时运行 `git log --oneline <base_commit>..HEAD` 确认无提前 commit；核实 `initial_dirty_paths` 未被篡改。
2. **本轮全量实测**：一次性运行项目规则、任务单及仓库配置要求的测试套件、typecheck、lint 与 build 命令。
3. **输出《尚书省终验疏》**：

```text
已运行：<exact command> → <exit code & concise result>
未运行：<exact command or check> → <客观受限原因>
失败项：<exact command or scenario> → <失败摘要与阻塞定位>
条陈覆盖：<<domain> S1.1 ...> → <对应测试名或核验证据>
分权审计：<门下封驳结论 / 双审摘要>
```

4. **终验裁定**：
   - **存在任何「失败项」或漏测 Scenario**：置 `edict.md` 为 `status: blocked` 并暂停——实现缺陷回第三阶，漏拆任务回第二阶，需求冲突回第一阶；**严禁带病归档**。
   - **零失败且条陈全覆盖**：展示《尚书省终验疏》，请用户选择结案方式：
     - `1. 归档 + commit` — 合入弘文馆典章、移入秘书省归档库，并执行精确白名单 `git commit`
     - `2. 只归档` — 合入弘文馆典章并移入秘书省归档库，不执行 `git commit`

## 2. 弘文馆典章合入与秘书省归档（顺序固定）

用户选定后一次性写定终态再移动目录，**杜绝归档或 commit 后二次修改案卷**：

1. **合入弘文馆长期典章（`docs/canon/<domain>.md`）**：
   - 若 `edict.md` 的 `canon_domains` 非空，逐个 `<domain>` 合入 `docs/canon/<domain>.md`；为空时跳过此步。
   - 典章尚不存在时按下列结构创建；已存在时将 `ADDED` 追加、`MODIFIED` 按原 `D<N>` 替换、`REMOVED` 移除，**只保留现行有效条陈，不残留增量标签或删除记录**：

```markdown
# Canon: <domain>

## Overview
<一两句话界定该领域模块的职责与架构不变量>

## Decrees

### Decree D1: <现行有效的规范行为陈述>

#### Scenario S1.1: <验证场景>
- **WHEN** <前置状态与触发动作>
- **THEN** <预期结果>
```

2. **落印封卷（不写 commit hash）**：
   - 将活跃目录内 `edict.md` frontmatter 更新为 `stage: completed`、`status: completed`（切勿回填 commit hash 以防二次变脏）。
3. **移入秘书省归档库**：
   - 将 `docs/edicts/<edict-name>/` 移至 `<archive_path>`（`docs/edicts/archive/YYYY-MM-DD-<edict-name>/`），核验目标存在且原活跃目录已移除；异常时立即停止排查，不得继续 commit。

选择 **`2. 只归档`** 时至此结束并输出结案摘要。

## 3. 精确白名单提交（仅当选 `1. 归档 + commit`）

1. **圈定白名单**：收集本案卷精确改动的源码、测试、配置、已同步的 `docs/canon/<domain>.md` 及 `<archive_path>`（含移动前若被跟踪的原路径），**严格排除 `initial_dirty_paths` 与无关未跟踪文件**（同一文件不可拆分交织时暂停交用户定夺）。
2. **暂存与提交**：执行 `git add -- <精确路径...>`（**严禁 `git add .` / `git add -A` / `git commit -a`**），跑 `git diff --cached --stat` 与 `git diff --cached --check` 确认纯净后按规范 `git commit`，再用 `git show --stat --oneline -1` 与 `git status -s` 核验（若 hook 失败，修复后仅重试精确 commit）。

## 4. 结案奏报

```text
XiaoEdict 结案。
- 案卷: <edict-name> (<mode>)
- 秘书省归档: <archive_path>
- 弘文馆典章: <更新的 docs/canon/ 列表 或 无契约变更>
- Commit: <实际 commit hash>（或：只归档未 commit）
- 保留的既有脏文件: <initial_dirty_paths 或 none>
```
