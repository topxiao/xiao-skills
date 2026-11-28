# xiao-skills

Xiao 团队的 Claude Code Skills 合集。

## Skills

| Skill | 说明 |
|-------|------|
| [xiao-flow](skills/xiao-flow/) | 自包含的分阶段规格驱动开发与并发编排工作流，内置长期增量规范（Living Specs）、多方案权衡、零占位符 TDD 计划、子代理分波并发、只读双审与新鲜验证归档。 |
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

# 仅安装 xiao-spec
npx skills add topxiao/xiao-skills@xiao-spec

# 仅安装 cli-creator
npx skills add topxiao/xiao-skills@cli-creator
```

手动安装：

```bash
git clone https://github.com/topxiao/xiao-skills.git
cp -r xiao-skills/skills/xiao-flow ~/.claude/skills/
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
