# oh-my-clm

Pi extension + DSH/Cordis plugin。两个宿主都默认关闭一条**自动清理**通道：turn 边界把已被同一目标取代或已老化的可重取 tool result 换成一行重取指针——DSH 用 log-only 的 `ignorable` plugin record 加消息投影，Pi 用 branch-local 的 `context_edit`。只改模型可见副本；会话日志、surface 和人类 transcript 都不动。手动路径仍保留 mirror + `cleanup`。

## 自动清理（默认关闭）

`autoClear.enabled: true` 时每个 turn 边界结算一次：清被同一目标后续调用取代的块，以及正文**全部可重取**、且已过期 `staleTurns` 个 turn 或年龄落在 `minAgeSteps`–`maxAgeSteps` 个 tool result 窗口内的块。单块小于 `minResultTokens`、结果还没进过模型请求、或落在会话第一条 user 消息之前的块不清；闸门为 `max(minTokens, minTokensWindowPercent × 窗口)`、窗口未知时按块数、或死内容占当前 prompt 的 5%，占用 ≥60% 停手交给宿主 compaction；同一个目标被重读 2 次即拒收该 key，被拒收的目标占已清目标一半以上才熔断。计时器按 step 计（老化另有 `staleSteps` 时钟），结算点留在 turn 边界，让一次断点摊到整批块上；`autoClear.midTurnSuffixTokens` 可单独放开尾部很短的 turn 内清理（仅 DSH，Pi 的 step 没有 turn 内结算点）。`autoClear.channel` 选判据：默认 `rot` 只看量与占比，`money` 额外要求一批的一次性重算成本与摊销净收益付得起，`both` 让被拒的批仍走 rot。`autoClear.canary: true` 只记账不执行；`npm run canary:replay` 可离线跑已存 DSH 会话。详见 [自动清理](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/auto-clear.md)。

## 手动通道：mirror 与 cleanup

```text
Pi projection ──► /tmp/clm-${sessionId}/LIVE_CTX_MAIN.md ◄── 模型 edit / cleanup
                              │
                              ▼
                 snapshot / 结构 / 配对 / shrink-only 校验
                              │
                              ▼
          Pi: context_edit          DSH: Session.append() replacement
```

- **Pi**：`turn_end` 把 mirror 差异提交为 branch-local `context_edit`；`/tree`、fork、resume 仍由 Pi 处理。
- **DSH**：通过 `Session.append()` 的 `surfaceOp: { op: "replace" }` 改写当前 active surface；append-only session log 保留原始事件。
- **cleanup**：在 host 侧按 1-based editable block ID 直接删除或软卸载，不读取 block body，不受 preview 截断影响。
- **block index**：DSH 把可操作的 ID 区间放进 runtime context；默认 `digest`，每个已完成 turn 一行。
- **自动清理**（默认关）：turn 边界把被同一目标取代或已老化的可重取 tool result 换成 `[set aside to save space · <target> · you read its <size> in full at the time … · re-read before editing]` 回执——会话日志与人类 transcript 都保留原文。DSH 通过消息投影与 `appendPluginRecord` seam 提交（缺 seam 时通道保持关闭）；Pi 在 `turn_end` 提交 branch-local `context_edit`，与手动 mirror 编辑共用同一条边界提案。

## 安装

npm 主包同时包含 Pi extension 与 DSH bundle。

```bash
# Pi：写入 ~/.pi/agent/settings.json；加 --local 写入项目 .pi/settings.json
pi install npm:oh-my-clm
pi install git:github.com/DevZjQx/oh-my-clm

# DSH：安装到指定 profile
dsh plugin --profile <profile> add oh-my-clm
dsh plugin --profile <profile> add github:DevZjQx/oh-my-clm

# 卸载
pi remove npm:oh-my-clm
dsh plugin --profile <profile> remove oh-my-clm
```

固定版本：npm 用 `oh-my-clm@<version>`，GitHub 用 `#<ref>`。DSH 不读取 Pi 设置；安装后重启对应宿主。

从源码试运行：

```bash
pi --extension ./extensions/clm.ts
pi -e .
```

## 使用

整理历史优先用 `cleanup`，一次调用批量给出所有目标：

```text
cleanup({ blockIds: [2, 3, 4] })
cleanup({ ranges: ["3-16"], skipRoles: ["user"] })
cleanup({ offload: [{ blockId: 2, note: "旧测试在 X 上失败，已修" }] })
cleanup({ list: "3-16" })
```

只有需要完整、未截断的正文做 rewrite 时才读 mirror。命令：

