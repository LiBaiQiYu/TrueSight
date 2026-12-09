# 变更记录

按时间倒序；每次功能/修复完成后在顶部追加一条。自动快照见 `state.md`。

## 2026-12-09

- 游戏数据对齐 **7.42 / 7.42a**：重跑 `fetch_raw.py` / `fetch_en.py` / `build.py`，名称表变为 127 英雄、736 技能、567 装备、1025 天赋。
- 装备：新增 24 个 key（锻星炉、双蛇杖、破天之矛、血腥投带、瑞斯图尔的奉献、莫尔迪基安的护足、战斗号角/大战斗号角、召回之石、寂灭、回归的短棍；中立 悬红/板砖/镇痛之钩/邪恶药瓶/虫巢思维头盔等，含 6 个图纸）；移除 `item_desolator_2`、`item_diffusal_blade_2`、`item_recipe_revenants_brooch`；61 项价格与 13 项合成公式更新（标枪下线、短棍回归）。
- 技能：新增 9 条（雷肤兽召唤、天劫前进/止步、穿越绝境、狼群猎手、摔扔、圣甲虫代谢、僵尸撕咬、时光倒流（友军）），移除 7 条（鼓声、原初锻造、迅捷斩、顶级捕食者、超级米波、神经刺激等）。
- 英雄属性：米波 敏捷 → **全才**；主宰/戴泽/编织者/混沌骑士/不朽尸王/兽王 技能数量变化。
- 天赋：40 条新增、37 条移除，`special_bonus_*` 层级与解锁等级全部完整（德鲁伊仍是本体 8 + 小熊 8）。
- 图片资源：新增 21 张图标（1430 张 / 44.1 MB）；`item_berserkers_hood`、`item_stone_of_recall`、`item_nothl_sigil`、`item_claszian_timepiece` 官方 CDN 仍 404，已记录在 `memory/dota-images.md`。
- 验证：`ui` 构建通过；浏览器实测名称包（新装备/新技能/新天赋中文名）与 9027308611 时间轴渲染正常，无控制台报错。

## 2026-11-11

- 本地运行环境：安装前端依赖并构建 `ui/dist`，用官方名称流程生成缺失的 `data/names/heroes.json`（127 个英雄中文名与原生技能），已验证首页、OpenDota 比赛查询（9027308611）和中文名称加载。
- `npm install` 修正 `ui/package-lock.json`：包名同步为 `truesight-ui`，补上原锁文件缺失的 `chart.js` 依赖。
- 上游 `b4b43e9` 已把 `data/names/heroes.json` 纳入版本库（忽略规则收窄为 `/heroes.json`），本地生成内容与上游一致。
- 开发环境高级分析恢复：使用本机 JDK 21（`JAVA_HOME`，PATH 默认仍是 Java 26）克隆并构建 sibling `../clarity`（53e60b1 / 5.0.1），生成 `lib/` 5 个 jar 与 `classes/MatchJsonMain.class`；用回放 8963173951 验证 `/api/parse`、缓存接口与时间轴 UI（schema 10，10265 条战斗事件）。
- 战斗节点击杀者标识：分析对象阵亡时，节点标题显示「击杀者」，并在「谁伤害了分析对象」表内给击杀者行加标签；击杀者为非英雄单位/召唤物或未计入承伤表时，在表下注明。已用 8963173951 的阵亡节点验证（巫妖击杀）。
- 官网客户端更新：重新构建 Portable/Setup（包含战斗节点击杀者标识与「关于」页更新日志），上传 R2 并部署 Worker；下载链接增加 `?v=20261111` 缓存参数，线上校验大小 185 / 202 MB。
- 官网战斗节点截图更新：重截标准主题浅色/深色两套 1488×920，展示击杀者标题与表内标签。

## 2026-11-10

