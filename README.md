# Hubbamax for Zed

A dark [Zed](https://zed.dev) theme based on Vim's **habamax**, ported from
[`alexpasmantier/hubbamax.nvim`](https://github.com/alexpasmantier/hubbamax.nvim).

Low-saturation, easy on the eyes, with the upstream `#1c1c1c` background and a muted accent palette
(green strings, purple keywords, blue types, pink constants, cyan functions).

## Theme details

- **Syntax** keeps variables neutral and gives properties a cool gray tint so cyan function
  calls stand out in method chains. Parameters use a muted sand color. Operators, punctuation,
  and brackets share the same gray (`#9e9e9e`).
- **Comments** are italic, with a lighter gray for documentation (`#9e9e9e`) than for regular
  comments (`#888888`). Markdown headings use bold gold and strong emphasis uses semibold
  light gray.
- **Workspace** panels, inactive tabs, and the title bar sit slightly darker (`#181818`) than
  the editor (`#1c1c1c`). The status bar uses `#202020` and popups use `#282828`. A purple
  tint marks the active tab (`#302a30`) and cursor line (`#252225`).
- **Highlights** use purple for selections and matching brackets, blue for keyboard focus,
  and cyan for references and search matches. Writes use a stronger cyan tint than reads.
  The current search result and Vim yanks use orange.
- **Diagnostics and diffs** use coral for errors, muted red for deletions, and gray-green for
  inline hints. The terminal keeps the editor background and uses lighter shades for dim
  ANSI text.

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

<img width="2561" height="1440" alt="Screenshot" src="https://github.com/user-attachments/assets/96bc8001-56aa-4472-bfb9-70f043c1a382" />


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
