# 快速开始

本页说明如何在本机安装、启动、构建和排障《不喝孟婆汤》的独立开源版，主要依据 [README.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/README.md)、[package.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/package.json)、[server/src/standalone.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone.ts) 与 [client/build.mjs](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/build.mjs)。

> **只做静态核对，没有实际运行。** 在 `c05aa88` 快照中，项目仍有多处 `@hatch/space-sdk` 导入与指向 `/opt/hatch/...` 的锁文件引用，可能导致 `bun install` / `bun run build` 不能开箱成功。请先读下面的「快照构建依赖警告」。

## 目录

- [快照构建依赖警告](#快照构建依赖警告)
- [前置条件](#前置条件)
- [client 与 server 分别是什么](#client-与-server-分别是什么)
- [安装与启动](#安装与启动)
- [打开方式与端口、存档位置](#打开方式与端口存档位置)
- [开发模式与生产构建](#开发模式与生产构建)
- [环境变量与本地设置](#环境变量与本地设置)
- [常见问题与排障](#常见问题与排障)

## 快照构建依赖警告

[README.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/README.md) 和 [docs/architecture.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/architecture.md) 把本仓库描述为已解耦的独立开源版；源码里也确实有独立化的尝试：

- `server/src/platform.ts`：本地复刻 `defineAction` / `isAction` / `Ctx` 等平台契约；
- `client/src/platform-client.tsx`：本地 `spaceQueryClient` 与 `SafeAreaTopScrim`；
- `client/src/fields.ts`：替代 SDK 的 `actionFields` 宏的手工字段表；
- `server/src/standalone.ts`、`standalone/db.ts`、`standalone/ctx.ts`：本地 HTTP 托管、`bun:sqlite` 与上下文。

但静态阅读当前快照会发现：

| 位置 | 观察到的情况 |
| --- | --- |
| `package.json` | `dependencies` 只有 `@tanstack/react-query`、`drizzle-orm`、`react`、`react-dom`、`recharts`、`zod`；**没有声明 `@hatch/space-sdk`** |
| `bun.lock` | 顶层 workspace 名仍为 `hatch-ts-space-__SPACE_SLUG__`，并把 `@hatch/space-sdk` 锁到本地文件 `file:/opt/hatch/skills/spaces/ts-runtime/dist/space-sdk.tgz` |
| `server/src/actions*.ts`、`state.ts`、`respond.ts`、`errors.ts` 等 | 大量文件仍 `import ... from "@hatch/space-sdk"`（`actions.ts` 也从这里导入 `defineAction` / `z` / `Ctx`，并未改用本地 `./platform`） |
| `client/src/App.tsx`、`main.tsx`、`api.ts` 及多个组件 | 仍从 `@hatch/space-sdk/client`、`@hatch/space-sdk/fields` 导入；本地的 `platform-client.tsx`、`fields.ts` 没被这些文件引用 |
| `client/build.mjs` | 只有 `import { buildClient } from "@hatch/space-sdk/build"; await buildClient();`，同样依赖该 SDK |

**这意味着什么**：如果机器上没有 `/opt/hatch/...` 下的 SDK 包或兼容的私有包，按 README 执行 `bun install`、`bun run build`、`bun run typecheck` 可能无法通过；但本 Wiki 没有实际执行命令，不能报告具体报错，也不能断定所有环境都会失败。**修复需要维护者补齐依赖声明/打包 SDK，或把这些导入完成切换到仓库内独立实现**；这超出文档编写范围。请不要靠改源码绕过——本页只如实说明当前快照的风险。

## 前置条件

| 项 | 要求 / 依据 |
| --- | --- |
| 运行时 | **Bun 1.x**（README「需要 Bun 1.x」）。`package.json` 没有 `engines` 字段或 `packageManager` 字段，`bun.lock` 也没有固定运行时版本；`@types/bun` 1.4.2 只是开发类型依赖，不等于硬性版本要求 |
| Node.js | README 与脚本未把 Node 列为运行方式；`start` / `dev` / `build` 都由 `bun` 执行。仅装 Node 是否可行，文档未说明 |
| Git | 克隆仓库需要；也可直接下载源码包。Wiki 本身不要求 |
| 浏览器 | 现代浏览器；客户端使用 React 19、CSS 主题变量、`localStorage`、Web Audio 等。没有列出的最低浏览器版本 |
| 依赖安装 | 需要能获取 `package.json` 中声明的 npm 依赖；快照还依赖上节所述 SDK 问题 |
| 联网与账号 | 本地游戏无需注册账号；AI 陪跑云端选项需要访问所选厂商，本地模型需要本机 Ollama / LM Studio。没有在线游戏服务器也可本地运行（前提是能构建） |

## client 与 server 分别是什么

| 目录 | 角色 | 主要内容 |
| --- | --- | --- |
| `client/` | **前端**：React 单页应用，负责界面、主题、音乐/音效、设置与用户操作 | `client/src/App.tsx`（应用外壳与视图切换）、`MainMenu.tsx`、`GameRules.tsx`、`Creation.tsx`、`GameBoard.tsx`、`ReincarnationPanel.tsx`、`SettingsPage.tsx`、`Encyclopedia.tsx`、各类 Panel、`api.ts`、`settings.ts`、`sfx.ts`、`theme.css`、`assets/`（立绘、场景、事件配图、音乐、音效）、`client/build.mjs` |
| `server/` | **后端/服务端**：Bun 单进程，托管构建后的前端静态文件与 `POST /api/<action>`；承担全部游戏逻辑、内容、校验和存档 | `server/src/standalone.ts`（HTTP 入口）、`actions*.ts`（动作定义）、`state.ts`（状态/存档/核心结算）、`checks.ts` / `dice.ts` / `rng.ts`（判定与随机）、`reincarnation.ts`（轮回结算）、`respond.ts`（响应整形）、`events-base.ts`、`content.ts`、`content/*.json`（全部内容池）、`storage.ts` / `schema.ts` / `savefields.ts` / `stores.ts`、`standalone/`、`ai.ts` |

两者不是两个独立服务：**server 启动后同时提供 API 和 `client/dist/` 的静态站点**。前端通过 `client/src/api.ts` 的类型化客户端调用动作，客户端只做类型导入（`import type { Actions }`），不把服务端运行时（`bun:sqlite` 等）打进浏览器包。

## 安装与启动

仓库文档给出的标准命令：

```bash
bun install
bun run build   # 打包客户端到 client/dist/
bun run start   # 启动服务，默认 http://localhost:4173
```

对应 `package.json` 的 scripts：

| 命令 | 实际执行 | 说明 |
| --- | --- | --- |
| `bun run build` | `bun ./client/build.mjs` | 构建客户端到 `client/dist/`；快照中该脚本导入 `@hatch/space-sdk/build`，见警告 |
| `bun run start` | `bun run server/src/standalone.ts` | 启动单进程服务，托管静态文件 + API；需要先有 `client/dist/` |
| `bun run dev` | `bun --watch server/src/standalone.ts` | 服务端热重载（`--watch`）；客户端改动不会自动重建，README 写明需重新 `bun run build` |
| `bun run typecheck` | `bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json` | 分别检查客户端和服务端；同样可能受 SDK 类型缺失影响 |

> 仓库没有 `test`、`lint`、`format`、`preview`、`e2e` 等脚本。CHANGELOG 提到的自检/回归脚本位于 `scripts/` 的表述，在本次快照中没有对应目录或文件。`bun run dev` 不会启动 Vite 或其他前端 HMR 服务——前端就是由 `bun run build` 打包后再被 server 托管。

## 打开方式与端口、存档位置

- **默认地址**：`http://localhost:4173`。源码中 `const PORT = Number(process.env.PORT ?? 4173)`；启动日志会打印 `http://localhost:<实际端口>`。文档与代码一致，没有猜测其他端口。
- **默认存档**：`./data/game.db`（相对当前工作目录的 SQLite 文件）。源码 `const DB_PATH = process.env.GAME_DB_PATH ?? "./data/game.db"`；首次启动会自动创建目录与 `saves` 表。`data/`、`*.db` 等已列入 `.gitignore`，不会随仓库提交。
- **注意**：`./data/game.db` 中的 `./` 是进程当前工作目录。若在别的目录启动命令、或换了启动方式，可能指向别处；想固定位置请设绝对路径的 `GAME_DB_PATH`。
- **未构建客户端时**：server 对非 API 的 GET 请求会回退到 `client/dist/index.html`；若文件不存在，返回 HTTP 503 文本 `client not built yet — run bun run build first`。所以「打开页面提示未构建」先执行 `bun run build`。
- **API 约定**：`POST /api/<action>`，请求体 `{ "args": ... }`；先按动作的 Zod `request` 校验，再调用 handler，最后用 `response` 校验，成功返回 `{ "data": ... }`，失败返回 `{ "error": "..." }` 与相应状态码。非 POST 的 `/api/` 请求返回 405；未知动作返回 404 JSON；非 `/api/` 的静态请求只接受 GET/HEAD，其余返回 405。
- **存档与设置分开**：源码显示游戏存档（主槽 `game`）、报错记录（`error-logs`）与三个归档槽（`archive-1/2/3`）分不同行保存；浏览器本地设置（主题、字号、动画、声音、AI 连接等）存 `localStorage`，键 `lunhui.settings.v1`。详见 [架构说明](Architecture)。

## 开发模式与生产构建

### 推荐的开发循环（按仓库设计）

1. `bun install` 安装依赖（注意 SDK 风险）。
2. 修改服务端代码：`bun run dev` 监听 `server/src/standalone.ts`，Bun `--watch` 热重载服务端。
3. 修改客户端 `client/src/` 后：另开命令或停止后重新 `bun run build`，刷新浏览器页面。没有「前端热更新」脚本的记录。
4. 提交前运行 `bun run build` 与 `bun run typecheck`（CONTRIBUTING 要求）。
5. 正式本地运行：`bun run build` 后 `bun run start`。`start` 不是另一个「仅预览」命令，它同时提供游戏 API 与静态页面。

### 构建产物

- 前端构建脚本是 `client/build.mjs`，只有调用 SDK 的 `buildClient()` 两行有效代码；README 说明产物在 `client/dist/`（该目录已 gitignore）。
- 服务端由 Bun 直接执行 TypeScript，package 中 `start`/`dev` 没有预编译步骤；`tsc` 仅做 `--noEmit` 类型检查，两个 tsconfig 都继承 `tsconfig.base.json` 的 `noEmit: true` 与 `incremental: true`。

### Windows 环境变量提示

源码通过 `process.env.PORT` 与 `process.env.GAME_DB_PATH` 读取配置；仓库没有提供 `.env.example`，`.env` 已被 gitignore，也没有在源码中另写 dotenv 加载逻辑（Bun 运行时自身是否自动读取 `.env` 以 Bun 文档为准，本仓库未说明）。若需改端口/存档路径，最稳妥的是由启动 shell 注入环境变量，例如 PowerShell 中先 `$env:PORT = "4300"` 再 `bun run start`（这是通用 shell 用法，不是仓库脚本）。

## 环境变量与本地设置

| 名称 | 来源 | 默认 | 说明 |
| --- | --- | --- | --- |
| `PORT` | `server/src/standalone.ts` | `4173` | 监听端口；非数字会得到什么行为文档未说明 |
| `GAME_DB_PATH` | `server/src/standalone.ts` | `./data/game.db` | SQLite 路径；`db.ts` 对 `:memory:` 有专门处理（测试用），否则自动建目录 |
| 浏览器 `localStorage` 键 `lunhui.settings.v1` | `client/src/settings.ts` | 代码默认值 | 主题、字号、动画、声音、选曲、AI 陪跑连接等本机偏好，不进游戏存档 |
| AI API Key | 浏览器本机 | 无 | 云端经服务端透传，不落盘不记日志；本地模型由浏览器直连，不走服务端中转 |

## 常见问题与排障

| 现象/疑问 | 可能原因与处理 |
| --- | --- |
| `bun: command not found` | 未安装 Bun 或不在 PATH；README 要求 Bun 1.x。仓库未给出其他运行时支持 |
| 安装或构建报找不到 `@hatch/space-sdk` / `/opt/hatch/...` | 快照残留平台 SDK 依赖，见开头警告；需要维护者补齐依赖或完成解耦，普通用户不能靠文档步骤消除 |
| 启动后浏览器 503「client not built yet」 | 还没构建前端：执行 `bun run build`，并确认 `client/dist/index.html` 存在 |
| 改了前端代码页面没变化 | `bun run dev` 只监听服务端；重新 `bun run build` 并刷新（必要时忽略缓存） |
| 端口 4173 被占用 | 通过 `PORT` 环境变量换端口；仓库没有自动切换端口的逻辑记录 |
| 换个目录启动后存档「消失」 | 默认存档是相对工作目录的 `./data/game.db`；用 `GAME_DB_PATH` 指向原文件或固定在项目根启动 |
| 打不开、页面报错、按钮无响应 | 源码会捕获页面报错写进报错记录（`getErrorLogs` 等动作，最多 200 条），但仓库没有独立运行的控制台脚本；浏览器控制台与终端日志也可看。不要公开粘贴含 Key 的浏览器配置 |
| 想重置进度 | 游戏内「散功重开」对应 `resetAll`，会用默认状态覆盖主存档；先导出 JSON 或存入归档槽。删除 `data/game.db` 是文件层面的彻底重置，请先确认路径并备份 |
| 导入存档失败 | `importSave` 会校验 JSON 结构，非法会拒绝并说明；请使用游戏内导出的原始 JSON，不要手工改坏结构 |
| AI 陪跑无响应 | 它是可选功能：确认所选厂商/模型/Key 或本地模型服务；本地模型必须由浏览器直连本机地址，服务端中转会拒绝。不配置也能完整游玩 |
| `bun run typecheck` 失败 | 先看是否为 SDK 模块缺失导致；若是代码错误按 tsconfig 严格规则修。没有类型检查之外的测试脚本可用 |
| 手机浏览器能打开吗 | 仓库没有原生 App，源码含移动端布局与安全区处理；需要服务对手机可访问。真机手感与帧率未在仓库验证，见 [FAQ](FAQ) |

## 下一步

- 想看怎么玩：读 [玩法指南](How-to-Play)。
- 想改代码：读 [架构说明](Architecture) 与 [开发与贡献](Development-and-Contributing)。
- 想了解为什么快照与 README 不一致：读 [路线图与更新日志](Roadmap-and-Changelog) 的「版本口径与已知限制」。
