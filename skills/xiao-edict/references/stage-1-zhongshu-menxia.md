# 第一阶：中书拟旨、门下独立封驳与御批准奏

仅在新建案卷、修订未决敕草，或执行 `/xiao-edict 封驳` 独审时加载。

## 1. 中书省实情勘察与五花判事

1. **代码与典章核实（防幻觉铁律）**：搜索并阅读真实源码、测试、配置及 `docs/canon/<domain>.md`（弘文馆现行典章）。未经实际读取验证，严禁臆造目录、标识符、表字段或验证命令。
2. **焦点澄清**：用 2–3 句话复述目标、边界与验收标准。对影响行为、契约、状态或异常边界的歧义，每次最多提 **1–3 个选择题**（首项标推荐），不靠臆测硬拟。
3. **五花判事（多方案权衡）**：
   - **`court`（朝议制）** 或涉及公共契约/状态模型取舍时：对比 **2–3 套可行方案**（爆炸半径、复杂度、兼容性、回退成本），明确推荐方案与弃选理由。
   - **`council` / `hanlin`**：边界清晰时直接采用最小正交方案，不为凑数编造陪跑方案。

## 2. 政事堂案卷与 `edict.md` 规范

活跃目录固定为 `docs/edicts/<edict-name>/`（`court` / `council` 含 `edict.md` + `dispatch.md`；**`hanlin` 仅含单文件 `edict.md`**）：

```markdown
---
mode: court # court | council | hanlin
stage: zhongshu_draft # zhongshu_draft | menxia_review | shangshu_dispatch | liubu_execute | shangshu_verify | completed
status: active # active | blocked | cancelled | completed
fengbo_rounds: 0
fengbo_verdict: pending # pending | approved | vetoed | overridden
approved_at: null
base_commit: <commit-sha | UNBORN | UNKNOWN>
initial_dirty_paths: []
canon_domains: [] # 发生长期契约演进的模块名（kebab-case），纯内部改动或修 Bug 留空 []
---

# <Edict Title>

## 1. 旨意与痛点 (Intent & Problem)
## 2. 疆界与禁区 (Scope & Non-goals)
## 3. 五花判事与定策 (Deliberation & Architecture)
## 4. 敕令条陈与验收契约 (Decrees & Scenarios)

### Domain: `<domain-name>`

#### Decree D4: [<ADDED | MODIFIED | REMOVED>] <规范行为陈述>
- **Reason**（仅 REMOVED 必填）: <移除原因与替代路径>

##### Scenario S4.1: <正常路径或边界异常场景>
- **WHEN** <明确前置状态与触发动作>
- **THEN** <可观察、可断言的预期结果>

## 5. 风险护栏与回退预案 (Blast Radius & Rollback)
## 6. 门下封驳录 (Menxia Veto & Audit Log)
- 待过堂（`hanlin` 注：翰林直办内联自检）
```

条陈与模式细则：
- **按域延续编号防撞号**：若 `docs/canon/<domain>.md` 已存在，`ADDED` 条陈必须从该典章现有最大 `D<N>` 之后递增续编（如已有 `D1–D3` 则从 `D4` 起编），`MODIFIED` / `REMOVED` 直接引用原 `D<N>`；新域或 `canon_domains: []`（局部改动可用 `Domain: local`）从 `D1` 起编。每条 `ADDED / MODIFIED` 至少含 1 个可测试 `WHEN/THEN` 的 `Scenario S<N>.<M>`，严禁 `TODO / TBD`。
- **`council`（政事堂）同堂联拟**：`council` 模式下同步加载 `references/stage-2-shangshu-dispatch.md` 一并写出 `dispatch.md`，将两份案卷同送门下省过堂。
- **`hanlin`（翰林直办）单文件内联**：免读第二阶、免建 `dispatch.md`，直接在 `edict.md` 末尾追加 `## 7. 翰林直办任务单`，写明唯一的 `### Task 1: [<部名>] <title>`（含 `Ministry Rules`、`Files`、`Scenarios`、`Verification`、`- [ ] Task complete` 与 `Evidence: pending`；若发现需拆超过 1 个 Task 则升格为 `council` 或 `court`）。

