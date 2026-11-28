# xiao-skills

Xiao 团队的 Claude Code Skills 合集。

## Skills

| Skill | 说明 |
|-------|------|
| [xiao-flow](skills/xiao-flow/) | 自包含的分阶段规格驱动开发与并发编排工作流，内置长期增量规范（Living Specs）、多方案权衡、零占位符 TDD 计划、子代理分波并发、只读双审与新鲜验证归档。 |
| [xiao-edict](skills/xiao-edict/) | 融合唐代三省六部制分权制衡思想的多代理编排与封驳审查工作流，支持朝议/政事堂/翰林/门下独审四模式、中书五花判事、门下新鲜眼独立封驳、尚书六部挂印 TDD 与跨 Claude Code / Codex / AGY 异构联审。 |
| [xiao-spec](skills/xiao-spec/) | 纯提示词规格驱动开发工作流，不要求 OpenSpec、Superpowers、Node.js 或自带脚本。 |
| [cli-creator](skills/cli-creator/) | CLI 项目脚手架生成器，支持 Python (Click) 和 Node (Commander)，可新建项目或追加子命令，生成后强制运行测试。 |

## 安装

```bash
# 从 GitHub 安装到当前项目
npx skills add topxiao/xiao-skills

# 全局安装
npx skills add topxiao/xiao-skills --global

# 仅安装 xiao-flow
npx skills add topxiao/xiao-skills@xiao-flow

# 仅安装 xiao-edict（三省六部制工作流）
npx skills add topxiao/xiao-skills@xiao-edict

# 仅安装 xiao-spec
npx skills add topxiao/xiao-skills@xiao-spec

# 仅安装 cli-creator
npx skills add topxiao/xiao-skills@cli-creator
```

手动安装：

```bash
git clone https://github.com/topxiao/xiao-skills.git
cp -r xiao-skills/skills/xiao-flow ~/.claude/skills/
# 安装三省六部制工作流（Claude Code / Codex / AGY 通用，也可放入项目 .agents/skills/）
cp -r xiao-skills/skills/xiao-edict ~/.claude/skills/
# 安装纯提示词版 xiao-spec
cp -r xiao-skills/skills/xiao-spec ~/.claude/skills/
# 安装 CLI 脚手架生成器
cp -r xiao-skills/skills/cli-creator ~/.claude/skills/
```

## xiao-flow 工作流

自包含的纯 Markdown 规格驱动开发与并发编排工作流，**零外部 CLI、零其他 Skill、零自带脚本与隐藏 JSON 依赖**；Git 与宿主子代理工具可用时自动启用分波并发、按需 Worktree 隔离与精确范围提交，不可用时平滑退化为串行执行。

### 使用

```text
/xiao-flow <需求描述>
/xiao-flow mini <单任务低风险需求>
/xiao-flow 继续 [change-name]
```

### 阶段路径与模式

```text
Standard：1. 设计与增量规范 [确认] → 2. 实施计划 [确认] → 3. 分波 TDD 与双审 → 4. 新鲜验证与归档 [确认]
Fast：    1. 设计与增量规范 [确认] → 2. 自动计划 ───────→ 3. 分波 TDD 与双审 → 4. 新鲜验证与归档 [确认]
Mini：    1. 精简设计与场景 [确认] → 2. 单任务计划 ─────→ 3. 内联 TDD 与双审 → 4. 新鲜验证与归档 [确认]
```

- **Standard**：跨模块、新功能或高风险变更；包含苏格拉底式边界澄清、2–3 套方案权衡、独立增量规范、分波并发实现与三道核心门禁确认。
- **Fast**（2–3 个同模块低风险任务）：保留完整增量规范、TDD 计划与分波双审；设计获批后自动生成计划并连续跑至新鲜验证报告。
- **Mini**（1 个独立低风险任务）：单方案精简设计（无契约变更时场景内联、免建 `specs/`）获批后，主会话串行完成单任务 TDD 与新鲜验证。

### 工件与长期规范库

默认使用 `docs/` 作为规范根（若仓库已存在 `openspec/` 目录则自动沿用 `openspec/`）：

