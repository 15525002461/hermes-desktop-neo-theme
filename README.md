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

## Usage

1. Copy `presets.ts` → `apps/desktop/src/themes/presets.ts`
2. Copy `styles.css` → `apps/desktop/src/styles.css`
3. Copy `context.tsx` → `apps/desktop/src/themes/context.tsx`
4. `npm run build` in `apps/desktop/`
5. Build asar — **NEVER use `npx asar pack dist app.asar`**:
   ```bash
   rm -rf /tmp/neo-asar-root && mkdir -p /tmp/neo-asar-root
   cp -r dist assets electron public /tmp/neo-asar-root/
   cp package.json /tmp/neo-asar-root/
   cd /tmp/neo-asar-root && npx asar pack . /path/to/Hermes.app/Contents/Resources/app.asar
   ```
6. Restart Hermes Desktop, `Cmd+K` → `/skin neo`

## Files (3 files, 418+ lines)

| File | Purpose |
|------|---------|
| `src/themes/presets.ts` | neoTheme definition + BUILTIN_THEMES registration |
| `src/styles.css` | 120+ CSS variable overrides + Matrix-specific rules |
| `src/themes/context.tsx` | Canvas rain inject/destroy useEffect |

## Based on

Hermes Agent v0.17.0 by Nous Research
https://github.com/NousResearch/hermes-agent

## License

MIT
