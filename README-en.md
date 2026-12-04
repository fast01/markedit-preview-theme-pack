# MarkEdit Preview Theme Pack

[简体中文](README.md) | English

A MarkEdit plugin that spans both **Preview** mode and **Markdown source** mode: it layers switchable preview themes on top of MarkEdit-preview and adds folding, themed export, sticky table headers, and more.

## Enhancements

- **Theme switching and opting out**: **Extensions > Preview Theme**; the active theme is checkmarked and applies immediately. The first item, **Default (no theme)**, makes the pack step aside completely: it removes every attribute it wrote onto the preview, returning to MarkEdit-preview's GitHub base plus any themes you installed separately. Folding levels, list folding, and sticky headers keep working in this mode.

- **Folding controls**: **Extensions > Folding Levels**, with **Fold All / Unfold All / Fold to H1–H6**, available in both preview and source mode. In preview, the disclosure triangle to the left of a heading is hidden until you hover the heading line; click it to fold. In source mode it uses MarkEdit's own triangles, and the menu checkmarks follow manual folds. The install script also registers the menu as a toolbar button you can drag in. Switching from source to preview keeps your place near the current cursor / visible line instead of jumping back to the top.

- **Themed HTML / PDF export**: **Extensions > Preview Theme > Export Current Theme as HTML…** saves a single self-contained HTML file with the current theme's CSS embedded. Open it in Chrome / Edge / Safari, then `Cmd+P` → Save as PDF for a PDF that matches the preview; MarkEdit's built-in PDF export does not read preview themes. See **Themed HTML / PDF export** below for details.

- **Sticky table headers**: long tables keep their header row pinned while scrolling (`stickyTableHeader` can be turned off in `settings.json`). This is behavior rather than coloring, and its rules use GitHub's own variables, so it still applies under the "no theme" option and alongside other installed themes. The header sticks to the top of the preview area (the plugin offsets by the measured panel `padding-top` to work around WebKit pinning sticky elements to the content box), with a single separator line. The trade-off: wide tables no longer scroll horizontally inside the table — the page scrolls instead.

- **Colors follow theme tone**: code-block syntax highlighting and mermaid diagram colors are chosen automatically from each theme's declared `tone` (`light` / `dark` / `auto`) instead of being patched theme by theme; ITS uses `auto` to follow the system appearance. Mermaid colors are rewritten only for dark themes — light themes keep mermaid's own colors (light-purple actors, yellow notes, and `classDef` colored nodes untouched). Exported HTML freezes the appearance you saw at export time, so opening it on a machine with the opposite system appearance won't shift colors.

## Preview themes

| Theme | Tone | Highlights |
| --- | --- | --- |
| Obsidianite | `dark` | Dark neon style: 7px solid bullets, 14px task boxes, both centered on the rail |
| Obsidianite Brackets | `dark` | Obsidianite variant with right-side teal brackets wrapping the current and all child levels; level markers shrink with depth |
| ITS | `auto` (follows system) | Classic ITS style with decorated headings; `autoFold` folds H3 and below |
| Maple Light | `light` | Maple's list system, gray main rail always visible, green active branch on hover |
| Maple Dark | `dark` | Dark counterpart of Maple Light, same geometry for rails, hollow bullets, and task boxes |

Full-page screenshots and notes for all five themes are in **Five previews** below. The interactive sample with live theme switching is at [pages/obsidian-themes.html](pages/obsidian-themes.html).

## Installation / rebuild

### Automatic install (recommended)

```bash
cd markedit-preview-theme-pack   # or your local directory name
./scripts/install-theme-pack.sh
```

The script builds `dist/markedit-theme-pack.js`, installs it into MarkEdit, updates the extension configuration, and removes the old standalone ITS plugin (backed up to `/tmp`). Restart MarkEdit after installation.

### Manual install of the built artifact

If you only want to install the already-built `dist/markedit-theme-pack.js` (committed in this repo), you can skip the install script:

1. Copy the artifact into MarkEdit's extension script directory (create it first if it doesn't exist):

   ```bash
   mkdir -p ~/Library/Containers/app.cyan.markedit/Data/Documents/scripts
   cp dist/markedit-theme-pack.js \
     ~/Library/Containers/app.cyan.markedit/Data/Documents/scripts/
   ```

2. Quit and reopen MarkEdit completely. Extension scripts are loaded only at launch.
3. Open **Extensions > Manage Extensions…** and confirm **markedit-theme-pack** is enabled. Scripts newly placed in `scripts/` are usually picked up automatically; if the switch is off, turn it on manually.
4. Use **Extensions > Preview Theme** to pick a theme and **Extensions > Folding Levels** for the folding menu.

