# Admin and Member Views (HTML/CSS)

**Best for**: showing how one screen differs by role or permission level in a plan
**Avoid when**: the difference is between two releases rather than two roles → use `legacy-to-new-order-screen.md`
**Answers**: which actions and navigation entries each role sees on the same screen

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-role { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-role-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-role-title { font-size: 15px; font-weight: 700; }
    .ui-role-sub { font-size: 11px; color: #4b5563; }
    .ui-role-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .ui-role-panel { overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-role-top { display: flex; justify-content: space-between; align-items: center; padding: 8px 10px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-role-screen { font-size: 11px; font-weight: 700; }
    .ui-role-id { margin-right: 5px; color: #2b66c4; font-weight: 800; }
    .ui-role-chip { padding: 2px 8px; border: 1px solid #265aac; border-radius: 10px; background: #d9e3f4; font-size: 10px; font-weight: 700; text-transform: uppercase; }
    .ui-role-body { display: grid; grid-template-columns: 104px 1fr; }
    .ui-role-side { display: grid; align-content: start; gap: 3px; padding: 10px 8px; background: #eef2fb; border-right: 1px solid #5b6b8c; font-size: 10px; }
    .ui-role-side div { padding: 5px 6px; border-radius: 3px; }
    .ui-role-side .on { background: #dfe5fb; font-weight: 700; }
    .ui-role-main { background: #ffffff; }
    .ui-role-bar { display: flex; justify-content: space-between; align-items: center; padding: 8px 10px; background: #f8fafc; border-bottom: 1px solid #5b6b8c; }
    .ui-role-bar b { font-size: 11px; }
    .ui-role-actions { display: flex; align-items: center; gap: 5px; }
    .ui-role-primary { padding: 4px 8px; border: 1px solid #265aac; border-radius: 4px; background: #2b66c4; color: #ffffff; font-size: 10px; font-weight: 700; }
    .ui-role-read { padding: 3px 8px; border: 1px dashed #265aac; border-radius: 10px; background: #d9e3f4; font-size: 10px; font-weight: 700; }
    .ui-role-table { width: 100%; border-collapse: collapse; font-size: 10px; }
    .ui-role-table th { padding: 5px 7px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; font-size: 9px; letter-spacing: 0.04em; text-align: left; text-transform: uppercase; }
    .ui-role-table td { padding: 6px 7px; border-bottom: 1px solid #5b6b8c; }
    .ui-role-status { display: inline-block; padding: 1px 6px; border: 1px solid #298b3c; border-radius: 8px; background: #daeedd; color: #1f7a33; font-size: 9px; font-weight: 700; }
    .ui-role-mark { display: inline-flex; justify-content: center; align-items: center; width: 15px; height: 15px; margin-left: 4px; border-radius: 50%; background: #2b66c4; color: #ffffff; font-size: 9px; font-weight: 800; vertical-align: middle; }
    .ui-role-legend { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 10px; font-size: 10px; color: #4b5563; }
    .ui-role-legend b { display: inline-flex; justify-content: center; align-items: center; width: 15px; height: 15px; margin-right: 4px; border-radius: 50%; background: #2b66c4; color: #ffffff; font-size: 9px; font-weight: 800; }
  </style>
  <section class="ui-role">
    <div class="ui-role-head"><div><div class="ui-role-title">Order list · role views</div><div class="ui-role-sub">same screen, two roles — the numbered marks highlight only what differs</div></div></div>
    <div class="ui-role-cols">
      <div class="ui-role-panel">
        <div class="ui-role-top"><span class="ui-role-screen"><span class="ui-role-id">B1</span>Order list</span><span class="ui-role-chip">Admin</span></div>
        <div class="ui-role-body">
          <nav class="ui-role-side"><div>Overview</div><div class="on">Orders</div><div>Customers</div><div>Settings<span class="ui-role-mark">3</span></div></nav>
          <div class="ui-role-main">
            <div class="ui-role-bar"><b>Orders</b><div class="ui-role-actions"><span class="ui-role-primary">New order</span><span class="ui-role-mark">1</span></div></div>
            <table class="ui-role-table">
              <thead><tr><th>Order</th><th>Status</th><th>Total</th><th>Actions<span class="ui-role-mark">2</span></th></tr></thead>
              <tbody>
                <tr><td>#1048</td><td><span class="ui-role-status">Paid</span></td><td>$128.40</td><td>Edit · Void</td></tr>
                <tr><td>#1047</td><td><span class="ui-role-status">Paid</span></td><td>$56.00</td><td>Edit · Void</td></tr>
                <tr><td>#1046</td><td><span class="ui-role-status">Paid</span></td><td>$312.90</td><td>Edit · Void</td></tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
      <div class="ui-role-panel">
        <div class="ui-role-top"><span class="ui-role-screen"><span class="ui-role-id">B1</span>Order list</span><span class="ui-role-chip">Member</span></div>
        <div class="ui-role-body">
          <nav class="ui-role-side"><div>Overview</div><div class="on">Orders</div><div>Customers</div></nav>
          <div class="ui-role-main">
            <div class="ui-role-bar"><b>Orders</b><div class="ui-role-actions"><span class="ui-role-read">Read-only</span></div></div>
            <table class="ui-role-table">
              <thead><tr><th>Order</th><th>Status</th><th>Total</th></tr></thead>
              <tbody>
                <tr><td>#1048</td><td><span class="ui-role-status">Paid</span></td><td>$128.40</td></tr>
                <tr><td>#1047</td><td><span class="ui-role-status">Paid</span></td><td>$56.00</td></tr>
                <tr><td>#1046</td><td><span class="ui-role-status">Paid</span></td><td>$312.90</td></tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
    <div class="ui-role-legend"><span><b>1</b>New order action — admin only</span><span><b>2</b>Row actions — admin only</span><span><b>3</b>Settings nav — admin only</span></div>
  </section>
</div>

## Data Shape

Two copies of the same screen, side by side, each with a role chip in its frame header. The shell,
table and sample rows are identical; the difference is only what one role can see or do. Numbered
marks on the admin panel point at the three differences, and a legend strip repeats them in words so
the claim survives a reader who cannot rely on colour.

## Key Options

| Option | Effect |
|---|---|
| Role chip in the frame header (`Admin` / `Member`) | Names the comparison without a caption above the figure |
| Numbered marks on the richer panel only | Directs the eye to the delta instead of making the reader diff two tables |
| A "Read-only" chip in place of the missing action | Explains the absence positively; a blank corner looks like a bug |
| Legend strip inside the figure | Keeps the mapping legible after export |

## Pitfalls

- ❌ Two unrelated screens presented as role views → ✅ identical shell and rows; only the permitted actions differ
- ❌ Removing elements without saying why → ✅ the read-only chip states the rule in words
- ❌ Marking differences only with colour → ✅ numbered marks plus a legend
- ❌ Showing three or more roles in one figure → ✅ pair two roles; add a second figure for the third

## Alternatives

| Variant | Use instead |
|---|---|
| One role at readable size | `order-list-screen.md` |
| Current version versus proposed version | `legacy-to-new-order-screen.md` |

<!-- source: interface-showcase screen kit — side-by-side role comparison with numbered marks -->
