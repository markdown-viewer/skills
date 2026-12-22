# Phased Release Screens (HTML/CSS)

**Best for**: a milestone-based plan showing which screens each phase delivers
**Avoid when**: every screen ships in one release → use `release-screen-overview.md`
**Answers**: which screens belong to phase 1 and which are later, at a glance

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-ph { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-ph-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-ph-title { font-size: 15px; font-weight: 700; }
    .ui-ph-sub { font-size: 11px; color: #4b5563; }
    .ui-ph-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .ui-ph-col { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-ph-col-head { display: flex; justify-content: space-between; align-items: center; padding: 8px 10px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-ph-col-name { font-size: 12px; font-weight: 700; }
    .ui-ph-col-sub { font-size: 10px; }
    .ui-ph-chip { padding: 2px 7px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 9px; font-weight: 700; text-transform: uppercase; }
    .ui-ph-chip.later { border-color: #8a5a00; background: #fdeedc; color: #8a5a00; }
    .ui-ph-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; padding: 10px; }
    .ui-ph-card { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 5px; }
    .ui-ph-card.later { border-style: dashed; }
    .ui-ph-mini { display: flex; height: 56px; border-bottom: 1px solid #5b6b8c; }
    .ui-ph-side { width: 20%; background: #eef2fb; border-right: 1px solid #5b6b8c; }
    .ui-ph-canvas { display: grid; flex: 1; align-content: start; gap: 3px; padding: 5px; }
    .ui-ph-canvas i { display: block; height: 5px; border-radius: 2px; background: #dfe5fb; }
    .ui-ph-canvas i.field { height: 9px; border: 1px solid #5b6b8c; background: #f8fafc; }
    .ui-ph-meta { padding: 5px 6px; font-size: 9px; font-weight: 700; }
    .ui-ph-id { margin-right: 4px; color: #2b66c4; font-weight: 800; }
    .ui-ph-note { margin-top: 10px; font-size: 10px; color: #4b5563; }
  </style>
  <section class="ui-ph">
    <div class="ui-ph-head"><div><div class="ui-ph-title">Release plan · screens by phase</div><div class="ui-ph-sub">phase 1 ships the order path; phase 2 adds detail and account screens</div></div></div>
    <div class="ui-ph-cols">
      <div class="ui-ph-col">
        <div class="ui-ph-col-head"><div><div class="ui-ph-col-name">Phase 1</div><div class="ui-ph-col-sub">MVP · weeks 1–4</div></div><span class="ui-ph-chip">3 screens</span></div>
        <div class="ui-ph-grid">
          <div class="ui-ph-card"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i></i><i></i><i></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">A1</span>Dashboard</div></div>
          <div class="ui-ph-card"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i></i><i></i><i></i><i></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">B1</span>Order list</div></div>
          <div class="ui-ph-card"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i class="field"></i><i class="field"></i><i class="field"></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">B2</span>New order</div></div>
        </div>
      </div>
      <div class="ui-ph-col">
        <div class="ui-ph-col-head"><div><div class="ui-ph-col-name">Phase 2</div><div class="ui-ph-col-sub">Expansion · weeks 5–8</div></div><span class="ui-ph-chip later">3 screens</span></div>
        <div class="ui-ph-grid">
          <div class="ui-ph-card later"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i></i><i></i><i></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">B3</span>Order detail</div></div>
          <div class="ui-ph-card later"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i></i><i></i><i></i><i></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">C1</span>Customers</div></div>
          <div class="ui-ph-card later"><div class="ui-ph-mini"><div class="ui-ph-side"></div><div class="ui-ph-canvas"><i class="field"></i><i class="field"></i></div></div><div class="ui-ph-meta"><span class="ui-ph-id">D1</span>Settings</div></div>
        </div>
      </div>
    </div>
    <div class="ui-ph-note">Dashed frames and the shaded chip mark later phases — the same convention as the overview.</div>
  </section>
</div>

## Data Shape

Two phase columns side by side, each with a column header (phase name, window, count) and a three-up
grid of thumbnail cards. Phase 1 cards use solid borders; phase 2 cards use dashed borders and a
shaded phase chip. Each card repeats the same miniature shell as the release overview, so the two
figures share a visual vocabulary and the plan can show either view of the same inventory.

## Key Options

| Option | Effect |
|---|---|
| Phase columns with a delivery window | Answers "what ships when" without a separate Gantt chart |
| Dashed card + shaded chip for later work | Two cues for deferred scope, so colour is never the only signal |
| Three cards per column | Keeps each phase scannable; split into a second figure when a phase grows past six |
| Same card shell as the overview | Lets the reader move between the release view and the phase view without relearning |

## Pitfalls

- ❌ Mixing scope and schedule into one long list → ✅ one column per phase, one grid per column
- ❌ A phase-2 screen that looks identical to phase 1 → ✅ dashed border and shaded tag on every deferred card
- ❌ Phase descriptions that only repeat the card names → ✅ put the delivery window or goal in the column header
- ❌ Shrinking cards until labels disappear → ✅ keep IDs readable; split the phase rather than reduce type size

## Alternatives

| Variant | Use instead |
|---|---|
| All screens in one grid regardless of phase | `release-screen-overview.md` |
| States of one screen instead of phases | `order-list-states.md` |

<!-- source: interface-showcase screen kit — phase columns for milestone plans -->
