Hi, I'm Jon. I rebuild games I love so they run better, working from their real files and checking every answer against the real thing. I set the direction and AI coding agents write most of the code, so I lean hard on checks that can tell me when something only *looks* right.

Most of this is unfinished, and I'm building it in the open.

## MC Hyper

A Minecraft 1.21.1 server and client, rewritten in [Blood](https://github.com/anomalyco/blood) from the real game's bytecode, data and assets. **[github.com/Noisemaker111/mc-hyper](https://github.com/Noisemaker111/mc-hyper)**

<p>
  <a href="https://github.com/Noisemaker111/mc-hyper/tree/server-list"><img alt="Server entries that match Minecraft" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2Fmc-hyper%2Fserver-list%2Fscore.json&query=%24.matched&label=server%3A%20entries%20that%20match%20Minecraft&color=5d9c3f"></a>
  <a href="https://github.com/Noisemaker111/mc-hyper/tree/server-list"><img alt="Entries on the server list" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2Fmc-hyper%2Fserver-list%2Fscore.json&query=%24.total&label=out%20of&color=555555"></a>
</p>

- **The server** runs and you can join it. It serves and saves a vanilla 1.21.1 world, with no Java for normal play. It runs plugins (those need a JDK) and lets clients from other releases join.
- **The score** comes from a list of everything the 1.21.1 server has. An entry counts only when Minecraft's own code was asked and every one of our answers was the same.
- **The client** reads your own `client.jar`, joins a server and draws and plays the world. It is further behind and has no published score yet.
- **Not finished.** Parts of the game are still missing or different, so keep a copy of any world you try. Mods and modpacks are paused.

Beside it, **[Minecraft Modding Tools](https://github.com/Noisemaker111/minecraft-modding-tools)** ports mods between versions and loaders, fixes broken modpacks and finds what causes lag. It is a [download](https://github.com/Noisemaker111/minecraft-modding-tools/releases/latest) for Windows and Linux.

## OpenARK

ARK: Survival Evolved's server, client and desktop app (with a mod studio), rebuilt in Blood from the real game. **[Download](https://openark.noisemakerjon.com/)** · **[Code](https://github.com/Noisemaker111/OpenARK)**

<p>
  <a href="https://openark.noisemakerjon.com/"><img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/site/installer.png" width="63%" alt="The OpenARK desktop app, showing a server to join and the features it adds"></a>
  <a href="https://github.com/Noisemaker111/OpenARK"><img src="https://raw.githubusercontent.com/Noisemaker111/OpenARK/main/ark-render/maps-art/TheIsland_relief.jpg" width="35%" alt="Relief map of ARK's The Island"></a>
</p>
<p>
  <a href="https://github.com/Noisemaker111/OpenARK/blob/whole-list/score.json"><img alt="Server entries that match ARK" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2FOpenARK%2Fwhole-list%2Fscore.json&query=%24.matched&label=server%3A%20entries%20that%20match%20ARK&color=c98a2b"></a>
  <a href="https://github.com/Noisemaker111/OpenARK/blob/whole-list/score.json"><img alt="Entries on the server list" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2FOpenARK%2Fwhole-list%2Fscore.json&query=%24.total&label=out%20of&color=555555"></a>
  <a href="https://github.com/Noisemaker111/OpenARK/blob/client-list/score.json"><img alt="Client entries that match ARK" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2FOpenARK%2Fclient-list%2Fscore.json&query=%24.matched&label=client%3A%20entries%20that%20match%20ARK&color=c98a2b"></a>
  <a href="https://github.com/Noisemaker111/OpenARK/blob/client-list/score.json"><img alt="Entries on the client list" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FNoisemaker111%2FOpenARK%2Fclient-list%2Fscore.json&query=%24.total&label=out%20of&color=555555"></a>
</p>

Not yet a replacement for the real game or server. The entries are very different in size, so the counts don't say how close a play session is.

## Tools

| Project | What it does |
|---|---|
| **[Compute](https://github.com/Noisemaker111/compute)** | Run builds, tests and GPU jobs here or on another machine you trust |
| **[binary-decompile](https://github.com/Noisemaker111/binary-decompile)** | Symbols, struct layouts and decompiled C from Windows and Linux programs, with no Java ([benchmarks](https://github.com/Noisemaker111/binary-decompile#readme)) |
| **[runtime-hook](https://github.com/Noisemaker111/runtime-hook)** | Watch and change live values inside a running program. Used on the ARK client and server |
| **[taskmgr-blood](https://github.com/Noisemaker111/taskmgr-blood)** | A Windows 11 Task Manager that draws on the CPU only, forked from [Hona's](https://github.com/Hona/taskmgr-blood) |
| **[t3code-custom](https://github.com/Noisemaker111/t3code-custom)** | My daily fork of [T3 Code](https://github.com/pingdotgg/t3code) for running many coding agents at once |
| **[opencode-plugins](https://github.com/Noisemaker111/opencode-plugins)** | Plugins for OpenCode, including what is left on your subscriptions |
| **[Shell Forensics](https://github.com/Noisemaker111/command-model)** | Reads what your coding agents actually ran in the shell, and how it failed |

<p>
  <a href="https://github.com/Noisemaker111/taskmgr-blood"><img src="https://raw.githubusercontent.com/Noisemaker111/taskmgr-blood/main/docs/processes.png" width="49%" alt="taskmgr-blood showing the processes tab"></a>
  <a href="https://github.com/Noisemaker111/compute"><img src="https://raw.githubusercontent.com/Noisemaker111/compute/main/docs/media/hub-basic.png" width="49%" alt="Compute's hub showing one PC's CPU, memory and graphics card"></a>
</p>

## Side quests

- **[Local models on a gaming PC](https://github.com/Noisemaker111/qwen4-jonslatest):** a 35B mixture-of-experts model (3B active) on one RTX 3070 with 8 GB, about 66–70 tokens/s in the fast build. That build misses my quality bar; the one that meets it does about 37–45. Built on a fork of [PolyStrata](https://github.com/simplexai-labs/PolyStrata).
- **[Fallout 4 multiplayer](https://github.com/Noisemaker111/fallout4multiplayer):** walk around the same world with a friend. Early and buggy.
- **[7 Days to Die mods](https://github.com/Noisemaker111/7days-public-mods):** the ones I've released.
- **[jgengine](https://github.com/Noisemaker111/jgengine):** a TypeScript game engine on three.js, made for coding agents, with [playable games](https://jgengine.com/games).
- **Server-side anti-cheat** experiments from player behaviour. Not public yet.

## In other people's projects

- **Merged:** getting [Videorc](https://github.com/TheOrcDev/videorc) running on Windows, an OpenCode integration for [React Grab](https://github.com/aidenybai/react-grab), fixes to [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack), a layout fix in [OpenCode](https://github.com/anomalyco/opencode), and UI work on [Parity](https://github.com/parity-labs/parity).
- **Open:** [eight pull requests](https://github.com/Hona/taskmgr-blood/pulls?q=is%3Apr+author%3ANoisemaker111) to taskmgr-blood and [map baking speedups](https://github.com/SunkenInTime/diorama/pulls?q=is%3Apr+author%3ANoisemaker111) for Diorama.
- **Reported:** [what I hit while building in Blood](https://github.com/anomalyco/blood/issues?q=author%3ANoisemaker111) and [Windows problems in mr-boxington](https://github.com/jdx/mr-boxington/issues?q=author%3ANoisemaker111).

## How I got here

| 2026 | What happened |
|---|---|
| **Early** | Contributing to other people's web and agent tools. |
| **Summer** | Started jgengine in TypeScript. |
| **Early December** | Started on ARK and then Minecraft in **Rust**: a native ARK renderer, mod tooling, a Minecraft server rewrite. |
| **Mid December** | Followed [Calcite](https://github.com/tinuxongit/calcite), a from-scratch Minecraft server that aims to match the original bug for bug. Some of my approach comes from seeing it. Forked [Horizon](https://github.com/horizon-rust/horizon) to try a mod layer on its Rust client. |
| **Late December** | Tried [Blood](https://github.com/anomalyco/blood) and moved ARK, Minecraft and the tooling over. |

**Next:** the MC Hyper client catching up to the server, and OpenARK looking and behaving like the real game at 1080p on Epic settings.

## Credit where it's due

- **[Calcite](https://github.com/tinuxongit/calcite)** by [tinuxongit](https://github.com/tinuxongit), for showing what a faithful rewrite looks like.
- **[Horizon](https://playhorizon.dev)** by Ludovic Marie and team, a Rust Minecraft client you can actually play today.
- **[Blood](https://github.com/anomalyco/blood)** by Anomaly, the language most of the new work is in.

<sub>Not affiliated with or endorsed by Studio Wildcard, Mojang or Microsoft. None of their game files are distributed here.</sub>
