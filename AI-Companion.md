# AI 陪跑指南

> 本页面向两类读者：想给游戏接一个大模型的玩家，以及在使用云端 API Key 前想知道「数据会去哪里」的人。内容来自仓库文档与 `c05aa88`（v1.4.0）快照源码；**没有实际向任何厂商发请求，也没有实测任何模型**，模型是否仍可用、当前计费多少，以厂商控制台为准。

## 一、先弄懂：它是什么、不是什么

《不喝孟婆汤》里有两个都容易被称为「GM」的东西，但职责完全不同：

| 名称 | 负责什么 | 不接 AI 时 |
| --- | --- | --- |
| **规则引擎 GM** | 掷骰、结算修炼/事件/斗法/轮回、记录编年史；所有数值与判定按既定规则执行 | **照常完整运行**，它是游戏本体 |
| **AI 陪跑**（可选第二层） | 在你的游戏页顶部点开后，用你自己的模型做解说、复盘与建议 | 隐藏为可选面板；设置页默认关闭 |

源码对这一点的表述很直接：

- 总开关默认 `enabled: false`。关闭时设置页状态写「当前由规则引擎 GM 陪跑……不连 AI 也能完整游玩」。
- 陪跑面板只做文字对话：`CompanionPanel` 没有调用任何游戏动作来改写进度；它读取当前状态生成摘要，发消息后只显示回复。源码反复注明「只做解说、复盘与建议，不替玩家做决定，也不直接改动存档」。
- 它**不会自动旁白、不会自动替你选事件、不会代掷骰**；你要在游戏内手动打开面板、输入问题或点快捷提问。
- 规则引擎不依赖 AI，云端厂商挂了或 Key 失效，只是陪跑这一问失败；不影响存档与核心玩法。

**界面入口**：进入游戏后，在游戏页顶部页签旁点「AI 陪跑」打开面板。未开启时面板只显示说明和「去设置页开启 AI 陪跑」按钮；开启后才有输入框和三个快捷提问（「复盘一下我这一世的得失」「眼下局势如何，下一步有什么建议？」「我卡在当前境界了，突破有什么讲究？」）。

## 二、支持的提供方与协议

### 1. 实际目录：22 项，不是「只有 18 家」

`client/src/ai-providers.ts` 的 `AI_PROVIDERS_UI` 与服务端 `server/src/ai.ts` 的 `AI_PROVIDERS` 都逐项列了 **22 项**：

- **18 家具名云端厂商**：国产 13 家 + 海外 4 家 + OpenRouter 聚合 1 家；
- **1 个自定义云端入口**：`custom`「自定义 OpenAI 兼容」；
- **3 个本地入口**：Ollama、LM Studio、自定义本地地址。

源码文件头注释写「共 21 项预设」，但数组实际长度是 22；设置页「关于」也用 `AI_PROVIDERS_UI.length` 动态显示，并写「本地模型 3 · 云端厂商 18 · 自定义云端入口 1」。README/CHANGELOG 的「18 家云端 + 本地模型」只点名了 18 家具名厂商，没有单独提自定义云端。**以数组为准。**

> 模型名是**快照里的预设**，不是实时从厂商拉取的目录。源码没有调用 `/models` 探测；带日期或版本号的型号可能已被厂商改名或下线。可点下拉预设，也可手动输入自己账号可用的模型名。

### 2. 18 家具名云端预设