```text
/clm
/clm status
/clm mode [blocks|digest|auto]   # 仅 DSH
```

`/clm mode` 是当前进程级覆盖，从下一步生效，重启后回到配置文件的 `index.mode`。没有 `/clm refresh`、`/clm export` 或专用 `/clm-compact`；手动压缩使用宿主原生的 `/compact`。

## 行为约束

mirror 只是编辑面：原始 session JSONL / DSH session log 是事实来源，只有当前 projection / surface 被替换。编辑只改 body，保留 header、snapshot、marker 与顺序；所有编辑必须严格缩短上下文，非法编辑整体拒绝。block ID 是 1-based 编辑序号，block 1、user-authored 正文、截断 preview 都不能被改写；tool call 与 result 配对级联。细节见 [Live context mirror](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/live-context-mirror.md)。

## 配置

不再读取任何 `CLM_*` 环境变量。配置是一个 JSON 文件，按会话工作目录解析：

1. 用户级 `$XDG_CONFIG_HOME/oh-my-clm/config.json`（未设或非绝对路径时为 `~/.config/oh-my-clm/config.json`）；
2. 项目级 `<cwd>/.oh-my-clm.json`，逐 key 覆盖用户级。

`XDG_CONFIG_HOME` 只决定用户级文件的位置（标准 XDG 语义），不是插件开关：没有任何配置*值*来自环境变量。

只写需要改的 key；其余取默认值。非法值回退到默认值并写一条 warning，不会因为一个拼写错误让插件整体失效。每次请求都会重新读文件，所以改完不需要重启宿主。

```json
{
  "context": { "budgetTokens": 32000 },
  "index": { "mode": "digest" },
  "cleanup": {
    "cacheDiscountPercent": 2,
    "paybackTurns": 10,
    "trigger": { "usagePercent": 70, "stepsSinceCleanup": 40 }
  },
  "autoClear": { "enabled": false, "canary": false }
}
```

