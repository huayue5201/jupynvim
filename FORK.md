# Fork notes

This repository is a personal fork of [sheng-tse/jupynvim](https://github.com/sheng-tse/jupynvim).
It tracks upstream closely and only carries a few small, upstream-shaped tweaks.

| | |
| --- | --- |
| upstream | `https://github.com/sheng-tse/jupynvim.git` |
| this fork  | `git@github.com:huayue5201/jupynvim.git` |
| synced to  | `afcbadd` — `docs: make the readme a short guide for new users (#54)`, on top of `4f50d38` (#53) |

## Local changes (on top of upstream)

### 1. `feat(notebook): highlight the selected cell's whole frame`

`lua/jupynvim/notebook/render.lua`, `lua/jupynvim/notebook/cellmode.lua`,
`tests/spec/cells/cellui_spec.lua`, `docs/notebooks.md`

In cell command mode the cursor is hidden (deliberate), so the only feedback
about which cell is focused used to be the 1-column `▌` bar in the gutter.
Now the **whole frame** of the selected cell (top/bottom borders, right border,
gutter-left border) is drawn in `JupynvimBorderSel`; every other cell keeps the
calm `JupynvimBorder`. On by default, no config key — override the highlight
group to change the color:

```lua
vim.api.nvim_set_hl(0, "JupynvimBorderSel", { fg = "#89dceb" })  -- default links DiagnosticInfo
```

Implementation notes:

- `render_cell()` already received a `selected` flag that upstream dropped;
  the border color is `busy and HL_BUSY or (selected and HL_BORDER_SEL or HL_BORDER)`.
- `JupynvimBorderSel` was already registered upstream but unused.
- The gutter's left border is evaluated live by the `statuscolumn` expression,
  so it follows `j`/`k` without any re-render; the other three sides are
  extmarks, so a selection change triggers one debounced `no_image` re-render
  (border rebuild only, ~0.5–1.3 ms for a notebook-sized buffer; kitty image
  placements are not re-asserted). `st.sel_seen` plus a `CursorMoved` check
  covers mouse clicks, searches and any other motion.
- No reveal-scroll is done: nvim's own `scrolloff` keeps the cell in view.

### 2. `feat(keymaps): let an override change only the description`

`lua/jupynvim/notebook/keymaps.lua`, `tests/spec/cells/keymap_override_spec.lua`,
`README.md` ("Change a key"), `docs/configuration.md`

`setup({ keymaps = { ... } })` used to need `lhs` to touch a binding. An entry
may now carry `desc` alone, so a description can be reworded (e.g. translated)
without restating or moving the key:

```lua
keymaps = {
  run_stay = { desc = "运行 cell（停留）" },        -- <C-CR> stays where it was
  pick_kernel = { lhs = "<leader>nK", desc = "选择 kernel" },
}
```

## Local patches that were dropped

An earlier diagnostic-mapping patch here (`fix(lsp): remap notebook diagnostics…`
atop upstream `7f35c22`) is gone: upstream `c5bb07f` (`feat: let language
servers see a notebook as one program`) rewrote `lua/jupynvim/lsp/notebook.lua`
with its own `M.remap` / `placed_sig` / `deliver` machinery that already
re-maps diagnostics when the layout changes. Keeping our version would have
meant maintaining a second, redundant implementation.

## Deliberately NOT implemented here

- **LSP request translation** (`cell_pos_for_buf_line` → `textDocument/definition`,
  references, rename…). Editor-side servers such as `ty` receive a notebook as
  one program with every non-code region blanked, so `gd`, `gr`, `<F2>` are
  unavailable inside a notebook. Upstream lists this as its own roadmap item;
  this fork does not pre-empt it. Hover, completion and `K` go through the
  kernel-backed virtual LSP and do work.

## Fixes that live outside this repo

A few notebooks issues are purely configuration and stay in the dotfiles:

- **dropbar / winbar**: notebooks use `buftype=acwrite` (needed for `BufWriteCmd`),
  so dropbar's default `bar.enable` predicate rejects them. The exemption
  (`buftype == "acwrite"` and a `.ipynb` name) lives in the user's
  `lua/plugins/ui/dropbar.lua`, not here.
- Chinese keymap descriptions (`keymaps` overrides plus a `retitle` pass for the
  cell command-mode maps whose `desc` is hard-coded in `cellmode.lua`) live in
  `lua/plugins/editor/jupyter.lua`.

## Syncing with upstream

```sh
git fetch upstream
git status                      # commit or stash local work first
git rebase upstream/main        # conflicts are usually in render.lua / cellmode.lua
git push --force-with-lease origin fork/local-tweaks
```

After a rebase, re-run the specs that guard the local changes:

```sh
nvim --headless -u NONE -c "luafile tests/spec/cells/cellui_spec.lua" -c 'qa!'
nvim --headless -u NONE -c "luafile tests/spec/cells/keymap_override_spec.lua" -c 'qa!'
```

(`tests/run_all.sh` needs the tmux test environment, which in turn needs a
python with `ipykernel`/`numpy`/`matplotlib`/`tqdm`/`ipywidgets`; use
`JUPYNVIM_TEST_KERNEL_PYTHON=...` to point at one.)

`cellops_spec.lua`'s `B2d the window record of the 50 MB stream arrives` fails on
a checkout whose `core/target/release/jupynvim-core` predates the current
`core/` sources (same failure on a clean upstream checkout) — rebuild the
backend before reading anything into it.
