# Alfslab Shell — design kit

Redeployable look and feel extracted from **OPS Portal**, so other Alfslab apps
share the same gray 3D shell, red accent, and PatternFly-friendly chrome.

**Project website:** [alfbach.github.io/artwork](https://alfbach.github.io/artwork/)

## Start here

1. **Visual check:** open [`preview/index.html`](preview/index.html) in a browser  
2. **Apply to an app:** follow [`DEPLOYMENT.md`](DEPLOYMENT.md)  
3. **Agent brief:** [`snippets/cursor-agent-brief.md`](snippets/cursor-agent-brief.md)

## Layout

```
artwork/
├── README.md                 ← this file
├── DEPLOYMENT.md             ← how to roll out to other frontends
├── tokens/
│   ├── design-tokens.json    ← palette, elevation, principles
│   └── alfslab-tokens.css    ← --alfslab-* CSS variables
├── css/
│   ├── patternfly-brand-red.css
│   └── alfslab-surface.css   ← Page / Card / Masthead surfaces
├── brand/
│   ├── logo.png
│   └── swatches.svg
├── preview/
│   └── index.html
└── snippets/
    ├── apply-patternfly-next.md
    └── cursor-agent-brief.md
```

## Signature look

| Element | Spec |
|---------|------|
| Accent | `#c9190b` (PatternFly red brand) |
| App canvas | `#c5cad4` + soft diagonal gradient |
| Menu / masthead | `#aeb4c0` + vertical gradient |
| Cards / tiles | `#d8dde6` raised plates, inset highlights |
| UI kit | PatternFly 6 preferred |
| Logo | `brand/logo.png` @ ~2.375rem masthead height |

## Version

Kit version is tracked in `tokens/design-tokens.json` (`version` field). Current: **1.0.0**.