| 分组 | 预设名称 | 默认 Base URL | 默认模型 | 接入要点 |
| --- | --- | --- | --- | --- |
| 国产 | Kimi · 月之暗面 | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` | OpenAI 兼容；Key 形如 `sk-…` |
| 国产 | 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-flash` | OpenAI 兼容；Key 为 `id.secret` 形式 |
| 国产 | 小米 MiMo | `https://api.xiaomimimo.com/v1` | `mimo-v2.6-flash` | 专走 `mimo` 协议：不是 Bearer，而是 `api-key` 请求头 |
| 国产 | 通义千问 Qwen | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` | OpenAI 兼容；百炼 Key |
| 国产 | 阿里云百炼 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-max` | 与千问同一把百炼 Key；此项偏平台口径，可调其上架模型 |
| 国产 | 火山引擎 · 豆包 | `https://ark.cn-beijing.volces.com/api/v3` | `doubao-1-5-lite-32k-250115` | OpenAI 兼容；模型名也可填方舟推理接入点 ID（`ep-…`） |
| 国产 | DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` | OpenAI 兼容；预设另有 `deepseek-reasoner` |
| 国产 | 百度千帆 · 文心 | `https://qianfan.baidubce.com/v2` | `ernie-4.5-turbo-128k` | OpenAI 兼容；Key 形如 `bce-v3/…` |
| 国产 | 腾讯混元 | `https://api.hunyuan.cloud.tencent.com/v1` | `hunyuan-turbos-latest` | OpenAI 兼容 |
| 国产 | 讯飞星火 | `https://spark-api-open.xf-yun.com/v1` | `generalv3.5` | Key 填 `APIKey:APISecret`，用冒号拼接两段 |
| 国产 | MiniMax | `https://api.minimax.chat/v1` | `MiniMax-Text-01` | OpenAI 兼容；Key 形如 `eyJ…` |
| 国产 | 阶跃星辰 StepFun | `https://api.stepfun.com/v1` | `step-1-flash` | OpenAI 兼容 |
| 国产 | 硅基流动 SiliconFlow | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` | 聚合平台；模型名带厂商前缀，预设另有 R1、Qwen |
| 海外 | Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` | `gemini-2.5-flash` | 走 OpenAI 兼容口；Key 形如 `AIza…`；API 计费与 Google AI Pro 会员是两回事 |
| 海外 | xAI Grok | `https://api.x.ai/v1` | `grok-3-mini` | OpenAI 兼容；Key 形如 `xai-…` |
| 海外 | OpenAI | `https://api.openai.com/v1` | `gpt-4.1-mini` | OpenAI 兼容；API 与 ChatGPT 订阅分开计费 |
| 海外 | Anthropic Claude | `https://api.anthropic.com/v1` | `claude-sonnet-4-5` | **唯一非 OpenAI 兼容的具名厂商**：原生 Messages API，`x-api-key` 鉴权 |
| 聚合 | OpenRouter 聚合 | `https://openrouter.ai/api/v1` | `deepseek/deepseek-chat` | OpenAI 兼容；一把 Key 路由多家模型，模型名带厂商前缀 |

各厂商的 `models` 数组还列有若干备选（例如 OpenAI 的 `gpt-4.1`、`gpt-5`、`o4-mini`，Claude 的 haiku/opus 等），完整清单以源码为准。这里只列默认模型，避免把快照型号说成长期有效。

### 3. 自定义云端与本地入口

| 分组 | 预设 | Base URL 默认值 | 模型/协议 | 调用路径 |
| --- | --- | --- | --- | --- |
| 聚合与自定义 | 自定义 OpenAI 兼容 `custom` | 空，**必填** | 模型名自己填；协议 `openai` | **经本机服务端中转**，Key 也随请求透传；适合中转站、自建网关 |
| 本地模型 | Ollama | `http://localhost:11434/v1` | 模型名**必填**，填本机已拉取的模型（界面举例 `qwen3:8b`、`llama3.1:8b`） | 浏览器直连，无 Key |
| 本地模型 | LM Studio | `http://localhost:1234/v1` | 模型名**必填**，填 LM Studio 显示的模型 id；需已加载模型并启动 Local Server | 浏览器直连，无 Key |
| 本地模型 | 自定义本地地址 `localcustom` | 空，**必填** | 任何本机 OpenAI 兼容服务（界面举例 llama.cpp server、vLLM 本地口） | 浏览器直连，无 Key |

本地三档的 `protocol` 是 `local`。服务端动作 `aiTestConnection` / `aiChat` 一旦识别到 `local` 会直接拒绝并说明「服务端中转够不到你本机的 localhost」；设置页和陪跑面板改由 `callLocalAi` 在浏览器里 `fetch`。所以**本地模型不是走服务端代理**，也就不会自动替你解决 CORS。

## 三、如何配置与测试

### 1. 从关闭到可用

