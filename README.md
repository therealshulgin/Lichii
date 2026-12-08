<!--
# SPDX-FileCopyrightText: Copyright 2025 Eden Emulator Project
# SPDX-License-Identifier: GPL-3.0-or-later

# SPDX-License-Identifier: GPL-2.0-or-later
-->

<h2 align="center">⚠️ Lichii has no official website ⚠️</h2>

> [!CAUTION]
> **Lichii has no official website.** The only site run by this project is the **game compatibility website, [lichii.zortos.me](https://lichii.zortos.me)**, for compatibility reports only. Download Lichii **only** from this repository's [releases page](https://github.com/zortos293/Lichii/releases). Any other "Lichii" website or download (such as lichii.org) is not ours and may contain malware ([#545](https://github.com/zortos293/Lichii/issues/545)).

<p align="center">
  <img src="dist/branding/lichii_icon_with_logo.png" alt="Lichii" width="600">
</p>

# Lichii

[![Total downloads](https://img.shields.io/github/downloads/zortos293/Lichii/total)](https://github.com/zortos293/Lichii/releases) [![Latest release downloads](https://img.shields.io/github/downloads/zortos293/Lichii/latest/total)](https://github.com/zortos293/Lichii/releases) [![Latest release](https://img.shields.io/github/v/release/zortos293/Lichii)](https://github.com/zortos293/Lichii/releases)

Lichii is an experimental, open-source Nintendo Switch and Switch 2 emulator written in C++. It builds on Eglantine, Eden, yuzu and Sudachi, preserving their contributions while developing this fork's game compatibility and renderer fixes.

This is an independent fork, not an official release of those upstream projects. Lichii is not affiliated with Nintendo.

Visit the [Lichii game compatibility website](https://lichii.zortos.me) to find games and compare community compatibility reports.

## Performance Benchmarks (this fork)

This fork (`therealshulgin/Lichii`) tracks upstream `zortos293/Lichii` (`nx2` / `build-596`, which integrated Layer 1 of [PR #3166](https://github.com/zortos293/Lichii/pull/3166) via [PR #3190](https://github.com/zortos293/Lichii/pull/3190)) and adds the remaining **Lot T Wave P0** optimizations: non-blocking `KickPendingFencesAsync`, fused ASTC-to-BC transcoding with a reusable `DeviceLocal` scratch buffer, VRAM-tiered reuse pool, `BindSparse` timeline semaphore ordering, `NeedNow` shader job priority, per-SSBO `NonWritable`/`Coherent` SPIR-V, host FP16 upscalers, DCC-friendly present targets, and lock-free `.nup`/VFS streaming (**`6.84×` faster** DKB `.nup` I/O: `156.9 → 22.9 ms`, zero `>16 ms` spikes).

> **Methodology**: Strict apples-to-apples comparison using identical `clang-cl 22.1.8` ThinLTO + PGO + AVX2 flags, **`-Clean` (0% profiling overhead)** in alternating runs on the same machine, and **`EDEN_NX2_NVIDIA_FP16` OFF by default**.

### Laptop RTX 3080 (8 GB VRAM, Ryzen 9 6900HX, Performance Mode)

| Game & Res. | Old `nx2` (`cd92133`) | Upstream `nx2` (`4a6aa07`, Phases 1–14) | **Unified PR `#3166` + Lot T** | **Net Delta vs Upstream (`4a6aa07`)** |
|---|---:|---:|---:|---|
| ***Mario Kart World* — 2K** | `27.82 FPS` (`p50` 33.7 ms) | `29.68 FPS` (`p50` 32.2 ms, `max` 235.0 ms, 4,941 MiB) | **`46.42 FPS`** (`p50` **19.8 ms**, `max` **113.9 ms**, **4,207 MiB**) | **`+56.4%` FPS**, **`-734 MiB` VRAM**, **`max -51.5%`** |
| ***Mario Kart World* — 4K** | `29.85 FPS` (`p99` 56.5 ms) | `31.84 FPS` (`p99` 49.0 ms, `max` 189.4 ms, 6,561 MiB) | **`46.12 FPS`** (`p99` **35.3 ms**, `max` **136.1 ms**, **5,473 MiB**) | **`+44.8%` FPS**, **`-1,088 MiB` VRAM**, **`p99 -27.9%`** |
| ***Donkey Kong Bananza* — 2K** | `68.29 FPS` (`p50` 14.3 ms) | `77.87 FPS` (`p50` 12.6 ms, `max` 24.5 ms, 0 stut) | **`99.12 FPS`** (`p50` **9.81 ms**, `max` **16.6 ms**, **`0`** stut) | **`+27.3%` FPS**, `p50 -22.3%`, **`max -32.2%`** |
| ***Donkey Kong Bananza* — 4K** | `56.11 FPS` (`67` stut) | `69.49 FPS` (`p50` 13.8 ms, `max` 237.1 ms, 2,599 MiB) | **`85.38 FPS`** (`p50` **11.3 ms**, `max` **46.4 ms**, **2,491 MiB**) | **`+22.9%` FPS**, **`-108 MiB` VRAM**, **`max -80.4%`** |
| ***Ocarina of Time* — 2K** | `31.87 FPS` (`p50` 30.8 ms) | `34.08 FPS` (`p50` 28.8 ms, 4,339 MiB, 0 stut) | **`36.49 FPS`** *(3/3 clean)* (`p50` **26.0 ms**, **4,040 MiB**, **`0`** stut) | **`+7.1%` FPS**, `p50 -9.6%`, **`-299 MiB` VRAM** |
| ***Ocarina of Time* — 4K** | `27.74 FPS` (`19` stut) | `30.19 FPS` (`p50` 31.6 ms, `max` 115.4 ms, 6,948 MiB) | **`30.61 FPS`** (`p50` **30.5 ms**, `max` **79.2 ms**, **6,669 MiB**) | **`+1.4%` FPS**, **`-279 MiB` VRAM**, **`max -31.4%`** |

### Desktop RTX 4090 Reference (24 GB VRAM, Ryzen 9 7950X — Layer 1 vs `cd92133`)

| Game & Scene | `nx2` (`cd92133`, Clang+PGO) | **Layer 1 (`pr/perf-opt-clean`)** | Net Delta |
|---|---:|---:|---|
| ***Ocarina of Time* — 5K (`2880p`)** | `55.69 FPS` (`p99` 24.2 ms, `max` 72.8 ms) | **`60.00 FPS` locked** (`p99` **21.3 ms**, `0` stut) | **`+7.7%` → exact 60.0 Hz lock at 5K** |
| ***Ocarina of Time* — 2K Zone-Load (`0–30 s`)** | `51.24 FPS` (`p99` 68.6 ms, `max` 581.8 ms) | **`54.55 FPS`** (`p99` **26.6–34.8 ms**, `max` **321.8–406.2 ms**) | **`p99 -49.3%` to `-60.0%`**, **`max -30.2%` to `-46.4%`** |
| ***Donkey Kong Bananza* — 2K / 5K Intro** | `58.95 FPS` (`max` 219.6 ms, `5` stut; `QC` 2,975/s) | **`59.76 FPS`** (`max` **112.0 ms**, **`1`** stut; `QC` **240/s**) | **`max -49.0%`**, **`-80%` stutters**, **`QC -91.9%`** |
| ***Mario Kart World* — 2K / 5K Open World** | `50.80 FPS` (`p99` 37.4 ms, `24` stut; boot 31.0 s) | **`58.49 FPS`** (`p99` **29.2 ms**, **`9`** stut; boot **25.0 s**) | **`+15.1%` FPS**, **`-62.5%` stutters**, **boot `-19.4%`** |

## Downloads and setup

Download Lichii only from this repository's [releases page](https://github.com/zortos293/Lichii/releases). Lichii has no other download site: archives offered elsewhere, such as lichii.org, are not built by this project, and one has been reported to install malware ([#545](https://github.com/zortos293/Lichii/issues/545)).

Linux ARM64 now ships only the standard AppImage and tarball. If no update appears on an older ARM64 PGO build, download the standard ARM64 package from the releases page.

On Windows, extract the entire build archive and run **lichii.exe**. Use homebrew you have permission to run, or your own games and system files dumped from a console you own, where permitted by applicable law. Games, keys and firmware are not included. The project does not provide download sources for them. Owning a console or game does not by itself establish permission to bypass access controls or redistribute its files.

### Existing saves and settings

Lichii uses its own profile: `%APPDATA%\lichii` on Windows, and the `lichii` directories under `$XDG_DATA_HOME`, `$XDG_CONFIG_HOME` and `$XDG_CACHE_HOME` on Linux and macOS. Without XDG overrides, these are `~/.local/share/lichii`, `~/.config/lichii` and `~/.cache/lichii`. An existing portable `user/` directory still takes priority and is not imported or changed by the wizard.

On the first non-portable GUI launch, Lichii offers to import Eden and other detected emulator profiles. Back up `%APPDATA%\eden` first on Windows, or the old data, config and cache directories on Unix, and close the source emulator. Choose **Keep Old Data** to copy without changing the source, then check your saves and relaunch. Existing destination data is retained in backup directories rather than merged. Move also retains a source backup until you remove it yourself; Link deliberately shares settings and saves. Paths outside the imported data root remain shared and unchanged. An interrupted import offers recovery on the next launch. `eden-cli`, including `--help` and `--version`, refuses to initialize configuration until you import or explicitly choose **Start fresh** in the GUI.

## Compatibility and issue reports

Compatibility and performance vary by game, hardware and driver. Rendering errors, stutters and crashes remain possible. Passing automated tests does not establish that a game renders correctly, and this project makes no universal frame-rate guarantee.

Browse [community compatibility reports](https://lichii.zortos.me/reports) for results with each player's build and setup.

Desktop reporting requires a build containing [PR #303](https://github.com/zortos293/Lichii/pull/303) and is not available in build 88. In builds that include it, play and stop a Switch 2 game, then right-click that game and choose **Submit compatibility report**. Only the latest session in the current Lichii process is eligible.

Confirm the matching website catalog entry and review the editable machine, game, setup, and enabled add-on details prefilled where available. Check the public preview and give explicit consent before submitting. Nothing uploads automatically, and the native v1 reporter does not read or upload logs or files.

When [reporting an issue](https://github.com/zortos293/Eglantine/issues), include:

- The exact build, game version, CPU, GPU and driver version.
- Relevant settings and steps to reproduce the problem.
- A screenshot and the log from the affected session, after checking it for personal information.

Do not upload game files, keys, firmware or private account information. Bug bundles, GPU traces, shader dumps, pipeline caches and crash dumps can also contain game data. Do not attach them to public reports; ask a maintainer for handling instructions before sharing them. Plain-text logs should be checked for sensitive information before posting.

## Building and contributing

See the [build guide](docs/Build.md), [user documentation](docs/user/README.md) and [coding guidelines](docs/Coding.md). Some inherited documentation and internal build target names still use upstream names. The GUI build target is `lichii`; its output is `lichii.exe` on Windows and `lichii` on other desktop platforms.

Keep changes focused and distinguish code-level checks from actual gameplay testing.

## Artwork
Art created by YOB (yobslab)
The supplied Lichii logo, icon and library artwork are in [dist/branding](dist/branding). Windows, Linux and macOS icon resources are generated from that artwork by [Generate-LichiiIcons.ps1](tools/Generate-LichiiIcons.ps1).

## Support Lichii

Lichii is free and stays free. If you want to help, you can donate in crypto. Donations help pay for the AI tools and build machines used to develop this open-source project faster.

**Solana (SOL)**
```text
JepEjfyWjGjhJvHSrqj52KtLjcbbbmUh1iGqerYBF4w
```

**Ethereum (ETH)**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

**Bitcoin (BTC)**
```text
bc1qcvxdpf4qvdhqp8ee4s355cjmxrzsphsdwpl8w4
```

**BNB Smart Chain (BNB)**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

**Polygon**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

Send each coin on its matching network. Coins sent on the wrong network can't be recovered.

> [!NOTE]
> Donations are voluntary gifts and are non-refundable. A donation does not buy any product, service, perk, early access, exclusive build, priority support or say in the project. Every release stays free and public for everyone.

## Credits and license

Lichii inherits the work of the Eglantine, Eden, yuzu and Sudachi projects and their contributors, including Eglantine's original developer Camille LaVey. Upstream attribution and third-party license obligations continue to apply.

See [LICENSE.txt](LICENSE.txt) and the source files for applicable license terms.
