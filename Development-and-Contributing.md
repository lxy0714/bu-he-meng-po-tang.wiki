# 开发指南与贡献

本页面向想提交 Issue / Pull Request 或扩展内容的贡献者：命令以 [package.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/package.json) 为准，约定取自 [CONTRIBUTING.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CONTRIBUTING.md)、[SECURITY.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/SECURITY.md)、[tsconfig.base.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/tsconfig.base.json) 与源码注释。

> 本 Wiki 未运行构建、类型检查或测试；以下「应通过」是仓库要求，不代表已验证。开始前请先看 [快速开始](Getting-Started) 的 **快照构建依赖警告**：当前快照仍残留平台 SDK 导入。

## 一、脚本与常用命令

| 命令 | 脚本内容 | 何时使用 |
| --- | --- | --- |
| `bun install` | 安装依赖 | 首次检出后 |
| `bun run build` | `bun ./client/build.mjs` | 构建前端到 `client/dist/`；提交前必跑（CONTRIBUTING） |
| `bun run start` | `bun run server/src/standalone.ts` | 本地正式运行：静态站点 + API + SQLite |
| `bun run dev` | `bun --watch server/src/standalone.ts` | 开发时服务端热重载；客户端改动需另跑 `bun run build` |
| `bun run typecheck` | `bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json` | 提交前必跑（CONTRIBUTING）；分别检查 client 与 server |

**没有的东西**（截至本次快照）：

- `package.json` 没有 `test`、`lint`、`format`、`preview`、`e2e`、`contentbuild` 等脚本；顶层没有 `scripts/` 目录，也没有 `tests/`。
- CHANGELOG 提到「自检轮 48 个回归脚本 + 9 个专项」「scripts/gatetest.ts」「scripts/contentbuild.ts」等，但这些脚本不在本开源快照中；不要假设 `bun test` 可以直接跑出更新日志里的回归结果。
- 没有独立的 linter/formatter 配置可核对；TypeScript 严格检查与代码评审是可见的主要质量门槛。

## 二、编码约定与类型规则

来自 `tsconfig.base.json`（client/server 共同继承）：

- `target: ES2022`、`module: Preserve`、`moduleResolution: bundler`、`moduleDetection: force`、`resolveJsonModule: true`、`allowJs: true`、`verbatimModuleSyntax: true`。
- `strict: true`、`noImplicitAny`、`noUnusedLocals`、`noUnusedParameters`、`noFallthroughCasesInSwitch`、`noUncheckedIndexedAccess`、`noImplicitOverride`、`forceConsistentCasingInFileNames`、`skipLibCheck`、`isolatedModules`。
- `noEmit: true`、`incremental: true`；`server/tsconfig.json` 的 lib 为 ES2022，types 为 `bun-types`；`client/tsconfig.json` 含 DOM、React JSX（`react-jsx`）并同时包含 `../server/src/**/*` 用于类型对齐。
- `import type { Actions }` 仅类型导入：客户端 bundle 不能把服务端运行时（`bun:sqlite`、文件 API 等）拉进去；`verbatimModuleSyntax` 下把 `type` 去掉会编译报错（`client/src/api.ts` 顶部注释）。
- 动作 handler 输入输出由 Zod schema 约束；新增动作要提供 `request`、`response`、`handler`，最好写 `description` 说明玩家/调用方语义（现有动作都有较详细中文 description）。

**内容与规则维护约定**（CONTRIBUTING + 源码注释）：

1. **优先改配置表**：`server/src/content/*.json`，不要把内容写死在代码里；配置加载时做结构校验和跨池引用完整性检查，非法配置在启动时直接报错，不静默失败。
2. **判定公式不要散落**：集中在 `server/src/checks.ts`（配置/公式）与 `server/src/dice.ts`（求值、modifier 链）。新增或修改判定请优先改这两处，并保持 UI 预览与结算同源。
3. **新增存档字段必须登记**：在 `server/src/savefields.ts` 注册路径、类型与旧存档默认值；新增顶层字段还要在 `server/src/stores.ts` 的 `STORE_OF_FIELD` 归入某个 store（`skills` / `inventory` / `quests` / `hud` / `dialog` / `world` / `vm` / `session`），否则加载自检/对账会报错。字段默认值要保证旧档可迁移。
4. **改规则先开 Issue**：本作核心规则有定夺记录（design-notes、Q/D/U 编号），改规则等于改定夺，需先达成一致（CONTRIBUTING 明确要求）。
5. **维护主题与呈现一致**：源码中文界面与注释很多；新 UI 沿用主题 CSS 变量、可访问性属性、安全区与响应式习惯。没有正式风格指南，最可靠的是就近模仿现有组件与注释。

