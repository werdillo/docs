# Tooling: OpenDesign and Penpot

How visual design tools connect to code without splitting the source of truth.
Foundations, rules and patterns stay tool-independent; when a project uses a
visual canvas, the default open-standards stack is **OpenDesign** +
**`tokens.json` (W3C Design Tokens)** + **Penpot**.

## The flow

```text
OpenDesign (Tier 1 semantic contract & starter theme)
        │
        ▼
shared/tokens.json  ◄── guarded by check-docs.mjs (aliases + WCAG 2.1 light/dark)
     │        ▲
     │        │ native W3C Design Tokens import / export
     │        ▼
     │     Penpot (visual canvas, token sets, layout boards, review)
     │
     ▼ shared/scripts/tokens-to-css.mjs
shared/theme.css  ──►  kit components  ──►  screens (internal & public)
```

## Role of each tool

| Piece | What it owns |
|---|---|
| **[OpenDesign](https://open-design.ai)** | The shared Tier 1 semantic token names (`--bg`, `--surface`, `--fg`, `--muted`, `--accent`, `--success`, `--warn`, `--danger`…) and starter design-system themes ([tokens](./tokens.md)). |
| **`tokens.json`** | The single machine-readable source of truth in Git (`shared/`), structured in three tiers ([`tokens.json`](./tokens.json)) and checked automatically for valid aliases and WCAG contrast in light and dark modes ([`check-docs.mjs`](../../shared/scripts/check-docs.mjs)). |
| **Penpot** | Open-source design canvas with native W3C Design Tokens support, CSS Flex/Grid layout and open file formats — used for visual direction, brand/public hero studies, component kit inspection, layout composition and stakeholder sign-off. |
| **[`tokens-to-css.mjs`](../../shared/scripts/tokens-to-css.mjs)** | Compiles `tokens.json` into one `theme.css` (`:root` light, dark overrides and `[data-density="public"]` touch density) consumed by the UI kit in code. |

## Mapping three tiers into Penpot

Follow the same bottom-up build order (**tokens → components → interfaces**)
inside Penpot as in code:

1. **Import `tokens.json` into Penpot token sets.** Map `contract.color.light`
   and `contract.color.dark` to Penpot's `Light` and `Dark` themes, keep shared
   scale/shape/extensions active in both, and toggle `components` vs
   `public-overrides` for `internal` (`32 px`) and `public` (`44 px`) density.
2. **Bind kit components strictly to tokens.** Every Penpot component reads
   named tokens (never raw hex or arbitrary pixel sizes) and mirrors the
   anatomy and six control states in [`components/`](./components/README.md).
3. **Export token edits back to Git.** When visual exploration adjusts a colour
   or spacing step in Penpot, export the updated W3C token JSON back into
   `tokens.json`, run `check-docs.mjs` to verify contrast and alias integrity,
   and regenerate `theme.css` via `tokens-to-css.mjs`.

## One source of truth

Penpot and code never compete as two drifting copies of the product:

- **Tokens:** `tokens.json` in Git is the single source of truth; Penpot reads
  from it and commits changes back to it.
- **Behaviour and states:** Penpot settles visual direction, hierarchy, public
  page composition and early layout review. Once a screen moves to
  implementation, `05-design.md`, the kit components and the running browser
  own exact interactive truth — all nine states, keyboard navigation,
  `360 px` reflow and live data ([states](../process/states.md)).

## Not this

- Drawing Penpot frames with hard-coded hex colours and hand-typed font sizes
  instead of binding tokens from `tokens.json`.
- Treating a Penpot board as the final spec while ignoring the nine states,
  real business words or `check-docs.mjs` contrast checks.
- Maintaining parallel static mockups in Penpot for screens that already live
  in the running app — update the kit and real screens instead.
- Relying on proprietary cloud-only variable formats that lock tokens out of
  Git and automated CI verification.
