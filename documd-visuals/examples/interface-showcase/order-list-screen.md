# Order List Screen (HTML/CSS)

**Best for**: showing one planned interface at readable size in a development plan, spec or acceptance doc
**Avoid when**: the structure is still undecided and colour would overstate it → use a wireframe such as `profile-screen-wireframe.md`
**Answers**: what the order list screen contains, and which actions the plan has to build

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-ord-frame { background: #f8fafc; border: 1px solid #5b6b8c; border-radius: 8px; overflow: hidden; color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-ord-head { display: flex; justify-content: space-between; align-items: center; padding: 10px 14px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-ord-id { margin-right: 8px; font-size: 11px; font-weight: 800; letter-spacing: 0.08em; color: #2b66c4; }
    .ui-ord-name { font-size: 14px; font-weight: 700; }
    .ui-ord-chips { display: flex; gap: 6px; }
    .ui-ord-chip { padding: 2px 8px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 10px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; }
    .ui-ord-body { display: grid; grid-template-columns: 176px 1fr; }
    .ui-ord-side { padding: 14px 12px; display: grid; align-content: start; gap: 14px; background: #eef2fb; border-right: 1px solid #5b6b8c; }
    .ui-ord-brand { font-size: 13px; font-weight: 800; }
    .ui-ord-nav { display: grid; gap: 4px; font-size: 12px; }
    .ui-ord-nav div { padding: 6px 8px; border-radius: 4px; }
    .ui-ord-nav .on { background: #dfe5fb; font-weight: 700; }
    .ui-ord-main { background: #ffffff; }
    .ui-ord-top { display: flex; justify-content: space-between; align-items: center; padding: 11px 16px; background: #f8fafc; border-bottom: 1px solid #5b6b8c; }
    .ui-ord-title { font-size: 15px; font-weight: 700; }
    .ui-ord-actions { display: flex; align-items: center; gap: 8px; }
    .ui-ord-search { padding: 6px 10px; border: 1px solid #5b6b8c; border-radius: 4px; background: #ffffff; color: #676f7e; font-size: 11px; }
    .ui-ord-primary { padding: 6px 11px; border: 1px solid #265aac; border-radius: 4px; background: #2b66c4; color: #ffffff; font-size: 11px; font-weight: 700; }
    .ui-ord-content { display: grid; gap: 10px; padding: 12px 16px 14px; }
    .ui-ord-filters { display: flex; gap: 6px; }
    .ui-ord-filters span { padding: 4px 10px; border: 1px solid #5b6b8c; border-radius: 10px; background: #ffffff; font-size: 11px; }
    .ui-ord-filters .on { background: #d9e3f4; border-color: #265aac; font-weight: 700; }
    .ui-ord-table { width: 100%; border-collapse: collapse; font-size: 11px; }
    .ui-ord-table th { padding: 6px 8px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; font-size: 10px; letter-spacing: 0.06em; text-align: left; text-transform: uppercase; }
    .ui-ord-table td { padding: 7px 8px; border-bottom: 1px solid #5b6b8c; }
    .ui-ord-table .num { text-align: right; }
    .ui-ord-status { display: inline-block; padding: 2px 8px; border-radius: 10px; font-size: 10px; font-weight: 700; }
    .ui-ord-paid { background: #daeedd; border: 1px solid #298b3c; color: #1f7a33; }
    .ui-ord-pending { background: #fdeedc; border: 1px solid #8a5a00; color: #8a5a00; }
    .ui-ord-void { background: #f7d8da; border: 1px solid #b82029; color: #b82029; }
    .ui-ord-foot { display: flex; justify-content: space-between; align-items: center; color: #4b5563; font-size: 11px; }
    .ui-ord-pager { display: flex; gap: 6px; }
    .ui-ord-pager span { padding: 3px 8px; border: 1px solid #5b6b8c; border-radius: 4px; background: #ffffff; color: #1f2937; }
  </style>
  <section class="ui-ord-frame">
    <header class="ui-ord-head">
      <div><span class="ui-ord-id">B1</span><span class="ui-ord-name">Order list</span></div>
      <div class="ui-ord-chips"><span class="ui-ord-chip">Desktop</span><span class="ui-ord-chip">Phase 1</span></div>
    </header>
    <div class="ui-ord-body">
      <aside class="ui-ord-side">
        <div class="ui-ord-brand">Harbor</div>
        <nav class="ui-ord-nav"><div>Overview</div><div class="on">Orders</div><div>Customers</div><div>Settings</div></nav>
      </aside>
      <div class="ui-ord-main">
        <div class="ui-ord-top">
          <span class="ui-ord-title">Orders</span>
          <div class="ui-ord-actions"><span class="ui-ord-search">Search orders</span><span class="ui-ord-primary">New order</span></div>
        </div>
        <div class="ui-ord-content">
          <div class="ui-ord-filters"><span class="on">All</span><span>Open</span><span>Paid</span><span>Paused</span></div>
          <table class="ui-ord-table">
            <thead><tr><th>Order</th><th>Customer</th><th>Status</th><th class="num">Total</th><th>Updated</th></tr></thead>
            <tbody>
              <tr><td>#1048</td><td>Dana Rivera</td><td><span class="ui-ord-status ui-ord-paid">Paid</span></td><td class="num">$128.40</td><td>Today</td></tr>
              <tr><td>#1047</td><td>Milo Chen</td><td><span class="ui-ord-status ui-ord-pending">Pending</span></td><td class="num">$56.00</td><td>Today</td></tr>
              <tr><td>#1046</td><td>Ana Silva</td><td><span class="ui-ord-status ui-ord-paid">Paid</span></td><td class="num">$312.90</td><td>Yesterday</td></tr>
              <tr><td>#1045</td><td>Jon Park</td><td><span class="ui-ord-status ui-ord-void">Void</span></td><td class="num">$19.50</td><td>Yesterday</td></tr>
            </tbody>
          </table>
          <div class="ui-ord-foot"><span>Showing 1–4 of 128 orders</span><span class="ui-ord-pager"><span>Prev</span><span>Next</span></span></div>
        </div>
      </div>
    </div>
  </section>
</div>

## Data Shape

A demo frame wraps an app shell. The header strip names the screen (`B1`) and carries the device and
phase chips; below it a sidebar and the main column, which holds a title bar, a filter row, a
five-column table and a pagination strip. Change the sample rows, not the frame — every screen in the
same plan repeats this header and shell so the document reads as one product instead of a collection
of unrelated mockups.

## Key Options

| Option | Effect |
|---|---|
| Frame header `ID · name` + chips | The screen keeps its identity after an export rasterises the figure |
| Status chips tinted by family | Paid / Pending / Void read at a glance, and the words survive greyscale |
| One primary action (`New order`) | Names where the screen starts without a second competing accent |
| Filter row above the table | Declares the slice on screen; describe default filters in the prose |

## Pitfalls

- ❌ Rows floating without a frame header → ✅ keep the `ID · name` strip; the plan references screens by ID
- ❌ A different sidebar or nav order on every screen → ✅ reuse the same shell in every screen figure
- ❌ Real charts or interactive controls inside a mockup → ✅ placeholder blocks and one primary button
- ❌ Scope notes living only inside the figure → ✅ exports rasterise; keep scope in the prose as well

## Alternatives

| Variant | Use instead |
|---|---|
| Structure without colour | `profile-screen-wireframe.md` |
| All screens of the release at a glance | `release-screen-overview.md` |
| Same screen for two roles | `admin-and-member-views.md` |
| Empty / loading / error states | `order-list-states.md` |

<!-- source: interface-showcase screen kit — frame header, app shell and table screen -->