Copying the file manually installs only the plugin — it does not register the **Folding Levels** toolbar button. To add that entry, insert the following into the `editor.customToolbarItems` array in `~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json`, then drag it in from Customize Toolbar after restarting:

```json
{
  "title": "折叠层级",
  "icon": "chevron.up.chevron.down",
  "menuName": "折叠层级"
}
```

> If you previously installed the standalone ITS plugin, delete or disable `scripts/markedit-theme-its-preview.js` to avoid two sets of ITS CSS being injected. The theme pack embeds ITS and no longer depends on that file.

## Themed HTML / PDF export

Entry point: **Extensions > Preview Theme > Export Current Theme as HTML…**

It writes the current theme's CSS, the rendered Markdown, local images (inlined as base64), and print styles into a standalone `.html` file. Open it with Chrome / Edge / Safari, then `Cmd+P` → Save as PDF to get a PDF matching the preview.

- Print styles are A4: code blocks wrap automatically, tables and images try to avoid page breaks.
- Under dark themes, mermaid is recolored to the theme palette; `classDef` custom node fills may be replaced by panel colors. Light themes are left untouched and keep mermaid's native colors.
- Dark themes print a full dark background; if your browser's print dialog has **Background graphics**, keep it checked.
- Local relative-path images are inlined as data URLs; **remote images** keep their URLs, and mermaid still uses MarkEdit-preview's CDN script, so those two need a network connection to display.
- MarkEdit's built-in **Export to PDF** and the `PDF Export` extension use their own templates and **will not** apply these preview themes; use the browser print flow above for themed PDFs.

## Five previews

All screenshots below come from the same interactive sample; click an image for the full size. The sample itself supports live theme switching at the top: [pages/obsidian-themes.html](pages/obsidian-themes.html).

### Obsidianite

Dark neon style: 7px solid bullets and 14px task boxes, both centered on the rail.

[<img src="previews/presets/theme-obsidianite.png" width="680" alt="Obsidianite preview">](previews/presets/theme-obsidianite.png)

### Obsidianite Brackets

Obsidianite's bracket variant: the vertical rail is replaced by right-side teal brackets wrapping the current and all child levels; level markers shrink with depth.

[<img src="previews/presets/theme-obsidianite-bracket.png" width="680" alt="Obsidianite Brackets preview">](previews/presets/theme-obsidianite-bracket.png)

### ITS

Classic ITS preview style with decorated headings; `autoFold` folds H3 and below.

[<img src="previews/presets/theme-its.png" width="680" alt="ITS preview">](previews/presets/theme-its.png)

### Maple Light

Maple's list system in light colors; the gray main rail is always visible, with a green active branch appearing on hover.

[<img src="previews/presets/theme-maple-light.png" width="680" alt="Maple Light preview">](previews/presets/theme-maple-light.png)

### Maple Dark

The dark version of Maple Light; list rails, hollow bullets, and task boxes follow the same geometry.

[<img src="previews/presets/theme-maple-dark.png" width="680" alt="Maple Dark preview">](previews/presets/theme-maple-dark.png)

## Directory

```
.
├── src/
│   ├── theme-pack-main.js        # menus, theme switching, folding, persistence
│   ├── theme-pack-themes.css     # Maple / Obsidianite / Brackets CSS
│   └── its/
│       └── markedit-theme-its-preview.js  # ITS source (CSS extracted at build time)
├── scripts/
│   ├── build-theme-pack.js       # builds dist/markedit-theme-pack.js
│   └── install-theme-pack.sh     # build + install + remove old plugin
├── dist/
│   └── markedit-theme-pack.js    # generated installable plugin
├── pages/
│   ├── obsidian-themes.html      # interactive sample for all five themes
│   ├── theme-pack-harness.html   # mock MarkEdit harness (real hljs/mermaid, ?host=light|dark pins appearance)
│   └── tone-check.html           # six-panel tone comparison (no MarkEdit needed)
├── previews/
│   ├── presets/                  # five full-page previews
│   ├── details/                  # list, task, bracket details
│   └── legacy-its/               # old ITS harness screenshots
├── docs/
│   └── theme-pack.md             # install, theme switching, configuration, development notes
├── archive/
│   ├── harness.html              # old ITS harness
│   ├── prototype.html            # early prototype
│   └── install-legacy-its.sh     # legacy standalone ITS installer (refuses to run by default)
└── test.md                       # local test file (gitignored, not distributed)
```

For full details see [docs/theme-pack.md](docs/theme-pack.md).

> Never set `position` / `min-height` on `.markdown-body`: MarkEdit-preview's overlay mode relies on `.markdown-body.overlay { position:absolute; inset:0; }`, and overriding it makes the preview still look like source mode.
