# 存档、导出与本地设置

> 这是一页「别把档弄丢」的实操手册。范围：v1.4.0（`c05aa88`）独立版源码 `server/src/storage.ts`、`schema.ts`、`standalone/db.ts`、`savefields.ts`、`stores.ts`、`actions-ai.ts`、`actions-batch60.ts`、`client/src/settings.ts`、`SettingsPage.tsx` 及 README/FAQ/CHANGELOG。只做静态核对，没有启动服务、执行备份或实测导入。

## 一、30 秒速查：东西到底存哪

| 对象 | 位置 | 谁在管 | 清除/覆盖后果 |
| --- | --- | --- | --- |
| 游戏主进度 | 运行机器 SQLite `saves` 表 `id=1`，槽名 `game`；默认文件 `./data/game.db` | 服务端每次动作落盘 | 导入存档、从归档读回、散功重开都会覆盖主槽 |
| 三个归档槽 | 同库 `id=11/12/13`，槽名 `archive-1/2/3` | 设置页「多存档槽」手动存入/读回/清空 | 存入会覆盖该归档；读回覆盖主槽；清空只删归档 |
| 报错记录 | 同库 `id=2`，槽名 `error-logs`，最多 200 条 | 服务端/客户端错误上报 | 与游戏进度分开；散功重开保留 |
| 主题、字号、音量、选曲、AI 陪跑配置 | 浏览器 `localStorage` 的键 `lunhui.settings.v1` | 浏览器按站点 origin 保存 | 清站点数据/换端口/换浏览器或设备会丢这套设置；**不是游戏进度** |
| 云端 API Key | 同一个 `localStorage` JSON 的 `ai.apiKey` | 浏览器明文保存 | 不进 SQLite、不进存档；清站点数据会消失，散功重开不会动它 |
| 存档备份 | 设置页导出下载 `lunhui-save.json` | 你自行保管 | 只含导出当时的主槽；不含归档槽、报错记录、API Key |
| 设置备份 | 设置页导出下载 `lunhui-settings.json` | 你自行保管 | 默认 Key 脱敏；开启含 Key 后导出文件是明文钥匙，务必自己保管 |

一句话：**进度在服务端数据库，偏好和 Key 在浏览器。**两者生命周期不同，排错前先分清是哪一种「没了」。

## 二、SQLite 文件与槽位

### 1. 路径只由 `GAME_DB_PATH` 决定，与 `PORT` 无关

独立入口 [server/src/standalone.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone.ts) 启动时读取：

- `PORT` 默认 `4173`，只决定网页/API 监听的端口；
- `GAME_DB_PATH` 默认 `./data/game.db`，决定 SQLite 文件；相对路径**相对启动进程的当前工作目录**，不是相对脚本位置或 `server/` 目录。

[standalone/db.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone/db.ts) 对普通路径会 `mkdirSync(dirname(path), {recursive:true})` 自动建上级目录，用 `bun:sqlite` `new Database(dbPath, {create:true})` 打开；对特殊的 `:memory:` 不建目录，数据只在进程内存，退出即没，适合测试不是正常存档。启动成功后终端打印 `存档：<DB_PATH>`，可用来核对当前进程究竟打开了哪个相对/绝对路径。

`DB_PATH` 在模块加载时读取一次；改了环境变量要重启服务才生效。**换端口本身不会搬库存**；但浏览器访问地址变了，`localStorage` 属于另一个 origin，可能出现「进度还在、主题/Key 却像重置」。如果看不到进度，先核对启动目录与 `GAME_DB_PATH`，不要急着覆盖文件。

### 2. 表结构：一行一个槽，整档塞进一个字符串

[server/src/schema.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/schema.ts) 的 Drizzle 声明与独立建表 SQL 对应：

```sql
CREATE TABLE IF NOT EXISTS saves (
  id integer PRIMARY KEY,
  payload text NOT NULL,
  updated_at integer DEFAULT (cast((julianday('now') - 2440587.5)*86400000 as integer)) NOT NULL
);
```

