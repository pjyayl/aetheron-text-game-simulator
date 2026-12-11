<p align="center">
  <a href="README.md">中文</a> &nbsp;|&nbsp; <b>English</b>
</p>

<p align="center"><img src="screenshots/hero.en.webp" alt="Aetheron: The Seven Crowns — an AI-assisted text adventure" width="100%"></p>

<h1 align="center">Aetheron: The Seven Crowns</h1>

<p align="center">
  <b>An AI-assisted text adventure RPG</b> · Windows · single-player · Chinese UI (English UI ~80% complete)
</p>

<p align="center">
  <code>v0.2.0</code> &nbsp;·&nbsp; work in progress, playtest only &nbsp;·&nbsp; fully playable without AI &nbsp;·&nbsp; closed source, installers only
</p>

---

> ## ⚠️ Work in progress — playtest build only
>
> This is an early preview, published so people can try it and tell me what breaks or feels wrong. Treat it as a preview, not a finished product:
>
> - Save files may not survive version changes;
> - The English UI and some event text are unfinished — switching to English will show mixed Chinese/English. That is expected;
> - Balance, event rates and prose are still being tuned, so builds may differ a lot;
> - **This repository ships installers only — no source code.**
>
> Bug reports and gameplay feedback are very welcome in Issues, and I read every one.
> This is a spare-time project, so updates are irregular and I can't promise quick fixes — thank you for your patience.

---

## Screenshots

<p align="center"><img src="screenshots/opening.webp" alt="Character creation" width="100%"></p>
<p align="center"><sub>Opening · nine origins, fifteen races, one-click random character</sub></p>

<p align="center"><img src="screenshots/story.webp" alt="A turn: prose, checks and action options" width="100%"></p>
<p align="center"><sub>A turn · scene, date and weather, prose, details you noticed, options with success odds, and a box where you can write anything you want to try</sub></p>

<p align="center"><img src="screenshots/map-travel.webp" alt="Map and travel planning" width="100%"></p>
<p align="center"><sub>Map and travel planning · terrain / political / crisis / trail views, province and faction borders, five ways to travel (flight, sea, riding, carriage, on foot) with their time and cost</sub></p>

<table>
  <tr>
    <td width="50%"><img src="screenshots/scene-forge-heart-city.webp" alt="Forgeheart City"></td>
    <td width="50%"><img src="screenshots/scene-frost-iron-pass.webp" alt="Frostiron Pass"></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/scene-white-tower.webp" alt="The White Tower"></td>
    <td width="50%"><img src="screenshots/scene-golden-crown-city.webp" alt="Golden Crown City"></td>
  </tr>
</table>

<p align="center"><sub>Every location has its own scenery, weather, accent and customs</sub></p>

---

## What it is

A western-fantasy text RPG where **the rules are code and the prose is the AI's job — and the AI is optional.**

- The world, factions, characters, foreshadowing and map are hand-written: 348 lore sections, 254 canon characters, 48 factions, 120+ towns and clans.
- Checks, wounds, money, standing, crisis clocks, plot arcs, nemeses and lineage are all resolved by a deterministic engine. **No text can change an outcome that has already been rolled.**
- With an LLM connected, the model does one thing: write up what the engine has already decided. Prose that contradicts the lore or the game state is sent back for a rewrite; after two failed attempts the built-in templates take over.
- **Without any AI, the game is fully playable start to finish** — checks, events and endings included.

It is not a chatbot pretending to be a game. It is a world that actually keeps accounts, with the AI as narrator.

## What you can play (v0.2.0)

| | |
|---|---|
| **Creation** | 9 origins, 15 races, one-click random character; three narration tempos (calm / storyteller / wild); chaos level 1–9, weather and seasons, 2–3 personality traits, an oath |
| **Every turn** | 2d6 checks in two variants, success odds printed on each option, bad-luck protection; beyond the listed options you can type any action and the engine will parse the intent, then set difficulty from the situation |
| **Oracle** | Ask a question starting with "Ask:" and get an answer in six gradations depending on likelihood and chaos; rolling doubles drags an event along with it |
| **Long game** | Contracts and rumours, companions and bonds, nemeses who hold grudges, faction standing and wars, random cases (name the wrong suspect and it goes cold) |
| **Ambition** | Open a ten-step track with "overthrow…", "monopolise…", "unify…" — the world pushes back; success brings holdings and renown |
| **Your own house** | Found a faction, recruit, open holdings, run a treasury, settle seasonal income and unpaid wages; lose cohesion and it falls apart |
| **Legacy** | When your character's story ends, pass it on — marks, household character and old stories carry over |
| **Map** | 18 imperial provinces, dwarven rail, underground rivers, sea routes; province and faction borders, scale bar, travel estimates |

