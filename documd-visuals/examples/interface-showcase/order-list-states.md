# Order List States (HTML/CSS)

**Best for**: a plan or acceptance checklist that has to show the states one screen must handle
**Avoid when**: only the happy path is in scope → use `order-list-screen.md`
**Answers**: what the order list shows when it is empty, loading or failing

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-st { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-st-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-st-title { font-size: 15px; font-weight: 700; }
    .ui-st-sub { font-size: 11px; color: #4b5563; }
    .ui-st-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .ui-st-panel { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-st-panel-head { display: flex; justify-content: space-between; align-items: center; padding: 7px 10px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; font-size: 10px; font-weight: 700; }
    .ui-st-id { margin-right: 5px; color: #2b66c4; font-weight: 800; }
    .ui-st-chip { padding: 2px 7px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 9px; font-weight: 700; text-transform: uppercase; }
    .ui-st-chip.err { border-color: #b82029; background: #f7d8da; color: #b82029; }
    .ui-st-body { display: grid; align-content: start; gap: 5px; padding: 10px; min-height: 132px; }
    .ui-st-row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; align-items: center; padding: 6px 8px; border: 1px solid #5b6b8c; border-radius: 3px; background: #ffffff; }
    .ui-st-row i { display: block; height: 6px; border-radius: 2px; background: #dfe5fb; }
    .ui-st-row.head { background: #eef2fb; }
    .ui-st-skel { height: 10px; border-radius: 3px; background: #dfe5fb; }
    .ui-st-skel.w70 { width: 70%; }
    .ui-st-skel.w45 { width: 45%; }
    .ui-st-center { display: grid; justify-items: center; gap: 8px; padding: 14px 0 8px; text-align: center; }
    .ui-st-icon { display: flex; justify-content: center; align-items: center; width: 34px; height: 34px; border: 1px solid #5b6b8c; border-radius: 8px; background: #dfe5fb; font-size: 15px; font-weight: 800; }
    .ui-st-icon.err { border-color: #b82029; background: #f7d8da; color: #b82029; }
    .ui-st-msg { font-size: 12px; font-weight: 700; }
    .ui-st-hint { font-size: 10px; color: #4b5563; }
    .ui-st-btn { display: inline-block; padding: 5px 12px; border: 1px solid #265aac; border-radius: 4px; background: #2b66c4; color: #ffffff; font-size: 10px; font-weight: 700; }
    .ui-st-btn.gray { border-color: #5b6b8c; background: #ffffff; color: #1f2937; }
    .ui-st-note { margin-top: 10px; font-size: 10px; color: #4b5563; }
  </style>
  <section class="ui-st">
    <div class="ui-st-head"><div><div class="ui-st-title">Order list · interface states</div><div class="ui-st-sub">four states the acceptance pass must cover — same frame, same header</div></div></div>
    <div class="ui-st-grid">
      <div class="ui-st-panel">
        <div class="ui-st-panel-head"><span><span class="ui-st-id">B1</span>Order list</span><span class="ui-st-chip">Default</span></div>
        <div class="ui-st-body">
          <div class="ui-st-row head"><i></i><i></i><i></i></div>
          <div class="ui-st-row"><i></i><i></i><i></i></div>
          <div class="ui-st-row"><i></i><i></i><i></i></div>
          <div class="ui-st-row"><i></i><i></i><i></i></div>
        </div>
      </div>
      <div class="ui-st-panel">
        <div class="ui-st-panel-head"><span><span class="ui-st-id">B1</span>Order list</span><span class="ui-st-chip">Empty</span></div>
        <div class="ui-st-body">
          <div class="ui-st-center"><div class="ui-st-icon">+</div><div class="ui-st-msg">No orders yet</div><div class="ui-st-hint">Orders you create will appear here.</div><span class="ui-st-btn">New order</span></div>
        </div>
      </div>
      <div class="ui-st-panel">
        <div class="ui-st-panel-head"><span><span class="ui-st-id">B1</span>Order list</span><span class="ui-st-chip">Loading</span></div>
        <div class="ui-st-body">
          <div class="ui-st-skel w70"></div>
          <div class="ui-st-skel"></div>
          <div class="ui-st-skel"></div>
          <div class="ui-st-skel w45"></div>
        </div>
      </div>
      <div class="ui-st-panel">
        <div class="ui-st-panel-head"><span><span class="ui-st-id">B1</span>Order list</span><span class="ui-st-chip err">Error</span></div>
        <div class="ui-st-body">
          <div class="ui-st-center"><div class="ui-st-icon err">!</div><div class="ui-st-msg">Couldn't load orders</div><div class="ui-st-hint">Check the connection and try again.</div><div><span class="ui-st-btn">Retry</span> <span class="ui-st-btn gray">Details</span></div></div>
        </div>
      </div>
    </div>
    <div class="ui-st-note">Every state shows a sentence and an action — colour alone never carries the state.</div>
  </section>
</div>

## Data Shape

A two-by-two grid of panels for one screen. Every panel repeats the same frame header with a state
chip, so the reader compares states rather than screens. The default panel carries the table rows;
empty and error are centred messages with an action; loading is a skeleton with the same rhythm as
the table. The error chip and icon use the `negative` family; everything else stays neutral.

## Key Options

| Option | Effect |
|---|---|
| State chip in every panel header | Names the state explicitly; the colour is a second cue, not the only one |
| Sentence + action in empty and error | Tells the plan what the state promises and what the user can do next |
| Loading skeleton, not a spinner glyph | Shows layout stability, which is the state's real acceptance criterion |
| Error family used once | Keeps the semantic colour meaningful instead of decorative |

## Pitfalls

- ❌ A state panel with no label → ✅ state chip plus sentence; never rely on a red border alone
- ❌ More than six states in one grid → ✅ keep four primary states here and note rare ones in prose
- ❌ A different shell per state → ✅ same frame header and body grid across all panels
- ❌ Showing a toast or transient overlay as a state → ✅ no animation; draw persistent states only

## Alternatives

| Variant | Use instead |
|---|---|
| The default screen at full size | `order-list-screen.md` |
| Structure before states are agreed | `profile-screen-wireframe.md` |
| Screens grouped by phase instead of by state | `phased-release-screens.md` |

<!-- source: interface-showcase screen kit — 2x2 state grid with labelled panels -->