- `payload` 是整份 `GameState` 的 JSON 字符串；游戏进度不是每个角色/每个槽各一张表。
- `updated_at` 是毫秒时间戳；首次 insert 用默认当前时间，更新时由存储层写入 `new Date()`。
- 数据库打开后执行 `PRAGMA journal_mode = WAL;`，即**实际启用了 WAL 日志模式**；备份注意事项见后文。
- `saves` 里没有单独的「存档版本号」列。旧档兼容依赖 `loadState()` 迁移，不靠切换表结构。

### 3. 槽位登记表

[storage.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/storage.ts) 的 `SLOT_ROW_IDS` 是唯一登记处：

| 槽位名 | 行 id | 内容 | 写入入口 |
| --- | ---: | --- | --- |
| `game` | 1 | 主存档整档 JSON | `saveState()`；导入、读回、重置也写它 |
| `error-logs` | 2 | `ErrorStore {seq, logs}`，最多 200 条的诊断旁路 | 服务端/页面错误上报；`clearErrorLogs` 清空 |
| `archive-1` | 11 | 手动归档快照 1 | `saveSlots({kind:"stash"})` 覆盖写 |
| `archive-2` | 12 | 手动归档快照 2 | 同上 |
| `archive-3` | 13 | 手动归档快照 3 | 同上 |

`write` 按登记 id 判断：已有行就 `update ... where id=rowId`，没有就 `insert`，不会无 `where` 地把别的槽一起覆盖；未登记槽写入直接抛错，读取返回 null，删除为空操作。`list()` 按登记顺序列出当前存在的槽。`error-logs` 和归档槽不包含在游戏存档导出里。

## 三、主存档什么时候写

本作没有「定时每 N 分钟自动保存」或单独的「保存主存档」按钮；它是**动作驱动的自动保存**：

1. 会改变进度的动作一般 `loadState(ctx)` 读主槽 → 修改内存状态 → `saveState(ctx, state)` 把整份状态写回 `game`；
2. 首次角色创建 `createCharacter` 落定并保存角色；之前只在客户端抽选，`confirmRules` 的注释明确「创建角色不做保存」，退出创建不保存半成品；
3. 日常修炼、探索、事件选择、交易、社交、宗门、轮回结算、读碑/确认下一世等动作成功后各自保存；失败/被拦截时是否写提示日志由动作决定，但不会因此清空原档；
4. `saveState()` 写盘前还会补呈现排队的年度/妖潮事件、快照随机流位置；读档时的一些派生结算（如到期限时帖、日常委托补板、法宝门槛对齐等）先在内存完成，随后续任一动作存档时落盘；
5. 只读动作如 `getState`、`exportSave`、`listSaveSlots` 不负责把主槽改成新内容；`exportSave` 只读取 `GAME_SLOT` 原始字符串。AI 的测试/对话也不写游戏存档；
6. 归档「存入」和「读回」会写存档槽，并给当前主档追加一条提示日志；它们不推进游戏时间，但属于手动存档操作，不是定时备份。

因此：**关掉页面不会丢已经成功的动作；但失败/未提交的界面输入不会变成存档。**例如未发送的提问、未确认的弹窗、AI 对话历史，都不是进度。

## 四、三个归档槽：真正的游戏内「手动存档」

入口：设置 → 存档 → 多存档槽。每次进入存档栏会调用 `listSaveSlots`，显示每个槽「空」或「角色名 · 第 N 世 · 已历 N 世」。操作定义在 [actions-batch60.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-batch60.ts)。

| 操作 | 实际行为 | 风险等级 | 建议 |
| --- | --- | --- | --- |
| **存入** `stash` | 读取当前主槽的**原始整档字符串**，写进所选 `archive-N`，覆盖该槽旧档；同时在主档追加一条「已存入归档槽」提示 | 中：会覆盖该归档原有快照，且界面没有单独的二次确认 | 覆盖前想保留旧归档，先把它读回或导出；想稳妥可先导出 JSON |
| **读回** `restore` | 先确认主档仍可读，再校验归档 payload 含 `character`、`settings`；通过后把归档整档写回主槽，再经 `loadState` 以当前版本规则迁移读入并保存；空档/坏档不动主槽，只记提示 | 高：会用归档覆盖你**此刻的全部主进度**，当前未另存的进度无法从归档找回 | 读回前：①先把当前进度存入另一个归档槽，或导出 JSON；②再点「读回」；③在行内确认「确认读回」 |
| **清空** `remove` | 删除该归档行；主档进度不变，只追加一条「归档槽已清空」提示 | 中：归档内容立即删除，无可恢复确认；主档不受影响 | 确认槽号；不要把归档当成唯一备份 |