1. 打开游戏：主菜单「设置」（游戏内也可从设置页进入），选 **AI 陪跑** 栏。
2. 打开最上方 **AI 陪跑总开关**。不打开时「测试连接」按钮禁用，只提示「先打开上方总开关」。
3. 在「厂商」下拉里按分组选提供方。切换厂商会立即把 `providerId`、`baseUrl`、`model` 覆盖为该预设的默认值；**不会清空已填的 API Key**。
4. 云端：填 API Key（默认密码框，可点「显示」查看，也可点「清除」）；按需改 Base URL 或模型名。本地：确认本机服务已启动，填地址与模型名，不需要 Key。
5. 按需调整思考强度、上下文、是否发送存档摘要、高级参数。
6. 点 **测试连接**，看返回的是延迟、实际请求的 endpoint、模型回复和实际思考映射，还是原始失败信息。
7. 通过后回到游戏页，点顶部「AI 陪跑」提问。设置修改即时生效，并存进本机 `localStorage`，不需要另点「保存」。

### 2. 配置字段与默认值

| 字段（`settings.ai`） | 默认值 | 作用与限制 |
| --- | --- | --- |
| `enabled` | `false` | 陪跑总开关。关闭不删 Key/厂商/模型配置 |
| `providerId` | `kimi` | 22 项目录里的 id；服务端拒绝未知 id |
| `apiKey` | 空串 | 整个应用**共用同一个字段**，不是每家一份；请求 schema 上限 512 字符 |
| `baseUrl` | `https://api.moonshot.cn/v1` | 预设默认，可覆盖（界面注明如走代理/中转）；`custom`/`localcustom` 必填；请求 schema 上限 300 字符 |
| `model` | `moonshot-v1-8k` | 预设或手填；请求 schema 上限 160 字符。云端已知厂商留空时服务端回退到该厂商 `defaultModel`；本地和 `custom` 没有默认模型 |
| `thinking` | `medium` | `low` / `medium` / `high`；映射见下表。本地直连不发送思考强度参数 |
| `contextRounds` | `10` | 界面滑杆 0–50，表示带最近 N 轮对话（一轮＝一问一答） |
| `sendSummary` | `true` | 是否把当前存档摘要附进系统提示；关闭后只发人设和你打的字 |
| `summaryDetail` | `standard` | `brief` 简要 / `standard` 标准 / `full` 详细；设置页有「预览将发送的存档摘要」 |
| `temperature` | `0.7` | 0–2，步长 0.1；界面说明「低则稳重，高则放飞」 |
| `maxTokens` | `1024` | 界面选项 512 / 1024 / 2048 / 4096；`aiChat` 请求 schema 允许 16–8192。Claude 原生思考时服务端会把 `max_tokens` 抬到至少「思考预算 + 512」 |
| `stream` | `true` | **只是把已经拿到的完整回复逐字显示**，不是网络流式，见排错节 |
| `systemPrompt` | 见下 | GM 人设/系统提示，可改、可一键恢复默认；`aiChat` 的 `system` 字段上限 4000 字符 |

默认人设原文（`DEFAULT_SYSTEM_PROMPT`）：

> 你是一位修仙跑团的 GM 陪跑：熟悉轮回、境界与因果。你只做解说、复盘与建议，不替玩家做决定，也不直接改动存档；回答用中文，简洁有仙气，不剧透未解锁的主线。

它只是给模型的提示词，不是硬性内容过滤；模型仍可能说错、越界或剧透，详见后文。

### 3. 思考强度到底发了什么

`server/src/ai.ts` 的 `thinkingExtras()` 只在已知组合上发送参数，测试连接成功时会显示 `appliedThinking`：

| 厂商/模型条件 | 实际附加参数 |
| --- | --- |
| Claude（协议 `anthropic`） | `thinking: {type:"enabled", budget_tokens}`：低 1024、中 4096、高 16384；并相应提高 `max_tokens` |
| OpenAI 且模型名以 `o`+数字或 `gpt-5` 开头 | `reasoning_effort`＝low / medium / high |
| Gemini（任意预设模型） | `reasoning_effort`＝low / medium / high |
| Grok 且模型名恰为 `grok-3-mini` | 只有两档：低档 `low`，中/高档都发 `high` |
| 通义千问或阿里云百炼，且模型名以 `qwen3` 开头 | `enable_thinking`：低档 `false`，中/高档 `true` |
| 火山豆包，模型名含 `seed-1-6` 或 `1-6` | `thinking.type`：低档 `disabled`，中/高档 `enabled` |
| 其他云端组合 | 不发额外参数，提示「没有统一的思考强度参数，由模型自身决定」 |
| 本地模型 | 直连请求不带思考强度字段，测试结果说明「由本地模型自身决定」 |