- 补齐缺失的源数据：data/names/heroes.json 此前被根 .gitignore 的 heroes.json 误伤，从未提交；改为只忽略根目录缓存 /heroes.json 后纳入版本控制。
- 官网下载卡排版修正：安装版 / 便携版按钮与规格列表之间增加 30px 间距，避免按钮和上方内容贴在一起。
- 修正便携版描述：官网与中英文 README 明确便携版是「自解压单文件 exe」而非 zip 解压包，并解释它比安装版小是因为不含安装向导、卸载器与安装/升级组件；新增对应 FAQ。
- README 重做为 GitHub 标准结构：默认英文 `README.md` + 中文 `README.zh-CN.md` 语言切换；补齐 Features、Screenshots、Tech Stack、Architecture、Requirements、Getting Started、Desktop Client、Configuration、Data & Assets、Project Structure、Website、Privacy、Limitations、Documentation、Contributing、License、Acknowledgements。
- 更新 README：补充本地图片资源与 Valve 版权、标准主题截图、官网深浅主题与截图规范、桌面打包命令与安装包大小、配置表（Claude/Codex、任意推理档位）与项目结构；界面预览截图全部替换为标准主题浅色截图。
- 修复官网深浅模式：浅色主题改为浅色页面 + 蓝色强调色，深色主题改为深色页面 + 绿色强调色；界面截图按主题自动切换，浅色用浅色截图、深色用深色截图（主界面/时间轴/战斗节点/设置均补齐两套）。
- 官网重做为 Apple 产品页风格：黑色 Hero、大字号编辑排版、全宽界面截图与深浅双主题；界面截图全部改用客户端标准主题（浅色主图 + 深色战斗节点），旧官网截图已清理。
- 版权与资源记忆：「关于」页新增版权说明（图片归 Valve Corporation），显示图标快照日期/数量；新增 `memory/dota-images.md` 记录快照、更新流程与已知缺失图标；`fetch_images.py` 支持 `--prune` 清理版本更新后不再引用的旧图；官网 footer 同步版权说明。
- 图片资源本地化：英雄头像/小图标、技能图标、装备图标共 1407 个文件（约 43.7 MB）抓取到 `ui/public/assets/`，前端默认只读本地文件；新增 `tools/assets/fetch_images.py` 负责下载/校验/先天技能占位；本地缺失时按 `data-fallback` 回退官方 CDN。

## 2026-11-09