归档槽与主槽、报错记录行 id 不同，互不覆盖；但三个归档槽只各存**一份**，后续 `stash` 是覆盖而非追加。`preReincarnationSnapshot`（轮回结算前自动保存的一份快照）是轮回归档/纠错机制，不是第四个手动槽，正常轮回后会被清掉，不能替代你自己备份。

## 五、导出与导入主存档

### 1. 导出（低风险，建议常做）

1. 设置 → 存档 → 游戏存档 → **导出存档**。
2. 浏览器下载 `lunhui-save.json`。内容来自 `exportSave`：返回主槽 `game` 原始 JSON 字符串；`exportedAt` 时间戳在响应里，下载保存的主体是这份 JSON。若主槽从未写过，动作会返回 `defaultState()` 的 JSON，那只是空档模板。
3. 自己复制到另一块盘/可信位置。导出**不包含**：三个归档槽、报错记录、浏览器设置、AI 配置或 API Key。它包含游戏规则 `settings`、角色、前世、编年史、跨世进度等主档内容。

### 2. 导入（高风险：直接覆盖主槽）

1. **先导出当前主存档**，或把当前进度存入一个不准备用的归档槽；导入不会自动替你备份旧主档。
2. 设置 → 存档 → **导入存档（覆盖当前）**，选 `.json` 文件。
3. 服务端 `importSave` 先 `JSON.parse`，再检查是否为对象、含 `settings` 段（其值类型为对象）、且 `log` 必须是数组。请求 JSON 字符串长度上限是 **3,000,000 字符**（schema 限制）。校验失败会在写库前抛错并说明，界面显示在存档栏消息里。
4. 校验通过后先写主槽原始 payload，再 `loadState` 按当前版本迁移读入，最后 `saveState` 规范化保存并把状态返回界面。导入完成后页面切换到导入的进度。
5. 导入是游戏存档，不是设置：不会改你的主题、AI Key 或本地偏好；反过来，「导入设置」也不会改游戏进度。

**常见导入失败原因**：文件不是合法 JSON；不是《不喝孟婆汤》的存档（缺 `settings`）；缺少 `log` 数组（源码举过残缺档曾被拒绝的例子，缺编年史的文件会被当场拒绝）；文件被手工改坏；超过大小上限；选成了 `lunhui-settings.json`；读文件/网络/服务端抛错。请用游戏内「导出存档」得到的原始文件，不要手工拼字段。README 称此 JSON 格式与 Muse 托管版互通，本 Wiki 没有连接 Muse 实测互导。

## 六、散功重开（`resetAll`）：风险最高

入口：设置 → 存档 → 散功重开（清空存档）。默认「散功三级确认」开启：

1. 点「散功重开（清空存档）」；
2. 出现确认行，点「确认散功」；
3. 弹窗要求**输入「不后悔」三个字**，按钮才解锁；再点「确认散功」才执行。

若把 `game.resetTripleConfirm` 关掉，只剩「点按钮 → 一次普通确认」；误触代价很高，不建议为省两步而关闭。服务端的 `resetAll` 本身没有额外确认参数，保护全在客户端流程。

| 会被清掉/重置 | 不会被清掉 |
| --- | --- |
| 角色、全部前世 `lives`、编年史 `log`、前尘残片、前世遗藏、跨世进度与当前规则锁定等——整个主槽写成 `defaultState()`；规则回到初始默认设定 | 三个归档槽；报错记录 `error-logs`；SQLite 文件本身及归档槽；`localStorage` 里的主题、音量、AI 配置/API Key；你已导出的 JSON 文件 |

所以它更像是「把主槽重置成新档」而不是删数据库。**它无法在游戏内撤销**：成功后界面回主菜单；想恢复只能导入事先导出的 JSON，或从另一个归档槽读回（读回也会覆盖当前空档）。执行前最稳的顺序：导出主档 → 把想保留的进度存入一个归档槽 → 再散功。若失败，界面会说明失败可重试，不要连续盲目操作；先确认服务仍在且数据已备份。

## 七、备份、恢复与 WAL 注意事项

### 方案 A：游戏内导出 JSON（最省事，适合日常与换版本前）