| 配置项 | 默认 | 作用 |
| --- | --- | --- |
| `context.budgetTokens` | `0` | Pi 侧近似目标 token；`0` 表示不设显式预算。用量达到约 `0.75 × max(1, budget − 2048)` 时追加同请求 budget nudge。 |
| `context.windowTokens` | `0` | 宿主不提供窗口时的兜底；未知时用量行写 `window unknown`。 |
| `context.fixedTokens` | `0` | DSH 额外计入 shrink-only gate 的固定 token。 |
| `context.maxBlockChars` | `12000` | 单个 block 的 preview 上限。 |
| `context.maxMirrorChars` | `96000` | 全部可编辑 preview 的总上限。 |
| `index.mode` | `digest` | 索引形状：`digest` 或 `blocks`。 |
| `index.previewChars` | `64` | `blocks` 模式每行 preview 字符数。 |
| `index.headBlocks` | `12` | 列表开头保留的 block 数。 |
| `index.tailBlocks` | `40` | 列表尾部窗口宽度。 |
| `index.maxLines` | `40` | `digest` 模式最多列出的 turn 数。 |
| `index.refreshSteps` | `4` | 同一 turn 内最多每几步重渲染一次；`1` 为每步刷新。 |
| `cleanup.resultMode` | `compact` | 结果模式：`compact` / `full` / `none`；两个宿主都读，`full` 把刷新后的 block index 附在工具结果里。 |
| `cleanup.cacheDiscountPercent` | `2` | 缓存命中价占全价的百分比（`2` = 1/50），即候选成本公式中的 `r`。 |
| `cleanup.paybackTurns` | `10` | 断点成本摊到**多少次后续请求**（一次请求 = 一步），即公式中的 `N`。按轮理解会高估成本。 |
| `cleanup.paybackSteps` | `0` | 显式请求数（horizon），覆盖 `paybackTurns`；`0` = 不设。 |
| `cleanup.trigger.usagePercent` | `0` | 用量达到窗口百分比时触发候选；`0` 关闭。Pi 用它覆盖 budget nudge 内置的 75% 阈值。 |
| `cleanup.trigger.completedTurns` | `0` | 已完成 turn 数达到该值时触发（仅 DSH）。turn 比 step 粗，优先用 `completedSteps`。 |
| `cleanup.trigger.completedSteps` | `0` | 已完成 step（请求）数达到该值时触发（仅 DSH）。 |
| `cleanup.trigger.toolResultSharePercent` | `0` | toolResult 占可编辑 token 的百分比达到该值时触发。 |
| `cleanup.trigger.turnsSinceCleanup` | `0` | 距上次成功清理的 turn 数达到该值时触发。 |
| `cleanup.trigger.stepsSinceCleanup` | `0` | 距上次成功清理的 step 数达到该值时触发。 |
| `cleanup.trigger.maxCandidates` | `3` | 一次触发最多给出的候选区间数；Pi 的 budget nudge 同样遵守。 |
| `cleanup.trigger.minSavingsTokens` | `0` | 小于该估算 token 的 turn 不作为候选；Pi 的 budget nudge 同样遵守。 |
| `autoClear.enabled` | `false` | 真正清理：把被取代或已老化的可重取 tool result 换成重取指针。 |
| `autoClear.canary` | `false` | 只记录自动清理决策到 `CANARY.jsonl`，不改模型输入。 |
| `autoClear.staleTurns` | `3` | 一个正文全可重取的块过期多少 turn 后按 rot 清理，不再要求被取代；`0` 关闭 turn 时钟。 |
| `autoClear.staleSteps` | `0` | 同一个块过期多少个 tool result（约等于 step）后按 rot 清理。一个 turn 有 11–39 个 step，所以 turn 时钟管不到单个长 turn 内部；`0` 关闭该时钟。 |
| `autoClear.channel` | `rot` | 清理通道：`rot` 按量与死内容占比判（抗腐烂，断点算注意力成本）；`money` 按一批的一次性重算成本与摊销净收益判，付不起的批直接跳过；`both` 先走 `money`，被拒的批再由 `rot` 接手。 |
| `autoClear.minAgeSteps` | `2` | rot 通道的年龄窗口下限（tool result 数）：比这更新的块还在热区，不清。`0` 关闭下限。 |
| `autoClear.maxAgeSteps` | `4` | rot 通道的年龄窗口上限：一批的重算成本从最早的块算起，无上界的年龄规则会把积压旧块一并选中，其尾部就是整个会话。`0` = 无上界。低于 step 时钟的下限时该时钟永不触发，解析会写一条 warning。 |
| `autoClear.minTokens` | `1200` | 一批至少释放的 token；低于它不值得断一次前缀。 |
| `autoClear.minTokensWindowPercent` | `5` | 同一个下限按窗口计的百分比，实际门槛取两者较大值；`0` = 只按固定值。 |
| `autoClear.minBlocks` | `2` | 窗口未知时按块数开闸；宿主报告了窗口后由缩放后的量门槛决定。 |
| `autoClear.minResultTokens` | `1000` | 单块下限：更小的块永不成候选，即使整批过闸。 |
| `autoClear.clearImages` | `false` | 是否把 `read_image` 结果当作可清块；默认交给宿主 compaction。 |
| `autoClear.minSharePercent` | `5` | 或者候选块占当前 prompt 的百分比达到该值；`0` = 只按量。这是抗 rot 判据，不是省钱判据。 |
| `autoClear.maxSuffixTokens` | `0` | money 通道：一批的一次性重算成本（最早被清块之后的模型可见 token，减同批删除的正文）超过该值即拒；`0` 关闭。 |
| `autoClear.minNetTokens` | `0` | money 通道：摊销净收益 `r·ΔL − (1−r)·S / N` 的下限，`r` 取 `cleanup.cacheDiscountPercent`，`N` 取 `cleanup.paybackSteps`（否则 `paybackTurns`）；`0` 允许恰好回本，负值关闭该测试。 |
| `autoClear.stopPercent` | `60` | 占用达到窗口百分比即停手，交给宿主 compaction。 |
| `autoClear.midTurnSuffixTokens` | `0` | 允许在 turn 内清理：死块之后待重算的尾部 ≤ 该 token 数即可，不再要求回本。`0` 关闭。（仅 DSH。） |
| `host.pluginRecordModule` | `@deepseek-ai/dsh-session` | 提供 `appendPluginRecord` seam 的宿主模块（仅 DSH）；默认值会依次探测 0.3+ 的 `@deepseek-ai/dsh-session-store` 与 0.2 的 `@deepseek-ai/dsh-session`；高级/测试用。 |

