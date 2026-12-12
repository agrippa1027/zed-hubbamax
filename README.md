# Hubbamax for Zed

A dark [Zed](https://zed.dev) theme based on Vim's **habamax**, ported from
[`alexpasmantier/hubbamax.nvim`](https://github.com/alexpasmantier/hubbamax.nvim).

A muted palette on a charcoal `#1c1c1c` background, with green strings, purple keywords,
blue types, pink constants, and cyan functions.

![Hubbamax 0.4.0 in Zed showing TypeScript syntax, the project panel, and the active tab](docs/images/hubbamax-zed.webp)

## What's new in 0.4.0

- **Syntax** uses cool gray for properties, muted sand for parameters, and gray for operators
  and punctuation. Cyan calls stand out in method chains.
- **Comments and line numbers** are brighter. Doc comments use a lighter shade of gray, and
  both comment styles stay italic.
- **Workspace** panels and inactive tabs sit slightly darker than the editor. Popups sit on
  a lighter surface, and muted purple marks the active tab and cursor line.
- **Interactions** use purple for selections and matching brackets, cyan for references and
  search matches, blue for keyboard focus, and orange for the current search result.
- **Terminal and diagnostics** use brighter dim ANSI colors, clearer reds for errors and
  deletions, and lighter inline hints.
- **Markdown** separates bold gold headings from light gray semibold emphasis.

## Install

### From Zed extensions

1. Open the command palette and run **`zed: extensions`**.
2. Search for **Hubbamax** and install it.
3. Open the theme picker (`cmd-k cmd-t`) and choose **Hubbamax**.

### As a dev extension (local)

1. Clone this repository.
2. In Zed, open the command palette and run **`zed: install dev extension`**.
3. Select this directory.
4. Open the theme picker (`cmd-k cmd-t`) and choose **Hubbamax**.

You can also select Hubbamax in Zed's `settings.json`. Hubbamax is a dark theme.

```json
{
  "theme": "Hubbamax"
}
```

## Vim mode

The status bar uses the mode colors from [hubbamax.nvim's lualine theme](https://github.com/alexpasmantier/hubbamax.nvim/blob/main/lua/lualine/themes/hubbamax.lua).

| Mode | Color |
| --- | --- |
| Normal | Gray `#9e9e9e` |
| Insert | Green `#5faf5f` |
| Visual, Visual Line, and Visual Block | Purple `#af87af` |
| Replace | Red `#af5f5f` |

Yanks flash orange `#ffaf5f`, and the cursor uses `#dadada` in every mode.

## Credits

- Original colorscheme: [hubbamax.nvim](https://github.com/alexpasmantier/hubbamax.nvim) by Alexandre Pasmantier
- Based on [vim-habamax](https://github.com/habamax/vim-habamax) by habamax

## License

MIT — see [LICENSE](./LICENSE).