- **操作**：设置 → 存档 → 导出存档，保存 `lunhui-save.json`；恢复时导入。
- **覆盖范围**：只保主槽，不保归档/报错/设置/Key。
- **优点**：跨平台、可读、可由游戏自身校验导入；与运行中的 SQLite 文件读写解耦。
- **风险等级**：导出低；导入高（覆盖主槽）。不要把唯一备份留在同一块即将重装/损坏的盘。

### 方案 B：复制 SQLite 文件（完整保数据，操作要停服）

源码启用 WAL（`PRAGMA journal_mode = WAL`）。WAL 模式下，运行中的新写入可能暂存在主库旁的 `-wal` 日志文件里，并非所有数据时刻都已经合并进 `game.db` 单文件。因此：

1. **正常停止正在运行的游戏服务**（关闭终端/进程），不要再有动作写库；
2. 找到启动日志打印的 `DB_PATH`，或你设置的绝对 `GAME_DB_PATH`；
3. 最稳妥是复制**整个数据目录**（默认 `data/`）；至少复制 `game.db`，并检查同目录是否还有 `game.db-wal`、`game.db-shm`——如果存在，一并原样复制，不要只拿走运行中的主文件。快照源码没有提供在线热备接口或自动备份策略，本 Wiki 也没有在真实运行库上做热拷贝试验；
4. 恢复：先停服务，另存当前整个数据目录以防万一，把备份文件（及对应 sidecar）放回目标路径，或用 `GAME_DB_PATH` 指向备份副本；再启动，核对角色/归档是否可见；
5. 数据库备份包含归档槽与报错记录，但**不包含**浏览器 `localStorage` 的偏好/Key。要完整迁移操作环境，还要导出设置或手动记录配置。

### 操作风险分级

| 操作 | 等级 | 说明 |
| --- | --- | --- |
| 导出存档 / 导出脱敏设置 | 低 | 只读取；注意下载文件的保管位置 |
| 存入空归档槽 / 另存副本 | 低→中 | 空槽低；覆盖已有槽前先确认旧内容 |
| 切换端口前备份 localStorage 配置 | 低 | 设置/Key 跟 origin 走，见后文 |
| 导入存档、读回归档 | 高 | 覆盖当前主槽，先导出/另存 |
| 散功重开、关闭三级确认 | 极高 | 主档重置，游戏内不可撤销 |
| 运行中只复制主库单文件当唯一备份 | 高（不推荐） | 源码启用 WAL，可能漏掉尚未合并的写入；停服后复制整个数据目录或旁文件更稳 |
| 手工编辑 SQLite 或存档 JSON | 高 | 仓库没有支持手工改库的工具；结构损坏时 `loadState` 可能退回默认状态 |

## 八、浏览器本地设置：`lunhui.settings.v1`

[client/src/settings.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/settings.ts) 用**一个键**保存一份版本化 JSON：`AppSettings {version: 1, ai: {...}, game: {...}}`。`App.tsx` 的 `updateSettings` 每次变更都调用 `saveAppSettings`；修改即生效并写入浏览器本机，不进 SQLite。

### 1. `game`：显示、操作与声音偏好

| 键 | 默认值 | 含义 |
| --- | --- | --- |
| `theme` | `"system"` | 主题：`system` 跟随系统 / `light` 浅色 / `dark` 深色 |
| `fontScale` | `"standard"` | 字号：`small` / `standard` / `large` / `xlarge`（实际缩放 0.92 / 1 / 1.08 / 1.16） |
| `animations` | `true` | 界面动画（骰子滚动、卡片淡入、呼吸光环等） |
| `autoScrollTop` | `true` | 新一世自动回到页面顶部 |
| `resetTripleConfirm` | `true` | 散功重开是否启用「按钮→确认→输入不后悔」三级确认；关闭只剩一次确认 |
| `sfxEnabled` | `true` | 音效总开关；关闭不再加载音效文件 |
| `sfxVolume` | `50` | 音效音量 0–100 |
| `ambientEnabled` | `false` | 按地点环境音，默认关 |
| `musicEnabled` | `true` | 背景音乐开关；关闭停止播放、不加载音乐文件 |
| `musicVolume` | `50` | 音乐音量 0–100；老存档沿用存量值不强制覆盖 |
| `masterVolume` | `70` | 主音量 0–100；实际音量＝主音量×各自音量（环境音走音效通道） |
| `musicTracks` | `menu: "bgm-menu"`、`explore: "bgm-explore"`、`cultivate: "bgm-cultivate"`、`battle: "bgm-battle"`、`settle: "bgm-settle"` | 五个场景各选一首曲库 id，或 `"random"` 随机轮换 |

