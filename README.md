<img src="assets/banner.svg" width="100%" alt="NoisemakerJon: rebuilding games from their real files. Three small scenes labelled real, rebuilt and difference.">

Hi, I'm Jon. I'm trying to rebuild games I love so they run better, by working from their real files and comparing against the real thing. I set the direction and AI coding agents write most of the code, so I lean hard on checks that can tell me when something only *looks* right.

Most of this is unfinished, and I'm building it in the open.

## What I'm building

| Project | What it is | Where it stands |
|---|---|---|
| **[OpenARK](https://github.com/Noisemaker111/OpenARK)** | ARK: Survival Evolved client, desktop app and dedicated server in [Blood](https://github.com/anomalyco/blood), read from real game files | In progress. Not yet a replacement for the real game or server |
| **MC Hyper** ([client](https://github.com/Noisemaker111/mc-client-hyper)) | A Minecraft client and server meant to run real game and mod JARs without a JVM | Early. Not playable yet. Server code isn't public yet |
| **[Minecraft Modding Tools](https://github.com/Noisemaker111/minecraft-modding-tools)** | Port mods between versions and loaders, fix modpacks, find lag | [Downloadable](https://github.com/Noisemaker111/minecraft-modding-tools/releases/latest) for Windows and Linux |
| **[Compute](https://github.com/Noisemaker111/compute)** | Run builds, tests and GPU jobs here or on another machine you trust | Early release |
| **[jgengine](https://github.com/Noisemaker111/jgengine)** | A TypeScript game engine on three.js, made for coding agents | [Playable games](https://jgengine.com/games) and an npm package |
| **[drive](https://github.com/Noisemaker111/drive)** | Drive a running game or app and pixel-diff its frame; a small standalone take on Marrow's idea | New. Your app has to speak its protocol |
| **Reverse-engineering tools** ([binary-decompile](https://github.com/Noisemaker111/binary-decompile), [runtime-hook](https://github.com/Noisemaker111/runtime-hook)) | A decompiler and a live function hooker, both in Blood | Both public. Decompiler tested on Linux only. Hooker works on Linux and under Wine; not yet tried on real Windows or a real game |

<p>
  <a href="https://jgengine.com/games/fernwild"><img src="https://raw.githubusercontent.com/Noisemaker111/jgengine/main/apps/web/public/covers/fernwild.webp" width="32%" alt="Wildwire, a game built on jgengine"></a>
  <a href="https://jgengine.com/games/drift-foundry"><img src="https://raw.githubusercontent.com/Noisemaker111/jgengine/main/apps/web/public/covers/drift-foundry.webp" width="32%" alt="Drift Foundry, a game built on jgengine"></a>
  <a href="https://jgengine.com/games/harbor-heat"><img src="https://raw.githubusercontent.com/Noisemaker111/jgengine/main/apps/web/public/covers/harbor-heat.webp" width="32%" alt="Harbor Heat, a game built on jgengine"></a>
</p>

## How I got here

| 2026 | What happened |
|---|---|
| **Summer** | Started jgengine in TypeScript. |
| **Early December** | Started on ARK and then Minecraft in **Rust**: a native ARK renderer, mod tooling, a Minecraft server rewrite. This was before I'd come across Blood or Marrow. |
| **Mid December** | Followed [Calcite](https://github.com/tinuxongit/calcite), a from-scratch Minecraft server that aims to match the original bug for bug. Some of my approach comes from seeing it. Forked [Horizon](https://github.com/horizon-rust/horizon) to try a mod layer on its Rust client. |
| **Late December** | Tried [Blood](https://github.com/anomalyco/blood), paused the Rust rewrites and started moving ARK, Minecraft and the tooling over. |
| **Now** | Saw [Marrow](https://github.com/MarrowMC/marrow) drive a real game from the command line and diff the picture, and I'm adopting that pattern in my own projects. |

**Next:** MC Hyper's client and server together in one place beside the modding tools, OpenARK looking and behaving like the real game at 1080p on Epic settings, and more of the tools public as they're ready.

## Side quests

- **[Local models on a gaming PC](https://github.com/Noisemaker111/qwen4-jonslatest):** a 35B mixture-of-experts model (3B active) on one RTX 3070 with 8 GB, about 66–70 tokens/s in the fast build. That build misses my quality bar; the one that meets it does about 37–45. Built on a fork of [PolyStrata](https://github.com/simplexai-labs/PolyStrata).
- **[Shell Forensics](https://github.com/Noisemaker111/command-model):** reads what your coding agents actually ran in the shell, and how it failed.
- **Server-side anti-cheat** experiments from player behaviour. Not public yet.

## Credit where it's due

A lot of this stands on other people's work:

- **[Marrow](https://marrowmc.com)** by Luke Parker ([Hona](https://github.com/Hona)) and contributors, a Minecraft mod loader written in Blood. The semantic `drive` interface and 5× pixel diff I use for testing are their idea.
- **[Calcite](https://github.com/tinuxongit/calcite)** by [tinuxongit](https://github.com/tinuxongit), for showing what a faithful rewrite looks like.
- **[Horizon](https://playhorizon.dev)** by Ludovic Marie and team, a Rust Minecraft client you can actually play today.
- **[Blood](https://github.com/anomalyco/blood)** by Anomaly, the language most of the new work is in.

<sub>Not affiliated with or endorsed by Studio Wildcard, Mojang or Microsoft. None of their game files are distributed here.</sub>
