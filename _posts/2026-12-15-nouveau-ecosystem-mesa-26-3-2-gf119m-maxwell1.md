---
permalink: /updates/nouveau-ecosystem-mesa-26-3-2-gf119m-maxwell1/
layout: post
title: "Nouveau Ecosystem Breakthrough: 3,200+ FPS on Fermi, Mesa 26.3.2 on AUR, GF119M DDR3 Reclocking, Maxwell 1 Fixes, and Zero-Stutter Telemetry"
date: 2026-12-15 19:40:00 +0200
author: The AliveOS Project
tags:
  - Nouveau
  - Mesa
  - Vulkan
  - NVK
  - Fermi
  - Maxwell
  - AliveOS
---

Over the past two weeks, the AliveOS Nouveau stack — [`nouveau-dkms`](https://github.com/Twilight0/nouveau-dkms), [`mesa-aliveos`](https://github.com/Twilight0/mesa-aliveos), [`vulkan-nouveau-aliveos`](https://github.com/Twilight0/vulkan-nouveau-aliveos), and [`nouveau-utils`](https://github.com/Twilight0/nouveau-utils) — has crossed several major hardware, compiler, and desktop-smoothness milestones.

The full community thread is also open in [GitHub Discussion #66](https://github.com/Twilight0/nouveau-dkms/discussions/66).

---

## Real-World Milestone: 3,200+ FPS `glxgears` on Fermi (`GF106M` / `NVC3`)

On our reference **Dell XPS L702X (`GF106M` / GeForce GT 555M, DDR3)** running the combined `nouveau-dkms` `v3.1.1-rc4` + `mesa-aliveos` `26.3.2-1` + `nouveau-utils` stack:

- **`glxgears` now exceeds 3,200+ FPS** with full DDR3 memory reclocking active and sub-millisecond transitions.
- The **per-second desktop micro-stutters** that previously occurred even at steady clocks are gone, thanks to the event-driven `nouveau-utils` daemon rewrite.
- Clean **OpenGL 4.6** rendering and pixel-exact 4 MiB RGBA8 FBO readback are verified with `nvc0` MS0 32bpp `0xd8` color tile compression enabled.

---

## 1. `nouveau-dkms` (`v3.1.1-rc4` → upcoming `v3.1.1`)

[`nouveau-dkms` `v3.1.1-rc4`](https://github.com/Twilight0/nouveau-dkms/releases/tag/v3.1.1-rc4) is live for testing with `37/37` clean `--fuzz=0` patches, passing `check-isolation` and `12/12` golden tests.

### `GF119M` DDR3 Reclocking Breakthrough
- Derived **7 targeted register and sequencing fixes** directly from `@Bonjour540`'s proprietary `390.157` `mmiotrace` on `GF119M` (GeForce 410M/520M/610M), including `0x10f6b8` MPLL divider sequencing, `0x10f924` DLL timing, and PMU `memx` script ordering.
- Confirmed working in the wild on `@kriho520m`'s **GT 520M** ([Discussion #34](https://github.com/Twilight0/nouveau-dkms/discussions/34)).
- **`rc3` (`3613113`)**: Added the host-side `NVD0` active-display reclock bracket (`0x610700 |= 0x1` / `0x625008 = 0x2`) after confirming zero FBPA/PHY/MPLL mismatches between `nvapeek` and `mmiotrace`.
- **`rc4` (`a11aefb`)**: Completed a full delta audit against `xnderv/nouveau-fix` and ported **single-strobe GPIO VID switching** for `GF117`/`GF119` (`0019`, `gf119_gpio_set_vid()` — eliminating intermediate voltage glitches on multi-pin VID transitions) alongside `nvkm_memx_fini()` / `gf100_ram_prog()` error propagation (`0011`/`0012`).

### Major Merged PRs & Fermi/Maxwell Fixes
- **PR #64 (`9487797`, `@pmdci`)**: Pre-Kepler `COPY0` (`0044-drm-nouveau-ce-channel-priv.patch`) channel-privilege fix.
- **PR #65 (`c3c33ce`, `@paulthedev`)**: **Maxwell 1 (`GM107`/`GM108`)** stability and performance bundle — FECS watchdog/halt protection, RM `580.196.07` GR tuning, and `GM108` boot-time `PRIVRING` read-fault fixes.
- **PRs #59, #62, #63**: Clocking, telemetry, and stability cleanups.
- **Issues #57 & #60 (`f73e9ee`)**: Guarded `NvFermiMemReclock` strictly to `NVKM_RAM_TYPE_DDR3` so GDDR5 cards are never touched by the DDR3 sequence, and removed an erroneous `NVKM_CLK_DOM_FLAG_CORE` flag on `nv_clk_src_mem` that broke `pstate` clock reporting.
- **`tools/nouveau-fermi-diag.py`**: Fixed BIT header parsing so diagnostic dumps work reliably across more Fermi VBIOS variants.

---

## 2. `mesa-aliveos` (`v26.3.2-1` — GitHub & AUR)

[`mesa-aliveos` `v26.3.2-1`](https://github.com/Twilight0/mesa-aliveos/releases/tag/v26.3.2-1) is tagged and published to the **AUR** (`mesa-aliveos` `26.3.2-1`).

- **PR #4 (`42b012a`, `@paulthedev`)**: Full rebase of all 17 patches (`0001`–`0017`, `-F0`) onto upstream **Mesa 26.3.2**.
- **`0017` `nvc0` MS0 32bpp `0xd8` Color Tile Compression**: Enables single-sample 32bpp color compression cleanly gated on `NOUVEAU_GETPARAM_COMPRESSED_TILE` (`0x1001`), while preserving stock-kernel `MS2/4/8` and `Z32` behavior (`a8f4180`) so users without `nouveau-dkms` never hit regressions.

---

## 3. `vulkan-nouveau-aliveos` (`1:26.3.2-1` — GitHub & AUR)

[`vulkan-nouveau-aliveos` `v26.3.2-1`](https://github.com/Twilight0/vulkan-nouveau-aliveos/releases/tag/v26.3.2-1) is tagged and published to the **AUR** (`vulkan-nouveau-aliveos` `1:26.3.2-1`).

- **PR #5 & PR #6 (`d89f87b`, `@paulthedev`)**: Full rebase onto **Mesa 26.3.2** (`--fuzz=0`) with major NVK and NAK improvements:
  - **Wayland WSI Hybrid / Optimus Fixes (`0016`/`0017`)**: Resolved hybrid-GPU presentation and modifier negotiation issues under Wayland.
  - **ZCULL Uncompressed Page-Aligned VA Fixes (`0018`/`0021`)**: Fixed page alignment on uncompressed ZCULL virtual addresses.
  - **NAK Compiler Optimizations**:
    - `0019`: `SM50+` literal-to-`c[1]` constant bank promotion.
    - `0020`: Bounded UBO vectorization.
    - `0022`: Pre-Turing vertex UBO constant-bank promotion.

---

## 4. `nouveau-utils` (`v2.7.0` + `master` → upcoming `v2.8.0`)

[`nouveau-utils`](https://github.com/Twilight0/nouveau-utils) underwent a major architectural cleanup to eliminate desktop micro-stutters and play nicely with hybrid/Optimus setups:

- **Event-Driven `AF_NETLINK` `UeventMonitor` (`v2.7.0`)**: Replaced 1 Hz polling with kernel uevent monitoring, eliminating the recurring ~101 ms ACPI EC reads and `drm_modeset_lock_all()` stalls that caused periodic frame pauses.
- **Unprivileged Sysfs Telemetry (`5cf2ae5`)**: Direct non-root reads of `gpu_clock`, `gpu_clock_measured`, `gpu_pstate`, and `gpu_busy_signals` when exposed by `nouveau-dkms`.
- **Optimus `D3cold` Runtime-PM Safety**: Prevents polling or status queries from waking a suspended discrete GPU unnecessarily.
- **Opt-In Persistence (`#3`)**: Added `--persist` / `LOCKED_STATE=` support and automatic coexistence with the in-kernel `NvDynClkGov` governor.
- **Clock Range Parsing (`#60`)**: Proper parsing of `cstep` `min-max` clock ranges in `nouveau-ctl status` (with `22/22` unit tests passing).

---

## Roadmap: What Comes Next

### Immediate (`v3.1.1` Final + `nouveau-utils v2.8.0`)
- Final hardware sign-off on `nouveau-dkms v3.1.1-rc4` (`GF119M` + `GF108` `#60` + Maxwell 1) and tag **`v3.1.1`**.
- Cut **`nouveau-utils v2.8.0`** (GitHub + AUR) with the new sysfs telemetry, `D3cold` safety, and `--persist` support.
- **Post-`v3.1.1` Kernel Base Rebase**: Rebase `nouveau-dkms` onto a newer upstream Linux kernel tree (`v7.3` target) once `v3.1.1` ships cleanly.

### Tier 3 (High-Impact Driver & Vulkan Work)
- **`GF116` / `GF114` / `GF104` GDDR5 Reclocking**: Capture `mmiotrace` evidence and safely bring GDDR5 Fermi cards up to parity with DDR3.
- **Mid-Render Downclock Stability**: Investigate VRAM/PTE fault reports during aggressive `900 → 324 MHz` mid-render downclocks ([Discussion #53](https://github.com/Twilight0/nouveau-dkms/discussions/53)).
- **NVK Fermi (`SM20`/`SM21`) Remaining CTS Gaps**: Resolve `indirect_draw.indexed_data_from_compute` L2/PFIFO coherency, intermittent instanced/divisor failures, `_linear` storage images, and `SM20` `suatom.p` image atomics.

### Tier 4 (Longer-Term Ecosystem)
- **Kepler (`GK10x`/`GK20x`) & Maxwell 2 (`GM20x`) Polish**: Expand dynamic clocking, compression, and NAK optimizations across generations.
- **3D Vision / Stereo Research**: Publish the experimental `3dvision` tooling once initial hardware testing is complete.
- **Automated Hardware Regression & `mmiotrace` Pipelines**: Continue streamlining one-command `mmiotrace` capture and analysis so community hardware reports turn into verified fixes even faster.

---

## Contributors & Testers

A huge thank you to everyone who contributed code, traces, and hardware testing for this cycle — especially **`@paulthedev`**, **`@pmdci`**, **`@Bonjour540`**, **`@kriho520m`**, **`@Dani-Thanks-you`**, **`@LSHqwq`**, and **`@xnderv`**.

If you test `nouveau-dkms v3.1.1-rc4`, `mesa-aliveos 26.3.2-1`, or `vulkan-nouveau-aliveos 1:26.3.2-1` on your hardware, please drop your results in [Discussion #66](https://github.com/Twilight0/nouveau-dkms/discussions/66)!