### 2. `ai`：陪跑配置（含 Key）

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 陪跑总开关 |
| `providerId` | `"kimi"` | 提供方 id |
| `apiKey` | `""` | 云端 API Key，明文；本地模型不使用。各厂商共用这一个字段 |
| `baseUrl` | `"https://api.moonshot.cn/v1"` | 接口地址前缀 |
| `model` | `"moonshot-v1-8k"` | 模型名 |
| `thinking` | `"medium"` | 思考强度 `low` / `medium` / `high` |
| `contextRounds` | `10` | 最近对话轮数，滑杆 0–50 |
| `sendSummary` | `true` | 是否附当前存档摘要 |
| `summaryDetail` | `"standard"` | 摘要 `brief` / `standard` / `full` |
| `temperature` | `0.7` | 0–2 |
| `maxTokens` | `1024` | 单次回复上限；界面档位见 [AI 陪跑指南](AI-Companion) |
| `stream` | `true` | 仅前端逐字呈现，非真流式 |
| `systemPrompt` | 内置 GM 人设 | 可自定义；默认值见 [AI 陪跑指南](AI-Companion) |

更细的字段含义、厂商名单和隐私边界见 [AI 陪跑指南](AI-Companion)。

### 3. 读取、失效与隐私模式

- `loadAppSettings()`：没有该键、JSON 解析失败或读取抛错 → 返回默认配置；成功则 `mergeSettings` 用默认值补齐缺少的 `ai`/`game` 字段，`musicTracks` 还逐场景补齐；`version` 强制为 1。已存值（例如老玩家音量）不强制覆盖。
- `saveAppSettings()`：写入失败会被 `catch` 静默吞掉，注释明确「设置仍在内存里生效」。源码**没有**专门检测隐私/无痕模式并弹警告的逻辑。
- 因此若浏览器禁用/限制 `localStorage`（某些隐私模式或存储配额异常）：当前标签页里仍可能表现为设置生效，但刷新/重开后不持久，Key 也可能需要重填；若读取也失败，则显示默认设置。具体隐私模式行为由浏览器决定，本仓库未说明，也没有服务器端偏好备份兜底。
- `localStorage` 按**scheme + host + port 的 origin** 隔离。换成 `http://localhost:4300`、`http://127.0.0.1:4173`、HTTPS 或另一个浏览器/配置文件，通常就读不到原来那套设置和 Key（服务端存档另算）。
- 明文 Key 的风险、含 Key 截图与外发设置文件的注意事项，请直接读 [AI 陪跑指南](AI-Companion) 的隐私章节。

### 4. 单独导出/导入本地设置

入口：设置 → 存档 → 设置文件。它管的是浏览器偏好和 AI 配置，不会改 SQLite 存档。

1. **导出设置（默认安全）**：`includeKey` 默认关，下载 `lunhui-settings.json`；有 Key 时写成 `"***"`，没有则空。页面下方「查看当前设置 JSON」也永远按脱敏展示。
2. **导出时包含 API Key**：必须先手动打开开关；下载文件里是**明文 Key**。屏幕和文件内容都属于敏感数据，别发群里、别贴 Issue、别存公共网盘。
3. **导入设置**：选 `.json`；`importSettingsJson` 要求顶层是对象且含 `ai` 段，否则报错。导入会合并默认值并立即应用、写回 `localStorage`。若导出的脱敏 Key 为 `"***"`，导入时会被置为空串，**需要重新填写真实 Key**。
4. 设置 JSON 可能包含你的自定义人设、模型名与代理地址等配置，即使脱敏也不建议公开分享。

### 5. 清浏览器数据会怎样