自动清理的记录在 DSH 侧必须是宿主可忽略的 plugin record，所以它需要宿主提供 `appendPluginRecord`：DSH 0.3+ 在 `@deepseek-ai/dsh-session-store`，0.2.2-rc.1 ≤ DSH < 0.3.0 在 `@deepseek-ai/dsh-session`（两者都需 ≥ 对应版本的宿主）。插件目录解析不到宿主包，所以解析器会再从宿主入口（`process.argv[1]`，即 `dsh/lib/bin.js`）和全局模块根兜底；默认配置会依次探测这两个模块，解析出的模块必须是会话所用的同一份宿主会话模块（否则私有字段写入会失败），导出 `Session` 时会在写入前比对原型。仍然解析不到时插件不会退回 `session.append()`（那会让含记录的会话在重启后被宿主拒绝恢复），而是保持关闭：会话创建时 warn 一次，`/clm` 显示 `stopped (unrecordable)`。Pi 不需要该 seam：自动清理在 `turn_end` 提交 branch-local `context_edit`，宿主重放即恢复。`autoClear.canary` 两个宿主都只写 `/tmp/clm-<session>/CANARY.jsonl`，不需要任何 seam。

所有触发阈值默认关闭（`0`）。命中后只在该 turn 边界装配一次用量行和候选；候选只取已完成的 turn，按断点后的净收益排序，并固定带 `skipRoles: ["user"]`。Pi 侧另认 `cleanup.trigger.stepsSinceCleanup`（回退 `turnsSinceCleanup`）、`toolResultSharePercent`、`usagePercent`（覆盖 budget nudge 内置的 75%）、`maxCandidates` 与 `minSavingsTokens`，预算 nudge 与 DSH 共用同一套用量行/候选格式；`completedTurns` / `completedSteps` 两个阈值仅 DSH 读取。

Pi 会话启动时会对 Pi 不读的 key（`index.*`、`context.fixedTokens`、`host.pluginRecordModule`、`autoClear.midTurnSuffixTokens` 及上述两个阈值）发一条 warning；这些 key 在 DSH 侧照常生效。

**计数单位**：陈旧度信号（`completedSteps` / `stepsSinceCleanup` / 候选的 `stepsOld` / 摊销 `N`）按 step 计；批次结算、闸门和候选区间仍按 turn，因为一次断点必须摊到多个块上。度量依据见 `src/features/live-context/auto-clear.ts`。

## DSH 适配

- 发现入口：`dsh-plugin.json`；host entry：`dist/dsh/index.js`；官方安装元数据：`package.json` 的 `dsh.bundle.patch` 与 `cordis.patch.yml`。
- 使用 Cordis 生命周期注册工具与 system prompt；不启动独立 agent loop，不扫描 JSONL。
- replacement 只在打开的 turn/step 内执行；`assistant/message` 不能作为 replacement。
- 生命周期、replacement 语义与未验证边界见 [DSH surface bridge](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/dsh-surface-bridge.md)。

打包：普通 `npm pack` 生成 Pi + DSH 完整包，含 DSH host、`dist`、manifest、bundle patch、locale、icon。

## 开发

```bash
npm test
npm run check
npm run typecheck
npm pack --dry-run
```

依赖方向固定为 `shared (src/lib) → features (src/features/live-context) → host adapters (extensions, dsh)`；`npm run check` 验证边界。目录与测试布局见 [项目结构](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/project-structure.md)。

## 文档

- [Live context mirror](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/live-context-mirror.md)：Pi 侧 mirror 生命周期、文件协议与校验。
- [Cleanup 与 block index](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/cleanup-tool.md)：工具契约、索引、结果模式与配置。
- [DSH surface bridge](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/dsh-surface-bridge.md)：Cordis 生命周期与 surface replacement。
- [自动清理](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/features/auto-clear.md)：`autoClear.canary` / `autoClear.enabled`、选择器口径、投影契约、闸门与熔断、离线重放。
- [项目结构](https://github.com/DevZjQx/oh-my-clm/blob/main/docs/project-structure.md)：分层、导入规则、测试与生成物。
- [架构图](https://github.com/DevZjQx/oh-my-clm/blob/main/diagrams/oh-my-clm-plugin.svg)：两个宿主、feature 分层与自动清理链路（源文件在 `diagrams/`）。

## 边界

不实现独立 agent runtime、rollback/retry harness、trajectory export、receipt store 或 `dsh-ops` 的工具矩阵。自动清理默认关闭，且**不承诺省算力**：在缓存命中价 0.02× 的端点上去掉断点之后的 token，省下的钱通常抵不过断点重算；它解决的是上下文腐烂，不是账单。token 估算不是 provider 精确 tokenizer，只用于编辑前后比较；宿主窗口仍是硬约束，超限交给宿主原生 auto-compaction / `/compact`。mirror 可能含 reasoning 与 tool output，由宿主负责临时文件生命周期与内容审计。
