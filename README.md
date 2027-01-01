# Jon

**I've been building with AI agents for a long time:** apps, game mods, developer tools, and right now Minecraft and ARK.

## OpenARK: play ARK without the 338 GB install

Start from a **324 MB** folder and stream the rest of the game as you explore. It's part of a new server, client and desktop app for ARK: Survival Evolved.

- Mods load and server settings change while you keep playing
- Fixes for stuck reloads and arrows that hit but don't count
- Ammo wheel, knockout card, order wheel and a phone that brings your tames to you

**[Download OpenARK](https://openark.noisemakerjon.com/)** · [Get the code](https://github.com/Noisemaker111/OpenARK) · [See the streaming timeline](https://openark.noisemakerjon.com/simulation)

<p>
  <a href="https://openark.noisemakerjon.com/"><img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/site/installer.png" width="63%" alt="The OpenARK desktop app, showing a server to join and the features it adds"></a>
  <a href="https://github.com/Noisemaker111/OpenARK"><img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/ark-render/maps-art/TheIsland_relief.jpg" width="35%" alt="Relief map of ARK's The Island"></a>
</p>

## MC Hyper: Minecraft without Java

A new Minecraft 1.21.1 server and client, written in [Blood](https://github.com/anomalyco/blood). Open your vanilla world, invite your friends, run your plugins, and let players on other versions join.

**Over 29,500 server behaviors already answer exactly like Minecraft's own code.** [See the live score](https://github.com/Noisemaker111/mc-hyper/tree/server-list) · **[Get the code](https://github.com/Noisemaker111/mc-hyper)**

Its sidekick, **[Minecraft Modding Tools](https://github.com/Noisemaker111/minecraft-modding-tools)**, moves mod jars to newer Minecraft versions without their source, fixes broken modpacks and finds what causes lag. [Download](https://github.com/Noisemaker111/minecraft-modding-tools/releases/latest)

## Gaming

### ARK mods

**Dino Books** (in the works): held books that store your tamed dinos and bring them back onto glowing runes. Metal holds 3, Fabricator 5, Tek 7.

<p>
  <img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/ark-render/tools/mod/spell-book/icons/T_DinoTome_Metal.png" width="110" alt="Metal Dino Book">
  <img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/ark-render/tools/mod/spell-book/icons/T_DinoCodex_Fabricator.png" width="110" alt="Fabricator Dino Book">
  <img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/ark-render/tools/mod/spell-book/icons/T_DinoGrimoire_Tek.png" width="110" alt="Tek Dino Book">
</p>

**Shrink Gate:** a dinosaur gate that makes anyone walking through it, you or your tames, 10x smaller. Walk back through to return to normal.

**Middle-click dino card:** middle-click a wild dino to see its level, health and how many shots knock it out.

### 7 Days to Die mods

| Mod | What it does |
|---|---|
| **[Party Portraits](https://7daysmods.com/mods/jon-party-portraits)** | Your party on screen with faces, health, stamina and XP |
| **[Follow](https://7daysmods.com/mods/jon-follow)** | Right-click a friend to follow them, on foot or driving |
| **[Ground Pings](https://7daysmods.com/mods/jon-ground-pings)** | Middle-click to point something out to your party |
| **[Shared Waypoints](https://7daysmods.com/mods/jon-shared-waypoints)** | Your map markers show up for your whole party |
| **[Loot Skulls](https://7daysmods.com/mods/jon-loot-skulls)** | See which buildings you cleared and when loot comes back |
| **[Category Storage](https://7daysmods.com/mods/jon-category-storage)** | Sort your loot into the right chests with one button |

Browse them on [7daysmods.com](https://7daysmods.com) or get the [source and downloads](https://github.com/Noisemaker111/7days-public-mods).

### Minecraft mods

Coming soon.

### Fallout 4

**[Multiplayer on the classic version](https://github.com/Noisemaker111/fallout4multiplayer):** my port of [ThePie88's FO4_Wrld](https://github.com/ThePie88/FO4_Wrld) to Fallout 4 1.10.163.

## Compute: borrow a bigger machine from your terminal

Put `compute` in front of a command. Ask for a GPU and it goes to a machine you trust, streams the output and brings changed files back.

```sh
compute bun test                      # run it, logged and timed
compute --gpu=24 python train.py      # needs a 24 GB graphics card
compute --each a,b,c ./bench.sh {}     # one job per item, in parallel
compute --dry-run cargo build         # where would this run?
compute why last                      # where did it go, and why?
compute pair mint                     # 6-digit code to add a friend's PC
```

**[Get Compute](https://github.com/Noisemaker111/compute)**

## Taking things apart

- **[binary-decompile](https://github.com/Noisemaker111/binary-decompile):** C from a compiled program with no Java. One function in 0.15 s, against 14.7 s for Java Ghidra to start up and answer
- **[runtime-hook](https://github.com/Noisemaker111/runtime-hook):** watched 600 methods of a booting Minecraft server through 67 million calls
- **[Faster pasting on Windows](https://github.com/Noisemaker111/windows-paste-investigation):** tracked slow pastes in Codex CLI and Grok Build to one shared library, with a patch that reads large input 45x faster in tests

## More things I've made

- **[A 35B model on an 8 GB graphics card](https://github.com/Noisemaker111/qwen4-jonslatest):** about 66 to 70 tokens a second on an RTX 3070
- **[jgengine](https://github.com/Noisemaker111/jgengine):** a game engine made for coding agents, with [ten games you can play now](https://jgengine.com/games) (they're kinda bad right now)
- **[My T3 Code](https://github.com/Noisemaker111/t3code-custom):** a custom app for running lots of coding agents at once (really bad I think, idk)
- **[OpenCode plugins](https://github.com/Noisemaker111/opencode-plugins):** including what's left on your subscriptions

## Work in other people's projects

**Merged pull requests**

- [OpenCode](https://github.com/anomalyco/opencode/pull/29796): one-line fix for a page that jittered
- [React Grab](https://github.com/aidenybai/react-grab/pull/40): OpenCode integration
- [Videorc](https://github.com/TheOrcDev/videorc/pull/39): got it running on Windows
- [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack/pull/831): Better-Auth + Convex setup steps, and [an AI SDK version fix](https://github.com/AmanVarshney01/create-better-t-stack/pull/785)
- Parity: [landing page](https://github.com/parity-labs/parity/pull/1), [a transaction expiry fix](https://github.com/parity-labs/parity/pull/2), [the create page](https://github.com/parity-labs/parity/pull/3) and [token cards](https://github.com/parity-labs/parity/pull/4)
- [KarpeSlop](https://github.com/CodeDeficient/KarpeSlop/pull/1): shorter reports by merging duplicate findings
- [WriteEverythingForLLM](https://github.com/StephenBarnes/WriteEverythingForLLM/pull/1): internal IDs in exports

**Issues I reported that got fixed**

- mr-boxington on Windows: [building without Visual Studio](https://github.com/jdx/mr-boxington/issues/1280), [rebuilds breaking](https://github.com/jdx/mr-boxington/issues/1281), [links failing without admin rights](https://github.com/jdx/mr-boxington/issues/1282)
- varlock: [a silent crash on Windows](https://github.com/dmno-dev/varlock/issues/1209)
- T3 Code: [dev and live apps grouped together on the Windows taskbar](https://github.com/pingdotgg/t3code/issues/265)

<sub>MC Hyper, OpenARK and its streaming are early; back up your worlds. Streaming needs ARK on Steam and a server that offers it. Not affiliated with or endorsed by Studio Wildcard, Mojang or Microsoft.</sub>
