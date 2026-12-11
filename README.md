<p align="center"><img src="screenshots/hero.webp" alt="埃瑟隆诸界 · 七冠大陆 — AI 文字游戏模拟器" width="100%"></p>

<h1 align="center">埃瑟隆诸界 · 七冠大陆</h1>

<p align="center">
  <b>AI 文字游戏模拟器</b> · 文字冒险 RPG · Windows 桌面单机 · 中文（英文界面在补）
</p>

<p align="center">
  <code>v0.2.0</code> &nbsp;·&nbsp; 开发中，仅限试玩 &nbsp;·&nbsp; 不接 AI 也能玩通 &nbsp;·&nbsp; 闭源，仅提供安装包
</p>

---

> ## ⚠️ 开发中，仅限试玩
>
> 这是**还在开发中的试玩版**，先放出安装包请大家试玩、提意见。请把它当作「早期预览」而不是成品：
>
> - 存档格式会随版本变化，**旧存档不保证能在新版本打开**；
> - 英文界面和部分事件文本还没完成，切成英文会看到中英混排，这是已知情况；
> - 数值、事件频率、文案都还在调，可能每版差别较大；
> - **本仓库不提供源代码**，只提供 Windows 安装包。
>
> 试玩中遇到问题、或者觉得哪里不好玩，欢迎开 Issue 告诉我，每一条我都会认真看。
> 只是目前利用业余时间在做，更新节奏不固定，未必能很快修好，还请见谅。

---

## 截图

<p align="center"><img src="screenshots/opening.webp" alt="开局：选择出身" width="100%"></p>
<p align="center"><sub>开局 · 九种出身、十五个种族，可一键随机身世</sub></p>

<p align="center"><img src="screenshots/story.webp" alt="游戏进行中：叙事、检定与行动选项" width="100%"></p>
<p align="center"><sub>每一回合 · 场景、日期与天气、正文、留意到的细节、带成功率的选项，以及想写什么就写什么的输入框</sub></p>

<p align="center"><img src="screenshots/map-travel.webp" alt="七冠大陆地图与行程规划" width="100%"></p>
<p align="center"><sub>地图与行程规划 · 地形 / 政治 / 危机 / 足迹四种视角，省界与势力边界，御空、海船、骑乘、马车、步行五种走法与耗时花费</sub></p>

<table>
  <tr>
    <td width="50%"><img src="screenshots/scene-forge-heart-city.webp" alt="熔心城"></td>
    <td width="50%"><img src="screenshots/scene-frost-iron-pass.webp" alt="霜铁关"></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/scene-white-tower.webp" alt="白塔"></td>
    <td width="50%"><img src="screenshots/scene-golden-crown-city.webp" alt="金冠城"></td>
  </tr>
</table>

<p align="center"><sub>每一处地点都有自己的场景、天气、口音与风俗</sub></p>

---

## 这是什么

一款西幻题材的文字冒险 / 文字模拟游戏：**规则由代码决定，文字由 AI 来写，而 AI 可以不接。**

- 世界、势力、人物、伏笔、地图都是手写的：348 节正典设定、254 名正典人物、48 个势力、120 多处城镇与部族。
- 检定、伤势、金钱、好感、危机时钟、剧情推进、宿敌记仇、传承，全部由确定性引擎结算。**任何一段文字都改不了已经掷出的结果。**
- 接上 AI 之后，模型只做一件事：把引擎已经定下的结果写成小说。写出与设定或状态矛盾的内容会被打回重写，两次不过就退回内置模板。
- **不接 AI 也能从头玩到尾**，剧情由内置模板拼写，照样有检定、有事件、有结局。

一句话：它不是「陪你和 AI 聊天」，而是「有一个真正会算账的世界，AI 负责把它讲得好看」。

## 能玩到什么（v0.2.0）

| | |
|---|---|
| **开局** | 9 种出身、15 个种族、一键随机身世；三档叙事节奏（安歇者 / 说书人 / 狂想者）；混沌值 1–9、天气与季节、2–3 个性格特质、一条誓言 |
| **每一回合** | 2d6 三档检定，红检 / 白检，选项直接标成功率，连败有保底；现成选项之外可直接写你想做的事，引擎先理解意图再定难度 |
| **神谕** | 以「问：」开头提问，按可能性与混沌给出六种答案；掷出对子时还会牵出一件事 |
| **长线** | 契约与传闻、同伴与羁绊、会记仇的宿敌、势力好感与战争、随机案件（指认错了就成悬案） |
| **野心** | 写「推翻…」「垄断…」「统一…」开一条十格轨道，世界会反扑；成事可得据点与名望 |
| **自建势力** | 开宗立派、招人、开据点、管公库，每季结算收入与欠饷，凝聚力散了就散伙 |
| **传承** | 主角走到尽头后可以传人接着玩，继承印记、家风与先人的旧事 |
| **地图** | 帝国十八省、矮人城邦铁路、地下暗河、海路；省界、势力边界、比例尺、行程估算 |

