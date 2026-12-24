<div align="center">

# TIMELINE.ENGINEERING

*What if we could replay a plant’s history and change one decision?*

[**Explore the Observatory**](https://timeline.wastewater.stream/) · [Council rules (EN / CN)](./council-rules/) · [About the author](https://runzexu1314.github.io/)

</div>

**Timeline Engineering** is a Wastewater.Stream project that turns the operating history of a wastewater treatment plant into a timeline. A branch shows how a different decision might have changed water quality and energy use, while the original record stays intact.

## TIMELINE KEEPER and the Three Councils

**TIMELINE KEEPER** watches each timeline and can call for review. Three isolated AI councils guide the process—each receiving only the information permitted for its stage, with deliberations and rationale withheld across handoffs:

- **First Council (Initiation)** — Examines the operating history at the decision time to determine whether intervention is warranted to maintain effluent compliance, mitigate exceedance risks, or reduce whole-plant energy consumption. Upon approval, it convenes the Second Council and transfers only the relevant timeline segment and decision time.
- **Second Council (Decision)** — Independently evaluates alternative operating strategies within existing facility capabilities, prioritizing stable compliance followed by energy minimization. It selects a single intervention or retains existing controls, transferring complete operating instructions to the Third Council.
- **Third Council (Projection)** — Projects the branch from the inherited plant state to the historical endpoint while preserving recorded influent conditions and unchanged parameters, maintaining mass and energy balances and process continuity. Persistent constraint conflicts prompt reconsideration by the Second Council.

The finalized council rules (December 18, 2026) are archived in [`./council-rules/`](./council-rules/): First Council ([EN](./council-rules/First-Council-Rules-EN.pdf) / [中文](./council-rules/First-Council-Rules-ZH.pdf)) · Second Council ([EN](./council-rules/Second-Council-Rules-EN.pdf) / [中文](./council-rules/Second-Council-Rules-ZH.pdf)) · Third Council ([EN](./council-rules/Third-Council-Rules-EN.pdf) / [中文](./council-rules/Third-Council-Rules-ZH.pdf)).

## Timeline Engineering Observatory · 时间线工程观测站

The **[Atlas of Timelines](https://timeline.wastewater.stream/)** marks two simulated plants in Hong Kong SAR spanning a synthetic morning (`08:00`–`11:15`), with a built-in **CN / EN** language toggle:

- **Chengwan** *(Oxidation ditch)* — Faces a rising influent load and forks into **Original** and **Branch** paths at `09:45`. Stages: *Headworks → Oxidation ditches → Clarifiers → UV channels → Outfall*.
- **Qingyu** *(Membrane bioreactor)* — Experiences a calmer load and follows one unbroken path to `11:15`. Stages: *Fine screens → Equalisation → Bioreactor → Membranes → UV & outfall*.

### What You Can Do

- **Travel along the currents:** Drag the time ruler or touch a thread to inspect any moment; press `←` / `→` to step **10 seconds** at a time and `Space` to pause or resume real-time playback.
- **Step inside the 3D digital plants:** Double-click a section, double-tap on touchscreens, or press `Enter` to orbit each plant and inspect equipment. View **10-second simulated signals** and **15-minute trailing trends**, and tap a reading to locate its sensor. **Silver** marks shared readings; where paths diverge, **blue** traces the original and **gold** traces the branch.
- **Ask TIMELINE KEEPER:** Select TIMELINE KEEPER in the observatory to ask questions in your own language. Live requests are verified by Cloudflare; during a cloud watch, the owner’s ChatGPT receives your exact question and the relevant public record, so please omit personal details. Public Q&A is read-only.

*Both timelines are read-only synthetic demonstrations (`Demo Timeline — Not real`) with no connection to operating equipment.*

## Join the Atlas

To help light up the map by sharing historical data from your wastewater treatment plant, select **Add your wastewater plant to the map** on [timeline.wastewater.stream](https://timeline.wastewater.stream/) or contact [runzexu@ust.hk](mailto:runzexu@ust.hk).

---

[Timeline.Stream Journal](https://journal.timeline.contact/) · [TIMELINE.STREAM](https://github.com/RunzeXu1314/TIMELINE.STREAM) · [MIT + NO CLAUDE License](./LICENSE) · © 2026 RunzeXU
