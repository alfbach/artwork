# Cursor agent brief — Alfslab Shell

When redesigning an Alfslab app frontend for a **common look and feel**, treat
`artwork/` in the OPS Portal repo as the source of truth.

## Must

- Use **red** brand accent `#c9190b` (PatternFly red brand remap).
- Prefer **PatternFly 6** components when the stack allows.
- Apply **soft gray 3D surfaces** (`alfslab-surface`) on product home / dashboards.
- Copy tokens + CSS from `artwork/tokens` and `artwork/css`; do not invent a new palette.
- Keep masthead logo ~`2.375rem` tall from `artwork/brand/logo.png`.

## Must not

- Purple / indigo gradient themes
- Warm cream + terracotta “AI default” landing looks
- Dense newspaper / broadsheet chrome as the default shell
- Flat pure-white card grids on white backgrounds (use raised gray tiles)
- Multiple competing accent colors

## Deploy steps (summary)

1. Copy `artwork/tokens/*`, `artwork/css/*`, `artwork/brand/logo.png`
2. Import PF base → `patternfly-brand-red.css` → `alfslab-surface.css`
3. Add `className="alfslab-surface"` on the main Page
4. Open `artwork/preview/index.html` as a visual reference
5. Follow `artwork/DEPLOYMENT.md` for stack-specific notes

Full guide: [../DEPLOYMENT.md](../DEPLOYMENT.md)