- 新增「关于」页面：版本号、更新日志弹窗、开源鸣谢、AI/STRATZ Key 本地保存与安全说明；设置页新增清除解析缓存/临时文件（保留录像、Key、设置和历史）。
- 战斗节点支持非德鲁伊分析对象：德鲁伊与小熊在参战表分开展示，承伤来源和时间线区分“熊灵”，德鲁伊行保留含熊灵总量；焦点为其他英雄时同样生效。
- 战斗节点熊灵独立展示：新增“熊灵”分析对象卡片（可与德鲁伊同时显示或单独切换）、参战表独立行、承伤来源单独列出熊灵、时间线区分熊灵；伤害/击杀总量仍计入德鲁伊，K/A 同步，熊灵阵亡不记为德鲁伊死亡。
- 战斗节点支持德鲁伊熊灵：熊灵造成的伤害/技能/物品归入德鲁伊，击杀同步；熊灵阵亡不计入德鲁伊死亡，参战英雄显示“含熊灵”。
- 战斗节点面板可读性提升：放大文字 1–1.5px，并在分析对象、参战英雄、承伤来源中加入英雄头像，在技能/道具标签中加入 Steam CDN 图标。
- 修复战斗节点助攻重复：回放 DEATH 事件的 assist 列表包含击杀者，统计时排除击杀者与死者；9027308611 3:52 节点灰烬之灵由 1 杀 1 助攻修正为 1 杀 0 助攻。
- 比赛查询新增 STRATZ 备用源：设置里填写 STRATZ Token 时，OpenDota 超时/5xx/网络失败会自动改用 STRATZ 查比赛，并在选择区提示数据降级；已验证 10 人阵容渲染与双源失败提示。
- 比赛查询增加 12 秒超时与明确错误提示：OpenDota 无响应/500 时不再无限转圈，区分 404/429/5xx/超时/网络错误。
- 战斗日志内部名兜底：新增 `ui/src/lib/labels.ts`，把 `npc_dota_*` 单位（英雄/小兵/防御塔/召唤物/野怪）、`plus_high_five`、`ability_lamp_use`、`ice_blast_release` 等名称表缺失项转成中文或可读名；战斗节点时间线、承伤来源、技能标签与 AI 提示词不再出现 `npc_xxx` 原始变量名。
- 修复官网打不开：`website/index.html` 中文编码损坏，且 `<title>` 的 `<` 被吞导致浏览器把整页当文本；重写页面并部署（版本 `e7dc592b`），已验证桌面/移动端渲染与下载链接。
- 战斗节点数据修正：过滤中立道具「狂石包」与 Invoker 的宝珠/Invoke 组件；普通攻击只认物理且无技能来源的伤害；无 inflictor 的 DoT 继承 2.5 秒内同目标来源（血腥榴弹），时间线显示 `MM:SS.mmm`。
- 时间轴「团战」Tab 升级为「战斗节点」：以分析对象击杀/助攻/阵亡为锚点，支持单杀、小规模、团战、多杀与助攻节点；schema 10 导出战斗事件、助攻、伤害类型和 1 秒 HP/MP/金钱/经验采样；新面板展示参战英雄、技能/普攻、承伤来源与时间线。
- 官网改为桌面客户端导向：Hero 下载客户端、安装版/便携版下载卡、版本/大小/系统信息、四步安装使用、FAQ 与 AI 提供商展示；下载文件通过 Worker `DOWNLOADS` 绑定从 R2 `truesight-downloads` 提供。
- 修复 Portable 高级分析找不到 Clarity：首次启动把 `resources/backend` 复制到 `%APPDATA%\TrueSight\portable-backend`，避免系统清理临时目录后 classes/lib/jre 丢失；使用稳定 backend 启动 Python/Java。
- 自定义推理档位改为标签编辑器：预设低/中/高/xhigh/max/ultra 可选，支持逗号/回车生成标签、× 移除和任意补充档位。
- 自定义模型目录自动识别思考档位：解析 `capabilities.reasoning.effort`、`reasoning.effort`、`thinkingLevelMap`，有元数据时自动填充 ultra 等档位，无元数据时保留手动填写。
- 自定义模型新增推理档位输入，支持 `ultra` 等非标准档位；留空不发送 `reasoning_effort`，OpenAI Responses 写入 `reasoning.effort`。
- 修复推理级别滑块：轨道保持完整圆角，点位按 12px 内边距对齐，填充从轨道左端延伸到当前 thumb，首尾点落在填充/轨道内，与参考图一致。
- 自定义模型补齐 Provider ID、显示名称、API 地址、协议、API Key、模型 ID、模型目录；支持 OpenAI Chat Completions / OpenAI Responses / Anthropic Messages，并实现 Responses/Anthropic SSE 转换。
- 设置页新增 OpenAI/Codex API、小米 MiMo、自定义 OpenAI 兼容模型；自定义模型支持 Base URL 和模型名，Ollama/LM Studio 可空 Key。
- 新增 DeepSeek 官方 API 提供商：内置 `deepseek-chat` / `deepseek-reasoner`，独立 Key/Base URL，本地代理不发送 `reasoning_effort`。
- 桌面打包区分产物名：`TrueSight-Portable-*` 与 `TrueSight-Setup-*`，NSIS per-user 安装包已可产出。
- 桌面客户端性能修复：移除无条件软件渲染，默认启用 D3D11/GPU 合成；桌面模式关闭卡片与时间轴 backdrop blur，并关闭失焦节流；GPU 状态写入 backend.log。

## 2026-11-06

