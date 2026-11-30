---
permalink: /updates/nvk-fermi-vulkan-progress-and-hurdles/
layout: post
title: "nvk-fermi Vulkan Progress: SM20 Formatted Image Loads, CTS Sweeps, Zink/mpv, and Remaining Hurdles"
date: 2026-11-30 08:20:00 +0200
author: The AliveOS Project
tags:
  - Vulkan
  - NVK
  - Fermi
  - Nouveau
  - Mesa
  - Zink
---

Here is an update on the `nvk-fermi` Vulkan driver ([`vulkan-nouveau-aliveos`](https://github.com/Twilight0/vulkan-nouveau-aliveos)) on **NVIDIA GeForce GT 555M (`GF106` / `NVC3`, Fermi `SM21`)**, also tracked in [Discussion #55](https://github.com/Twilight0/nouveau-dkms/discussions/55) on `nouveau-dkms`.

---

## Recent Fixes & Findings

### 1. SM20 Formatted `imageLoad` Unpacking (`nak_nir_lower_tex.c`)
- `dEQP-VK.draw.renderpass.depth_bias.*` was failing `0/6` because its compute verification shader reads `rgba8` images via `imageLoad`, and on `SM20` (`NV90C0`/`NV9097`), `OpSuLd` lowers `image_load` to unformatted `suld.b` without unpacking pixel formats.
- Added `lower_sm20_image_load()` using `nir_format_unpack_rgba()` for `nak->sm < 30` on `image_load` and `bindless_image_load`.
- **Result:** `dEQP-VK.draw.renderpass.depth_bias.*` now passes **6/6 (100%)**, and tiled `dEQP-VK.image.load_store.with_format.2d.*` jumped from `22/234` to **39/39 tiled formats passing** (`78/234` total, with `39` `_linear` failures and `78` unsupported).

### 2. Clean Fermi `CB0` Selector Isolation (`nvk_cmd_buffer.h`, `nvk_cmd_draw.c`, `nvk_cmd_dispatch.c`)
- Replaced temporary `FERMI_TEST` environment hooks with `cmd->state.gfx.fermi_cb0_dirty` and `nvk_cmd_restore_fermi_cb0()`, isolating `NV9097` (3D) and `NV90C0` (compute) constant buffer selectors cleanly.

### 3. `SM20` `Op::R2UR` Gate (`from_nir.rs`)
- Gated `Op::R2UR` in `nir_intrinsic_as_uniform` on `self.sm.num_regs(RegFile::UGPR) > 0 && !DEBUG.no_ugpr()`, fixing panics across `dEQP-VK.subgroups.*`.

### 4. Fermi VA Quarantine `< 4 GiB` & `M2MF` Linear Copy Flush (`nvkmd_nouveau.h`, `nvk_cmd_copy.c`)
- Reduced `NVKMD_NOUVEAU_FERMI_VA_QUARANTINE_LEN` from `4096` to `512` so long CTS runs keep low VA allocations below `4 GiB` for `gf100.fuc3` linear CE transfers.
- Changed `nvk_cmd_m2mf_linear_copy()` `.completion_type` from `COMPLETION_TYPE_FLUSH_DISABLE` to `COMPLETION_TYPE_FLUSH_ONLY`.

---

## Verified Passing Tests & Clients (on `GF106`)

- **`testing/vk_smoke`:** **17/17** (`ALL SMOKE TESTS PASSED`, including `zink_shader_object`, `compute_image_rw`, `instanced_divisor`, and `sampler_lod_cts`)
- **`dEQP-VK` CTS Subsets (0 failures):**
  - `dEQP-VK.pipeline.monolithic.stencil.format.*`: **16,708 / 29,239** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.multi_draw.*`: **9,024 / 9,024** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.basic_draw.*`: **331 / 331** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.shader_draw_parameters.*`: **24 / 24** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.depth_bias.*`: **6 / 6** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.depth_clamp.*`: **82 / 118** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.scissor.*`: **22 / 22** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.linear_interpolation.*`: **12 / 21** Passed (`0` Failed)
  - `dEQP-VK.draw.renderpass.inverted_depth_ranges.*`: **10 / 12** Passed (`0` Failed)
  - `dEQP-VK.compute.pipeline.basic.*`: **74 / 81** Passed (`0` Failed)
  - `dEQP-VK.subgroups.shuffle.*`: **3,696 / 9,562** Passed (`0` Failed)
  - `dEQP-VK.subgroups.quad.*`: **1,320 / 3,415** Passed (`0` Failed)
  - `dEQP-VK.subgroups.vote.*`: **343 / 805** Passed (`0` Failed)
- **Real Vulkan Clients:**
  - **Mesa Zink (`MESA_LOADER_DRIVER_OVERRIDE=zink glxinfo -B`):** Enumerates `zink Vulkan 1.2(GeForce GT 555M (Dell XPS 17 L702X) (NVK GF106) (MESA_NVK))` with **OpenGL 4.5 (Core & Compatibility)** and **OpenGL ES 3.2**.
  - **`mpv --vo=gpu --gpu-api=vulkan`:** Renders and exits cleanly.

---

## Difficulties & System Freezes

- **Compute-to-Indirect-Draw GPU Hang (`indexed_data_from_compute`):**
  - Running `dEQP-VK.draw.renderpass.indirect_draw.indexed_data_from_compute.indirect_draw.triangle_list` triggered hard system freezes across multiple reboots (`job timeout`, `fifo: SCHED_ERROR 0d`, `nvkm_runl_preempt_wait` deadlock).
  - To diagnose it safely without locking up the machine, we used an `LD_PRELOAD` wrapper (`no_exec.so`) intercepting `DRM_IOCTL_NOUVEAU_EXEC` and `DRM_IOCTL_SYNCOBJ_WAIT` to inspect the compiled NIR/NAK shaders and `NVK_DEBUG=push_dump` command stream offline.
  - This revealed that `NV90C0` runs a bitwise-NOT compute shader over the indirect draw buffer (`~3 = 0xfffffffc` indices, `~1 = 0xfffffffe` instances) right before `NVK_MME_DRAW_INDEXED_INDIRECT` reads it via `nvk_cmd_buffer_push_indirect()`. `NV906F_SET_REFERENCE` does not stall `PFIFO` or guarantee `PFIFO` vs `NV90C0` L2 coherency, so `PFIFO` can read un-inverted `0xfffffffc` / `0xfffffffe` counts and wedge `PGRAPH`. Testing a `NV90C0_SET_REPORT_SEMAPHORE` + `NV906F_SEMAPHORE_ACQUIRE` barrier in `nvk_cmd_invalidate_deps` passed once, then hit `VK_ERROR_DEVICE_LOST` in the full suite (where `46/46` non-compute `indirect_draw.*` tests passed) and froze again on repeated solo runs, so that experiment was reverted pending a proper Fermi L2-to-DRAM/PFIFO sync or CPU/compute-safe indirect fallback.

- **Intermittent Draw Failures:**
  - `dEQP-VK.draw.renderpass.vertex_attribute_divisor.*` (`20/288` failed), `dEQP-VK.draw.renderpass.instanced.*` (`215/1016` failed), and `dEQP-VK.draw.renderpass.indexed_draw.update_index_buffer_before_draw_16` (`1/203` failed) still exhibit intermittent failures.
  - Diffing passing vs failing `NVK_DEBUG=push_dump` logs on `draw_multi_ext.non_zero.1` confirmed **zero differences** in the command stream, and the issue persists even with `NVK_DEBUG=push_sync`, `gart`, `coherent`, `zero_memory`, `no_cbuf`, and `NV9097_WAIT_FOR_IDLE` before draws.

---

## Remaining Known Gaps (before dropping `NVK_I_WANT_A_BROKEN_VULKAN_DRIVER=1`)

1. **`indirect_draw.indexed_data_from_compute.*`:** `PFIFO` vs `NV90C0` L2 coherency / GPU hang on Fermi indirect pushbufs.
2. **Intermittent instanced / divisor / index-update failures:** `vertex_attribute_divisor.*`, `instanced.*`, and sequential `update_index_buffer_before_draw_16`.
3. **`*_linear` storage images:** All `39/39` tiled `2d` formats pass in `image.load_store.with_format.2d.*`, while `39/39` `_linear` formats still fail.
4. **64-bit subgroup compile times & `SM20` image atomics:** `build_sm20_shuffle_scalar()` expands 64-bit shuffles into 64 `nir_ballot` ops per scalar (causing long compile times on `clustered.*` 64-bit shaders), and `suatom.p` (`imageAtomic*` lowering on `SM20`) is still unimplemented.
