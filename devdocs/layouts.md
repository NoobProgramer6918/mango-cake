# How mangowm handles layouts

## 1. Layout is a struct of function pointers

`include/mango/layout/layout.h`:

```c
typedef struct Layout {
    const char *symbol;   // "T", "S", ...
    void (*arrange)(Monitor *);
    const char *name;     // "tile", "scroller", ...
    uint32_t id;          // enum TILE, SCROLLER, ...
} Layout;
extern Layout layouts[15];
```

The table lives at the bottom of `src/layout/arrange.c`: `tile`, `scroller`, `grid`,
`monocle`, `deck`, `center_tile`, `right_tile`, `vertical_scroller`, `vertical_tile`,
`vertical_grid`, `vertical_deck`, `dwindle`, `fair`, `vertical_fair`, `infinite`.
There's also a separate `overviewlayout` used only while a monitor is in overview mode.

## 2. Which layout a monitor/tag uses

Selection is **per monitor, per tag**, not global: `Monitor.pertag->ltidxs[PERTAG_SLOTS]`
holds a `const Layout *` (see `include/mango/manage/monitor.h`). Alongside it, each tag
also carries its own `nmasters[]` (master count) and `mfacts[]` (master ratio).

- Config tag rules (`tag_rule=id:1,layout_name:tile`) resolve to `layouts[jk]` in
  `src/config/reapply.c` and are stored in `config_ltidxs[tag]`; `ltidxs[tag]` is the
  live value.
- `set_layout` (by name) and `switch_layout` (cycles the `circle_layout` config list, or
  steps through `layouts[]`) in `src/dispatch/bind.c` just reassign `ltidxs[tag]` and
  call `arrange()`.

## 3. The single entry point: `arrange()`

`src/layout/arrange.c` is the dispatcher every layout goes through:

```
arrange(m, want_animation, from_view)
  ├─ pre_calculate_before_arrange()   // counts visible clients, sets master/stack flags
  ├─ tab_sync_monitor()
  ├─ if m->isoverview: overviewlayout.arrange(m)
  │  else:             m->pertag->ltidxs[tag]->arrange(m)
  ├─ tag_gather_apply()  (optional tag compaction)
  └─ printstatus(IPC_WATCH_ARRANGGE); workspace_overview_layout_changed(m)
```

`pre_calculate_before_arrange` is where the shared bookkeeping happens: it counts
`visible_clients`, `visible_tiling_clients`, `visible_fake_tiling_clients`, assigns
`ismaster` / `isleftstack`, sums weight totals, and calls `reset_size_per_mon` to
normalize each client's share. It also seeds/updates the per-tag ratio state
(`src/layout/tag_ratio.c`) so proportions survive tag switches and client changes.

## 4. The layout functions themselves

Each layout function is a plain C function that walks `server.clients`, computes a
`struct wlr_box`, and calls `client_tile_resize(c, box, 0)`. They're grouped by file:

| File | Layouts |
|---|---|
| `src/layout/horizontal.c` | `tile`, `right_tile`, `center_tile`, `deck`, `monocle`, `grid`, `fair` |
| `src/layout/vertical.c` | `vertical_tile`, `vertical_deck`, `vertical_grid`, `vertical_fair` |
| `src/layout/scroll.c` | `scroller`, `vertical_scroller` (stack-based, `TagScrollerState` per tag) |
| `src/layout/dwindle.c` | `dwindle` (binary `DwindleNode` tree per tag, `pertag->dwindle_root[tag]`) |
| `src/layout/arrange.c` | `infinite` (keeps each window's geometry; viewport panned by `infinite_pan`) |
| `src/layout/overview.c` | the overview pseudo-layout |

Most of them use `m->visible_fake_tiling_clients` and the flags `ISTILED` /
`ISFAKETILED` / `ISSCROLLTILED`, and `m->w` (window area inside gaps/borders).

`infinite` is the exception: its arrange function never re-tiles. Every window keeps
its own geometry, and the viewport is panned by `infinite_pan` /
`infinite_home` / `infinite_center` in `src/dispatch/bind.c`, which shift every
visible window and track a per-tag canvas origin in `pertag->inf_cam_x/y`. The same
shift helper is used for right-drag camera panning (`pointer_process_motion`). `resize()`
skips monitor clamping while this layout is active so windows can live off-screen.
`infinite_pan_step` and `infinite_cascade_offset` live in `config`; `0` pan step means
half the monitor. New windows open centered on the current viewport.

## 5. Per-client size state (how ratios persist)

The layouts don't store geometry; they store **weights** on the client, normalized by
`reset_size_per_mon`:

- `master_mfact_per` – master-area width fraction
- `master_inner_per` / `stack_inner_per` – share within the master / stack column
- `grid_col_per` / `grid_row_per` (+ `grid_col_idx`/`grid_row_idx`) – grid/fair weights
- `scroller_proportion` – scroller width

`tag_ratio.c` mirrors these into a per-tag `TagRatioState` so they survive
re-arranges and diffs, and `resize_tile_client` (also in `arrange.c`) routes manual
resizes by `layout->id` to the matching routine (`resize_tile_master_horizontal`,
`resize_tile_grid_fair`, `resize_tile_scroller`, `dwindle_resize_client`, …), then
re-runs `arrange`.

## 6. Small supporting pieces

- `get_layout_abbr` in `src/manage/misc.c` and `build_layouts_response` in
  `src/ipc/ipc.c` expose the layout list over IPC (`mmsg get layouts`).
- `layout_uses_tag_ratios()` decides which layouts participate in the per-tag ratio
  state (tile/grid/deck/center/right/fair families; scroller and dwindle have their
  own state).
- Gaps are computed per layout, with `smartgaps` collapsing them when a tag has one
  client.

## Summary

The model is: **one global `layouts[]` vtable, per-tag selection pointer, a shared
pre-calculate/normalize step, and each layout a self-contained geometry function that
consumes per-client weights.**

Not covered here: `client_tile_resize` down into scene/animation, and the exact `mmsg`
IPC schema; both are downstream of the layout math.
