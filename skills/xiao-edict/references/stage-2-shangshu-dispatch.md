# 第二阶：尚书省立卷派部与六部职能红线

在 `court` 御批 `edict.md` 后、在 `council` 首阶同堂拟单时，或在 `hanlin` 超出单任务触发升格时加载。`dispatch.md` 是多任务案卷唯一的文件边界、依赖与进度真相源。

## 1. 尚书省挂印准则（按需定部，严禁凑数拆碎）

重读 `edict.md` 全部条陈并核实真实源码与测试路径。每个任务按核心属性**仅挂印 1 个主责部**，注入该部专属工程红线，**绝不为凑齐六部强拆高内聚改动**：

| 挂印部门 | 掌管工程域 | 派部强制红线（注入执行上下文） |
|---|---|---|
| **`[吏部]`** | 模块划分、接口/类型契约、依赖治理、认证授权(RBAC/IAM) | 严禁循环依赖、隐式 `any`/弱类型逃逸或默认放行鉴权；跨模块只走显式契约 |
| **`[户部]`** | 数据模型、Schema/SQL 迁移、缓存与事务状态、性能/配额核算 | 迁移须向前兼容或可回滚；严禁无界查表、N+1 查询、无锁并发扣减或内存泄漏 |
| **`[礼部]`** | 外部 API/CLI 协议、错误码规范、前端 UI/UX 交互与公开文档 | 严禁静默破坏入参/出参；UI 须具备层次感与无障碍语义，拒绝廉价默认渐变塑料感 |
| **`[兵部]`** | 核心业务算法、领域状态机、复杂逻辑攻坚与先锋单测 | 严格红灯先行（Red → Green → Refactor）；空集、极值、重放幂等与异常分支须有断言 |
| **`[刑部]`** | 输入校验、安全加固、防注入/越权、异常兜底与回归补测 | 严禁吞异常、放宽断言、硬编码或打印敏感信息；外部输入默认不可信 |
| **`[工部]`** | 构建打包、CI/CD 配置、脚手架脚本、容器环境与日志可观测性 | 脚本须幂等且具明确非零失败退出码；严禁破坏既有构建链路或引入幽灵依赖 |

## 2. `dispatch.md` 统一格式（零占位符）

固定保存在 `docs/edicts/<edict-name>/dispatch.md`：

```markdown
# <Edict Title> — 尚书省派部符契

### Task 1: [<兵部 | 吏部 | 户部 | 礼部 | 刑部 | 工部>] <简明任务名>

**Ministry Rules:** <提炼本任务最关键的 1–2 条该部强制红线>
**Depends on:** none
**Files:**
- Create: `<exact file path>`
- Modify: `<exact file path>`
- Test: `<exact test path>`
**Scenarios:** `<domain>: S1.1, S1.2`
**Verification:** `<exact targeted test or check command>`

- [ ] Task complete
Evidence: pending
```

契约约束：
- **单一状态行**：标题固定 `### Task N: [<部名>] <title>`（执行期不改标题）；唯一状态行仅用待办 `- [ ] Task complete`、执行中 `- [~] Task complete`、测试与双审通过 `- [x] Task complete`。
- **零占位符与精确路径**：`Files` 按 `Create / Modify / Test` 列精确路径（无则省略），严禁通配符、`TODO / TBD` 或“视情况调整”。
- **全覆盖与并发解耦**：所有 `ADDED / MODIFIED` 的 `<domain>: S<N>.<M>` 均须绑定到具体 Task，`REMOVED` 须有清理与回归任务；无先后依赖的任务尽量避免 `Files` 交集，写清 `Depends on: none` 或 `Task K`。
- **非单测任务兜底**：纯配置/文档任务须在 `Verification` 写明精确校验命令，并在 `Evidence` 注明无单测原因。

## 3. 升格复核与派部御批

自检无循环依赖、无漏绑 Scenario、无占位符、验证命令真实可跑：
- **升格检查**：`council` 若拆出超过 3 个 Task、跨多模块或触及高危边界，强制升格为 `court`（更新 `edict.md` 的 `mode: court`）。
- **流转**：
  - **`court`**：呈报 `dispatch.md` 路径、六部任务表、分波预览与验证命令，等待**派部御批**；获批后更新 `stage: liubu_execute`，加载 `references/stage-3-liubu-execute.md`。
  - **`council`**：在第一阶同堂过门下封驳并获一次御批后，直接进入第三阶执行。

派单生效后，任何增删 Task、改动 `Files` 边界或变更 `Scenarios` 映射均属**符契漂移**，必须暂停请用户确认。
