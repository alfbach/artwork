# Alfslab Shell — Deployment guide

Redeploy this look and feel onto other Alfslab frontends so apps share one visual language (extracted from **OPS Portal**).

## What you get

| Path | Purpose |
|------|---------|
| `tokens/design-tokens.json` | Machine-readable palette, elevation, motion, principles |
| `tokens/alfslab-tokens.css` | CSS custom properties (`--alfslab-*`) |
| `css/patternfly-brand-red.css` | PatternFly 6 brand → red |
| `css/alfslab-surface.css` | Soft gray 3D Page / Card / Masthead / Sidebar |
| `brand/logo.png` | Masthead logo |
| `brand/swatches.svg` | Static color board |
| `preview/index.html` | Standalone visual smoke test (no build) |
| `snippets/` | Copy-paste integration notes for agents & engineers |

**Image:** Portal production image remains `quay.io/abach/portal:latest` — this folder is **design**, not a runtime container.

---

## Quick start (5 minutes)

1. Open `preview/index.html` in a browser — confirm gray plates + red CTA.
2. Copy into the target app:

```bash
PORTAL_ART=/path/to/portal/artwork
APP=/path/to/other-app

mkdir -p "$APP/styles/alfslab" "$APP/public/brand"
cp "$PORTAL_ART/tokens/alfslab-tokens.css" "$APP/styles/alfslab/"
cp "$PORTAL_ART/css/patternfly-brand-red.css" "$APP/styles/alfslab/"
cp "$PORTAL_ART/css/alfslab-surface.css" "$APP/styles/alfslab/"
cp "$PORTAL_ART/brand/logo.png" "$APP/public/brand/logo.png"
```

3. Fix the `@import` inside `alfslab-surface.css` if needed so it points at
   `alfslab-tokens.css` in the same folder:

```css
@import url("./alfslab-tokens.css");
```

4. Wire imports and `alfslab-surface` (see stacks below).
5. Compare side-by-side with OPS Portal and the preview page.

---

## Stack: Next.js + PatternFly 6 (recommended)

Same stack as OPS Portal.

### Dependencies

```bash
npm install @patternfly/react-core @patternfly/react-icons
# charts optional: @patternfly/react-charts victory
```

### Import order

```ts
import "@patternfly/react-core/dist/styles/base.css";
import "@/styles/alfslab/patternfly-brand-red.css";
import "@/styles/alfslab/alfslab-surface.css";
```

### Shell

```tsx
import { Page, Masthead, MastheadMain, MastheadBrand, MastheadLogo } from "@patternfly/react-core";

export function AppShell({ children }: { children: React.ReactNode }) {
  return (
    <Page
      className="alfslab-surface"
      masthead={
        <Masthead>
          <MastheadMain>
            <MastheadBrand>
              <MastheadLogo href="/" className="alfslab-masthead-logo">
                <img
                  src="/brand/logo.png"
                  alt="App"
                  className="alfslab-masthead-logo__img"
                />
              </MastheadLogo>
            </MastheadBrand>
          </MastheadMain>
        </Masthead>
      }
    >
      {children}
    </Page>
  );
}
```

### Dark mode

Toggle `pf-v6-theme-dark` on `<html>`. Surface overrides intentionally apply only
in light mode (`html:not(.pf-v6-theme-dark)`). Dark mode uses PatternFly defaults
with the red brand remap still active.

### Admin vs product home

- **Product / portal home:** `alfslab-surface` on
- **Dense admin / forms (optional):** omit the class for flatter PF chrome  
  (OPS Portal uses this split.)

Details: [snippets/apply-patternfly-next.md](snippets/apply-patternfly-next.md)

---

## Stack: Plain HTML / CSS / any SPA

1. Load `tokens/alfslab-tokens.css`.
2. Add `class="alfslab"` on `<html>` or a root wrapper.
3. Use utility classes:

| Class | Role |
|-------|------|
| `.alfslab-tile` | Raised gray card |
| `.alfslab-value` | Brand-colored metric |
| `.alfslab-label-caps` | Uppercase muted label |

4. Backgrounds:

```css
body {
  background: var(--alfslab-gradient-app);
  font-family: var(--alfslab-font);
}
.sidebar {
  background: var(--alfslab-gradient-menu);
  box-shadow: var(--alfslab-shadow-sidebar);
}
```

Reference implementation: `preview/index.html`.

---

## Stack: Other React UI kits (MUI, shadcn, …)

Do **not** force PatternFly components if the app already has a kit. Instead:

1. Import **only** `alfslab-tokens.css`.
2. Map kit theme primary → `--alfslab-brand` (`#c9190b`).
3. Set paper/surface colors to `--alfslab-tile` / `--alfslab-surface-app`.
4. Prefer soft shadows from `--alfslab-shadow-tile` over multi-layer neon glows.
5. Keep one accent; avoid introducing a second brand color.

Use `tokens/design-tokens.json` as the contract for designers and codegen.

---

## Design rules (non-negotiable)

1. **Red only** for brand / primary actions (`#c9190b`).
2. **Soft gray plates**, not flat white-on-white cards (light product surfaces).
3. **No purple / indigo marketing gradients.**
4. **One job per section**; avoid hero clutter (stats strips, chip clouds).
5. **Logo** in masthead ≈ 2.375rem height; page titles stay text.
6. Prefer **PatternFly** semantics (Page, Card, Button, Label, Alert) when available.

Full principles list: `tokens/design-tokens.json` → `principles`.

---

## Verifying a redesign

- [ ] Preview HTML and target app share the same gray / red mood
- [ ] Primary buttons read as red, not blue/purple
- [ ] Cards show inset top highlight + soft drop shadow
- [ ] Sidebar / masthead slightly darker than main canvas
- [ ] Logo asset is `brand/logo.png` (or approved replacement)
- [ ] Dark mode still usable (brand remap OK; surfaces may be stock PF)
- [ ] No new decorative font stack unless approved (default: Red Hat Text via PF)

---

## Updating the system

1. Change tokens in this `artwork/` folder first (portal is the reference app).
2. Bump `version` in `design-tokens.json`.
3. Re-copy CSS into consuming apps (or publish as a private package later).
4. Optionally sync visual tweaks back into `src/app/globals.css` of OPS Portal so
   production and the kit stay aligned.

---

## Agent / automation

Point coding agents at:

- [snippets/cursor-agent-brief.md](snippets/cursor-agent-brief.md)
- This deployment guide
- `preview/index.html` + `brand/swatches.svg`

Prompt starter:

> Redesign this frontend to match Alfslab Shell. Use artwork/ from the portal
> repo as the source of truth. Follow DEPLOYMENT.md. Do not invent a new palette.