## 3. 门下省独立封驳门（Fresh-Context Veto Gate）

`court` 与 `council` 模式下，初稿完成后更新 `stage: menxia_review`。若用户明确声明**“待外部封驳”**，保持 `fengbo_verdict: pending` 落盘停驻并告知用户在异构工具运行 `/xiao-edict 封驳`；否则立即派发**全新只读子代理**执行门下省盲审（无子代理环境时清空起草立场逐条冷眼核对）：

1. **盲审物理隔离**：只传入 ① 用户原始需求原文、② `edict.md`（及 `council` 的 `dispatch.md`）、③ 项目规则与代码库只读搜索权限；**严禁传入中书起草时的推理铺垫或折中辩解**。
2. **门下六维封驳尺**（逐条对照真实代码核验）：
   - **旨意契合**：是否遗漏诉求、曲解语义或夹带未授权重构（Scope Creep）？
   - **事实真伪**：引用的文件路径、签名、数据结构与测试命令在仓库中是否真实存在？
   - **契约完备**：`WHEN/THEN` 是否覆盖空值/极值、失败回退、幂等与并发边界？是否可断言？
   - **兼容护栏**：公共接口、Schema 或 `docs/canon/` 既有条陈变更是否有兼容与回滚方案？
   - **刑律安全**：是否有未校验输入、越权、密钥泄露、注入隐患或触碰 `initial_dirty_paths` 风险？
   - **度支节用**：能否用更少文件或更直接结构达成目标？有无多余抽象层？
3. **准驳闭环**（追加记录至 `## 6. 门下封驳录` 并递增 `fengbo_rounds`）：
   - **`VETO（封还重拟）`**：存在任一阻塞硬伤时置 `fengbo_verdict: vetoed`。`fengbo_rounds < 2` 时中书原地修订重审（最多自动往返 **2 轮**）；满 2 轮仍分歧时**熔断防空耗**，并列中书方案与门下异议呈请用户圣裁。
   - **`PASS（准予过堂）`**：无阻塞硬伤（轻量建议记 `[附注]` 顺手吸收），置 `fengbo_verdict: approved`。

## 4. 门下独审模式（`/xiao-edict 封驳 [目标]`）

针对指定案卷、方案文档、PR 或工作区变更执行纯只读挑刺，绝不修改业务源码：
1. **完整取证（防漏审新建文件）**：审工作区未提交变更时，必须同时运行 `git status --short`、`git diff` 并**直接读取所有未跟踪新增文件全文**（裸 `git diff` 对新文件为空）。
2. 按门下六维封驳尺 + 刑部安全法度逐项核查真实代码上下文。
3. 若目标为 `edict.md`（含本地已审但需异构二次把关的案卷），将结论追加至 `## 6. 门下封驳录` 并覆写 `fengbo_verdict`（`approved` 或 `vetoed`）；否则直接输出结构化 **《门下封驳勘验疏》**（`准行 PASS` | `附条件准行 CONDITIONAL` | `封还驳回 VETO` + 编号硬伤证据与最小修正建议）。

## 5. 呈请御批与流转

门下过堂（或 `hanlin` 第 2、3、6 维内联自检，或 2 轮分歧圣裁）后，向用户汇报案卷路径、模式、核心决策、封驳修正摘要与 `Scenario` 清单，等待批准：
- 用户批准后写入 `approved_at`（若系分歧后圣裁放行，同步置 `fengbo_verdict: overridden`）：
  - **`court`**：更新 `stage: shangshu_dispatch`，加载 `references/stage-2-shangshu-dispatch.md` 编制 `dispatch.md`。
  - **`council` / `hanlin`**：任务单已就绪，免二次停顿，直接更新 `stage: liubu_execute` 并加载 `references/stage-3-liubu-execute.md`。
