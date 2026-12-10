# Snippet: Apply Alfslab Shell to a Next.js + PatternFly 6 app

## 1. Copy artifacts

```bash
# from the portal repo
mkdir -p src/styles/alfslab public/brand
cp artwork/tokens/alfslab-tokens.css src/styles/alfslab/
cp artwork/css/patternfly-brand-red.css src/styles/alfslab/
cp artwork/css/alfslab-surface.css src/styles/alfslab/
cp artwork/brand/logo.png public/brand/logo.png
```

Adjust `@import` in `alfslab-surface.css` if the relative path to tokens changes
(e.g. `@import url("./alfslab-tokens.css");` when all files sit in one folder).

## 2. Import order in `layout.tsx` / `globals.css`

```ts
import "@patternfly/react-core/dist/styles/base.css";
import "@/styles/alfslab/patternfly-brand-red.css";
import "@/styles/alfslab/alfslab-surface.css";
```

## 3. Page shell

```tsx
<Page className="alfslab-surface" masthead={…} sidebar={…}>
  …
</Page>
```

Use `alfslab-surface` on home / product surfaces. Admin or dense forms can omit
the class to keep flatter PatternFly chrome (same pattern as OPS Portal).

## 4. Masthead logo

```tsx
<img src="/brand/logo.png" alt="App name" className="alfslab-masthead-logo__img" />
```

Wrap with `className="alfslab-masthead-logo"` on `MastheadLogo`.

## 5. Color mode

Keep PatternFly dark class `pf-v6-theme-dark` on `<html>`. Surface styles are
light-mode only by design.

## 6. Checklist

- [ ] Brand CTAs use PF `primary` (red after brand CSS)
- [ ] No purple / indigo marketing gradients
- [ ] Cards sit on gray plates, not pure white (when surface class is on)
- [ ] Logo height ≈ 2.375rem in masthead
- [ ] One primary accent only (`#c9190b`)