因此换一个模型名，思考强度可能从「实际生效」变成「仅保存偏好、不发送」；以测试结果和面板回复为准，不要只看下拉选项。

### 4. 测试连接做了什么

- **云端**：`POST /api/aiTestConnection` → 检查厂商 id → 拒绝 `local` → 向厂商发超短对话：用户消息 `ping`，系统提示要求只回「在」，`temperature: 0`、`maxTokens: 64`，并带当前思考档位的附加参数。成功显示耗时、实际 endpoint、回复前 120 字和思考映射；失败显示 `ok:false` 的错误。
- **本地**：浏览器直接向 `${Base URL}/chat/completions` 发同样的 ping，`temperature: 0`、`maxTokens: 64`；成功显示直连耗时、endpoint、回复前 120 字。
- 设置页明示：**测试会消耗极少量额度（本地模型不花钱）**。哪怕只是一句 ping，云端仍可能按厂商规则计费。
- 测试**不检查**模型是否真的适合角色扮演、是否听话、是否支持某个参数；它只验证这一次请求有没有返回可读文本。

## 四、对话如何工作

- 每次发送时，面板把历史整理为最近若干轮，再加当前问题。默认 10 轮；`contextRounds` 越大，请求携带的上下文越多，越可能增加 token 花费。
- 源码取 `maxMsgs = Math.max(1, contextRounds) * 2`，也就是说 **滑杆的 0 档实际仍至少带最近 1 轮（2 条消息）**，与界面提示「0 = 每句都是新话题」有细微出入。
- 请求上限：`messages` 1–100 条，每条 `content` 1–8000 字符。界面输入框 `maxLength` 是 2000；服务端单条上限更宽，但完整系统提示（人设 + 摘要）超过 4000 字符会被 `aiChat` 校验拒绝。
- 云端请求是非流式的 Chat Completions 或 Anthropic Messages。OpenAI 分支取 `choices[0].message.content`；Anthropic 分支拼接 `content` 中 `type === "text"` 的块。成功但取不到文本时，报「厂商返回成功，但没有可读的文本内容（可能模型名不对或响应格式不同）」。
- 对话历史只放在 `CompanionPanel` 的 React 内存状态里。关闭面板或离开再回来，组件会卸载重建，**历史不落盘、不写编年史、不进游戏存档**；想留复盘结论请自行复制。
- `stream: true` 时，收到完整回复后前端每 16 ms 多显示 3 个字符；本地和云端都是「非真流式，呈现层逐字吐字」。它不是 SSE，也不会一边生成一边降低等待。
- 一次请求的超时是 **30 秒**（`AbortController`），测试和对话都一样；超过就报超时。若模型思考很长、网络很慢，即使服务端最终能答，客户端也可能先放弃。

## 五、Key、隐私与数据边界

### 1. AI 配置存在哪里

| 数据 | 存放位置 | 关键事实 |
| --- | --- | --- |
| AI 配置与 API Key | 浏览器 `localStorage`，键 `lunhui.settings.v1` | 与主题、音量等一起序列化为普通 JSON；源码没有加密/脱敏存储，Key 是明文字段 |
| 游戏主存档 | 服务端 SQLite `saves` 表 id=1 | `GameState` 不含 AI Key；AI 对话调用的动作不读写主存档 |
| 服务端中转时的 Key | 单次 HTTP 请求内存/厂商请求头 | `aiCallRequest` 接收后传给 `callAiProvider`，未写入文件、数据库或游戏状态 |
| 报错记录 | `error-logs` 独立槽位 | `actions-ai.ts` 的失败走返回值 `ok:false` 而非抛错，源码注释说明避免把 Key 带进错误日志；不要把「源码没有记录逻辑」理解成「任何代理、抓包工具或浏览器扩展都看不到」 |
| 设置导出文件 | 你下载的 `lunhui-settings.json` | 默认 Key 显示为 `***`（原为空则仍空）；打开「导出时包含 API Key」后是**明文 Key** |
| 游戏存档导出 | 你下载的 `lunhui-save.json` | 只含主存档，不含 API Key，也不含浏览器设置 |

