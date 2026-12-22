# Order Creation Walkthrough (HTML/CSS)

**Best for**: explaining, step by step, which screens one task passes through in a development plan
**Avoid when**: the screens exist only as an inventory → use `release-screen-overview.md`
**Answers**: the order of screens for creating an order, and what the user does at each step

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-flow { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-flow-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-flow-title { font-size: 15px; font-weight: 700; }
    .ui-flow-sub { font-size: 11px; color: #4b5563; }
    .ui-flow-row { display: grid; grid-template-columns: 1fr 24px 1fr 24px 1fr 24px 1fr; align-items: stretch; }
    .ui-flow-card { display: flex; flex-direction: column; overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-flow-top { display: flex; align-items: center; gap: 6px; padding: 7px 8px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-flow-num { display: flex; flex: none; justify-content: center; align-items: center; width: 18px; height: 18px; border-radius: 50%; background: #2b66c4; color: #ffffff; font-size: 10px; font-weight: 800; }
    .ui-flow-name { font-size: 10px; font-weight: 700; }
    .ui-flow-id { color: #2b66c4; font-weight: 800; }
    .ui-flow-body { display: grid; flex: 1; align-content: start; gap: 5px; padding: 9px 8px; }
    .ui-flow-body i { display: block; height: 7px; border-radius: 2px; background: #dfe5fb; }
    .ui-flow-body i.on { background: #d9e3f4; border: 1px solid #265aac; }
    .ui-flow-body i.field { height: 11px; border: 1px solid #5b6b8c; background: #f8fafc; }
    .ui-flow-body i.btn { width: 62%; height: 12px; background: #2b66c4; border: 1px solid #265aac; }
    .ui-flow-body i.short { width: 55%; }
    .ui-flow-done { display: flex; justify-content: center; align-items: center; width: 24px; height: 24px; border-radius: 50%; background: #daeedd; border: 1px solid #298b3c; color: #1f7a33; font-size: 12px; font-weight: 800; }
    .ui-flow-cap { padding: 7px 8px; border-top: 1px solid #5b6b8c; background: #f8fafc; font-size: 10px; line-height: 1.35; }
    .ui-flow-arrow { display: flex; justify-content: center; align-items: center; color: #676f7e; font-size: 16px; }
  </style>
  <section class="ui-flow">
    <div class="ui-flow-head"><div><div class="ui-flow-title">Order creation · screen walkthrough</div><div class="ui-flow-sub">four screens, one task — the numbers are the order a user meets them</div></div></div>
    <div class="ui-flow-row">
      <div class="ui-flow-card">
        <div class="ui-flow-top"><span class="ui-flow-num">1</span><span class="ui-flow-name"><span class="ui-flow-id">B1</span> Order list</span></div>
        <div class="ui-flow-body"><i class="on"></i><i></i><i></i><i class="short"></i><i class="btn"></i></div>
        <div class="ui-flow-cap">Pick a draft order or start a new one.</div>
      </div>
      <div class="ui-flow-arrow">→</div>
      <div class="ui-flow-card">
        <div class="ui-flow-top"><span class="ui-flow-num">2</span><span class="ui-flow-name"><span class="ui-flow-id">B2</span> New order</span></div>
        <div class="ui-flow-body"><i class="field"></i><i class="field"></i><i class="field"></i><i class="short"></i><i class="btn"></i></div>
        <div class="ui-flow-cap">Fill customer, items and delivery date.</div>
      </div>
      <div class="ui-flow-arrow">→</div>
      <div class="ui-flow-card">
        <div class="ui-flow-top"><span class="ui-flow-num">3</span><span class="ui-flow-name"><span class="ui-flow-id">B3</span> Review</span></div>
        <div class="ui-flow-body"><i></i><i></i><i class="short"></i><i class="field"></i><i class="btn"></i></div>
        <div class="ui-flow-cap">Confirm totals and stock before saving.</div>
      </div>
      <div class="ui-flow-arrow">→</div>
      <div class="ui-flow-card">
        <div class="ui-flow-top"><span class="ui-flow-num">4</span><span class="ui-flow-name"><span class="ui-flow-id">B4</span> Confirmation</span></div>
        <div class="ui-flow-body"><div class="ui-flow-done">✓</div><i></i><i class="short"></i><i class="field"></i></div>
        <div class="ui-flow-cap">Receipt, copy link and return to the list.</div>
      </div>
    </div>
  </section>
</div>

## Data Shape

A horizontal strip of step cards separated by arrows. Each card has the same three layers: a step
header (number badge + screen ID and name), a simplified screen body of placeholder bars, and a
caption naming the user's action at that step. The step numbers and arrows carry the order; the
caption carries the intent, so the reader does not have to decode the placeholder blocks.

## Key Options

| Option | Effect |
|---|---|
| Numbered badge + screen ID in the header | Ties the step to the screen figure the plan already has |
| Caption inside the frame | Survives rasterisation, so the figure explains itself in an export |
| One highlighted row (`on`) at step 1 | Shows the selection that starts the flow |
| Arrow as a text glyph | No SVG marker IDs to collide when the same document repeats the figure |

## Pitfalls

- ❌ Listing screens without the action between them → ✅ every arrow step gets a one-line caption
- ❌ More than four screens in one row → ✅ split the flow into two rows or drop to the three key steps
- ❌ A full high-fidelity screen in each step → ✅ simplified bodies; the full screen is its own figure
- ❌ Branching error paths inside the same strip → ✅ put the happy path here and show states separately

## Alternatives

| Variant | Use instead |
|---|---|
| The same screens as a flat inventory | `release-screen-overview.md` |
| A three-step setup wizard instead of a task | `onboarding-wizard-walkthrough.md` |
| Changes between current and proposed screens | `legacy-to-new-order-screen.md` |

<!-- source: interface-showcase screen kit — step strip with numbered frames -->