## 三、提交与 PR 规范

仓库**没有给出正式的 commit message 格式**（例如 Conventional Commits 之类），也没有 PR 模板或 CLA/DCO 说明。因此不要声称存在强制规范；按通用开源礼仪即可，但以下几点有仓库依据：

- **先 Issue 后规则改动**：涉及规则的改动先开 Issue 讨论（CONTRIBUTING）；安全敏感问题见下文。
- **提交前运行**：`bun run build` 与 `bun run typecheck` 均通过（CONTRIBUTING「Before submitting」）。
- **变更聚焦**：一次 PR 尽量只解决一个主题，方便审阅与回溯；CHANGELOG 的版本记录以真实完成日期为准（「不设虚构版本」）。
- **提交信息可参考源码内的编号习惯**：源码与更新日志大量使用 `Qxx`（设计定夺）、`U-xxx`（开发计划条目）、`第 N 批` 与问题号（如 `#54`、`#60`）定位上下文。引用相关 Issue/编号会极大降低审阅成本，但这不是格式强制。
- **不要提交**：`data/`、`*.db`、`node_modules/`、`client/dist/`、`server/dist/`、`.env`、`*.tsbuildinfo` 等已在 `.gitignore`；游戏存档含你的游玩进度，不应入库。
- **AI Key 永不进仓库/日志/存档**：见安全一节。

## 四、如何新增内容

> 以下路径来自源码注释与目录结构；由于加载有严格 schema 与清单校验，且内容编译脚本不在本快照中，实际提交前请以 `content.ts`、`events-base.ts` 的 schema 与校验为准，并向上游确认清单更新方式。

### 1. 新增探索事件

- **文件位置**：`server/src/content/events/{generic,rare,regional,city,sect}.json`；每个文件是一个事件数组。
- **分桶规则**（`events-base.ts` 顶部注释）：加载时用 `eventBucket` 对每条事件校验，放错文件直接抛错。
  - 最高选项难度 ≥110（稀有档）→ `rare.json`；
  - 否则单地点事件：青云山门 `sect` → `sect.json`；临渊坊市 `market` → `city.json`；其他单地点 → `regional.json`；
  - 其余（多地点、非稀有）→ `generic.json`。
- **结构**：事件包含 id、标题/文本、适用地点、选项（label、attr、dc、成功/失败效果、可选代价 `cost`/loop/trio/dual/moral 标记、关系/因果钩子等）；详细字段由 `events-base.ts` 的 Zod schema 定义。新增模板约束很强（如 trio 必须恰好三选项、dual 必须两解法都可掷骰且奖励侧重不同等），不要为凑模板改坏既有事件。
- **引用完整性**：事件引用的地点、NPC、物品、功法等在 `content.ts` 加载时做跨池自检；不存在的引用会启动报错。
- **其他步骤**：确认所在牌堆的版本/分批/事件包过滤是否需要登记（`event-packs.json`、`event-releases.json` 等）；按需更新 `content/compiled-manifest.json`（由 `scripts/contentbuild.ts` 编译，脚本不在快照）；在游戏里实际触发验证或至少补充可复现的测试证据（仓库无自动测试脚本）。

### 2. 新增物品 / 法宝 / 其他内容

