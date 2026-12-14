# 架构说明

本页从工程视角说明《不喝孟婆汤》如何把「界面、动作、逻辑、内容、存档」分层：一个 React 单页客户端，经普通 HTTP 调用 Bun 服务端的动作层；动作层驱动纯 TypeScript 逻辑核和 JSON 内容池，再经存储抽象读写作战存档。主要依据 [docs/architecture.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/architecture.md)，并逐项对照了当前源码。

> 本 Wiki 没有运行或压测项目；下文的「独立版」既包括文档描述的目标架构，也包括快照实际状态。两者在构建依赖上有出入，见「独立版目标架构与快照现状」。

## 目录

- [总览](#总览)
- [独立版目标架构与快照现状](#独立版目标架构与快照现状)
- [技术栈](#技术栈)
- [一次动作请求的数据流](#一次动作请求的数据流)
- [服务端目录与关键模块](#服务端目录与关键模块)
- [逻辑核：判定、随机、轮回与状态](#逻辑核判定随机轮回与状态)
- [内容池与加载校验](#内容池与加载校验)
- [存档与状态分层](#存档与状态分层)
- [客户端结构与交互](#客户端结构与交互)
- [AI 透传](#ai-透传)
- [当前架构的限制与阅读提示](#当前架构的限制与阅读提示)

## 总览

[docs/architecture.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/architecture.md) 把项目定位为「React + TypeScript 全栈网页游戏」，核心设计是把**逻辑、内容、存档、界面**四层彻底分开：

```text
浏览器：React 单页应用（client/src）
        │  api.<action>(args)  →  HTTP POST /api/<action>  { args }
        ▼
服务端入口：server/src/standalone.ts（Bun.serve 单进程）
        ├─ 静态文件：client/dist/（SPA，非 API 路径回退 index.html）
        └─ 动作层：actions*.ts + actions.ts 汇总表
                 │  Zod request 校验 → handler → Zod response 校验
                 ▼
           纯 TypeScript 逻辑核：state.ts / checks.ts / dice.ts / rng.ts /
                                 reincarnation.ts / events-base.ts …
                 │ 读取
                 ▼
           JSON 内容池：server/src/content/*.json（事件、地点、NPC、法宝…）
                 │
                 ▼
           SaveStorage 抽象（storage.ts）
                 │
                 ▼
           独立版实现：bun:sqlite + drizzle → ./data/game.db 的 saves 表
```

启动命令在 `package.json`：`bun run dev` 运行 `bun --watch server/src/standalone.ts`；`bun run start` 运行 `bun run server/src/standalone.ts`；`bun run build` 运行 `bun ./client/build.mjs`。

## 独立版目标架构与快照现状

README 的「独立版架构」表把托管版依赖替换为本地实现：

| 能力 | 托管版（README 表） | 独立版目标 / 仓库内文件 |
| --- | --- | --- |
| 动作定义与校验契约 | `@hatch/space-sdk` 的 `defineAction` / `z` / `Ctx` | `server/src/platform.ts`：同契约本地复刻（品牌字符串、字段、`isAction` 等） |
| 客户端动作调用 | 平台桥 RPC `createActionClient` | `client/src/api.ts` 计划改走 `fetch`：`POST /api/<action>`；另有 `client/src/platform-client.tsx`、`client/src/fields.ts` 两个本地垫片 |
| 数据库 | 平台数据库（libsql） | `server/src/standalone/db.ts`：`bun:sqlite` + drizzle，`saves` 表形一致 |
| 动作分发 | 平台 worker | `server/src/standalone.ts`：`Bun.serve` 托管静态文件 + 按动作 schema 校验分发 |
| 存档读取 | 平台注入 `ctx.db` | 仍走既有 `SaveStorage` 抽象（`server/src/storage.ts`），只换 `ctx.db` 来源 |

**快照实际接线（静态核对）**：

- 本地平台文件确实存在：`platform.ts` 的 `ACTION_BRAND = "@hatch/space-sdk/action/v1"`、`defineAction`、`isAction`、`Ctx`；`standalone/ctx.ts` 把 `createStandaloneDb` 包装成 `Ctx.db` 并把 `invalidateQueries` 设为单机空操作；`standalone.ts` 从 `./actions` 读取 `Actions` 并建立 `actionTable`，在 `/api/` 分支做 `request.safeParse`、执行 handler、`response.safeParse`，最后返回 `{ data }` 或 `{ error }`。
- 但动作模块（包括 `actions.ts` 本身）仍从 `@hatch/space-sdk` 导入 `defineAction` / `z` / `Ctx`，客户端（`api.ts`、`App.tsx`、`main.tsx`、多个面板）仍从 `@hatch/space-sdk/client` 或 macros 导入；本地的 `platform-client.tsx`、`fields.ts` 没有被引用。
- `client/build.mjs` 导入 `@hatch/space-sdk/build` 的 `buildClient`。`package.json` 未声明 `@hatch/space-sdk`，`bun.lock` 却把该包锁到 `file:/opt/hatch/skills/spaces/ts-runtime/dist/space-sdk.tgz`，workspace 名还是模板占位符 `hatch-ts-space-__SPACE_SLUG__`。
- **结论**：从源码结构看，独立版解耦是半成品/导出快照状态，而不是「无需任何托管依赖即可开箱构建」的已验证状态。详见 [快速开始](Getting-Started) 的警告；这不影响阅读逻辑与内容，但影响复现构建。

## 技术栈

以下版本来自 [package.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/package.json)（不是根据 README 猜测）：

| 层 | 依赖 / 版本 | 用途 |
| --- | --- | --- |
| 视图 | `react` 19.2.5、`react-dom` 19.2.5 | 单页界面与组件 |
| 服务端请求/缓存 | `@tanstack/react-query` 5.100.10 | 客户端查询/变更缓存；`spaceQueryClient` 提供默认 `staleTime` 等 |
| 校验 | `zod` 4.4.3 | 动作请求/响应、内容表结构校验 |
| 数据库 ORM | `drizzle-orm` 0.45.2 | SQLite 访问；`standalone/db.ts` 用 `drizzle-orm/bun-sqlite` |
| 图表 | `recharts` 2.15.3 | 依赖中存在；客户端用于部分可视化面板（未逐一核验组件） |
| 样式 | `tailwindcss` 4.1.13、`tailwindcss-safe-area` 1.3.0、`bun-plugin-tailwind` 0.0.15（dev） | Tailwind 样式、安全区；通过 SDK 构建插件接入 |
| 类型 | `typescript` 5.6.3、`@types/bun` 1.4.2、`@types/react` 19.2.14、`@types/react-dom` 19.2.3 | 类型与构建 |
| 运行时 | Bun（README：1.x） | `Bun.serve`、`bun:sqlite`、`bun --watch`、测试/打包由 Bun 执行 |
| 数据存储 | SQLite 文件 `./data/game.db` | 单表 `saves`：`id` / `payload` / `updated_at` |

包是 ESM（`"type": "module"`），`private: true`，`license: MIT`。没有 Next.js、Express、Vite 或独立前端 dev server 的依赖记录；前端构建由 SDK 的 `buildClient()` 负责。

## 一次动作请求的数据流

以「执行一次修炼」为例（`api.act({ kind: "cultivate", ... })` 的概念流程；具体参数以类型为准）：

1. **客户端触发**：组件通过 `api.<action>(args)` 发起请求（`client/src/api.ts` 用 `createActionClient<typeof Actions>()` 提供类型化代理；快照中实际实现来自 `@hatch/space-sdk/client` 的桥接客户端，目标独立版应走 `POST /api/<action>`）。
2. **HTTP 入口**：`standalone.ts` 只处理 `url.pathname.startsWith("/api/")` 的 POST 请求；请求体解析出 `{ args }`，非法 JSON 返回 400。
3. **动作查找**：按 `/api/` 后的动作名在 `actionTable` 查找；未知动作 404 JSON。`actionTable` 由 `Actions` 对象构造并只收 `isAction(def)` 为真的定义。
4. **请求校验**：`def.request.safeParse(args)`；失败返回 400 `{ error: "invalid args for action ..." }`。
5. **执行 handler**：`await def.handler(ctx, parsed.data)`。handler 通常先 `loadState(ctx)` 读主槽、调用逻辑核修改状态、`saveState(ctx, state)`，再 `toResponse` 整形返回。
6. **响应校验**：`def.response.safeParse(result)`；失败记服务端错误日志并返回 500 `{ error: "response validation failed..." }`。handler 抛错由外层捕获并返回 500 `{ error: message }`。
7. **返回与缓存**：成功 `{ data: checked.data }`；客户端拿到新的 `StateResponse` 后用 React Query 更新界面。`Ctx.invalidateQueries` 在独立版是空操作，单机同页靠动作返回值刷新。

静态文件走另一支：非 `/api/` 且为 GET/HEAD 时，`serveStatic(pathname)` 在 `client/dist/` 下找文件（按扩展名给 MIME）；找不到文件则回退 `client/dist/index.html`；`index.html` 也不存在则 503 提示先构建。

> `api.ts` 的文件头注释写着 `createActionClient` 返回的代理会 POST `{action, args}` 到 `./actions`；结合 `standalone.ts` 的接口可知独立版目标是 `POST /api/<action>` + `{ args }`。快照里客户端仍从 SDK 导入 `createActionClient`，因此这段注释与当前实际桥接实现存在历史残留，阅读时以 `standalone.ts` 的接口为准。

## 服务端目录与关键模块

`server/src/` 的体量很大：既有核心引擎，也有按批次合并的动作模块与内容。以下按职责归类，不要求逐文件记全。

| 文件/组 | 职责 |
| --- | --- |
| `standalone.ts`、`standalone/db.ts`、`standalone/ctx.ts` | 本地 HTTP 入口、静态托管、SQLite 建库、最小 `Ctx` 实现 |
| `platform.ts` | 本地动作契约（`defineAction`、`isAction`、`Ctx`、`ActionsModule` 类型）；与 SDK 同品牌字符串 |
| `actions.ts` | 汇总所有动作模块为 `rawActions`，经 `withErrorLogging` 包装后导出 `Actions`；自身含 `getState`、`setSetting`、`confirmRules`、`resetAll`、报错记录读写等 7 个动作 |
| `actions-play.ts`（约 372 KB） | 日常行动 `act`（修炼/突破/探索/休整/副职等）、渡劫、事件选择、路线节点、旅行、翻格、埋藏/取回、扫图、占卜等 26 个动作 |
| `actions-life.ts`（约 215 KB） | 降生抽选、创建角色、轮回结算准备/选择保留物/降生、点数分配、主动轮回等 32 个动作 |
| `actions-world.ts`、`actions-combat.ts`、`actions-trade.ts`、`actions-craft2.ts`、`actions-board.ts`、`actions-quests.ts`、`actions-goals.ts`、`actions-timed.ts`、`actions-beast.ts`、`actions-legacy.ts`、`actions-dispersal.ts`、`actions-memory.ts`、`actions-ai.ts` | 斗法/社交/经济、切磋地牢约战、交易与工坊、委托板、连环任务、单轮目标、限时帖、妖潮备战、轮回谱系、散功重修、记忆玉简、AI 与导入导出等动作 |
| `actions-batch25.ts` … `actions-batch68.ts`（编号有跳号） | 第 25 批起的扩展动作，每文件通常 1 个聚合动作 + 多 `kind` 分支；覆盖宗门、社交、战斗构筑、世界探索、血脉、读档槽、飞升与挑战等，是源码体量最大的来源之一 |
| `state.ts`（约 987 KB） | `GameState` / `Character` 类型、默认状态、`loadState`/`saveState`、行动点/时间/寿元、事件与战斗引擎、出生与角色构造、读档期派生结算等；`SaveStorage` 的唯一上层调用点 |
| `reincarnation.ts`（约 111 KB） | `memoryOutcome`、`realmMemoryOutcome`、`buildReincarnation`、评级/传承点纯函数、结算快照生成、前尘残片等 |
| `checks.ts`（约 33 KB） | 判定配置表：`DICE_SYSTEMS`、`diceRangeFor`、`rescaleDc`、`BREAKTHROUGH_CHECK`、`COMBAT_CHECK`、`MEMORY_CHECK`、各具名检定等；启动自检配置 |
| `dice.ts`（约 33 KB） | 骰子表达式解析与求值、修正链、连败保底 modifier、结构化 `CheckDetail`、优势/劣势双掷 |
| `rng.ts`（约 17 KB） | `SeededRng`（ARC4-drop 256）、`makeSeed`、状态导出/恢复、加权抽取 `weighted` |
| `events-base.ts` | 事件 schema、稀有度/分桶规则、事件模板（代价/loop/trio/dual/moral 等）与校验、合并加载说明 |
| `content.ts`（约 793 KB）、`data.ts`、`content-manifest.ts` | 从 `content/*.json` 导入并做 Zod 结构校验、导出各类内容常量与派生函数、跨池引用完整性检查；`content-manifest.ts` 校验编译清单版本 |
| `respond.ts`（约 517 KB） | 将完整 `GameState` 整形为面向客户端的 `StateResponse`（权限、派生展示、界面所需字段、部分随机一致性） |
| `savefields.ts`（约 221 KB）、`stores.ts` | 存档字段注册表（旧档默认值、自检）；顶层字段归入 8 个 store 与跨世/本世分层 |
| `storage.ts`、`schema.ts`、`errors.ts` | `SaveStorage` 接口与 Drizzle 实现、槽位映射；`saves` 表 schema；报错记录（独立槽位，最多 200 条） |
| `ai.ts`、`conversion.ts`、`flags.ts`、`gamedict.ts`、`macro-syntax.ts`、`narrative.ts`、`strings.ts` | AI 厂商适配/调用、配额折算、特性开关、文本/叙事宏等辅助 |
| `content/`（约 147 个 JSON，含 `content/events/*.json`） | 全部静态内容与数值配置表：事件、地点、NPC、敌人、法宝、功法、灵根、命格、天赋、宗门、任务、战斗、飞升等 |

动作数量的口径：architecture.md 写「38 个已发布动作」，但 `c05aa88` 的静态源码中共有 **167 处 `defineAction(` 定义**（分布在 58 个 `actions*.ts` 文件，`actions.ts` 自身 7 个），`actions.ts` 还从 `batch25`–`batch68` 等模块逐项展开。38 显然是较早版本的文档数字；运行时的准确注册数量还取决于 SDK `isAction` 与重名覆盖，本 Wiki 未实际启动核对。

## 逻辑核：判定、随机、轮回与状态

- **纯逻辑核**：`state.ts`、`checks.ts`、`dice.ts`、`rng.ts`、`reincarnation.ts`、`events-base.ts` 等不依赖 React 或 DOM；文档称其可直接移植到其他引擎（路线图 Godot 计划）。它们仍依赖 Zod、JSON 配置与 `ctx.db` 类型，但业务结算集中在服务端。
- **配置表驱动判定**：`checks.ts` 声明骰面上下限、基准难度、技能加分、法宝加成与记忆保留公式；`dice.ts` 做实际求值与修正链；`rollCheck` 在 `state.ts`/动作里调用；引擎各系统不再各写一套判定公式（源码注释多处强调「唯一实现点」）。
- **种子化随机**：`SeededRng` 使用 ARC4-drop（初始化后丢弃前 256 字节，避免初始偏差）；种子为可读字符串 `save:<saveId>|life:<世号>|op:<操作类型>|seq:<序号>`；每次判定/抽选用独立实例，绝不覆盖全局 `Math.random`。PRNG 状态导出为 256 字节置换 + `i`/`j`，校验合法后可恢复；部分系统走 `rngForNext(state, "操作名")` 或只读快照种子（如走火轻重、渡劫判定），以保证同存档同操作可复现。源码注释说这正是回归脚本「同种子克隆双跑」可验证的基础。
- **存档入口**：`loadState(ctx)` 从 `GAME_SLOT` 读原始 JSON；空则 `defaultState()`。读入时合并设置默认值、调用 `applySaveFieldDefaults` 补齐旧字段，再运行读档期派生处理（委托板补齐、限时帖到期结算、日常委托刷新、法宝门槛对齐等）。`saveState` 序列化后写入槽位。
- **字段注册表**：新增可持久化字段必须在 `savefields.ts` 登记路径、类型与旧存档默认值；模块加载时自检重复登记、缺父路径等，非法立刻抛错。`loadState` 注释说除设置合并与旧结算结构失效外，其余缺省补值全部由注册表驱动，因此旧存档能自动迁移。
- **store 分区**：`stores.ts` 把顶层字段归入 `skills` / `inventory` / `quests` / `hud` / `dialog` / `world` / `vm` / `session` 八个 store；`PER_LIFE_KEYS`（`character`、`birthDraw`、`birthBoost`、`lifeAlloc`、`birthBoons`、`reincarnation`、`preReincarnationSnapshot`）是本世/结算面，其余顶层字段视为 persistent 跨世层；`serializeStores` 只做只读分区投影。存档本体仍是一段完整 JSON 字符串，不是分表存储。
- **派生而非硬存**：不少值（骰面上下限、部分门槛、当前行动年份、状态标记）由属性/境界/配置表现算；PRNG 状态与关键快照则落盘。读档期会做幂等的派生补齐（如 `ensureCommissionBoard`、`ensureDailyBoard`、`syncArtifactGate`），结果随下一次存档写入持久化。

## 内容池与加载校验

- **位置**：`server/src/content/*.json`，另有 `content/events/{generic,rare,regional,city,sect}.json`。`content/compiled-manifest.json` 记录版本与逐文件行数/哈希；快照中版本为 `2026-12-04.b61`。`content-manifest.ts` 在加载时只核对清单存在、`version` 可读、`files` 非空，并把版本号下发；逐文件哈希对账需另跑 `scripts/contentbuild.ts --check`，但该脚本不在本次快照中。
- **装载方式**：`content.ts` 使用静态 `import ... with { type: "json" }` 导入各表，经 Zod 结构校验（多为 `z.strictObject`）与跨池引用自检（地点、NPC、功法、灵根、命格、法宝门槛、分桶归属等）后导出类型化常量；`data.ts` 做一层命名导出/查表函数。
- **内容增长可见于清单**：仅列举几个 2026-12-04 编译清单条目：`artifacts.json` rows 29、`action-points.json` 2、`affection.json` 24、`annual-events.json` 2、`calamity-chain.json` 10；`content/` 下共 142 个顶层 JSON、含 `events/` 共 147 个 JSON（静态文件计数，其中 `daily-events.json` 等可能后来改为其他结构，以实际导入为准）。
- **事件分桶**：`events-base.ts` 注释定义确定性分桶规则——最高选项难度 ≥110 为稀有 `rare.json`；否则单地点按青云山门→`sect.json`、临渊坊市→`city.json`、其余→`regional.json`；多地点非稀有→`generic.json`。合并顺序固定为通用 → 稀有 → 地区 → 城市 → 宗门；放错文件加载即报错。注释中的「80 条 / 各桶数量」是早期口径，当前 JSON 实际条目更多（见 [机制专题](Gameplay-Systems)）。
- **改内容只改 JSON**：CONTRIBUTING 与设计手记都强调优先改配置表而非硬编码；但修改后需通过加载校验，若涉及编译清单与哈希还需重新编译（脚本未在本快照提供，需向上游确认）。

## 存档与状态分层

### 表结构与槽位

`server/src/schema.ts`：

```ts
export const saves = sqliteTable("saves", {
  id: integer("id").primaryKey(),
  payload: text("payload").notNull(),
  updatedAt: integer("updated_at", { mode: "timestamp_ms" }).notNull(),
});
```

`standalone/db.ts` 用 `bun:sqlite` 打开 `GAME_DB_PATH`（默认 `./data/game.db`，`:memory:` 不建目录），`PRAGMA journal_mode = WAL`，并执行与平台迁移等价的 `CREATE TABLE IF NOT EXISTS saves (id integer PRIMARY KEY, payload text NOT NULL, updated_at integer DEFAULT ... NOT NULL)`；Drizzle 实例传回给 `Ctx`。

`storage.ts` 的 `SLOT_ROW_IDS` 是槽位名与行 id 的唯一登记处：

| 槽位名 | saves 行 id | 内容 |
| --- | ---: | --- |
| `game` | 1 | 游戏主存档（整档 JSON 字符串） |
| `error-logs` | 2 | 服务端/页面报错记录，与游戏存档互不覆盖 |
| `archive-1`、`archive-2`、`archive-3` | 11、12、13 | 多存档归档槽：整档快照副本 |

`SaveStorage` 只有 `write/read/list/remove` 四个异步方法，**存储层只收发不透明 JSON 字符串，不解析游戏数据**；槽位注册自检（非空、唯一、正整数、双向映射一致）在模块加载时运行。未登记槽位 `read` 返回 null、`remove` 为空操作、`write` 抛错。

读写行为：`write` 先查全表找 id，存在则 `update ... where id = rowId`（限定本行），不存在则 `insert`；`read` 按 id 取 `payload`。归档槽的 `stash/restore/remove` 在 `actions-batch60.ts`，`restore` 写前校验 payload 形态、坏档不动主槽。

### 持久化生命周期

- **主存档范围**：`GameState` 顶层包括设置、当前角色、降生抽选、前世列表 `lives`、编年史 `log`、前尘残片 `fragments`、主线进度、跨世货币/池、世界月历、妖潮/量劫、宗门/家园/关系账、飞升/挑战、报错快照 `preReincarnationSnapshot` 等大量字段。新增顶层字段要同时更新 `GameState`、`defaultState`、`savefields.ts` 注册表，并在 `stores.ts` 的 `STORE_OF_FIELD` 归店（注释要求「新增顶层字段必须先来这里归店」）。
- **迁移**：旧档缺字段由 `applySaveFieldDefaults(GAME_SLOT, parsed, ...)` 按注册表补默认值；设置项合并默认值在前、存档值覆盖；限时帖/日常委托时钟有 `migrateTimedClock`、`migrateDailyClock` 等专门换算，避免旧档直接判超时/连刷。旧档结构不兼容字段由注册表或专项逻辑处理，非法数据在读取路径上尽量安全降级（例如报错记录 parse 失败回空）。
- **导出/导入**：`exportSave` 直接读 `GAME_SLOT` 原始字符串（无存档时返回 `defaultState()` JSON）并带 `exportedAt`；`importSave` 校验结构后写入槽位并按现行规则迁移读入，非法结构拒绝并说明。导出不包含报错记录与 API Key。README 称此格式可与 Muse 托管版互通、进度可迁移；这是文档记录，本 Wiki 未实际与托管版互导验证。
- **重置**：`resetAll` 创建 `defaultState()` 并写回主槽。源码描述为「散功重开：清空角色、前世、编年史、前尘残片与遗藏，设计树回到已定稿状态」。

## 客户端结构与交互

- **入口**：`client/index.html` 提供根元素；`client/src/main.tsx` 从 `[data-generated-space-root]` 挂载 React，包在 `QueryClientProvider`（`spaceQueryClient`）与 `.hatch-space-root[data-hatch-space-root]` 容器内，以应用移动端安全区与视口规则。快照中 `spaceQueryClient` 依旧从 `@hatch/space-sdk/client` 导入，`platform-client.tsx` 是未接线的本地版本。
- **应用外壳** `App.tsx`：视图状态 `menu`、`setup`、`game`、`rules`、`encyclopedia`、`settings`；启动先停主菜单，新游戏先规则设定并确认锁定再进创建，进入游戏后才显示底部导航。持有 `game-state` 查询、错误上报（运行时错误、未处理 Promise 拒绝、查询/变更失败）、桥接失败重试、动作失败页面提示与全局 busy 悬挂提示。
- **主要组件**：`MainMenu.tsx`（水墨主菜单）、`GameRules.tsx` + `tree-data.ts`（19 条规则展示/设定）、`Creation.tsx` 与 `BirthDrawPanel.tsx`、`GameBoard.tsx`（游戏盘主界面，体积最大）、`ReincarnationPanel.tsx`（结算与降生）、`SettingsPage.tsx`、`Encyclopedia.tsx`、`ChronicleTimeline.tsx`、`EventModal.tsx`、`PointsAllocator.tsx`，以及玩法面板：`SectWorldPanel.tsx`、`ExpeditionPanel.tsx`、`DeepPathsPanel.tsx`、`GrowthPathsPanel.tsx`、`CrossLifePanel.tsx`、`CompanionPanel.tsx`、`FinalePanel.tsx`、`TechniquesPage.tsx`、`KnowledgeCodexPage.tsx` 等。
- **视图状态与数据**：所有游戏进度来自动作返回值；主题/字号/动画/声音/AI 连接等本机偏好存 `localStorage`（`client/src/settings.ts`，键 `lunhui.settings.v1`）。`sfx.ts` 管 Web Audio 音效、环境音与 BGM 层；`game-icons.ts` 内嵌 Game-icons 路径；`assets/` 存本地图片、立绘、音乐与音效。
- **主题**：CSS 变量 + Tailwind 4；浅色/深色/跟随系统三档，`theme.css` 引入 `tailwindcss-safe-area`；组件中使用安全区 env padding、响应式宽度与悬浮按钮。

## AI 透传

- **可选**：未配置 AI 也能完整游玩；AI 陪跑是设置页的附加连接，相关动作为 `aiTestConnection`、`aiChat`（`actions-ai.ts`），`ai.ts` 定义厂商适配与调用。
- **云端**：18 家厂商预设。Key 只在单次请求里由服务端透传给玩家选的厂商，服务端不落盘、不记日志、不进存档；失败走返回值 `ok=false` 而非抛错，避免报错记录带入 Key。Key 本体存浏览器 `localStorage`。
- **本地模型**（Ollama / LM Studio）：由浏览器直连玩家本机地址；服务端中转 `protocol=local` 时直接拒绝并说明「服务端够不到 localhost」。
- **边界**：SECURITY 声明不收集任何用户数据，存档只在本地 SQLite，不向其他服务器上报游戏数据；使用云端 AI 时玩家输入会发送给自己选的厂商，这是可选功能的必要数据流。

## 当前架构的限制与阅读提示

1. **构建依赖未完成解耦**：文档目标与实际 imports/锁文件不一致，是当前复现、开发、贡献的第一风险（见开头）。
2. **文档数字滞后**：动作 38 vs 静态 167；事件、法宝、地点等数量前后不一；路线图对回合制/飞升的判断也旧。以源码 + CHANGELOG 为准。
3. **巨型文件与批处理模块**：`state.ts`、`actions-play.ts`、`respond.ts`、`savefields.ts` 等数万行量级，`actions-batch25`–`batch68` 以批次累积；阅读时先找导出函数、Zod schema、动作 `description` 与顶部注释块，它们记录了规则口径与 U-/Q 编号。
4. **测试/构建工具不完整**：快照无 `scripts/`、无测试脚本；CHANGELOG 提到的回归脚本/内容编译脚本不在仓库中。不要假设 CI 或自动测试可一键运行。
5. **桌面/移动验证范围**：源码有移动布局与安全区适配，但更新日志明确标注真机触摸手感与帧率未验；`npm install` 之外的部署形态（Docker、反向代理、HTTPS、多用户托管）仓库未说明。
6. **独立版 vs 托管版同步**：roadmap 说托管版是开发主线，本仓库在里程碑节点同步发布；快照 `v1.4.0 — snapshot sync part 7/7` 是同步批次产物，可能保留部分同步/导出残留，应以仓库当前状态为准。
