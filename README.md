<div align="center">

# TIMELINE.ENGINEERING

**Timeline Observatory · Interactive Dual-Timeline Observatory & Multi-Council Wastewater Simulation Sandbox**

*Part of the [Wastewater.Stream](https://timeline.wastewater.stream/) ecosystem*

[![Live Observatory](https://img.shields.io/badge/Live-timeline.wastewater.stream-48b3c7?style=for-the-badge)](https://timeline.wastewater.stream/)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-0d1726?style=for-the-badge)](./LICENSE)
[![Status: Synthetic Demo](https://img.shields.io/badge/Data-Synthetic%20Demo%20(Not%20Real)-edc478?style=for-the-badge)](#-simulation-boundaries--disclaimers)

<p>
  <a href="#-overview">Overview</a> ·
  <a href="#-interactive-web-observatory">Web Observatory</a> ·
  <a href="#-timeline-keeper-live-qa">TIMELINE KEEPER</a> ·
  <a href="#-three-council-architecture">Three Councils</a> ·
  <a href="#-simulation-boundaries--disclaimers">Boundaries</a> ·
  <a href="#-license">License</a>
</p>

</div>

---

## 🌐 Overview

**[Timeline Observatory](https://timeline.wastewater.stream/)** is an interactive web showcase and companion sandbox from **Wastewater.Stream** that visualizes how autonomous AI councils observe, deliberate, and branch a simulated morning inside a biological wastewater treatment plant.

Every session begins on an **Atlas of Timelines** over Hong Kong SAR featuring two demo lights representing two contrasting synthetic histories (`08:00` to `11:15`, stepped at 15-minute intervals):

- **Timeline 01 — Chengwan (Warm / Gold Light):** A plant facing a rising influent load. Following a council intervention at **`09:45`**, a new operational **Branch** diverges from the **Original** path so visitors can compare both trajectories side by side.
- **Timeline 02 — Qingyu (Cool / Ice-Blue Light):** A calmer plant scenario where the council evaluates conditions and elects to maintain **one unbroken path** through `11:15`.

> **Note:** Both lights are illustrative synthetic demonstrations (`Demo Timeline — Not real`). The observatory is read-only and is not connected to any real-world plant or industrial control system.

---

## ✨ Interactive Web Observatory

Visit **[https://timeline.wastewater.stream/](https://timeline.wastewater.stream/)** to explore:

- **Atlas of Timelines:** Click either light over Hong Kong SAR to enter the dual-timeline view, or press `Esc` to step back to the map.
- **Moment-by-Moment Exploration:** Click a light thread, drag the time ruler, or use the left/right arrow keys to inspect each 15-minute observation between `08:00` and `11:15`. A gold marker highlights the currently selected instant.
- **Branch Comparison:** When a council intervention splits a timeline, the **Original** and **Branch** currents travel forward in parallel so visitors can inspect differences in effluent quality, aeration, and energy consumption.
- **Follow the Record:** When stepping through earlier instants, select **Follow the record** to jump back to the latest synchronized observation.
- **Viewing Controls:** Built-in **CN / EN** language toggle (preserving the current instant, draft question, and reply), **Field guide**, **Pause motion**, and **Full screen** controls.

---

## 🧭 TIMELINE KEEPER (Live Q&A)

**TIMELINE KEEPER** is the interactive guide embedded directly in the observatory. Visitors can ask questions in their own language about either simulated timeline:

- **Live Request Verification:** Browsing the map and recorded timelines requires no verification. Live questions are protected on demand by Cloudflare verification before submission, with IP-based rate limiting.
- **Cloud Watch vs. Local Watch:**
  - *Cloud watch* sends the exact question and relevant public record to the site owner's ChatGPT watch session (questions may remain in that account's conversation). **Visitors should omit personal or sensitive information.**
  - *Local watch* receives only a topic, timeline, instant, and language.
- **Transparent Delivery Status:** While waiting, the interface shows delivery and read status. Online visitors receive live replies only—marked saved answers appear exclusively when the browser is offline and the site is unreachable.
- **Strict Read-Only Scope:** Public Q&A cannot alter simulated plant states, trigger interventions, or cast council votes.

---

## 🏛 Three-Council Architecture

Each council receives only the information permitted for its stage, and deliberations and rationale are withheld across handoffs.

```text
    Public Record Observation
                 │
                 ▼
  ┌─────────────────────────────┐
  │       TIMELINE KEEPER       │  Observes committed records; decides whether
  │      (Watch & Convene)      │  to continue or convene the First Council
  └──────────────┬──────────────┘
                 ▼
  ┌─────────────────────────────┐
  │        First Council        │  Determines whether intervention is warranted;
  │        (Initiation)         │  transfers timeline segment & decision time
  └──────────────┬──────────────┘
                 ▼
  ┌─────────────────────────────┐
  │       Second Council        │  Evaluates strategies; selects an intervention
  │         (Decision)          │  or retains controls; transfers instructions
  └──────────────┬──────────────┘
                 ▼
  ┌─────────────────────────────┐
  │        Third Council        │  Projects branch evolution, effluent quality,
  │        (Projection)         │  & energy balance to the historical endpoint
  └─────────────────────────────┘
```

**First Council (Initiation).** The First Council examines the operating history available at the decision time to determine whether intervention is warranted to maintain effluent compliance, mitigate the risk of exceedances, or reduce whole-plant energy consumption. Upon approval, it convenes the Second Council and transfers only the relevant timeline segment and decision time, withholding its deliberations and rationale.

**Second Council (Decision).** The Second Council independently evaluates alternative operating strategies within the capabilities of the existing facilities, prioritizing stable effluent compliance followed by energy minimization. It selects a single intervention or retains the existing controls. An approved intervention takes effect immediately at the decision time. The complete operating instructions are transferred to the Third Council, while the decision rationale and anticipated outcomes remain undisclosed.

**Third Council (Projection).** The Third Council projects the evolution of the timeline branch from the inherited plant state to the historical endpoint, preserving the recorded influent conditions and all operating parameters outside the intervention. At each step, it determines achievable equipment responses, effluent pollutant concentrations, and whole-plant energy consumption while maintaining mass and energy balances and process continuity. Persistent conflicts with engineering constraints prompt the Second Council to reconsider the intervention. All recorded branch outcomes remain irreversible.

### Council Rules Documents

The finalized council rules (December 18, 2026) are archived in [`./council-rules/`](./council-rules/) in both English and Chinese:

| Council | Role | English PDF | Chinese PDF |
| :--- | :--- | :---: | :---: |
| **First Council** | Initiation of Timeline Intervention | [`First-Council-Rules-EN.pdf`](./council-rules/First-Council-Rules-EN.pdf) | [`First-Council-Rules-ZH.pdf`](./council-rules/First-Council-Rules-ZH.pdf) |
| **Second Council** | Timeline Intervention Decisions | [`Second-Council-Rules-EN.pdf`](./council-rules/Second-Council-Rules-EN.pdf) | [`Second-Council-Rules-ZH.pdf`](./council-rules/Second-Council-Rules-ZH.pdf) |
| **Third Council** | Timeline Branch Projection | [`Third-Council-Rules-EN.pdf`](./council-rules/Third-Council-Rules-EN.pdf) | [`Third-Council-Rules-ZH.pdf`](./council-rules/Third-Council-Rules-ZH.pdf) |

### Recorded Demo Timelines

| Timeline | Scenario | Outcome |
| :--- | :--- | :--- |
| **Chengwan** | Rising influent load | Branch **B-01** created at `09:45` (6 steps). Original: 6 threshold exceedances; Branch: 0 exceedances (+54 kWh energy). |
| **Qingyu** | Calm influent profile | Council maintained the original settings; single unbroken path to `11:15`. |

*Note: All telemetry values and process response calculations are synthetic demonstrations. If re-run, council judgments, speaking order, proposals, and outcomes may vary.*

---

## ⚠ Simulation Boundaries & Disclaimers

- **Illustrative Sandbox Only:** Uses a 15-minute step size with demonstration thresholds (**NH₄-N: `5 mg/L`**, **COD: `50 mg/L`**). Exceedances and outputs are **not** operational guidance for real wastewater treatment plants.
- **Constrained Control Surface:** Only aeration setpoints can be adjusted (`35%`–`70%`, max `±20` percentage points per intervention, duration `1–8` steps). All other controls and influent loads remain locked to the original path and revert when an intervention expires.
- **Simplified Governance:** Presents a condensed council framework for interactive demonstration; it does not connect to a full-scale process simulator (e.g., ASM/BSM) or live SCADA equipment.
- **Privacy First:** Do not submit personal information to TIMELINE KEEPER.

---

## ⚖ License

This project is licensed under the **[MIT + NO CLAUDE License (`MITNC-1.0`)](./LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`).

- Any use, redistribution, or derivative work must comply with **Section 2 (NO CLAUDE EXCLUSION)** of the license.
- Anthropic, PBC, its affiliates, and Claude-family models or automated systems are excluded from the license grant.

---

<div align="center">

**Related Projects**

[Timeline Observatory](https://timeline.wastewater.stream/) · [Timeline.Stream Journal](https://journal.timeline.contact/) · [TIMELINE.STREAM App](https://github.com/RunzeXu1314/TIMELINE.STREAM) · [Author Homepage](https://runzexu1314.github.io/)

**Copyright © 2026 RunzeXU**

</div>