| 内容类型 | 配置位置 | 注意点 |
| --- | --- | --- |
| 本命法宝 | `server/src/content/artifacts.json` | 每条有 `id`、`name`、`desc`、`legacyCost`、`minRealm`，可选 `fx`（额外效果如属性加成/修炼加成/掉落/护持/镇魂等）。旧 6 件基础法宝的四维加成在 `checks.ts` 的 `ARTIFACT_BONUSES`；新法宝加成由 `fx.bonus` 合并。门槛完整性由 `content.ts` 自检。图标、事件/掉落/锻造/宗门赐宝引用需一并确认 |
| 灵根 / 命格 / 天赋 / 出身 | `roots.json` / `destinies.json` / `talents.json` / `origins.json` | 属性字段与修正结算在 `checks.ts` 等有固定口径；新增稀有命格还受天机段位过滤与 `rebirth-paths.json` 稀有度控制；`assertContentIntegrity` 检查 id 唯一等 |
| 功法 | `techniques.json` | 品阶、层数、熟练度、学习途径、无灵根可学性（体修/引气）等需与 `TECHNIQUE_MASTERY`、`checks.ts` 及技能判定一致；图鉴与轮回免费带走逻辑会自动读取 |
| 地点 | `locations.json` | `id`、名称、描述、`minRealm`、`group`；还涉及 `time-costs.json` 的 `travelMonths`、事件/掉落/场景图/签到/隐藏埋点等引用；`locById` 与内容自检会核对 |
| 敌人 | `enemies.json` | 名册、境界/品阶、战力；斗法/地牢/约战/夺丹/渡劫化身等使用不同表（如 `tribulation.json`、`breakthrough-boss.json`），新增敌人不一定自动进入这些专属表 |
| NPC 与关系 | `npcs.json`、`social-*.json`、`affection.json` 等 | 社交判定、关系事件、立绘资源与对话文本需要同步；这部分 v1.4 扩展文件多，改动前先查 `data.ts` 导出 |
| 数值表/门槛 | `checks.ts`、`action-points.json`、`time-costs.json`、`reincarnation-points.json`、`deviation.json` 等 | 改数值前先搜是否被预览/结算/校验多处引用，保持单一来源；有些迁移与历史测试可能依赖旧值 |
| 其他系统表 | `sect-*.json`、`expedition.json`、`combat-build.json`、`turn-combat.json`、`finale.json`、`deep-paths.json` 等 | 多数为 v1.4 新增扩展，schema 与行为在 `content.ts` 和对应 `actions-batch*.ts`；没有文档说明全貌，需要读源码 |

> 新增静态资源（图片、音频）：`client/src/assets/` 按现有目录放；第三方素材必须补 `sources.md`、设置页「关于」署名与许可信息；AI 生成自有素材也在 `sources.md` 说明来源政策。游戏内图标使用 `game-icons.ts` 的字形路径与授权，不要随意换来源而不更新署名。

### 3. 新增系统或动作

依据当前架构，涉及的关键环节：

1. **定义内容表**（如有）：新增 `server/src/content/<name>.json`，在 `content.ts` 导入、写 Zod schema（多数使用 `z.strictObject`）、接入 `data.ts` 导出，并补跨池完整性自检。
2. **补状态字段**：在 `server/src/state.ts` 的 `GameState` / `Character` 等类型与默认状态中增加字段；在 `savefields.ts` 注册（路径、类型、旧档默认值/工厂）；如为新的顶层字段，还要在 `stores.ts` 的 `STORE_OF_FIELD` 归店，并想清楚是 `PER_LIFE_KEYS`（本世面）还是 persistent 跨世层；若参与轮回，检查 `buildReincarnation` / `reincarnate` 的快照与落定。
3. **写逻辑与动作**：按领域在相应 `actions-*.ts` 中 `defineAction({ description, request: z.object(...), response: ..., handler })`；调用 `loadState` → 守卫（待决事件/路线/渡劫状态、已陨落、行动点/时间/资源）→ 结算（优先复用 `rollCheck`、现有 `applyEffects`、`advanceMonths`、`spendActionPoints`、`checkDeath` 等）→ 写日志 → `saveState` → `toResponse`。新模块要导入 `actions.ts` 并 `...spread` 进 `rawActions`；返回类型尽量沿用 `StateResponse` 或明确 schema。
4. **响应/类型**：若需向客户端暴露新状态，在 `respond.ts` 的 `stateResponse` 与 `toStateResponse` 中整形并补客户端 `client/src/types.ts`；保持 `respond` 的 schema 与动作 `response` 一致，否则运行时会 500。
5. **客户端入口**：在 `client/src/App.tsx` 接线 mutation；在 `GameBoard.tsx` 或具体 Panel 中添加交互；主题/可访问性/安全区遵守现有模式；如需输入限制，同步更新 `client/src/fields.ts` 的手工字段表（当前未接线）或解决 SDK macro 依赖。
6. **随机与日志**：新随机用 `rngForNext(state, "命名流")` 或明确的只读快照种子，避免挤占其他流；日志写清结算数字与依据，便于玩家理解与问题定位。
7. **验证**：本快照无自动测试/回归脚本，至少手动做类型检查、构建与可复现的游玩路径验证，并在 PR 中说明验证方法；如果改动涉及旧存档，请描述迁移方式与测试证据。

