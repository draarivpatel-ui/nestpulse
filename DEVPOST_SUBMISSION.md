# NestPulse Devpost submission

## Elevator pitch

NestPulse is an offline service bench for planning a personal home NAS, combining RAID capacity math, memory fitting, cleanup planning, automation rule checks, and rebuild risk analysis in one zero dependency page. Every number is computed locally from labeled demo data, with the arithmetic and the limits visible.

## Links

- Live demo: <https://draarivpatel-ui.github.io/nestpulse/>
- Repository: <https://github.com/draarivpatel-ui/nestpulse>

## 60-second judge demo script

**One click, 30 seconds.** The problem statement sits at the top of the page: planning a home NAS means juggling drive capacity, memory budgets, photo cleanup, automation clashes and rebuild risk in separate calculators and forum posts, with none of them showing their arithmetic. Under it, press **Run 30s Judge Demo** once. The **Live proof** card fills in one move every five seconds, and every line is computed by the shipped math modules on the values the page already holds, so the proof changes when the controls above it change:

1. **Storage Doctor.** RAID 5 and RAID 6 usable space, efficiency and rebuild time for the drives on the page.
2. **Memory Fit.** How many catalog entries fit the current budget and context, and the largest one that fits with the share of the budget it uses.
3. **Tidy Plans.** Proposals, reclaimable bytes and the lower confidence proposals still hidden at the current threshold.
4. **Rule Forge.** Rule fires across the demo logs, predicted conflicts by kind, and validation notes.
5. **Resilience and URE Lab.** Rebuild loss risk for RAID 5, 6 and 10 at the drive error rate class in use, and the lowest risk of any level.
6. **Digest and self tests.** The deterministic self test count, whether the report digest verifies, and the different digest one moved field produces.

The card closes with a verdict computed from those six moves. A second press on the button jumps straight to the verdict. The card is a polite live region, so a screen reader hears each move as it lands. The manual walk-through below covers the same ground for anyone who wants to drive the page by hand.

**0 to 8 seconds - Orientation.** Open the live demo. Point to the **Offline Demo** pill, the module index, and the spec strip: the page runs offline, has zero dependencies, uses synthetic data, and is MIT licensed.

**8 to 18 seconds - Storage Doctor.** The starting state is **Drives** 4, **Drive size** 8 TB, and **Rebuild speed** 250 MB per second. Change the drive count or speed. The RAID cards update usable space, raw capacity, efficiency, fault tolerance, and rebuild windows, while the footnote explains TB versus TiB and the single stream rebuild assumption.

**18 to 27 seconds - Memory Fit.** Start with **RAM or VRAM budget (GB)** 8, **Context length (tokens)** 8,192, and **Show only models that fit** checked. Raise the context length or budget. The table recomputes Best Quant, Weights, KV Cache, Total, and Verdict for each visible catalog row.

**27 to 36 seconds - Tidy Plans.** Move **Minimum confidence** below and above 50 percent. The labeled demo library produces ranked proposals for exact duplicates, burst sets, copy suffix patterns, and aged screenshots. Toggle **Keep the newest copy when deduplicating** and point out that no file is proposed for removal twice.

**36 to 45 seconds - Rule Forge.** Click **Rerun Dry Run**. Nine demo rules are checked against three days of synthetic hourly sensor logs. Show **Potential Conflicts**, **Validation Notes**, and **Fires per Rule**, including the distinction between a predicted conflict and one observed in the logs.

**45 to 52 seconds - Cross-Panel Insights.** Move **Target usable capacity** and change **Context length for the memory frontier**. The storage frontier, memory frontier, cleanup curve, conflict graph, and most entangled rules ranking all recompute from the same math modules used by the earlier panels.

**52 to 60 seconds - Resilience and URE Lab.** Switch among **Consumer 1e-14**, **NAS 1e-15**, and **Enterprise 1e-16**. Click **Verify and Tamper Demo** and **Run Self Tests**. Close on the SHA-256 digest line: JSON, CSV, and Markdown exports carry the same fingerprint, while the footnote states that no NAS hardware is connected.

## Inspiration

A home NAS touches storage planning, local compute, photo cleanup, automation, and failure risk, but each decision usually lives in a different calculator or forum post. NestPulse explores what a single local-first service bench could look like when every answer shows its arithmetic and admits its assumptions.

## What it does

NestPulse ships six working browser panels. Storage Doctor compares RAID 0, 1, 5, 6, and 10. Memory Fit checks illustrative catalog entries against quantization, memory budget, and context length. Tidy Plans ranks cleanup proposals over a synthetic library manifest. Rule Forge detects automation conflicts and replays synthetic sensor logs. Cross-Panel Insights searches capacity, memory, cleanup, and conflict frontiers. Resilience and URE Lab estimates rebuild loss risk, exports digest-stamped reports, restores bookmarked state, and runs deterministic self tests.

Nothing is scanned on the user's machine, no real NAS is controlled, and no network request is needed by the application.

## How we built it

The project is a static single page app written with vanilla HTML, CSS, and JavaScript. It has no dependencies, no build step, and no backend. Shared math modules are loaded by both the browser interface and the Node test suite.

The test suite exercises RAID math, memory fitting, cleanup planning, rule conflict detection, insights searches, resilience math, digest exports, static accessibility contracts, and live panel rendering through a zero dependency DOM shim.

## Challenges

The hardest challenge was making the page useful without implying that a simplified planning model is a measurement of real hardware. RAID rebuilds, memory requirements, file cleanup, and automation behavior all have edge cases. The interface handles that by labeling demo data, spelling out formulas, separating predicted conflicts from observed log events, and marking unavailable RAID states instead of drawing false low risk curves.

Another challenge was keeping the page rigorous while staying dependency free. The DOM shim, SHA-256 implementation, canonical state codec, CSV escaping, and export verifier all had to be small enough to inspect and strong enough to test.

## Accomplishments

- Six working planning panels run entirely in one static page.
- Every module reuses shared math that is directly covered by Node tests.
- The interface shows formulas, units, confidence bands, assumptions, and data provenance beside the results.
- The resilience lab stamps JSON, CSV, and Markdown exports with one canonical SHA-256 digest.
- Bookmarked state uses a whitelisted fail-closed hash codec.
- The test suite includes math, invariant, regression, accessibility, compliance, and live DOM interaction coverage.
- A one-button 30 second judge demo sits above the fold. It calls the same math modules as the panels, reports real computed results in a polite live region, and ends with a verdict that follows the page inputs.

## What we learned

Local-first tools earn trust by showing their work. A number without a formula is easy to ship but hard to judge, while a visible assumption lets the user decide whether the model fits the situation. Synthetic data can also be a feature when it is labeled clearly and designed to expose edge cases.

## What's next

- Optional import of user supplied RAID, memory, library, and automation data without sending it anywhere.
- Exportable planning reports with more comparison scenarios.
- Richer accessibility review with screen reader users.
- More exhaustive validation of browser share links across versions.
- A small adapter layer that could read real NAS telemetry if the owner explicitly provides it.

## Assistance disclosure

Human-directed automated coding assistance was used during implementation and documentation. The author reviewed the source, math, tests, and final copy. The shipped page does not call a remote inference service, does not generate live content, and does not send data anywhere.

## Local verification

Exact test command declared in `package.json`:

```sh
npm test
```

Equivalent direct command:

```sh
node --test tests/*.test.js
```
