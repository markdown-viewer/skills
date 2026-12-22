# Customer Profile Screen — Wireframe (HTML/CSS)

**Best for**: agreeing a mobile screen's structure before visual design, or showing plan scope in a low-fidelity register
**Avoid when**: the visual language is part of the decision → use the themed treatment in `order-list-screen.md`
**Answers**: which regions the profile screen has, and where content and the tab bar sit

<div style="max-width: 420px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-prof-frame { background: #f8fafc; border: 1px solid #5b6b8c; border-radius: 22px; overflow: hidden; color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-prof-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 10px 14px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-prof-id { margin-right: 8px; font-size: 11px; font-weight: 800; letter-spacing: 0.08em; color: #2b66c4; }
    .ui-prof-name { font-size: 12px; font-weight: 700; }
    .ui-prof-chips { display: flex; gap: 5px; }
    .ui-prof-chip { padding: 2px 6px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 9px; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; }
    .ui-prof-screen { background: #ffffff; }
    .ui-prof-status { display: flex; justify-content: space-between; padding: 6px 16px; background: #f8fafc; border-bottom: 1px solid #5b6b8c; font-size: 10px; }
    .ui-prof-nav { display: flex; align-items: center; gap: 10px; padding: 10px 16px; border-bottom: 1px solid #5b6b8c; }
    .ui-prof-nav b { font-size: 13px; }
    .ui-prof-nav span { font-size: 11px; }
    .ui-prof-body { display: grid; gap: 14px; padding: 14px 16px; }
    .ui-prof-avatar { width: 56px; height: 56px; border-radius: 50%; background: #dfe5fb; border: 1px solid #5b6b8c; }
    .ui-prof-lines { display: grid; gap: 6px; }
    .ui-prof-bar { height: 10px; border-radius: 3px; background: #dfe5fb; }
    .ui-prof-bar.w70 { width: 70%; }
    .ui-prof-bar.w45 { width: 45%; }
    .ui-prof-bar.w85 { width: 85%; }
    .ui-prof-section { margin: 0; font-size: 10px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: #4b5563; }
    .ui-prof-row { display: grid; grid-template-columns: 1fr 44px; gap: 8px; align-items: center; padding: 8px 10px; border: 1px solid #5b6b8c; border-radius: 4px; background: #f8fafc; }
    .ui-prof-row .ui-prof-bar { height: 8px; }
    .ui-prof-primary { padding: 9px; border: 2px solid #334155; border-radius: 6px; background: #dfe5fb; text-align: center; font-size: 12px; font-weight: 700; }
    .ui-prof-tabs { display: grid; grid-template-columns: repeat(3, 1fr); padding: 9px 0; border-top: 1px solid #5b6b8c; background: #f8fafc; text-align: center; font-size: 10px; }
    .ui-prof-tabs .on { font-weight: 800; }
  </style>
  <section class="ui-prof-frame">
    <header class="ui-prof-head">
      <div><span class="ui-prof-id">C1</span><span class="ui-prof-name">Customer profile</span></div>
      <div class="ui-prof-chips"><span class="ui-prof-chip">Mobile</span><span class="ui-prof-chip">Wireframe</span></div>
    </header>
    <div class="ui-prof-screen">
      <div class="ui-prof-status"><span>9:41</span><span>5G · 82%</span></div>
      <div class="ui-prof-nav"><span>←</span><b>Customer</b><span>···</span></div>
      <div class="ui-prof-body">
        <div class="ui-prof-avatar"></div>
        <div class="ui-prof-lines"><div class="ui-prof-bar w70"></div><div class="ui-prof-bar w45"></div></div>
        <p class="ui-prof-section">Recent orders</p>
        <div class="ui-prof-row"><div class="ui-prof-bar w85"></div><div class="ui-prof-bar"></div></div>
        <div class="ui-prof-row"><div class="ui-prof-bar w70"></div><div class="ui-prof-bar"></div></div>
        <p class="ui-prof-section">Contact</p>
        <div class="ui-prof-lines"><div class="ui-prof-bar w85"></div><div class="ui-prof-bar w45"></div></div>
        <div class="ui-prof-primary">New order</div>
      </div>
      <div class="ui-prof-tabs"><span>Overview</span><span class="on">Orders</span><span>Profile</span></div>
    </div>
  </section>
</div>

## Data Shape

A phone frame: frame header, status bar, nav bar, body, tab bar. Content is drawn as `surface-2` bars
rather than prose, because a wireframe is answering "where does each region sit", not "what does the
copy say". The one labelled control is the primary action; everything else stays a placeholder until
the structure is agreed.

## Key Options

| Option | Effect |
|---|---|
| `Wireframe` chip in the frame header | Tells the reader this is structure, not final visual design |
| Placeholder bars with varied widths | Shows text hierarchy without inventing copy or a second colour |
| Bounded primary action | Marks the one decision the screen is for, even in a low-fidelity frame |
| Bottom tab bar with one active item | Declares the app-level navigation that the plan must build |

## Pitfalls

- ❌ Real labels on every element in a wireframe → ✅ placeholder bars; labels belong to the mockup
- ❌ Semantic colours in a wireframe → ✅ `surface-*` fills + `line` borders; save status colour for the themed screen
- ❌ A different nav bar per screen → ✅ reuse one phone shell across the app's mobile screens
- ❌ A phone frame wider than its content needs → ✅ keep the root near 390–420px so the export stays legible

## Alternatives

| Variant | Use instead |
|---|---|
| Themed desktop mockup | `order-list-screen.md` |
| Mobile steps shown as a sequence | `onboarding-wizard-walkthrough.md` |
| The default screen plus its states | `order-list-states.md` |

<!-- source: interface-showcase screen kit — phone frame and wireframe fidelity -->