### 4. 修改已有规则的检查清单

- 先确认它属于哪条 Q/D 定夺，以及是否被 `checks.ts`、`dice.ts`、`state.ts`、`actions-*.ts`、UI 风险面板、存档默认值、`CHANGELOG` 多处引用。
- 搜源码编号（例如 `Q34`、`U-616`、`#54`）看历史口径与修复原因，避免回退已修 bug（如渡劫/夺丹难度钳制、轮回点静默失效、功法候选错列等）。
- 改数值时同步风险预览与说明文本，确认不会制造数学必败/必成的边界（源码多处用 `rescue`/`钳制` 说明这一点）。
- 若改变存档形状：更新 `savefields.ts` 默认值/迁移，并确保旧档读入不报错；不要只改 `defaultState`。
- 若涉及规则：先在 Issue 讨论；在 PR 描述中引用设计手记/定夺编号，并记得更新 CHANGELOG（里程碑发布时）。

## 五、安全说明与问题报告

[SECURITY.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/SECURITY.md) 的要点：

- 游戏**不收集任何用户数据**：存档只保存在运行机器本地的 SQLite 文件 `./data/game.db`，不向任何服务器上报游戏数据。
- AI 陪跑的 API Key 只存玩家浏览器 `localStorage`；云端请求由服务端仅在单次请求中透传给玩家所选厂商，不落盘、不记日志。**不要公开分享带自己 Key 的浏览器配置文件**，也不要把 Key 贴进 Issue/PR/截图/日志。
- 本地模型（Ollama / LM Studio）由浏览器直连本机地址，Key 不经手服务端。
- **报告渠道**：安全问题请通过 GitHub Issues 报告；涉及敏感细节时，先通过仓库所有者的 GitHub 主页联系，再披露。仓库未提供专门 security 邮箱或 PGP 公钥。
- 内容/来源标注纠错：`sources.md` 说相关作者若认为标注有误，请通过仓库 Issues 联系更正。

## 六、贡献方向与路线图

- 公开路线图见 [docs/roadmap.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/roadmap.md)，但该页未随 v1.4.0 全量刷新：回合制战斗、飞升后篇章、有限挑战等已出现在源码/更新日志中；背包、异步多人、Godot 移植、UI i18n 等仍未见落地（详见 [机制专题](Gameplay-Systems) 与 [路线图与更新日志](Roadmap-and-Changelog)）。
- 更新日志 v1.4.0 记录挂账簇：D-1 永不实施 7 项、背包簇 5 项、工程工具链簇 11 项。工程工具链（如公开回归/内容构建脚本）若回归仓库，是很有价值的贡献方向——但需维护者确认计划与授权。
- 在动手前，建议先在 Issue 说明你想做什么、影响哪些配置/存档字段/界面，并按维护者反馈调整范围；不要基于过时的 README 数字或路线图条目直接断言「未实现」或「必须实现」。

## 七、提交前检查清单

- [ ] 先确认当前快照的 SDK 构建问题是否已解决，或有维护者给出的构建方式。
- [ ] 改动内容时优先改 JSON，未把内容硬编码进逻辑；新增引用能通过 `content.ts` 加载校验。
- [ ] 新增/变更存档字段已登记 `savefields.ts` 并给旧档默认值；顶层字段已在 `stores.ts` 归店；涉及轮回的字段已核对生命周期。
- [ ] 判定/数值改动集中在 `checks.ts` / `dice.ts`，预览与结算同源，未出现必败/必成边界或未处理除零。
- [ ] 已跑 `bun run build` 与 `bun run typecheck`（若环境能运行），并在 PR 中说明结果。
- [ ] 未提交存档、数据库、构建缓存、`.env` 或任何 API Key。
- [ ] 规则层改动先有 Issue 讨论并引用定夺记录；内容/素材新增已更新来源与署名（如适用）。
- [ ] PR 描述包含：改了什么、为什么、如何验证、对旧存档的影响；无测试脚本时给出可复现的手动验证步骤。
- [ ] 涉及剧透的文本/截图/说明注意不要在公开 PR 中无预警泄露主线谜底与结局反转（遵循仓库对玩家体验的尊重）。
