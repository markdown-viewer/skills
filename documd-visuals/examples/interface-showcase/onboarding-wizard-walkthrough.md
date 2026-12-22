# Onboarding Wizard Walkthrough (HTML/CSS)

**Best for**: showing a three-step first-run wizard in a plan — one screen per step, with progress visible
**Avoid when**: the task is a longer transactional flow → use `order-creation-walkthrough.md`
**Answers**: what each onboarding step asks for and where the user ends up

<div style="max-width: 1040px; box-sizing: border-box; position: relative;">
  <style scoped>
    .ui-onb { color: #1f2937; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; }
    .ui-onb-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ui-onb-title { font-size: 15px; font-weight: 700; }
    .ui-onb-sub { font-size: 11px; color: #4b5563; }
    .ui-onb-row { display: grid; grid-template-columns: 1fr 24px 1fr 24px 1fr; align-items: stretch; }
    .ui-onb-card { display: flex; flex-direction: column; overflow: hidden; background: #ffffff; border: 1px solid #5b6b8c; border-radius: 6px; }
    .ui-onb-top { display: flex; align-items: center; gap: 6px; padding: 7px 8px; background: #eef2fb; border-bottom: 1px solid #5b6b8c; }
    .ui-onb-num { display: flex; flex: none; justify-content: center; align-items: center; width: 18px; height: 18px; border-radius: 50%; background: #2b66c4; color: #ffffff; font-size: 10px; font-weight: 800; }
    .ui-onb-name { font-size: 10px; font-weight: 700; }
    .ui-onb-id { color: #2b66c4; font-weight: 800; }
    .ui-onb-progress { display: grid; grid-template-columns: repeat(3, 1fr); gap: 3px; padding: 6px 8px 0; background: #ffffff; }
    .ui-onb-progress span { display: block; height: 3px; border-radius: 2px; background: #dfe5fb; }
    .ui-onb-progress .on { background: #2b66c4; }
    .ui-onb-body { display: grid; flex: 1; align-content: start; gap: 6px; padding: 10px 8px; }
    .ui-onb-body i { display: block; height: 7px; border-radius: 2px; background: #dfe5fb; }
    .ui-onb-body i.field { height: 13px; border: 1px solid #5b6b8c; background: #f8fafc; }
    .ui-onb-body i.btn { width: 55%; height: 12px; margin-top: 4px; background: #2b66c4; border: 1px solid #265aac; }
    .ui-onb-body i.short { width: 50%; }
    .ui-onb-mark { width: 26px; height: 26px; border-radius: 6px; background: #d9e3f4; border: 1px solid #265aac; }
    .ui-onb-cap { padding: 7px 8px; border-top: 1px solid #5b6b8c; background: #f8fafc; font-size: 10px; line-height: 1.35; }
    .ui-onb-arrow { display: flex; justify-content: center; align-items: center; color: #676f7e; font-size: 16px; }
  </style>
  <section class="ui-onb">
    <div class="ui-onb-head"><div><div class="ui-onb-title">Onboarding wizard · screen walkthrough</div><div class="ui-onb-sub">three steps, one decision per screen — progress is visible on every step</div></div></div>
    <div class="ui-onb-row">
      <div class="ui-onb-card">
        <div class="ui-onb-top"><span class="ui-onb-num">1</span><span class="ui-onb-name"><span class="ui-onb-id">W1</span> Welcome</span></div>
        <div class="ui-onb-progress"><span class="on"></span><span></span><span></span></div>
        <div class="ui-onb-body"><div class="ui-onb-mark"></div><i></i><i class="short"></i><i class="btn"></i></div>
        <div class="ui-onb-cap">Explain the product in one sentence; one action to start.</div>
      </div>
      <div class="ui-onb-arrow">→</div>
      <div class="ui-onb-card">
        <div class="ui-onb-top"><span class="ui-onb-num">2</span><span class="ui-onb-name"><span class="ui-onb-id">W2</span> Workspace</span></div>
        <div class="ui-onb-progress"><span class="on"></span><span class="on"></span><span></span></div>
        <div class="ui-onb-body"><i class="short"></i><i class="field"></i><i class="short"></i><i class="field"></i><i class="btn"></i></div>
        <div class="ui-onb-cap">Two inputs only: workspace name and team size.</div>
      </div>
      <div class="ui-onb-arrow">→</div>
      <div class="ui-onb-card">
        <div class="ui-onb-top"><span class="ui-onb-num">3</span><span class="ui-onb-name"><span class="ui-onb-id">W3</span> Invite team</span></div>
        <div class="ui-onb-progress"><span class="on"></span><span class="on"></span><span class="on"></span></div>
        <div class="ui-onb-body"><i class="field"></i><i class="field"></i><i class="short"></i><i class="btn"></i></div>
        <div class="ui-onb-cap">Invite colleagues by email; skipping is allowed.</div>
      </div>
    </div>
  </section>
</div>

## Data Shape

Three step cards with a progress strip under each header. The strip fills one more segment per
screen, so the reader can see how far the wizard has advanced without reading the caption. Each
screen asks one question and offers one primary action; step 1 is a welcome screen, step 2 a short
form, step 3 an invite list with a skip path.

## Key Options

| Option | Effect |
|---|---|
| Three-segment progress strip | Makes "where am I" legible in a static figure |
| One primary action per screen | Keeps the wizard's decision per step obvious in a plan |
| Caption naming constraints ("two inputs only") | Carries the scope rule that the figure cannot draw |
| `W1`–`W3` IDs | Keeps references stable across the overview and the wizard figure |

## Pitfalls

- ❌ Five steps in one row → ✅ cap a wizard strip at three or four frames
- ❌ A full form in each step → ✅ show the field blocks; the detailed screen belongs to a showcase figure
- ❌ Progress shown only through the arrows → ✅ keep the progress strip; arrows say order, strips say position
- ❌ Step captions describing styling instead of scope → ✅ say what the step asks the user to decide

## Alternatives

| Variant | Use instead |
|---|---|
| A four-screen transactional task | `order-creation-walkthrough.md` |
| One mobile screen at readable size | `profile-screen-wireframe.md` |

<!-- source: interface-showcase screen kit — three-step wizard strip with progress -->