- 修复 Electron 客户端双击无反应：固定 Electron 44.0.0、修正打包后的 backend 目录识别，并新增 `tools/desktop/fix-integrity.ps1` 处理沙箱产物 Low integrity 问题；Portable 与 win-unpacked 均已验证可启动。
- 新增 Electron 桌面客户端（`desktop/`），与 Web 模式并行：共用 UI/server/Clarity，随机本地端口，数据写入 `%APPDATA%\TrueSight\data`；支持 dev、portable 打包和可选 NSIS。
- 官网 footer 增加开发者 `CarlosWhite_A1E`、个人网站 `cwa1e.top`，以及 OpenDota / STRATZ / Clarity powered 信息。
- 官网新增 TrueSight / 标准双主题，支持本地记忆与跨标签同步；默认 TrueSight，标准主题使用中性蓝灰配色。
- 官网已部署到 Cloudflare Worker：<https://truesight.carloswhitea1e.workers.dev/>；新增 `wrangler.jsonc`、`cloudflare/worker.js`、自定义 404，并改用 `npx wrangler deploy` 发布。
- 新增 `website/` 官方静态官网：清爽浅色视觉、功能/界面/下载/使用说明/FAQ、响应式布局与截图。
- 更新 Clarity 至 `53e60b1`（5.0.1 未变版本号）：重建 `clarity-5.0.1.jar`、复制依赖并重新编译 `MatchJsonMain`；实解析两场英雄数据验证 positions/series/players/timeline/damage 等字段与旧缓存一致，`bearItems` 归属修复生效。

## 2026-11-05

- 新增 `/api/parse/cache` 预检与前端自动加载：已有录像解析缓存时，选择英雄且处于高级分析会直接显示时间轴按钮，无需重新跑 AI。
- 新增 `HeroSelect` 自定义下拉组件：分析对象菜单按天辉/夜魇分组，显示头像、名称、位置、阵营和选中状态，替换原生 select。
- 自定义对位双方上限统一为 3 人：我方含分析对象最多 3 人，敌方最多 3 人，支持 3v3 / 2v3 / 3v2。
- 时间轴顶部改为完整对位阵容：显示我方队友与全部敌方，分析对象高亮描边；点击队友/对手可切换时间轴查看对象，顶部可切换 1v1 / 2v2 / 自定义对位。
- 修复德鲁伊小熊数据归属：解析器只对德鲁伊本人导出 `bearItems`，时间轴也只在分析德鲁伊时显示「本体 / 小熊」背包；分析祈求者等其他英雄不再出现「小熊 · 独行德鲁伊」。
- 修复停止分析后重新开始高级分析时 `POST /api/parse` 返回 `ERR_EMPTY_RESPONSE`：SSE 响应改为 `Connection: close` 并显式关闭连接，避免浏览器复用已关闭的流式连接。

## 2026-11-04

- 新增 `tools/setup.ps1`：检查 Python 3.10+/Java 21+、默认拉取并构建最新 Clarity、复制依赖、编译 `MatchJsonMain`；`start.bat` 在无内置 Python 时回退系统 `python` / `py -3`。
- 新增 `memory/ai/` 项目记忆库、自动 `state.md` 快照、`.githooks/pre-commit|pre-push` 与 `tools/memory/install.ps1`；初始化 Git 仓库并启用 `core.hooksPath=.githooks`。
- 团战分析：参团要求改为“伤害/治疗/增益/技能行为 + 战场半径”，支持全球伤害/治疗技能白名单；战场中心用伤害玩家位置中位数。
- 德鲁伊：新增完整小熊天赋树 8 条（4 层 × 2），天赋区支持本体/小熊切换；技能图标移除等级数字角标。
- 时间轴：组合守卫拆成真假眼独立记录；补齐卷轴 `mergedInto`，修复雷神之锤等卷轴漏并；消耗品 FIFO；精确守卫类型解析。
- 名称：补充 Lone Druid 新天赋 1687–1690 和通用天赋；结果正文图标/中文名映射与表格对齐修复。
- 分析：对位 2v2 前 10 分钟数据（HP/MP、技能次数、购买、视野、击杀）、停止分析、全英雄回放缓存。
- 品牌：TrueSight logo/favicon、主题适配、时间轴弹窗样式统一。

## 2026-11-03

- 初始化 TrueSight 品牌、AI 提供商（OpenCode/MiniMax）、名称库、时间轴与深度分析基础能力。