| 动作 | 对游戏存档（SQLite） | 对本地设置/Key | 说明 |
| --- | --- | --- | --- |
| 清浏览器「缓存的图片和文件」 | 不会删 | 通常不影响 `localStorage` | 源码管不到浏览器清理策略；不要把「缓存」与「站点数据」混为一谈 |
| 清此站点的 `localStorage`/Cookie 等站点数据 | 不会删（数据库在服务端机器，不在浏览器站点存储里） | 设置丢失，AI Key 消失 | 进度仍在原 `GAME_DB_PATH`，重新打开页面可由服务端读回 |
| 使用无痕/隐私窗口 | 服务端能读到同一库（若服务可访问） | 可能只在本次会话有效，关闭即没；源码未专门检测 | 不建议用来长期保存 AI 配置 |
| 删除服务端 `data/` 或整个 `GAME_DB_PATH` | 会丢主档、归档、报错记录 | 不影响浏览器设置/Key | 管理员手动动文件；游戏内「归档/导出」可能一起没，先备份 |
| 点「散功重开」 | 主档重置为默认 | 不影响 | 与清数据库文件不同，见第六节 |

## 九、跨版本兼容与旧档迁移

源码采用「整档 JSON + 字段注册表 + 专项迁移」，不是数据库 schema 迁移：

1. `loadState()` 读取主槽：找不到行返回 `defaultState()`；有数据先解析 JSON、检查 `settings` 存在，再 **`{...defaultSettings(), ...parsed.settings}`** 合并规则设置默认值。
2. `applySaveFieldDefaults(GAME_SLOT, parsed, ...)` 按 [savefields.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/savefields.ts) 登记顺序，只对值为 `null`/`undefined` 的字段用工厂补默认；已有值不改写。注册表有顶层字段、角色嵌套字段、各种扩展状态；报错槽 `error-logs` 共用该机制。
3. 还有注册表之外的专项：`migrateTimedClock`（旧按年计限时帖换算为天序、保留剩余时间）、`migrateDailyClock`（旧 `dayAge` 对齐累计月）、`migrateTechProgressLayers`（旧功法 `prof` 按比例换层数点）、旧轮回 `originChoices` 结构失效重抽、法宝门槛对齐封存、量劫/时代/妖兽之乱按旧档已有进度定位等。完整条目见 [路线图与更新日志](Roadmap-and-Changelog) 的迁移注意。
4. 规范读入成功后，新格式通常在**下一次动作保存、导入后立即保存、读回归档后保存**时写回主槽；只是打开页面不会自动把数据库重写成新格式。

风险提醒：

- 迁移代码处理的是「旧字段缺失/旧口径」，不是万能修复损坏 JSON。`loadState()` 外层有 `try/catch`，解析/迁移途中出现异常会**返回 `defaultState()`**。界面这时可能看起来像新档；原始主槽字符串未必立刻被覆盖，但若你继续动作，后续保存可能把默认状态写回主槽。遇到这种情况应**先停服务、复制整个数据目录留存**，不要点散功或开始新游戏，再排查备份/报错记录。
- 没有看到面向「新档降级到旧版本」的兼容保证；跨大版本或新旧代码混跑前，先导出 + 复制数据目录双备份。设置 JSON 的 `version:1` 也不是游戏存档版本。
- 导入、读回归档也会走 `loadState`，因此同样有迁移/降级默认值的可能；只导入来源可信、版本明确或自己的备份。

## 十、常见问题：操作步骤与风险

### 1. 换了端口/启动目录，存档「消失」了

- **先分清**：若只改了 `PORT`、工作目录和 `GAME_DB_PATH` 没变，服务端进度不应消失；最常见是换了访问 origin 导致主题/Key 等本地设置看起来重置。若换了目录或在别处启动，默认 `./data/game.db` 指到了新位置，真的会读到空库。
- **操作（低风险排查）**：停旧服务前记下启动日志打印的 `存档：…`；新启动时把 `GAME_DB_PATH` 设为旧库的**绝对路径**，或回到原工作目录启动；仍是原数据库文件则进度会读回。想让本地设置/Key 跟过去，提前在旧地址导出设置，再在新地址导入并重填 Key。
- **不要**为了「找回」而在新空库上导入不明备份或反复启动多个写同一库的实例；先确认文件位置。

### 2. 清缓存/清站点数据会不会丢档