## Known gaps

- English UI roughly 80% complete; some right-hand panels and map labels are still Chinese, and some engine-generated text has no English template yet
- Weather and a few minor events are keyword-driven and occasionally read off-key
- Contract rewards, nemesis escalation, seasonal wages and similar numbers are first-pass values and will change with feedback
- No cloud saves and no auto-update — grab the new installer manually
- Saves are local only; export one from inside the game before reinstalling or switching machines

## Download

Get the latest build from [Releases](../../releases). Two files:

| File | Who it's for | Notes |
|---|---|---|
| `Aetheron.Simulator-0.2.0-portable.exe` | **First try — recommended** | No installation; delete the file and it's gone |
| `Aetheron.Simulator-0.2.0-setup.exe` | If you want Start-menu / desktop shortcuts | Installer with a custom install path and an uninstaller |

**Requirements**: Windows 10 / 11, 64-bit. The first launch takes a few seconds while the local engine starts.

**On first run Windows SmartScreen will warn you** — every unsigned build does this; it is not malware. Click "More info" → "Run anyway". If your antivirus flags it, add an exception.

**Uninstall**: use Settings → Apps for the installer build; for the portable build delete the exe and then the data folder described below.

## First session

1. Open the game and click "新的旅程" (New journey) on the title screen.
2. Pick an origin (or hit the dice for a random one), then set personality, oath, birthplace and narration tempo.
3. The first turn gives you an opening scene and a few options. Choose one, or type what you want to do in the input box.
4. Hotkeys: `M` map, `C` character, `P` people, `B` notice board, `K` chronicle, `L` replay the story.
5. To play safe, take the options with printed odds. To probe the engine, type something reckless — it will set a difficulty from the situation and roll honestly.

**For a first run, try it without AI** to learn the rules; connect a model for the second run to see the difference.

## AI narration (optional)

The game plays fine without any AI. Connecting one is a bonus.

1. In game: top-right "设置" (Settings) → "叙事方式" (Narration).
2. Pick a preset (DeepSeek / Qwen / OpenAI / OpenRouter / Ollama / LM Studio / llama.cpp), or enter an endpoint manually.
3. Enter model name and API key. Local models (Ollama etc.) need no key; the endpoint is usually something like `http://127.0.0.1:11434/v1`.
4. Save, then start a new game — or hit "换个写法" (rewrite) on the current turn to try it immediately.

Notes:

- **API costs are billed by your provider directly. The game never proxies, relays or reports them.** Your key is stored locally and in plain text at `%APPDATA%\aetheron-simulator\llm_config.local.json`.
- Local models (Ollama / LM Studio / llama.cpp) cost nothing and never touch the network; prose quality and speed depend on your machine.
- The AI only narrates; it never decides outcomes. If it writes something inconsistent (a character who isn't present speaks, exact money figures appear in prose), the text is rejected and rewritten, and after that the offline templates take over.

## Saves, mods and data

Everything lives in `%APPDATA%\aetheron-simulator`:

| Path | Contents |
|---|---|
| `saves\` | Saves. Five rotating backups per save; if the main file is unreadable the game falls back to the newest working backup |
| `llm_config.local.json` | Your AI endpoint settings (plain text, local only) |
| `mods\` | Mod folder — drop in yaml to add to or override gameplay data |
| `map_pins.json` | Your own map markers |

Saves can be exported and imported as zip from inside the game. Delete the folder for a complete reset.

## Feedback

- **Bugs**: open an Issue with the version, what you were doing, what you expected and what happened — a screenshot or save file helps a lot.
- **Gameplay feedback**: equally welcome. "This part isn't fun" or "I don't understand this screen" is far more useful than "please optimise it".
- **Not available**: source code, the lore database text, commercial licensing. This is a closed-source playtest for now.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). New builds go to Releases; anything marked pre-release is a work-in-progress build.

## License

Closed-source free playtest, all rights reserved. Terms in [EULA.txt](EULA.txt) (Chinese; short version below):

- Free for personal, non-commercial play;
- You may share a link to this repository;
- Please do not reverse-engineer or unpack the build (the `app.asar` and the lore database are inside), extract assets, redistribute the installer, or publish derivatives.

Third-party open-source components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
