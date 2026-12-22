# Current and Proposed Order Screen (HTML/CSS)

**Best for**: a migration or redesign plan that shows the current screen next to the proposed one
**Avoid when**: the two versions serve different roles → use `admin-and-member-views.md`
**Answers**: which parts of the order list change in this release

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-ba { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-ba-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-ba-title { font-size: 15px; font-weight: 700; }
    .ui-ba-sub { font-size: 11px; color: #4b5563; }
    .ui-ba-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .ui-ba-panel { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-ba-panel-head { display: flex; justify-content: space-between; align-items: center; padding: 8px 10px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-ba-label { font-size: 11px; font-weight: 700; }
    .ui-ba-chip { padding: 2px 8px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 10px; font-weight: 700; text-transform: uppercase; }
    .ui-ba-body { display: grid; gap: 8px; padding: 10px; }
    .ui-ba-bar { display: flex; justify-content: space-between; align-items: center; gap: 6px; }
    .ui-ba-bar b { font-size: 12px; }
    .ui-ba-filters { display: flex; align-items: center; gap: 5px; }
    .ui-ba-filters span { padding: 3px 7px; border: 1px solid #5b6b8c; border-radius: 9px; background: #ffffff; font-size: 9px; }
    .ui-ba-filters .on { background: #d9e3f4; border-color: #265aac; font-weight: 700; }
    .ui-ba-bulk { display: flex; align-items: center; gap: 8px; padding: 5px 8px; border: 1px solid #5b6b8c; border-radius: 4px; background: #f8fafc; font-size: 9px; }
    .ui-ba-table { width: 100%; border-collapse: collapse; font-size: 10px; }
    .ui-ba-table th { padding: 5px 7px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; font-size: 9px; letter-spacing: 0.04em; text-align: left; text-transform: uppercase; }
    .ui-ba-table td { padding: 6px 7px; border-bottom: 1px solid #5b6b8c; }
    .ui-ba-status { display: inline-block; padding: 1px 6px; border: 1px solid #298b3c; border-radius: 8px; background: #daeedd; color: #1f7a33; font-size: 9px; font-weight: 700; }
    .ui-ba-num { display: inline-flex; flex: none; justify-content: center; align-items: center; width: 15px; height: 15px; margin-right: 4px; border-radius: 50%; background: #2b66c4; color: #ffffff; font-size: 9px; font-weight: 800; }
    .ui-ba-foot { display: flex; justify-content: space-between; align-items: center; font-size: 9px; color: #4b5563; }
    .ui-ba-pager { display: flex; align-items: center; gap: 4px; }
    .ui-ba-pager span { padding: 2px 6px; border: 1px solid #5b6b8c; border-radius: 3px; font-size: 9px; }
    .ui-ba-filters .ui-ba-num, .ui-ba-pager .ui-ba-num { padding: 0; border: 0; border-radius: 50%; background: #2b66c4; color: #ffffff; }
    .ui-ba-legend { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 10px; font-size: 10px; color: #4b5563; }
  </style>
  <section class="ui-ba">
    <div class="ui-ba-head"><div><div class="ui-ba-title">Order list · current and proposed</div><div class="ui-ba-sub">four changes in this release — the numbered marks match the change list</div></div></div>
    <div class="ui-ba-cols">
      <div class="ui-ba-panel">
        <div class="ui-ba-panel-head"><span class="ui-ba-label">B1 Order list</span><span class="ui-ba-chip">Current</span></div>
        <div class="ui-ba-body">
          <div class="ui-ba-bar"><b>Orders</b></div>
          <table class="ui-ba-table">
            <thead><tr><th>Order</th><th>Customer</th><th>Total</th></tr></thead>
            <tbody>
              <tr><td>#1048</td><td>Dana Rivera</td><td>$128.40</td></tr>
              <tr><td>#1047</td><td>Milo Chen</td><td>$56.00</td></tr>
              <tr><td>#1046</td><td>Ana Silva</td><td>$312.90</td></tr>
            </tbody>
          </table>
        </div>
      </div>
      <div class="ui-ba-panel">
        <div class="ui-ba-panel-head"><span class="ui-ba-label">B1 Order list</span><span class="ui-ba-chip">Proposed</span></div>
        <div class="ui-ba-body">
          <div class="ui-ba-bar"><b>Orders</b><div class="ui-ba-filters"><span class="on">All</span><span>Paid</span><span>Paused</span><span class="ui-ba-num">1</span></div></div>
          <div class="ui-ba-bulk"><span class="ui-ba-num">3</span>2 selected · Mark paid · Void</div>
          <table class="ui-ba-table">
            <thead><tr><th>Order</th><th>Customer</th><th>Status<span class="ui-ba-num">2</span></th><th>Total</th></tr></thead>
            <tbody>
              <tr><td>#1048</td><td>Dana Rivera</td><td><span class="ui-ba-status">Paid</span></td><td>$128.40</td></tr>
              <tr><td>#1047</td><td>Milo Chen</td><td><span class="ui-ba-status">Paid</span></td><td>$56.00</td></tr>
              <tr><td>#1046</td><td>Ana Silva</td><td><span class="ui-ba-status">Paid</span></td><td>$312.90</td></tr>
            </tbody>
          </table>
          <div class="ui-ba-foot"><span>Showing 1–3 of 128</span><span class="ui-ba-pager"><span class="ui-ba-num">4</span><span>Prev</span><span>Next</span></span></div>
        </div>
      </div>
    </div>
    <div class="ui-ba-legend"><span><b class="ui-ba-num">1</b>Filter bar</span><span><b class="ui-ba-num">2</b>Status chips</span><span><b class="ui-ba-num">3</b>Bulk actions</span><span><b class="ui-ba-num">4</b>Pagination</span></div>
  </section>
</div>

## Data Shape

Two panels with the same screen ID: the current screen on the left, the proposed one on the right.
The left panel stays deliberately plain; the right panel repeats the same rows and adds four regions.
Each added region carries a numbered mark, and the legend strip under the panels maps every number
to a one-line change name that matches the plan's change list.

## Key Options

| Option | Effect |
|---|---|
| `Current` / `Proposed` chips in each panel header | Labels the comparison without relying on left-right reading order |
| Numbered marks only on the proposed side | Keeps the left panel clean and turns the right into an annotated delta |
| Legend strip inside the figure | The delta list stays readable when the figure becomes an image |
| Same sample rows on both sides | Makes the added columns and bars obviously additive |

## Pitfalls

- ❌ Two screens with different sample data → ✅ identical rows; only the controls change
- ❌ Placing marks on both panels → ✅ mark the proposed side and let the legend name each change
- ❌ Renaming the screen in one panel → ✅ keep the same `ID + name` on both sides
- ❌ A change list that exists only in prose → ✅ repeat the numbered names inside the figure

## Alternatives

| Variant | Use instead |
|---|---|
| The proposed screen on its own | `order-list-screen.md` |
| A permission difference rather than a version difference | `admin-and-member-views.md` |

<!-- source: interface-showcase screen kit — current vs proposed with numbered change marks -->
