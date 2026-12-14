# 机制专题

本页把《不喝孟婆汤》的主要系统拆成「是什么 / 规则 / 玩家策略 / 对应文档」，面向想系统理解规则或审阅实现的读者。来源包括 [docs/how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md)、[docs/design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md)、[docs/architecture.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/architecture.md) 与 `c05aa88` 源码。

> **口径说明**：本页没有实际运行游戏。文档与源码冲突时，以当前快照源码为准并标明；只出现在 `docs/roadmap.md`、没有源码落点的条目标为「规划中」，源码存在但文档仍在路线图中的会单独指出。涉及主线谜底与结局的内容仅保留结构，**涉及结局，谨慎阅读**。

## 目录

- [一、版本与证据口径](#一版本与证据口径)
- [二、轮回结算与评级](#二轮回结算与评级)
- [三、记忆封印与死法保留](#三记忆封印与死法保留)
- [四、传承点、本命法宝与轮回保留](#四传承点本命法宝与轮回保留)
- [五、境界、修为、属性与判定骰](#五境界修为属性与判定骰)
- [六、事件、探索与时间系统](#六事件探索与时间系统)
- [七、突破、渡劫与走火入魔](#七突破渡劫与走火入魔)
- [八、斗法：从单次掷骰到回合制](#八斗法从单次掷骰到回合制)
- [九、世界事件与长线系统](#九世界事件与长线系统)
- [十、主线、飞升与结局入口（剧透保护）](#十主线飞升与结局入口剧透保护)
- [十一、已落地与规划中对照](#十一已落地与规划中对照)

## 一、版本与证据口径

- **默认规则**：以下没有特别说明时，指新游戏规则设定页的推荐值（Q1–Q18 + Q34）。规则可以改，改后整局锁定。
- **源码位置**：逻辑核心在 `server/src/`；内容表在 `server/src/content/`；界面在 `client/src/`。`server/src/state.ts`、`actions-play.ts`、`reincarnation.ts` 等文件很大，包含许多扩展系统；本页优先讲主线规则，再列出扩展。
- **数据规模差异**：README 与设计文档仍沿用早期数字；快照 JSON 静态条目数已经增长。差异见下表，不代表全部条目都进入当前存档的可用池（还受解锁、分批、版本钉住等过滤）。

| 内容 | 文档常见口径 | 快照 JSON 静态条目数 |
| --- | --- | --- |
| 探索事件 | 80 条（README/多处注释） | `events/*.json` 合计 **124** 条（generic 46、rare 7、regional 41、city 6、sect 24） |
| 本命法宝 | 28 件 | `artifacts.json` **29** 条 |
| 地点 | 12 处（design-notes/architecture 部分段落）；15 处（README v1.1+） | `locations.json` **15** 条 |
| 灵根 | 10 种（含无灵根） | `roots.json` **11** 条 |
| 天赋 | 24（design-notes） | `talents.json` **22** 条 |
| 功法 | 10 门（历史注释） | `techniques.json` **12** 条 |
| 出身 / 命格 / NPC / 敌人 | 36 / 18 / 12 / 10 | 一致：36 / 18 / 12 / 10 |
| 动作数量 | 38 个（architecture.md） | 源码静态检索 `defineAction(` **167** 处，分布于 58 个 `actions*.ts`（含 `actions.ts` 的 7 个；未运行时核验） |

## 二、轮回结算与评级

**是什么**：一世结束后，由 `prepareReincarnation` / `reincarnate` 触发，`buildReincarnation` 生成一次结算快照；评级、发点、候选池、记忆判定都在这一处派生。

**规则**

- **评级分数**：`buildReincarnation` 中 `gradeScore = 境界序号×4 + 小阶序号 + floor(累计修为/400) + 关系分折步 + 重逢分折步`；阈值 S ≥14、A ≥9、B ≥5，其余 C。`state.ts` 的 `lifeGrade` 给出不含关系/重逢的基础版同公式。
- **轮回点**：按评级从 `reincarnation-points.json` 发放 S 6 / A 4 / B 3 / C 2；本世新收集碎片分档追加 1→1、2→2、3→3、5→5。旧余额保留，归入 `state.reincarnationPoints`。
- **传承点**：`legacyPointsBreakdown` = 境界点（境界序号×2）+ 阶段点（小阶序号）+ 评级加成（S/A/B/C=4/3/2/1）+ 法宝加成（达门槛法宝的 `fx.legacyBonus`，走火不入）。另有遗憾、任务清单、天机等独立入账来源。
- **死因与评级塑形**：评级可抬下一世出身/灵根候选下限；横死会压低出身候选上限（`rebirth-paths.json` 的 `gradePaths` 等）。
- **一次性与快照**：`prepareReincarnation` 会在结算前自动保存一份 `preReincarnationSnapshot`，供结算出问题时恢复（同世只存第一份，正常轮回后清除）；有 `u-xxx` 扩展均基于本世真实记录。

**玩家策略**

- 评级不只看修为：多结善缘与故人重逢也会折入评级；但轮回点的主要来源仍是境界、小阶与累计修为。
- 死亡前不用「清空背包式」焦虑：结算界面会列出合法候选；但要提前准备——例如想要的本命法宝必须本世已持有且境界达门槛，功法要修到精通才能免费带走。

**对应文档**：[how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md)、[design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md)、[reincarnation.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/reincarnation.ts)、[reincarnation-points.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/reincarnation-points.json)。

## 三、记忆封印与死法保留

**是什么**：轮回主题的核心机制。`checks.ts` 的 `MEMORY_CHECK` / `memoryChanceFor` 计算保留率，`reincarnation.ts` 的 `memoryOutcome` 掷 d100，`reincarnate` 据此写入「上一世清晰/封印」与前尘残片。

**规则（默认 Q12 严格版）**

| 死因/加成 | 保留率 |
| --- | ---: |
| 寿终坐化（死因含寿元/坐化） | 30% |
| 战死（死因含陨落） | 10% |
| 横死或其他 | 0% |
| 境界加成 | 每高 1 个境界序号 +5% |
| 天赋「宿慧深种」 | +10%（若拥有） |
| 镇魂类法宝（如镇魂塔） | 达到门槛后按 `fx.memoryPct` 再加百分点（按当前快照口径） |
| 上限 | 50% |

- 判定：`rng.int(1,100) ≤ round(chance×100)` 即保留上一世记忆；未通过则上一世也被封印，只余前尘残片。**更高更早的世不会因一次判定全部清晰，记忆是分层的。**
- **走火入魔例外**：死因含「走火入魔」直接返回保留率 0，且本命法宝碎裂、赎回的法宝也不带走；之后是否以「残魂形态」等形态降生属于附加设定，不会把记忆捡回来。
- **规则覆盖**：Q3 选「只留记忆」则必保留（修为清零）、选「只留法宝」则必封印；Q7 改选「按境界判定」会覆盖 Q12（坐化全留、元婴以上全留、筑基/金丹七成、炼气四成；上限 100%，同样吃镇魂法宝加成，走火仍全失）。默认推荐下执行 Q12。
- **额外锚**：源码还可见全记忆机会、劫力攒满保一次、玉简/生死簿等扩展通道；它们不改基础概率，只提供一次性的改判或额外残片。

**玩家策略**

- 想留记忆，尽量不要以走火入魔收尾；坐化基础三成高于战死一成，但坐化通常意味着寿元耗尽，是否值得取决于你当世的收益。
- 境界越高，保留率越高；但 50% 封顶，不能指望必过。真正稳定的跨世资产是轮回点、传承点、图鉴、主线碎片和达门槛法宝。

**对应文档**：[design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md) Q12/Q35、[checks.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/checks.ts)、[reincarnation.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/reincarnation.ts)。

## 四、传承点、本命法宝与轮回保留

**是什么**：三层货币与结算赎回体系。`design-notes.md` 明确「三层货币，分工不混用」。

| 货币 | 作用 | 是否跨世 |
| --- | --- | --- |
| 轮回点 | 开局分配到四维、买开局强化、重抽天赋/灵根候选、在世淬体等 | 永久保留 |
| 传承点 | 轮回结算时赎回装备/功法/遗藏/道体命格等，或付功法入门价 | 余额永久保留 |
| 灵石 | 当世交易、买丹、洞府、矿材等 | 死后清零，新世固定 50 |

**规则**

- **轮回点花费**（`reincarnation-points.json`）：属性 1 点/点、单项上限 10；重置天赋与灵根候选 3 点。强化四项：生机灌体（2 点，气血上限 +30）、灵泉润脉（2 点，法力上限 +30）、延寿金光（3 点，寿元 +25%）、天道馈赠（2 点，开局灵石 +120）。在世分配由 #60 修复起即时生效。
- **本命法宝**：默认第一世没有；首次轮回起可带走本世实际持有的一件。法宝按功能强度分使用门槛，未达门槛封存、达境自动解封；可通过锻造（炼器等级+境界双门槛）、探索掉落、宗门晋升、委托奖励等获得。只有本世真正持有的那件进入候选，未达门槛的条目标 `locked` 不可选。走火入魔魂飞魄散时法宝碎裂，法宝候选失效。
- **功法保留**：本世所学功法进传承点赎回池（按品阶定价）；知识图鉴里曾精通的功法可免费带走一门（`selectFreeTechnique`）；图鉴中往世学过但未精通的功法可花传承点赎回或按「入门价」取得重练资格。无灵根下一世会拦截引气类，仅可带体修类。
- **道体命格**：上一世命格可固定价赎回，赎回则下一世沿用该命格、不再另掷；不赎则散去。
- **遗藏/道具**：可埋下宝物给后世取回；结算也有遗藏/道具候选，埋点与天意有关。未了因果纳入待办。
- **继承抉择（U-065）**：部分存档/扩展提供三选一：只带天赋、只带修为、只带法宝；选定其一会关闭其余通道，法宝赎回价按规则退还。默认常规轮回不要求做此抉择。
- **extras**：`reincarnation-extras.json` 还可见金手指、传承 perk、掉落保留、通天塔、存活年数折永久属性点、生死簿勾名等扩展，由 `buildReincarnation` 按条件生成；它们不是 README 主线三条刻度的替代。

**玩家策略**

- 轮回点不要只无脑堆一个属性：单项上限 10，且四维失衡有负面状态；机动、神识、机缘常被低估。
- 传承点有限时先保「下一世能立刻形成战力或长期复利」的东西：达门槛的本命法宝、关键功法、能围绕构筑的道体命格；不要把点数花在下一世带不了的临时资产上。
- 本世想带的法宝必须尽早拿到并修到门槛以上；若打算以走火收尾，不要投资本命法宝传承。

**对应文档**：[design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md)、[actions-life.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-life.ts)、[reincarnation.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/reincarnation.ts)、[artifacts.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/artifacts.json)。

## 五、境界、修为、属性与判定骰

**是什么**：`checks.ts` 集中声明判定配置；`dice.ts` 是表达式解析、modifier 链和结构化掷骰；`rng.ts` 是确定性伪随机；`state.ts` 驱动角色数值与行动结算。

**规则**

- **境界**：默认经典九境，每境四阶；各境基础寿元/HP/MP 在 `realms.json`（如炼气 120 岁、60 HP、50 MP；渡劫 6000 岁、780 HP、1600 MP）。
- **四维**：战力 `might`、神识 `sense`、机缘 `fortune`、体魄 `body`。灵根、命格、出身、天赋、法宝等会调整四维；属性天赋（剑骨天成等）每个给对应检定 +6；副职天赋每个给对应副职检定 +12；承世玉每层给所有检定 +2（`CHECK_CONFIG`）。
- **分系统骰面与动态上下限**（Q34，取代旧 d150）：

| 系统 | 基础骰面 | 下限（`lo`） | 上限（`hi`） |
| --- | --- | --- | --- |
| 斗法/决斗/复仇 | d20 | `1 + floor(战力/5)` | `20 + floor(战力/2)` |
| 突破 | d100 | `1 + 境界序号×2` | `100 + 机缘` |
| 探索 | d80 | `1 + floor(机缘/5)` | `80 + floor(机缘/2)` |
| 副职 | d60 | `1 + 副职等级×3` | `60 + floor(神识/2)` |
| 社交 | d40 | `1 + floor(好感/10)` | `40 + floor(机缘/2)` |
| 宗门差事 | d50 | `1 + 宗门位阶序号×2` | `50 + floor(体魄/2)` |
| 记忆保留 | d100 | 百分比口径 | 直接与保留率×100 比较 |

- **相对难度**：难度以 d150 基准标尺声明，掷骰时经 `rescaleDc` 等概率重标到当前骰面；撑起骰面的属性被吸收，不再重复进固定修正。因此同境界同属性的成功率与旧时代一致，境界涨时敌手/事件档位也同步上涨，避免高境界碾压低档。
- **相对差距示例**（源码常量）：斗法难度 `70 + 敌手境界×18 + 敌手战力`；突破基准 `118 + 境界×6`（守心天赋 −10、师父护法 −8 等）；社交按 NPC 境界每境 ±8；探索有 `FATE_TIER` 对高品阶事件加难、机缘部分抵消；副职基准炼器 95 > 炼丹 92 > 垂钓 88 > 灵田 80。
- **判定公式**：总值 ≥ 难度成功，难度 ≤0 自动成功；胜势差 = 总值 − 难度，用于奖惩浮动。支持优势/劣势双掷（2 颗取高 L / 取低 H）。
- **属性共鸣**：四维最高/最低比 ≤1.6 为「四象共鸣」（修炼 +5%，探索可能触发共鸣奇遇）；≥2.5 为「灵力失衡」（可触发灵力暴走待决事件并留 6 个月「灵力紊乱」：修炼 −10%）；中间平稳。暴走伤害钳制、不致死。
- **修为门槛**：`60 + 境界序号×45 + 小阶序号×15`；修为达到门槛才能尝试下一小阶/大境界。

**玩家策略**

- 骰面下限让你「下限不低」，上限让高属性有更高天花板；但难度同步增长，提升关键属性与情境修正同样重要。
- 均衡四维避免灵力失衡；想利用共鸣，则四维尽量贴近。
- 探索遇高难度事件时，机缘既能提高骰面上限、又能抵消一部分品阶差；高机缘角色更适合探索。

**对应文档**：[design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md)「判定」节、[checks.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/checks.ts)、[dice.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/dice.ts)。

## 六、事件、探索与时间系统

**是什么**：以月为最小时间单位、以年行动点做年度预算；内容侧由事件牌堆、路线、探索模式、年度事件、委托/任务、世界事件共同构成。

**规则**

- **时间**：`time-costs.json` 定义 `monthsPerYear: 12`，降生初始月计入累计月份，年龄由累计月份推导；行动推进月份，寿元按月结；限时帖按天/月、日常委托按月刷新、年度事件按年，均依赖同一时钟。
- **行动点**：`action-points.json` 年度上限 40；修炼 20、探索 10、突破 15、副职 12、宗门差事 12、斗法 6、社交 6、旅行 4、休整 0；跨年刷新，耗尽后只能做免费动作。
- **事件牌堆**：每世 `shuffledEventDeck` 洗一副新牌堆，从通用/稀有/地区/城市/宗门分桶加权不放回抽取；事件按版本/解锁过滤。探索结算默认走 d80；选项可带明码代价、加圈、三选一、双解法、道德分叉等模板，加载时做结构自检。
- **探索形态**：地点探索（15 个地点，各自密度、隐藏埋点、掉落、境界门槛）；五层分叉路线（每层从战斗/精英/事件/商店/休息选不同节点）；随机探索三模式（各独立事件池）；3×3 翻格探索（3 个月 + 10 行动点，源码描述金丹解锁）。
- **探索纵深/高危**：同一地点连续探索增加纵深档（浅/中/深），提高战斗与际遇难度，同时提高通用正向收益倍率；高危区域（如万兽山脉等）的致命际遇失败可按横死处理，但撤退无损。
- **世界大事件**：年度事件（`annual-events.json` 记录 8 个事件、大奖概率 30% 等）；百年妖潮；本世时代；量劫链；借势拦路；观摩灵宝。参见下一节和第九节。
- **目标与支线**：单轮目标（候选可放弃无惩罚）、委托板（最多同时 3 个，无时限）、连环任务（3 条链，整链限时、可分支）、限时帖（双倒计时）、日常委托、签到、封印之蛋。
- **随机性**：`rng.ts` 用 ARC4-drop 256 的 `SeededRng`，种子形如 `save:<id>|life:<世号>|op:<类型>|seq:<序号>`；PRNG 状态可导出/恢复并随存档保存；不用全局 `Math.random`。

**玩家策略**

- 行动点按年预算：先留出探索/旅行/社交的份额，再决定修炼几次；休整免费，别让气血与伤势拖死节奏。
- 事件有明码代价时先看清付不付得起；见好就收型事件每一圈收益落袋，但失败按该圈放大后的后果结算，贪多要有底线。
- 同一地点连续探索是「风险与收益同涨」的加注，适可而止；换地点/轮回会重置纵深。

**对应文档**：[how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md)、[time-costs.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/time-costs.json)、[action-points.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/action-points.json)、[events-base.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/events-base.ts)、[rng.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/rng.ts)。

## 七、突破、渡劫与走火入魔

**是什么**：修为达到门槛后的升境流程；源码中由 `actions-play.ts` 的突破分支、`tribulation` 动作、`checks.ts` 的 `BREAKTHROUGH_CHECK`、`deviation.json` 与 `tribulation.json`、`breakthrough-boss.json` 共同实现。

**规则**

- **门槛与骰面**：修为门槛见上一节；突破 d100[下限,上限]+修正 vs 难度，基准难度 `118 + 境界序号×6`。守心如玉 −10、有师父护法 −8、业力每 5 点 +1、破关天赋 +10 等。连败保底：每败一次下次难度 −5，封顶 −20，成功清零。
- **失败后果**（源码口径，纠正文档「失败不惩罚」）：普通失败气血 −20（至少 1）且修为折半；判定失败后 15% 基础概率触发走火入魔（时代可倍率、护持法宝可挡），轻/重见上一节与 [How-to-Play](How-to-Play)。`DEVIATION`：重度概率 35%，轻伤折损修为 50%、气血 40%，疗伤期 6 个月；定魂符抢救后气血回到 30%、修为折损 60%，同样需疗伤。具体以配置和风险预览为准。
- **破境丹**：大境界突破须持丹；判定成功才消耗，失败不消耗。无丹被拦不耗时。禁地夺丹：8 位 Boss 按目标境界配表（`breakthrough-boss.json`），按一次斗法计，败可再战，源码有难度钳制。
- **渡劫**：大境界判定成功后进入 `arrival → battle → settle` 三段；雷劫化身 8 位（`tribulation.json`，按目标境界），渡劫战败不致死；劫后结算胜则正式升境并耗丹，败则退回本境大圆满、修为全退、丹不耗、保底恢复。渡劫状态入档，可中断续走。
- **升境后**：源码中还有仙命、境界特性三选一收尾（`chooseImmortalFate`、`chooseRealmTrait`），与下次大境界突破替换关系。
- **心神考验（客户端小游戏）**：源码注释显示它只定额外奖惩（完美且判定通过 → 寿元增加；失手 → 本境修为散、扣血但不致死），不改变核心掷骰阈值。更新日志把「本体」列为未验项。

**玩家策略**

- 先看风险面板再点；条件允许时带定魂符或护持法宝，提高容错。
- 大境界前先备丹；没有丹就先去筹或夺，不要在必被拦时反复尝试。
- 渡劫战失败不致死、不耗丹，是相对安全的试错，但仍会退回大圆满并损失本次推进，别在资源空窗期硬冲。

**对应文档**：[how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md)、[design-notes.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/design-notes.md) Q35、[actions-play.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-play.ts)、[checks.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/checks.ts)。

## 八、斗法：从单次掷骰到回合制

**是什么**：`actions-world.ts` 的 `fight` 是主斗法入口，底层 `state.ts` 的 `resolveFight` / `resolveTurnBattle`。旧文档仍称斗法为「d20 一次判定」，但当前源码描述明确写「第 67 批 U-329/U-616 起全面回合制」。

**规则（当前快照）**

- 五行：金、木、水、火、土，相生相克由 `turn-combat.json` 定义（如金克木、木克土、水克火、火克金、土克水；相生相应）。
- 每场最多 5 回合，先赢 3 回合或打空对方「势池」者胜；每回合耗灵力 2。势池基础 100，另按敌手品阶 ×8、境界 ×6 增长；克制/被克修正 ±8，被泄/得生另有 ±3 等。
- 五行出手由战前选定的**战术**决定：五行轮转（按相生序轮换）、力压千钧（本命灵根一路，判定 +4、不作段间调整）、体修近身（土行 +2）、御宝（随本命法宝流派 +3）、御兽（火行，按兽等级 +1/级、封顶 +6）。部分战术允许在段间（第 2、4 回合后）调整、有次数与冷却惩罚。
- 回合内对抗仍走 Q34 斗法 d20 动态骰面与相对难度；胜负奖励与伤势按全场归一化胜势差浮动结算。战前可预留丹药进药囊（聚气/回春）、施针得临时加成；胜后有掉落与胜后抉择（立威/结仇）；本命法宝有充能时可触发败局翻盘回合。
- 扩展斗法：虚神界切磋（不伤本体、不扣修为、不触发死亡，奖励封顶）、地牢速通（计分/战利品分层）、约战闭环（下书/应约/比斗/扬名或结仇）、通天塔、宗门战等（源码可见）。

**玩家策略**

- 看敌方流派与常用五行选战术，五行轮转更灵活、专精战术赌底子；段间调整时机不要浪费。
- 带足回灵手段与战前丹药；败局不一定结束，翻盘回合可能救命；但普通斗法败北可能触发死亡，别把切磋的安全规则误套到主斗法。

**对应文档**：[turn-combat.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/turn-combat.json)、[actions-world.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-world.ts)、[state.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/state.ts)（回合制斗法引擎段）、[roadmap.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/roadmap.md)。

## 九、世界事件与长线系统

**是什么**：把单世体验接入跨世世界史的扩展系统，主要在 v1.2.0–v1.3.0 更新，内容表 `annual-events.json`、`beast-tide.json`、`era-events.json`、`calamity-chain.json`、`bluff-encounters.json`、`spirit-treasures.json` 等。

**规则**

- **年度事件**：`annual-events.json` 记录 8 个事件，`grandChancePct: 30`；每年一次，多选一，走既有奖惩链。
- **世界历与百年妖兽之乱**：`worldMonths` 跨世累加；每满 100 年一次，第 97 年起备战，至多三次；大灾三选（迎击/固守/疏散），失败折声望/灵石/气血但不致死；轮回交替期错过下一世补发，备战窗口关闭。
- **本世时代**：`era-events.json`；降生掷定，约三成（含第一世），只保本世；灵气潮汐或遗迹开启，收益与危险同涨。
- **量劫链**：`calamity-chain.json`；四环固定顺序，每世推进一环，四世一周期；探索概率约 6% 撞见；参与成得传承点+修为、败只伤气血不致死；旁观修为减半、无传承点；整世未亲历补记；每周期额外传承点。
- **拦路借势**：`bluff-encounters.json`；声望折成唬人加成；可打可走。
- **观摩灵宝**：`spirit-treasures.json`；成则随机已学功法 +1 层；失败无罚；每件每世一次；不得宝本体。
- **扩展世界系统**：v1.4.0 源码还可见宗门世界/扩张、跨世牵绊、远征、深度路线、心魔/流派/化身、轮回之境等大量 `actions-batch*.ts` 与内容表；它们已在源码中出现，但文档覆盖有限。不要把它们与路线图中的「计划」混为一谈，也不要假设每个存档都能立即看到。

**玩家策略**

- 世界历跨世累计，备战与迎灾是「提前投入降低难度」；大灾不会致死，失败也不是世界末日。
- 量劫参与有失败气血代价但不致死，愿意承担风险可换传承点；旁观稳妥但收益减半且没有传承点。
- 时代有利有弊：灵气潮汐不是纯 buff，突破时更要留保命手段；遗迹开启适合高机缘、高战力角色博收益。

**对应文档**：[how-to-play.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/docs/how-to-play.md)、[CHANGELOG.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CHANGELOG.md) v1.3.0、`server/src/content/` 对应 JSON。

## 十、主线、飞升与结局入口（剧透保护）

> **涉及结局，谨慎阅读。** 以下不披露主线谜底、关键人物身份、结局反转与具体路线文本；只列可核对的结构。

**是什么**：仓库有多层「终局」内容：轻主线「前世之谜」的九碎片章节、v1.4.0 源码中的终局路线/飞升后篇章、有限轮回挑战、其他终局目标等内容表。文档曾把飞升后篇章列为长期计划，但源码已有落点，阅读时注意版本差。

**规则（仅结构）**

- **前世之谜**：`mainline.json` 的 `totalShards: 9`，五章需求 1/3/5/7/9 枚；跨世累计；集满后给额外奖励与后续世的「前世道果」类加成。主线不强制、不阻挡其他行动。
- **终局路线与飞升**：`finale.json` 包含 `ascension`（渡劫飞升后的仙界内容：仙晶经济、仙界设施/弟子、新地点、圣地庇护与反攻等）以及 `camp`、`challenge`、`tiandao` 等节；`actions-batch68.ts` 的 `finale` 动作提供 `ascend`、`challengeStart`、`campInvest` 等入口。源码注释显示飞升后带「带走/留下」二选一，影响仙界起点。
- **有限轮回挑战**：可选终点（更新日志与源码注释提到「十一世飞升」「九世核心功法」等）；与默认无限轮回区分，属于 v1.4.0 落地的挑战簇。
- **死亡不是单一失败画面**：普通陨落进入轮回；飞升时源码按「功成坐化」处理进入结算并开启飞升后篇章。具体结局文本这里不展开。

**玩家策略**：因涉及结局与可选终局，本文只建议——不要为了「通关」赶主线；先确认自己是想体验默认无限轮回，还是主动开有限挑战；任何终局路线一旦在本世落定可能不可逆（源码中终局路线有「一经落定不改，等下一世」的描述）。

**对应文档**：[mainline.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/mainline.json)、[finale.json](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/content/finale.json)、[actions-batch68.ts](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/server/src/actions-batch68.ts)、[CHANGELOG.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CHANGELOG.md) v1.4.0。

## 十一、已落地与规划中对照

| 条目 | 文档所处位置 | 本次快照核验状态 |
| --- | --- | --- |
| 回合制战斗（Q39） | roadmap「中期 · Mid term」列为计划 | **已在源码落地**：`turn-combat.json`、`TURN_COMBAT`、`resolveTurnBattle`、v1.4.0 更新日志「回合制斗法簇」；roadmap 滞后 |
| 走火入魔分轻重（Q35） | roadmap「中期」仍列计划 | **已落地**：`deviation.json`、突破分支轻重判定与定魂符；v1.0.0 更新日志已记录 Q35 |
| 背包系统（Q36） | roadmap「中期」 | **未见落地**：`server/src` 与 `client/src` 的 TS/TSX 中未检索到 backpack/背包实现；v1.4.0 更新日志把「背包簇 5 项」列为挂账。仍属计划/待裁决 |
| 飞升后新篇章（D-5） | roadmap「长期」列为计划 | **已在源码落地**：`finale.json`、`finale` 动作、v1.4.0 更新日志「飞升后篇章」；roadmap 滞后 |
| 有限轮回挑战模式（D-2） | roadmap「长期」 | **已在源码落地**：`finale.json` 的 `challenge`、`challengeStart` 等；v1.4.0 更新日志「挑战簇」；roadmap 滞后 |
| 多重世界/异步多人 | roadmap「长期」候选方向 | **规划中**：仓库无多人联机/匹配实现，明确「具体形态待定，单人仍是主线」 |
| Godot 引擎移植与上架 | roadmap「长期」 | **规划中**：无 Godot 工程或移植代码，仅文档目标（Steam 优先、TapTap 其次） |
| 游戏 UI 国际化（i18n） | roadmap「长期」 | **规划中**：界面仅中文，源码未见语言包/切换实现；文档已双语 |
| 血脉投胎、散功重修、主动轮回等 | roadmap「近期」 | 源码可见 `bloodline`、`disperse`、`voluntaryRebirth` 等动作与内容表，CHANGELOG v1.4.0 记录「跨世簇」；具体每项完成度以更新日志和源码为准，路线图未同步 |
| 工程工具链簇 | CHANGELOG v1.4.0 挂账 11 项 | 仓库没有 `scripts/` 目录、没有 test 脚本；更新日志提到的自检/回归脚本未包含在快照中。属于挂账/未公开或未完成 |

> 结论：判断「现在有没有」应看 [CHANGELOG.md](https://github.com/lxy0714/bu-he-meng-po-tang/blob/main/CHANGELOG.md) 与源码，不能只看 roadmap；判断「以后做什么」再参考 roadmap，但要意识到它停留在旧版本。