Secret 相关提醒：

- **不要公开分享包含你 Key 的截图**。设置页 Key 输入框有「显示/隐藏」；一旦切到显示，或浏览器窗口被截屏/录屏/共享，屏幕上就是完整明文。
- 不要公开含 Key 的设置导出文件、带本地存储的浏览器配置文件/用户数据目录、开发者工具 Application 面板截图。仓库 [SECURITY.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/SECURITY.md) 也提醒不要公开分享浏览器配置文件。
- 如果怀疑 Key 已泄露：立即去对应厂商控制台吊销/轮换旧 Key，再回来点「清除」并填新的。游戏本身没有替你吊销 Key 的能力。

### 2. 云端请求路线：浏览器 → 本机服务 → 厂商

```text
浏览器设置/面板（Key 从 localStorage 读出）
  → POST /api/aiTestConnection 或 /api/aiChat（请求体含 apiKey）
  → server/src/actions-ai.ts
  → server/src/ai.ts：按协议把 Key 放进 Authorization / x-api-key / api-key
  → 厂商 API → 返回文本 → 浏览器显示
```

- 云端调用**不是浏览器直接连厂商**；Key 会经过运行游戏服务的这台机器。本机服务端在转发期间当然能在内存里看到明文 Key；它的承诺与实现是「只透传、不落盘、不记日志、不进存档」。
- 服务端把请求发到自定义的 `baseUrl`；若你填了代理/中转，**Key 实际是给那个代理的**，不是一定直达厂商官方。请只使用你信任的自建网关或中转。
- 云端厂商会收到你的 Key、模型名、系统提示、带上的对话，以及开启摘要时的存档概况，按其计费与隐私政策处理。这一步超出本仓库控制范围。

### 3. 本地请求路线：浏览器直连你填的地址

```text
浏览器（callLocalAi）
  → POST {你填的 Base URL}/chat/completions，无 Authorization 头
  → 本机 Ollama / LM Studio / 其他 OpenAI 兼容服务
```

- 本地三档不显示 Key 输入框，请求不带 Key；不经过游戏服务端，也**没有交给服务端日志**。
- 但源码没有强制校验本地 Base URL 必须是 `localhost` 或回环地址；`callLocalAi` 只是向玩家配置的 `${baseUrl}/chat/completions` 发 `fetch`。若你手动把本地档地址填成远程主机，内容当然会发往该远程主机。「不出电脑」的前提是你填的确实是本机服务。
- 对话与存档摘要仍会发给你配置的本地服务；若本地服务自身把请求转发到云端，那属于该软件的行为，游戏源码无法验证。

### 4. 到底发送了哪些存档内容

`buildSaveSummary()` 与设置页预览、面板实际发送共用同一套代码。关闭「发送当前存档摘要给 AI」就完全不自动发送；关闭与否都不影响你手动在聊天里说出角色信息。

| 摘要档位 | 自动拼入的内容 |
| --- | --- |
| `brief` 简要 | 角色名、第几世、境界·小阶、年龄与寿元上限、所在地、气血/最大气血、灵力/最大灵力、修为、灵石、业力 |
| `standard` 标准（默认） | 上述全部，再加：出身、灵根、命格、四维、本命法宝及封存状态、功法、天赋、主线碎片 X/总数与是否全解、已历世数、传承点、轮回点；有社交关系时附姓名/关系类别/牵绊数值 |
| `full` 详细 | 上述全部，再取编年史最近 8 条文字；有前尘残片时附其条数 |

发送模式是：`system = 你的 GM 人设 + 摘要`。不想让角色社交关系或近期编年史离开本机，至少别选 `full`，或直接关闭「发送当前存档摘要给 AI」。

### 5. 本地地址限制与 SSRF 检查结论（重要）

源码里能找到的边界只有：

- `providerId` 必须在登记目录中，未知 id 返回「未知厂商」；
- 任何 `protocol === "local"` 的登记项，服务端中转直接拒绝；
- 字段长度上限：`providerId` 40、`apiKey` 512、`model` 160、`baseUrl` 300；请求 30 秒超时；
- 没有看到对云端 `baseUrl` 的协议白名单、域名白名单、私网/回环 IP 封禁或解析后地址复核，也没有看到鉴权中间件。

