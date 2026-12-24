<div align="center">

# TIMELINE.ENGINEERING

*What if we could replay a plant’s history and change one decision?*

[![Live Observatory](https://img.shields.io/badge/Live-timeline.wastewater.stream-48b3c7?style=for-the-badge)](https://timeline.wastewater.stream/)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-0d1726?style=for-the-badge)](./LICENSE)
[![Data: Synthetic Demo](https://img.shields.io/badge/Data-Synthetic%20Demo%20(Not%20Real)-edc478?style=for-the-badge)](#-timeline-engineering-observatory--时间线工程观测站)

<p>
  <a href="#-timeline-keeper-and-the-three-councils">Three Councils</a> ·
  <a href="#-council-rules">Council Rules</a> ·
  <a href="#-timeline-engineering-observatory--时间线工程观测站">Observatory</a> ·
  <a href="#-interactive-3d-digital-plants">3D Plants</a> ·
  <a href="#-join-the-atlas">Join the Atlas</a> ·
  <a href="https://runzexu1314.github.io/">Author</a>
</p>

</div>

---

**Timeline Engineering** is a **Wastewater.Stream** project that turns the operating history of a wastewater treatment plant into a timeline. A branch shows how a different decision might have changed water quality and energy use, while the original record stays intact.

---

## 🏛 TIMELINE KEEPER and the Three Councils

**TIMELINE KEEPER** watches each timeline and can call for review. Three isolated AI councils guide the process—each receiving only the information permitted for its stage, while deliberations and rationale are withheld across handoffs.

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

### 📜 Council Rules

The finalized council rules (December 18, 2026) are archived in [`./council-rules/`](./council-rules/) in both English and Chinese:

| Council | Role | English PDF | Chinese PDF |
| :--- | :--- | :---: | :---: |
| **First Council** | Initiation of Timeline Intervention | [`First-Council-Rules-EN.pdf`](./council-rules/First-Council-Rules-EN.pdf) | [`First-Council-Rules-ZH.pdf`](./council-rules/First-Council-Rules-ZH.pdf) |
| **Second Council** | Timeline Intervention Decisions | [`Second-Council-Rules-EN.pdf`](./council-rules/Second-Council-Rules-EN.pdf) | [`Second-Council-Rules-ZH.pdf`](./council-rules/Second-Council-Rules-ZH.pdf) |
| **Third Council** | Timeline Branch Projection | [`Third-Council-Rules-EN.pdf`](./council-rules/Third-Council-Rules-EN.pdf) | [`Third-Council-Rules-ZH.pdf`](./council-rules/Third-Council-Rules-ZH.pdf) |

---

## 🌐 Timeline Engineering Observatory · 时间线工程观测站

The **[Atlas of Timelines](https://timeline.wastewater.stream/)** marks two simulated plants in **Hong Kong SAR** spanning a synthetic morning (`08:00`–`11:15`), with a built-in **CN / EN** language toggle, **Field guide**, **Pause motion**, and **Full screen** controls.

| Timeline | Light | Process | Scenario | Trajectory |
| :--- | :---: | :--- | :--- | :--- |
| **Chengwan** | Gold | Oxidation ditch | Rising influent load | Branches into **Original** and **Branch** paths at `09:45` |
| **Qingyu** | Ice-Blue | Membrane bioreactor (MBR) | Calmer influent profile | Follows **one unbroken path** to `11:15` |

> [!NOTE]
> Both timelines are read-only synthetic demonstrations (`Demo Timeline — Not real`). Their thresholds and outputs are illustrative, with no connection to operating equipment.

### 🏭 Interactive 3D Digital Plants

Double-click a section, double-tap on touchscreens, or press **`Enter`** from either timeline view to step inside a synchronized **3D digital wastewater treatment plant**:

| Timeline | Treatment Pipeline |
| :--- | :--- |
| **Chengwan** | `Headworks` → `Oxidation ditches` → `Clarifiers` → `UV channels` → `Outfall` |
| **Qingyu** | `Fine screens` → `Equalisation` → `Bioreactor` → `Membranes` → `UV & outfall` |

- **Real-time & 10-second navigation** — Drag the time ruler or touch a current to pick a moment. Press `←` / `→` to step **10 seconds** at a time, and `Space` to pause or resume playback.
- **Inspect equipment & signals** — Drag to orbit, scroll or pinch (or use `+` / `−`) to zoom, and select any treatment stage to inspect **10-second simulated signals** and **15-minute trailing trends**. Tap a reading to locate its sensor or equipment in 3D.
- **Compare diverging histories** — **Silver** marks shared readings; where paths differ, **blue** traces the **Original** and **gold** traces the **Branch**, with a solid dot marking the current instant.

### 🧭 Ask TIMELINE KEEPER

Select **TIMELINE KEEPER** anywhere in the observatory to ask questions in your own language:

- **Live verification** — Browsing the map, timelines, and 3D plants requires no verification. Live questions are verified on demand by Cloudflare before submission.
- **Privacy notice** — During a cloud watch, the owner’s ChatGPT receives your exact question and the relevant public record (questions may remain in that account’s conversation). Please omit personal details. Public Q&A is strictly read-only.
- **Live replies & offline mode** — Online visitors receive live replies only; marked saved answers appear exclusively when the browser is offline and the site is unreachable.

---

## 🌍 Join the Atlas

To help light up the map by sharing historical data from your wastewater treatment plant, select **Add your wastewater plant to the map** on [timeline.wastewater.stream](https://timeline.wastewater.stream/) or contact [**runzexu@ust.hk**](mailto:runzexu@ust.hk).

---

<div align="center">

[Explore the Observatory](https://timeline.wastewater.stream/) · [Timeline.Stream Journal](https://journal.timeline.contact/) · [TIMELINE.STREAM](https://github.com/RunzeXu1314/TIMELINE.STREAM) · [Author Homepage](https://runzexu1314.github.io/)

**Licensed under [`MITNC-1.0`](./LICENSE) (MIT + NO CLAUDE License) · © 2026 RunzeXU**

</div>
