# Hubbamax for Zed

A dark [Zed](https://zed.dev) theme based on Vim's **habamax**, ported from
[`alexpasmantier/hubbamax.nvim`](https://github.com/alexpasmantier/hubbamax.nvim).

Low-saturation, easy on the eyes, with a `#161616` background (one notch darker than the
nvim original's `#1c1c1c`) and a muted accent palette
(green strings, purple keywords, blue types, pink constants, cyan functions).

## Personal tweaks

This port carries over a couple of personal adjustments from my Neovim config:

- **Variables** use the plain foreground (`#bcbcbc`) instead of cyan, and **punctuation and
  brackets** are dimmed to muted grey (`#9e9e9e`), so only the more meaningful tokens
  (keywords, types, strings, constants) carry color.
- **Comments are italic.** hubbamax.nvim leaves `Comment` upright; this follows the more
  common Zed convention instead. Doc comments are a step brighter (`#8a8a8a`) than regular
  comments.
- **Layered chrome, no divider lines.** Title bar, tab bar, status bar, and panels sit one
  notch darker (`#111111`) than the editor (`#161616`); regions separate by depth alone —
  borders match the chrome, so there are no hard separator lines. The active tab fuses with
  the editor surface.
- **Matching brackets** highlight with the keyword purple (`#af87af`, at low alpha) instead
  of a grey tint.

## Vim mode

With Zed's Vim mode enabled, the status bar mode indicator is colored per mode, matching
hubbamax.nvim's [lualine theme](https://github.com/alexpasmantier/hubbamax.nvim/blob/main/lua/lualine/themes/hubbamax.lua):

| Mode | Color |
| --- | --- |
| Normal | grey `#9e9e9e` |
| Insert | green `#5faf5f` |
| Visual / Visual Line / Visual Block | purple `#af87af` |
| Replace | red `#af5f5f` |

Yank highlights flash orange `#ffaf5f`, matching the colorscheme's `IncSearch`.

The editor cursor itself is a single color (`#dadada`, the normal-mode color) — Zed exposes
one cursor color, not one per mode.

## Gallery

<!-- TODO: replace with a real screenshot, e.g. a Rust or Go file plus the project panel. -->

_Screenshot coming soon._

## Install

### From Zed extensions

1. Open the command palette and run **`zed: extensions`**.
2. Search for **Hubbamax** and install it.
3. Open the theme picker (`cmd-k cmd-t`) and choose **Hubbamax**.

### As a dev extension (local)

1. Clone/keep this folder somewhere on disk.
2. In Zed, open the command palette and run **`zed: install dev extension`**.
3. Select this directory.
4. Open the theme picker (`cmd-k cmd-t`) and choose **Hubbamax**.

To activate it in `settings.json` (Hubbamax is a dark-only theme):

```json
"theme": "Hubbamax"
```

## Credits

- Original colorscheme: [hubbamax.nvim](https://github.com/alexpasmantier/hubbamax.nvim) by Alexandre Pasmantier
- Based on [vim-habamax](https://github.com/habamax/vim-habamax) by habamax

## License

MIT — see [LICENSE](./LICENSE).