这意味着：**`custom` 这个「自定义 OpenAI 兼容」入口在服务端登记为云端 `openai` 协议，可填任意 Base URL；具名云端厂商的 Base URL 也允许被覆盖。** 如果游戏服务暴露给不可信的人，对方可以借 `aiChat`/`aiTestConnection` 让本机服务向任意指定地址发 POST 并携带自选的 Key 头，具有 SSRF 风险面；这属于静态源码审计的边界提醒，不代表仓库已确认有被利用漏洞。建议：

- 只在可信本机使用，不要把无鉴权的独立服务直接映射公网或开放给不可信局域网用户；
- 不要把未知来源的「代理地址」填进云端 Base URL，更不要把别人的 Key 发给它；
- 不要用本地入口来要求服务端中转「绕 CORS」——源码会直接拒绝；若需改/加固，请走仓库 Issues（安全问题按 SECURITY.md）。

## 六、常见问题与排错

| 现象 | 依据是什么 | 建议排查顺序 |
| --- | --- | --- |
| 打开面板只看到「陪跑还没有开启」 | 面板先判断 `ai.enabled` | 去设置页打开总开关；不是网络错误 |
| 开了总开关但状态说「还没填 API Key」/「还差模型名」 | `SettingsPage` 状态检查 | 云端补 Key；本地补地址与模型名；`custom` 的两项都必填 |
| 无响应，随后「请求超时（30 秒未响应）」 | 统一 30 秒 `AbortController` | 先用「测试连接」缩小范围；检查网络/代理、端点是否可达；较长回答可先调低思考强度、减少上下文或换更快模型；源码没有自动重试/退避 |
| 云端返回 401 或带鉴权错误原文 | 服务端只回显 `HTTP 状态 + 原始响应前 300 字` | 核对 Key 是否完整、是否复制了空格/引号、是否使用了对应厂商的格式（GLM 的 `id.secret`、星火 `APIKey:APISecret`、MiMo 原始 `api-key`、Claude `sk-ant-…` 等）；到厂商控制台确认 Key 有效、账户有权限。源码没有针对 401 的统一诊断码，原文以厂商为准 |
| 返回 404/400，或「模型不存在」类原文 | 同上，错误由厂商返回；游戏不识别「模型不存在」这一语义 | 确认模型名与 Base URL 属于同一厂商/平台；带厂商前缀、日期、大小写的 ID 要完全一致；预设型号可能已下线，到厂商控制台确认可用模型并手填。不要照抄别家的模型名 |
| 返回成功但没有可读文本 | 解析器只读 OpenAI 的 `choices[0].message.content` 或 Claude 的 `text` 内容块 | 确认选择了正确协议预设（Claude 走原生 Messages、MiMo 走 `api-key`），服务返回的是普通 Chat Completions/Messages 非流式 JSON，模型没有把内容只放在别的字段里；可换预设模型重测 |
| 云端 Base URL 填了完整接口路径仍失败 | 代码会自己追加 `/chat/completions`（Claude 追加 `/messages`） | Base URL 只填到 API 根前缀，例如 `https://api.openai.com/v1`；不要填成 `…/v1/chat/completions`。代理/中转还必须兼容对应的路径、鉴权头、请求体和响应 JSON。仓库没有给出通用代理配置或环境变量说明 |
| 本地测试显示「直连失败：…」 | `callLocalAi` 的 catch 文案列出三类常见原因 | ①本地服务没启动；②地址/端口不对（Ollama 默认 11434、LM Studio 默认 1234，以你实际配置为准）；③页面是 https 而本地是 http 被浏览器混合内容策略拦截。默认本地游戏是 `http://localhost:4173`，若放在 HTTPS 反代后需自行处理，仓库未提供现成 HTTPS 本地模型方案 |
| 本地服务已启动，仍报「Failed to fetch」类错误 | 浏览器跨源 `fetch`；需要本地服务允许页面的来源（Origin） | 页面端口与本地模型端口不同即跨源；本仓库不代理本地模型、也不自动改 CORS 响应。请让本地服务或浏览器侧放行当前来源，具体开关/配置见你所用的 Ollama/LM Studio 等软件文档；本仓库未说明各家配置步骤。这不是填错 API Key |
| 点了“流式输出”仍要等整段生成完才出现 | `stream` 只在收到完整回复后做逐字呈现；请求本身不带 `stream:true` | 网络延迟/首字等待只能靠更快模型、降低思考/上下文等缓解；这不是流式被代理缓冲的问题 |
| 填了很长的自定义 GM 人设后报参数校验失败 | `aiChat` 的 `system` 是可选字符串且上限 4000；人设与自动摘要会拼在一起 | 缩短人设，或关闭摘要/改 `brief`；输入框本身没有 4000 字限制，需自己控制 |
| 返回限流、余额不足等厂商错误 | 400/401/403/429/5xx 都只按原状态与响应摘要显示；游戏没有重试、退避、限额或费用管理 | 到厂商控制台查额度/限流；稍后再试或换模型/厂商。测试也会产生请求，不要连续狂点 |
| 切换厂商后仍显示/发送旧 Key | `pickProvider` 只重置厂商、地址、模型，不清 `apiKey` | 换厂商前先点「清除」，再填新厂商的 Key；不要把 A 家的 Key 误发给 B 家或不受信任的代理 |
| 清浏览器数据或换端口后配置/Key 不见了 | 配置在浏览器 origin 的 `localStorage` | 设置页重新填，或导入事先导出的设置 JSON（默认脱敏导出的 Key 需重填）。游戏进度在服务端，不应随这个一起消失；详见 [存档、导出与本地设置](Save-and-Settings) |