## 已知不足（先说在前面）

- 英文界面约完成八成，右侧面板与地图还有旧中文；引擎生成的部分文本没有英文模板
- 天气与部分小事件仍靠关键词判断，偶尔会出现与情境不太贴的句子
- 契约报酬、宿敌升级间隔、季节工钱等数值都是初值，需要根据试玩反馈调
- 没有云存档、没有自动更新，换版本要手动下载安装包
- 存档只在本地，重置系统或换电脑前请自己在游戏内导出备份

## 下载与安装

到 [Releases](../../releases) 页面下载最新版本，里面有两个文件：

| 文件 | 适合谁 | 说明 |
|---|---|---|
| `Aetheron.Simulator-0.2.0-portable.exe` | **第一次试玩，推荐这个** | 免安装，双击直接进游戏；删掉这个文件就等于卸载干净 |
| `Aetheron.Simulator-0.2.0-setup.exe` | 想放开始菜单 / 桌面图标的 | 安装版，可以选安装目录，带卸载程序 |

**系统要求**：Windows 10 / 11，64 位。首次启动约需几秒（要拉起本地引擎）。

**第一次运行会看到 SmartScreen 蓝色提示**：这是没买代码签名证书的软件都会有的提示，不是病毒。点「更多信息」→「仍要运行」就行。如果杀软误报，把它加入信任区即可。

**卸载**：安装版走「设置 → 应用 → 卸载」；便携版直接删掉 exe，再删掉下面说的数据目录。

## 第一次玩怎么上手

1. 打开后是卷首页，点「新的旅程」。
2. 选一个出身（拿不准就点「🎲 随机身世」），再定性格、誓言、出生地和叙事节奏。
3. 第一回合有一段开场，然后给你几个选项。挑一个，或者直接在输入框写你想做的事。
4. 快捷键：`M` 地图、`C` 角色、`P` 人物、`B` 告示板、`K` 编年史、`L` 回看剧情。
5. 想省事就一直选带成功率标注的选项；想试探引擎的边界，就写点离谱的——它会按处境给你定个难度，然后照实结算。

**建议第一局先不接 AI**，用内置模板熟悉规则；第二局再开 AI 看差别。

## AI 叙事设置（可选）

不接 AI 完全能玩，接上是锦上添花。

1. 进游戏 → 右上「设置」→「叙事方式」。
2. 选一个预设（DeepSeek / 通义 / OpenAI / OpenRouter / Ollama / LM Studio / llama.cpp），或手动填接口地址。
3. 填模型名和 API Key。本地模型（Ollama 等）不需要 Key，地址一般填 `http://127.0.0.1:11434/v1` 这一类。
4. 保存后开新局，或对当前这一回合点「换个写法」试试效果。

几点说明：

- **API 费用直接结算给你选的服务商，游戏不经手、不上报、没有中转站**；Key 只存在你自己电脑的 `%APPDATA%\aetheron-simulator\llm_config.local.json`，明文保存。
- 用本机模型（Ollama / LM Studio / llama.cpp）完全不花钱、不联网，代价是文笔和速度取决于你的机器。
- AI 只负责叙述，不参与判定。它写错了（让不在场的人说话、正文报出具体钱数之类）会被检查出来打回重写，仍然不过就退回离线模板。

## 存档、模组与数据

所有数据都在 `%APPDATA%\aetheron-simulator`：