- 进度不丢：主档在运行机器的 SQLite，不在浏览器缓存。若你是把服务部署在别处、用手机浏览器访问，清手机浏览器数据仍不动服务器库。
- 本地设置与 Key 可能丢：清除该站点的本地存储/站点数据后需要重填；可用事先导出的脱敏设置恢复偏好并重填 Key。清理浏览器缓存选项是否包含 localStorage 取决于浏览器，源码无法控制。

### 3. 手机换设备怎么迁移

- **只是换一台手机/浏览器访问同一个仍在运行的本地服务**：存档在服务端库，新设备打开同一服务地址即可读同一进度；但主题/Key 等 `localStorage` 不会跨设备，需要在新浏览器重配。`localhost` 指各自设备本机，手机不能靠 localhost 访问电脑服务，需要服务对手机可达（部署方式仓库未说明）。
- **把游戏服务/存档搬到另一台电脑**：先在旧机导出主档 JSON（或停服复制整个数据目录，连同 WAL sidecar）；在新机启动服务后导入 JSON（覆盖新机主档）或放回数据库并设 `GAME_DB_PATH`；再在新浏览器重配偏好/Key，或导出设置（脱敏默认不含真实 Key）导入后补 Key。没有账号/云同步/自动跨设备迁移功能。
- **风险等级**：同服换浏览器低；搬迁导入/覆盖数据库高，先保留旧机与原库。

### 4. 导入失败怎么办

- 看设置页存档栏的 `✕ 导入失败：…` 消息（或用原始导出行对照）。优先重新导出，确认文件还是合法 JSON、是 `lunhui-save.json` 而不是设置文件、含 `settings` 与 `log`、未超过 3,000,000 字符、文件未被编辑或截断；仍失败就保留原文件，用停服复制数据库方案，不要反复导入不同残档覆盖主档。
- 网络断开时导入可能未完成；先备份再用只读方式确认当前进度，不要急着重试。

### 5. 重置/散功后后悔了

- 游戏内没有通用撤销键。若之前存入过归档槽：设置 → 存档 → 多存档槽 → 对目标槽「读回」并确认，可把主槽恢复为归档时的状态（会覆盖当前进度）。若有导出 JSON：导入它。两者都没有：只能从第三方备份/文件系统快照恢复 `game.db` 及其 WAL，仓库没有内置恢复工具。
- 预防优于补救：大操作前「导出主档 + 存入另一个归档槽」；不要关闭散功三级确认。

### 6. 设置文件导入成功但 Key 没了

这是设计行为：默认脱敏导出会把 Key 写成 `***`，导入时识别为占位符并置空。重新在 AI 陪跑栏填真实 Key，确认总开关与模型后再测试。详见 [AI 陪跑指南](AI-Companion)。

### 7. 找不到 `.db` 文件或给管理员反馈时

默认路径相对启动目录，不是仓库根目录的固定绝对位置。看服务启动日志、询问启动者 `GAME_DB_PATH`/工作目录；不要公开上传整个数据库或浏览器配置来求助：数据库含你的角色记录，浏览器配置/localStorage 还可能含 API Key。报错记录可通过服务端诊断动作读取，但同样可能含本地路径/堆栈，公开前先审阅脱敏。

## 十一、源码与文档索引

- 存储与数据库：[storage.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/storage.ts)、[schema.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/schema.ts)、[standalone.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone.ts)、[standalone/db.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone/db.ts)、[errors.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/errors.ts)
- 读写、迁移与归档：[state.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/state.ts)、[savefields.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/savefields.ts)、[stores.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/stores.ts)、[actions-batch60.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-batch60.ts)、[actions.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions.ts)
- 导出/导入与 AI 隐私：[actions-ai.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-ai.ts)、[client/src/settings.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/settings.ts)、[client/src/SettingsPage.tsx](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/SettingsPage.tsx)、[client/src/App.tsx](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/App.tsx)
- 文档：[README.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/README.md)、[SECURITY.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/SECURITY.md)、[CHANGELOG.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CHANGELOG.md)、[docs/architecture.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/architecture.md)

> 延伸阅读：[快速开始](Getting-Started)（安装/端口/环境变量）、[架构说明](Architecture)（存储分层）、[路线图与更新日志](Roadmap-and-Changelog)（迁移历史与版本差异）、[AI 陪跑指南](AI-Companion)（Key 与云端/本地数据流）。