### 费用、内容与可用性的边界

- **云端费用由玩家自付**：源码不含充值、订阅、额度统计、预算上限、费用估算或代付逻辑；测试连接和每次陪跑都可能按厂商的输入/输出 token 计费，高思考档位、更多上下文、更长的回复通常意味着更大开销。具体价格与账单以你的厂商账户为准，本仓库未给出价格表。
- **本地模型不花厂商 API 费**（设置页原话），仍需你自己的硬件、电力和部署成本；本地模型的质量/速度取决于机器与所选模型。
- **生成内容可能出错**：它只是外部模型文本，可能幻觉规则、给出错误建议、误解存档摘要、输出不当内容，甚至无视提示词剧透。遇到规则争议请以游戏内风险预览、[玩法指南](How-to-Play) 与 [机制专题](Gameplay-Systems) 为准；不要把 AI 回复当成官方规则或存档事实。
- **不保证服务可用性**：厂商接口、模型名、定价、隐私条款会变；本快照的目录与映射只是静态实现，没有运行时探测或自动升级机制。

## 七、核对口径与源码索引

- **文档滞后**：[docs/how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md) 末尾仍写「AI 陪跑面板在路线图中」；当前源码已有 `client/src/CompanionPanel.tsx`、游戏页入口及 `aiChat` 中转，面板功能已经落地。这里区分了「源码实现」与「文档声称」，没有做运行实测。
- **目录注释差异**：`client/src/ai-providers.ts` 文件头写「共 21 项预设」，实际数组 22 项；设置页「关于」按实际数组长度显示。
- **流式/上下文小差异**：`stream` 是呈现层逐字，不是真 SSE；`contextRounds=0` 实际最少仍带 1 轮。
- **没有依据的内容**：各厂商当前价目表、限流阈值、具体模型是否支持某思考参数、本地软件具体的 CORS 配置步骤、通用 HTTP/反向代理环境变量行为——仓库文档未说明，本页不把它写成既定事实。

源码与文档依据：[README.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/README.md)、[SECURITY.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/SECURITY.md)、[CHANGELOG.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CHANGELOG.md)、[client/src/ai-providers.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/ai-providers.ts)、[client/src/settings.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/settings.ts)、[client/src/SettingsPage.tsx](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/SettingsPage.tsx)、[client/src/CompanionPanel.tsx](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/client/src/CompanionPanel.tsx)、[server/src/ai.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/ai.ts)、[server/src/actions-ai.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-ai.ts)、[server/src/standalone.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/standalone.ts)。

> 延伸：Key 与配置的备份、换机、清除站点数据后果，见 [存档、导出与本地设置](Save-and-Settings)；遇到配置项不懂，可查 [术语表](Glossary)。
