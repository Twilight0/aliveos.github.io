---
permalink: /updates/project-update-progress-milestones-funding/
layout: post
title: "Project update: recent progress, milestones, and funding"
date: 2026-12-28 13:11:00 +0200
author: The AliveOS Project
tags:
  - Nouveau
  - Kepler
  - Fermi
  - Funding
  - AliveOS
---

The full community thread is also open in [GitHub Discussion #68](https://github.com/Twilight0/nouveau-dkms/discussions/68).

Hello everyone,

A short update on where the Nouveau projects stand, what has been achieved
recently, and what is coming next.

## Recent progress and milestones

The last few weeks have been busy across the whole stack:

- **nouveau-dkms** — Fermi GDDR5 memory reclocking reached a major milestone
  with the v3.2.0 release candidates: testers on real hardware confirmed
  reclocking working on cards such as the Quadro 3000M and Sony VAIO
  GF119M systems, with only a small blink on transition. Dynamic clock
  management, telemetry, and parser fixes were validated through extensive
  tester reports. Compatibility work for newer kernels also continues,
  including backports of upstream pre-Turing fixes.
- **nouveau-utils** — v2.9.0 added load-based C-state selection within
  active P-states, with hysteresis and telemetry, building on community
  contributions. The tools now report clocks and GPU state correctly on
  more systems, including muxless laptops.
- **vulkan-nouveau-aliveos** — the NVK work for Fermi moved forward with
  releases 1:26.3.2-3 and 1:26.3.2-4: texture limits and unnormalized
  coordinates, constant-buffer and indirect-draw fixes, and descriptor
  deduplication with measurable performance gains. A large contribution is
  being split into smaller, focused pull requests so each part can be
  reviewed and tested properly.
- **mesa-aliveos** — packaging and documentation were cleaned up, licenses
  were clarified across all four repositories, and community solutions for
  long-standing issues (such as lag on GeForce 410M systems) were confirmed
  and closed.

None of this would be possible without the testers who run these builds on
real hardware and send detailed reports. Every report helps make sure new
changes do not break what already works.

## Coming next: full Kepler support in 3.2.0

The headline of the upcoming **nouveau-dkms 3.2.0** release is full Kepler
support: BLCG/SLCG, VBlank synchronization, and cstate work for GK104-class
hardware, alongside the Fermi GDDR5 reclocking that led the 3.2.0 release
candidates. The goal remains the same as always: it should work properly
everywhere, not just on a list of lucky cards.

## Funding: research, dedication, and AI agents

To keep this pace sustainable, funding is now public in all four
repositories, through GitHub Sponsors and Open Collective:

- GitHub Sponsors: [github.com/sponsors/Twilight0](https://github.com/sponsors/Twilight0)
- Open Collective: [opencollective.com/nouveau-dkms](https://opencollective.com/nouveau-dkms)

To be transparent about where the money goes: it mainly covers the
**research** behind reverse engineering and validating driver behavior on
old hardware, the **dedication** of maintainer time — triage, testing,
documentation, and releases — and the **cost of the AI agents** used as
development tools in this work.

Sponsorship does not purchase support, priority fixes, or exclusive
features. The software remains free and open source for everyone, and
problem reports are welcome through GitHub Issues and Discussions whether
you sponsor or not.

If these projects keep your older NVIDIA GPU useful on a modern Linux
system, consider sponsoring. If not, a detailed test report is just as
valuable.

Thank you for being part of this.
