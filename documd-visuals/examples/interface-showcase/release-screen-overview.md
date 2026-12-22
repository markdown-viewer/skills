# Release Screen Overview (HTML/CSS)

**Best for**: opening a development plan with the full screen inventory — what ships, grouped by module, with IDs
**Avoid when**: the reader only needs one screen → use `order-list-screen.md`
**Answers**: which screens are in scope, how they group by module, and which are deferred

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-ov-board { padding: 16px; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 8px; color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-ov-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .ui-ov-title { font-size: 15px; font-weight: 700; }
    .ui-ov-sub { font-size: 11px; color: #4b5563; }
    .ui-ov-chip { padding: 2px 8px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 10px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; }
    .ui-ov-group { margin: 0 0 8px; font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: #4b5563; }
    .ui-ov-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 14px; }
    .ui-ov-card { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-ov-card.later { border-style: dashed; }
    .ui-ov-mini { display: flex; height: 76px; border-bottom: 1px solid #5b6b8c; }
    .ui-ov-side { width: 22%; background: #eef2fb; border-right: 1px solid #5b6b8c; }
    .ui-ov-canvas { flex: 1; display: grid; gap: 4px; align-content: start; padding: 7px; }
    .ui-ov-canvas i { display: block; height: 7px; border-radius: 2px; background: #dfe5fb; }
    .ui-ov-tiles { display: grid; grid-template-columns: 1fr 1fr; gap: 4px; }
    .ui-ov-tiles i { height: 20px; }
    .ui-ov-fields i { height: 11px; border: 1px solid #5b6b8c; background: #f8fafc; }
    .ui-ov-meta { display: flex; justify-content: space-between; align-items: center; padding: 6px 8px; font-size: 10px; }
    .ui-ov-id { margin-right: 5px; font-weight: 800; color: #2b66c4; }
    .ui-ov-tag { padding: 1px 6px; border: 1px solid #265aac; border-radius: 8px; background: #d9e3f4; font-size: 9px; font-weight: 700; text-transform: uppercase; }
    .ui-ov-tag.p2 { border-color: #8a5a00; background: #fdeedc; color: #8a5a00; }
  </style>
  <section class="ui-ov-board">
    <header class="ui-ov-head">
      <div><div class="ui-ov-title">Release 1.0 · screen overview</div><div class="ui-ov-sub">six screens across three modules · one screen deferred</div></div>
      <span class="ui-ov-chip">6 screens</span>
    </header>
    <p class="ui-ov-group">Overview</p>
    <div class="ui-ov-grid">
      <div class="ui-ov-card"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas ui-ov-tiles"><i></i><i></i><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">A1</span>Dashboard</span><span class="ui-ov-tag">P1</span></div></div>
    </div>
    <p class="ui-ov-group">Orders</p>
    <div class="ui-ov-grid">
      <div class="ui-ov-card"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas"><i></i><i></i><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">B1</span>Order list</span><span class="ui-ov-tag">P1</span></div></div>
      <div class="ui-ov-card"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas ui-ov-fields"><i></i><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">B2</span>New order</span><span class="ui-ov-tag">P1</span></div></div>
      <div class="ui-ov-card later"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas"><i></i><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">B3</span>Order detail</span><span class="ui-ov-tag p2">P2</span></div></div>
    </div>
    <p class="ui-ov-group">Account</p>
    <div class="ui-ov-grid">
      <div class="ui-ov-card"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas"><i></i><i></i><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">C1</span>Customers</span><span class="ui-ov-tag">P1</span></div></div>
      <div class="ui-ov-card"><div class="ui-ov-mini"><div class="ui-ov-side"></div><div class="ui-ov-canvas ui-ov-fields"><i></i><i></i></div></div><div class="ui-ov-meta"><span><span class="ui-ov-id">D1</span>Settings</span><span class="ui-ov-tag">P1</span></div></div>
    </div>
  </section>
</div>

## Data Shape

A board of thumbnail cards grouped under module headings. Each card is a thin slice of the screen kit:
a sidebar strip, a canvas of placeholder bars or form fields, and a footer with `ID + name` and a
phase tag. The IDs here are the same IDs the per-screen figures carry, so the overview works as the
plan's figure index. A dashed card with a shaded tag marks a screen that ships later.

## Key Options

| Option | Effect |
|---|---|
| Group headings by module | Answers "what is in this module" before the reader opens a single screen |
| `P1` / `P2` tags | Separates in-scope from deferred at a glance; the dashed border repeats the signal |
| Canvas variants (rows vs fields) | A list screen and a form screen read differently even at thumbnail size |
| Full inventory in one figure | Lets the plan describe the release without nine separate thumbnails in prose |

## Pitfalls

- ❌ Thumbnails detailed enough to need a magnifier → ✅ keep three or four blocks per card; detail lives in the screen figure
- ❌ IDs that differ from the per-screen figures → ✅ one ID scheme across overview, showcase and walkthrough
- ❌ More than nine cards in one figure → ✅ split by module or by phase instead of shrinking further
- ❌ A deferred screen styled like a shipped one → ✅ dashed border and a shaded tag, not colour alone

## Alternatives

| Variant | Use instead |
|---|---|
| Screens grouped by delivery phase | `phased-release-screens.md` |
| One screen at full size | `order-list-screen.md` |
| A task that visits several screens in order | `order-creation-walkthrough.md` |

<!-- source: interface-showcase screen kit — screen inventory board -->