```text
docs/
  specs/<capability>.md                 # 长期主规范库（Living Specs，归档时合入增量变更）
  changes/<change-name>/                # 当前活跃变更（状态直接保存在 design.md frontmatter 与 plan.md 中）
    design.md                           # 动机、范围、方案权衡与恢复状态
    specs/<capability>.md               # ADDED / MODIFIED / REMOVED + WHEN/THEN 验收场景
    plan.md                             # 零占位符文件级 TDD 任务、依赖与波次进度
  changes/archive/YYYY-MM-DD-<name>/    # 归档目录
```

## xiao-edict 工作流

融合唐代**三省六部制**分权制衡精髓的自包含多代理编排与封驳审查工作流，跨 **Claude Code、Codex 与 Antigravity (AGY)** 通用。**制度入骨、行文务实**（不输出古装戏腔寒暄，代码标识符全英文），核心解决单上下文“既当起草员又当裁判员”的橡皮图章问题，同时通过弹性朝制避免小任务空耗 Token。

### 使用

```text
/xiao-edict <需求描述>                                 # 自动分拣朝议制 / 政事堂 / 翰林直办
/xiao-edict 政事堂 <中低风险 2-3 任务需求>             # 拟旨+派部同堂过门下封驳，一次御批直达终验
/xiao-edict 翰林 <单任务低风险微调>                    # 翰林单兵直办，免会审省 Token
/xiao-edict 封驳 [案卷路径 / PR / 分支差异]            # 门下省+刑部冷眼独审（支持 Claude × Codex × AGY 异构联审）
/xiao-edict 继续 [edict-name]                          # 证据优先断点续办
```

### 朝制路径与门下封驳机制

```text
朝议制 (court)  ：1. 中书五花判事拟旨 + 门下新鲜眼封驳 [御批] → 2. 尚书六部挂印派单 [御批] → 3. 六部分波TDD+双审 → 4. 尚书终验+秘书归档 [御批]
政事堂 (council)：1. 中书拟旨+派部同堂 + 门下新鲜眼封驳 [御批] ───────────────────────────→ 3. 六部分波TDD+双审 → 4. 尚书终验+秘书归档 [御批]
翰林制 (hanlin) ：1. 单文件精简条陈+内联任务 [确认] ─────────────────────────────────────→ 3. 内联TDD+冷眼自审 → 4. 尚书终验+秘书归档 [御批]
独审制 (fengbo) ：门下六维封驳尺 + 刑部安全勘验 → 直接出具《门下封驳勘验疏》（准行 / 附条件准行 / 封还驳回）
```

### 馆阁与案卷结构

```text
docs/
  canon/<domain>.md                     # 弘文馆 · 长期现行典章库（Living Canon）
  edicts/<edict-name>/                  # 政事堂 · 当前活跃案卷
    edict.md                            # 中书敕草、五花判事、验收条陈、门下封驳录与状态机（hanlin 内联唯一任务）
    dispatch.md                         # 尚书省六部挂印符契（court / council 多任务生成；hanlin 免建）
  edicts/archive/YYYY-MM-DD-<name>/     # 秘书省 · 归档奏折库
```

## xiao-spec

xiao-spec 是独立的纯提示词规格驱动开发工作流，不要求 OpenSpec、Superpowers、Node.js、Git、子代理或自带脚本。

```text
/xiao-spec <需求描述>
/xiao-spec 继续 <change-name>
```

阶段路径：

```text
Standard/Fast：设计 → 计划 → 实现 → 验证 → 归档 → 完成
Mini：         设计 → 实现 → 验证 → 归档 → 完成
```

每个 change 默认使用两份文档：

```text
docs/changes/<change-name>/
  change.md                 # 需求、设计、范围、验收和阶段状态
  implementation-plan.md    # 唯一任务定义与完成状态
```

Git 可用时用于提供更强的范围证据；不可用时仍可执行，但必须说明可信度限制。xiao-spec 不内置评估数据或可执行状态脚本。

## cli-creator

CLI 项目脚手架生成器。用户说"创建 xxx-cli"或"给 xxx-cli 加个子命令"时触发。

```text
支持栈：Python >=3.9 (Click) / Node >=18 (Commander)
模式：  新建项目 / 在已有 CLI 项目追加子命令
```

流程要点：先从描述推导完整方案供用户一次性确认，确认后写入，**写入后必须运行测试（pytest / node --test）全绿才交付**。命令层与业务逻辑分离（`commands/` + `core/`），共享选项和错误处理集中在 `commands/common.*`。

## License

MIT
