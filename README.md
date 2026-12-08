# base-theme

Shared color theme for Fabio's projects (project-hub, jarvis-web, omega-editor, jarvis-vscode).
It is plain CSS custom properties: no build step and no framework dependency.

- **Base theme** (`src/tokens.css`): the token contract with its default values, the "dark"
  theme, taken from the ai web UI. It is the default dark theme of every project.
- **Child themes** (`src/themes/*.css`): override any subset of the contract on
  `:root[data-theme="<id>"]`. Anything a child theme leaves out is inherited from the base theme.
- **Base styles** (`src/base.css`): scrollbar and `::selection`, driven by the tokens.
- **Metadata** (`src/themes.json`): id, display name, scheme (`dark`/`light`) and description of every
  theme, for building theme selectors.

Version 0.x covers **colors only**. The prefixes `--space-*`, `--font-*`, `--radius-*` and
`--shadow-*` are reserved for later versions.

## Usage

### The rule: `vendor/base-theme` must exist

Every consuming project expects the theme at `vendor/base-theme` (git-ignored):

- **Development machine:** a symlink to a local checkout, created once, so theme edits show up
  immediately without pulling:

  ```sh
  ln -s ~/Code/base-theme vendor/base-theme
  ```

- **Anywhere else** (a fresh clone, a build server): the build finds nothing there and clones this
  repository at a pinned tag.

To set this up in a project:

1. Copy `scripts/ensure-base-theme.mjs` into the project's `scripts/` folder.
2. Add the config and run the script before every serve, build and test:

   ```json
   {
     "scripts": {
       "base-theme": "node scripts/ensure-base-theme.mjs",
       "prestart": "npm run base-theme",
       "prebuild": "npm run base-theme"
     },
     "baseTheme": {
       "repo": "https://github.com/tugapse/base-theme.git",
       "ref": "v0.1.0"
     }
   }
   ```

3. Add `/vendor` to `.gitignore`.

Bump `ref` to move a project to a newer theme version; clones are refreshed automatically,
symlinks are never touched.

### Import

Import it once in the global stylesheet (path relative to that stylesheet):

```css
@import "../vendor/base-theme/src/index.css";
```

Pick a theme by setting `data-theme` on `<html>`; without it the base "dark" theme applies:

```html
<html data-theme="arctic-night">
```

Project-specific names should be aliases of the contract, defined in the project:

```css
:root {
  --editor-panel-background: var(--color-surface);
}
```

All declarations live in cascade layers (`base-theme.tokens`, `base-theme.themes`,
`base-theme.base`), so unlayered application styles always take precedence.

## Token contract

| Token | Role |
| --- | --- |
| `--color-bg` | Application canvas |
| `--color-surface-sunken` | Sidebars, wells |
| `--color-surface` | Panels, columns |
| `--color-surface-raised` | Cards, menus, dialogs |
| `--color-surface-hover` | Hovered or selected rows |
| `--color-input-bg` / `--color-input-border` | Form inputs |
| `--color-text` | Main text |
| `--color-text-strong` | Titles |
| `--color-text-muted` | Secondary text |
| `--color-text-subtle` | Placeholders, idle icons |
| `--color-border` | Lines and borders |
| `--color-accent` | Primary interactive color |
| `--color-on-accent` | Text and icons on the accent |
| `--color-accent-secondary` | Secondary accent |
| `--color-success` / `--color-warning` / `--color-danger` | Status |
| `--color-on-danger` | Text on the danger color |
| `--color-backdrop` | Modal backdrop |
| `--color-shadow` | Shadow color |

Derived tokens (computed from the ones above unless a theme sets them):
`--color-accent-hover`, `--color-accent-soft` (tinted backgrounds), `--color-focus-ring`,
`--color-scrollbar-track`, `--color-scrollbar-thumb`, `--color-scrollbar-thumb-hover`.

For other transparencies use `color-mix()` instead of RGB triplets:

```css
background: color-mix(in srgb, var(--color-accent) 10%, transparent);
```

## Themes

| Id | Scheme | Origin |
| --- | --- | --- |
| `dark` (base, default dark) | dark | jarvis-web (ai web UI) |
| `light` (default light) | light | jarvis-web (ai web UI) |
| `slate` | dark | project-hub |
| `slate-light` | light | project-hub |
| `midnight` | dark | omega-editor default |
| `dark-classic` | dark | omega-editor |
| `arctic-night` | dark | omega-editor |
| `arctic-light` | light | omega-editor |
| `twilight-coral` | dark | omega-editor |
| `autumn-rust` | dark | omega-editor |
| `cyber-pulse` | dark | omega-editor |

## Adding a theme

1. Create `src/themes/<id>.css` with `:root[data-theme="<id>"] { color-scheme: ...; ... }` inside
   `@layer base-theme.themes`.
2. Import it in `src/index.css`.
3. Add its entry to `src/themes.json`.