| 位置 | 内容 |
|---|---|
| `saves\` | 存档。每次保存自动轮换 5 份备份，主档损坏会自动用最近能读的备份 |
| `llm_config.local.json` | 你填的 AI 接口配置（明文本地保存） |
| `mods\` | 模组目录，放 yaml 就能追加或覆盖玩法数据 |
| `map_pins.json` | 你在地图上自己加的标记 |

游戏内可以导出 / 导入存档（zip），换电脑时用它搬。删掉这个目录就是彻底重置。

## 反馈

- **Bug**：请开 Issue，写清版本号、当时在做什么、期望发生什么、实际发生了什么；有截图或存档就更好。
- **玩法意见**：同样欢迎，直接说哪里不好玩、哪里看不懂，比「希望能优化一下」有用得多。
- **暂不提供**：源代码、设定库原文、商用授权。这个项目目前是闭源试玩。

## 更新记录

见 [CHANGELOG.md](CHANGELOG.md)。新版本会发在 Releases，勾了 pre-release 的就是开发中版本。

## 授权

闭源免费试玩版，保留所有权利。条款见 [EULA.txt](EULA.txt)：

- 个人非商业试玩，免费；
- 可以分享这个仓库的链接；
- 请不要反编译、解包（`app.asar`、设定库都在里面）、提取素材，也不要转载安装包或做衍生版。

第三方开源组件许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

# English

**Aetheron: The Seven Crowns** — an AI-assisted text adventure RPG for Windows. Single-player, playable fully offline. UI is Chinese; the English UI is about 80% done.

> ### ⚠️ Work in progress — playtest build only
>
> v0.2.0 is an early preview, released so people can try it and tell me what breaks or feels wrong.
>
> - Save files may not survive version changes.
> - The English UI and some event text are unfinished; switching to English will show mixed Chinese/English. That is expected.
> - Balance, event rates and prose are still being tuned.
> - **This repository ships installers only — no source code.**
>
> Bug reports and gameplay feedback are very welcome in Issues, and I read every one. This is a spare-time project, so I can't promise quick fixes — thank you for your patience.

## What it is

A western-fantasy text RPG where **the rules are code and the prose is the AI's job — and the AI is optional.**

- The world, factions, characters, foreshadowing and map are hand-written: 348 lore sections, 254 canon characters, 48 factions, 120+ towns and clans.
- Checks, wounds, money, standing, crisis clocks, plot arcs, nemeses and lineage are all resolved by a deterministic engine. **No text can change an outcome that has already been rolled.**
- With an LLM connected, the model does one thing: write up what the engine has decided. Prose that contradicts the lore or the game state is sent back for a rewrite; after two failed attempts the built-in templates take over.
- **Without any AI, the game is fully playable start to finish** — checks, events, endings included.

## Playable in v0.2.0

- 9 origins, 15 races, one-click random character generation; three narration tempos (calm / storyteller / wild); chaos level, weather, seasons, personality traits, an oath.
- 2d6 checks with red/white variants, success odds shown on every option, bad-luck protection.
- Curated options **plus free-text actions** — the engine parses your intent, then sets difficulty from the situation.
- An oracle: ask a question and it answers in six gradations, sometimes pulling an event in with it.
- Contracts, rumours, companions and bonds, nemeses who hold grudges and come back years later, faction standing and wars, random cases (name the wrong suspect and it goes cold).
- Ambition tracks ("overthrow…", "monopolise…", "unify…"), founding your own house with treasury and seasonal upkeep, story arcs, chronicles, and generational succession.
- 120+ locations across 18 imperial provinces, dwarven rail, underground rivers and sea routes, with borders, faction control and zoom layers.

## Known gaps

- English UI ~80% complete; some right-hand panels and map labels are still Chinese, and some engine-generated text has no English template yet.
- Weather and a few minor events are keyword-driven and occasionally read off-key.
- Reward, nemesis-escalation and wage numbers are first-pass values and will change with feedback.
- No cloud saves, no auto-update — grab the new installer manually.

## Download

See [Releases](../../releases). Two files:

| File | Notes |
|---|---|
| `Aetheron.Simulator-0.2.0-portable.exe` | **Recommended.** No installation; delete the file to remove it |
| `Aetheron.Simulator-0.2.0-setup.exe` | Installer with Start-menu and desktop shortcuts, custom install path |

Windows 10 / 11, 64-bit. First launch takes a few seconds while the local engine starts.

**On first run Windows SmartScreen will warn you** — the build is unsigned, not malicious. Click "More info" → "Run anyway".

## Saves, mods, data

Everything lives in `%APPDATA%\aetheron-simulator`: `saves\` (five rotating backups, automatic restore if the main save is unreadable), `llm_config.local.json`, `mods\`, `map_pins.json`. Delete the folder for a clean reset. Saves can be exported/imported as zip from inside the game.

## AI is optional

Settings → Narration. Choose a preset (DeepSeek / Qwen / OpenAI / OpenRouter / Ollama / LM Studio / llama.cpp) or enter any OpenAI-compatible endpoint. **API costs are billed by your provider directly; the game never proxies or reports them.** Your key is stored locally in plain text. Local models cost nothing and never touch the network.

## Feedback

Open an Issue with the version, what you were doing, what you expected and what happened — a screenshot or save file helps a lot. Source code, the lore database text and commercial licensing are not available; this is a closed-source playtest.

## License

Closed-source free playtest, all rights reserved. See [EULA.txt](EULA.txt) (Chinese; the short version: personal non-commercial play only, no reverse-engineering or unpacking, no redistributing the installer or publishing derivatives). Third-party notices in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
