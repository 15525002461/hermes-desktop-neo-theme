# Hermes Desktop Neo Theme — Matrix Digital Rain UI

A complete Matrix/cyberpunk built-in theme for the Hermes Desktop Electron app.

## Features

- **Matrix digital rain** — Canvas animation of binary 0/1 falling code, bold fluorescent green, 50ms frame rate, auto-inject into #root DOM
- **Full dark-mode color palette** — green phosphor (#00ff41 / #c8ffc8) on pure black
- **Light-mode safe** — `html:has(body.neo-active)` + `documentElement.classList.add('dark')` double lock
- **Tooltip/Bubble/Button fixes** — custom CSS overrides prevent the bg-foreground/text-background inversion trap
- **Noto Sans SC** leading font stack with Source Code Pro fallback for legible Chinese
- **Neon glow borders** on search fields, scroll-to-top buttons, focus rings
- **16-color green ANSI** terminal palette

## Installation

### First-time install

```bash
git clone https://github.com/Neo-bot1998/hermes-desktop-neo-theme.git
```

Copy the 3 source files into your Hermes Desktop source tree:

```bash
cd hermes-desktop-neo-theme
cp presets.ts   <hermes-agent>/apps/desktop/src/themes/presets.ts
cp styles.css   <hermes-agent>/apps/desktop/src/styles.css
cp context.tsx  <hermes-agent>/apps/desktop/src/themes/context.tsx
```

Build and pack:

```bash
cd <hermes-agent>/apps/desktop
npm run build

# ⚠️ NEVER use `npx asar pack dist app.asar` — missing package.json + electron/main.cjs will crash the app
rm -rf /tmp/neo-asar-root && mkdir -p /tmp/neo-asar-root
cp -r dist assets electron public /tmp/neo-asar-root/
cp package.json /tmp/neo-asar-root/
cd /tmp/neo-asar-root && npx asar pack . <Hermes.app/Contents/Resources/app.asar>
```

Restart Hermes Desktop, `Cmd+K` → `/skin neo`.

### Restore after Hermes Desktop update (~5 min)

When Hermes Desktop updates, it replaces `app.asar` — your neo theme will be lost. To restore:

```bash
# 1. Clone (or pull if you already have it)
git clone https://github.com/Neo-bot1998/hermes-desktop-neo-theme.git
cd hermes-desktop-neo-theme

# 2. Copy 3 files back into the source tree
cp presets.ts   <hermes-agent>/apps/desktop/src/themes/presets.ts
cp styles.css   <hermes-agent>/apps/desktop/src/styles.css
cp context.tsx  <hermes-agent>/apps/desktop/src/themes/context.tsx

# 3. Build
cd <hermes-agent>/apps/desktop
npm run build

# 4. Backup current asar (always!)
cp release/mac-arm64/Hermes.app/Contents/Resources/app.asar \
   release/mac-arm64/Hermes.app/Contents/Resources/app.asar.bak-$(date +%Y%m%d-%H%M)

# 5. Pack complete asar (NOT just dist/)
rm -rf /tmp/neo-asar-root && mkdir -p /tmp/neo-asar-root
cp -r dist assets electron public /tmp/neo-asar-root/
cp package.json /tmp/neo-asar-root/
cd /tmp/neo-asar-root && npx asar pack . \
   <hermes-agent>/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar

# 6. Restart Hermes Desktop → Cmd+K → /skin neo
```

**Note:** If the upstream Hermes Agent updated `presets.ts`, `context.tsx`, or `styles.css` 
with breaking changes (renamed variables, new theme system, etc.), you may need to 
manually re-apply the neo theme changes. Check the diff between your version and the 
upstream version of these 3 files.

## Files (3 files, 418+ lines)

| File | Purpose |
|------|---------|
| `presets.ts` | neoTheme definition + BUILTIN_THEMES registration |
| `styles.css` | 120+ CSS variable overrides + Matrix-specific rules |
| `context.tsx` | Canvas rain inject/destroy useEffect |

## What the neo theme changes in each file

### presets.ts
- Adds `neoTheme` object (colors, typography, terminal palette)
- Registers `neo: neoTheme` in `BUILTIN_THEMES`

### styles.css (appended at end)
- `#matrix-rain-canvas` — fixed full-screen canvas styling
- `body.neo-active #root` — z-index layering
- `html:has(body.neo-active)` — forces dark mode CSS variables
- 120+ `!important` CSS variable overrides for all `--theme-*`, `--ui-*`, `--dt-*` tokens
- Tooltip, search field, scroll-to-top button, user bubble, hover state fixes

### context.tsx
- Adds a `useEffect` in `ThemeProvider` that:
  - When `themeName === 'neo'`: adds `neo-active` + `dark` class, creates canvas, starts rain animation
  - When switching away: removes classes, clears timer, removes canvas
  - Rain: binary 0/1 chars, bold `#00ff66` green, 50ms interval, `rgba(0,0,0,0.03)` trail fade

## Based on

Hermes Agent v0.17.0 by Nous Research
https://github.com/NousResearch/hermes-agent

## Compatibility

Built and tested on Hermes Desktop v0.17.0 (macOS arm64).
Future versions may require manual re-integration if the theme system changes.

## License

MIT
