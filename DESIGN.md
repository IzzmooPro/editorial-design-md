# DESIGN.md — Editorial Web Design System Template

A brand-neutral, production-tested design system for fast, high-contrast editorial web apps (news feeds, blogs, reading experiences, mobile shells, and optional admin panels).

| Tag | Meaning |
|---|---|
| `[CORE]` | Reusable rules that stay intact across projects |
| `[BRAND]` | Replaceable identity values (name, accent color, fonts, voice) |

Companion drop-in stylesheet: [`starter.css`](starter.css) · Turkish edition: [`DESIGN.tr.md`](DESIGN.tr.md).

---

## 1. Design Principles & Anti-Patterns

`[CORE]`

1. **Disciplined spacing scale:** Use `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 32 px` for layout gaps and containers (`14` and `18` for cards, modals, and forms). Buttons, pills, and segments define their own compact padding.
2. **Minimum type floor (11 px):** Never ship UI text smaller than `11 px` (`0.6875rem`).
3. **One filled primary button per view:** A view gets a single filled accent button; a second filled primary button is allowed only in a distinct zone (for example, per-card header `Save` in an admin panel). Sibling buttons share equal height.
4. **Subtraction test:** Remove any label, border, icon, or wrapper whose absence does not lose meaning. Show each piece of information once; hide empty sections.
5. **No colored left stripe on cards:** Separate cards with a subtle `1 px` neutral edge (`--card-edge`), never a thick colored left bar.
6. **Zero layout shift:** Lock media aspect ratios, keep skeletons close to final layout, avoid changing `font-weight` on active tabs, and apply `scrollbar-gutter: stable` on `html`.
7. **Touch and pointer separation:** Primary and icon buttons are `44×44 px` on touch (`min 40 px`); small controls meet `≥28 px` via `::after` hit expansion (`pointer: coarse`). Wrap `:hover` effects inside `@media (hover: hover) and (pointer: fine)`.
8. **Visible inner focus ring:** Use a `2 px` inset outline (`outline-offset: -2px`) so sticky headers and clipped lists never hide keyboard focus; on filled buttons use `outline-color: currentColor`. Never strip focus from text inputs.
9. **Dual-theme contrast:** Verify normal text `≥4.5:1` and large text (`≥24 px` / `≥18.66 px` bold) or icons `≥3:1` in both light and dark modes.
10. **Restrained motion:** Animate `transform`/`opacity` for position and size; allow `150–200 ms` transitions for color, border, and shadow. Keep exit transitions shorter than enter transitions (`≤220 ms`). Respect `prefers-reduced-motion`.
11. **Controls next to their effect:** Place toggles and `Save` actions inside the card header they control; tuck long explanations into tooltips.
12. **Protect user effort:** Roll back optimistic UI on error, keep drafts intact, and never run silent infinite retries.

### Do Not

- Do not nest cards inside cards or modals inside modals.
- Do not add decorative neon glows, random gradients, or colored card borders.
- Do not display zero counters (`0 likes · 0 comments`) or premature poll percentages (`<10` votes).
- Do not allow `resize` on textareas, add native `<select>` where custom pills fit better (language pickers excluded), or block reading with center popups.
- Do not ship unverified color pairings or hard-coded hex values outside the token layer.

---

## 2. Color System & Theme Switching

`[CORE]` neutrals paired with a replaceable **`[BRAND]` Editorial Cobalt** sample accent.

| Group | Token | Light | Dark | Role |
|---|---|---|---|---|
| **Surface** | `--bg-canvas` | `#F3F2EE` | `#0F0F0D` | Page background (warm paper / warm charcoal) |
| | `--bg-card` | `#FFFFFF` | `#191916` | Modals, menus, sheets, drawers |
| | `--bg-subtle` | `#EBEAE4` | `#24231F` | Inputs, capsules, secondary surfaces |
| **Text** | `--ink-primary` | `#17160F` | `#F4F3EE` | Headlines and primary copy |
| | `--ink-secondary` | `#3B3930` | `#CBC9C0` | Body text and summaries |
| | `--ink-muted` | `#5C594F` | `#9C998E` | Dates, metadata, labels |
| **Border** | `--border-subtle` | `#E3E1D9` | `#2C2B26` | `1 px` hairlines and dividers |
| | `--border-strong` | `#CFCCC1` | `#403E37` | Hover borders and active dividers |
| **Brand** `[BRAND]` | `--accent-brand` | `#1D4ED8` | `#60A5FA` | Sample brand accent |
| | `--accent-main` | `#17160F` | `#F4F3EE` | Active text, focus ring, progress bar |
| | `--accent-fill` | `#17160F` | `#60A5FA` | Primary filled button background |
| | `--accent-fill-hover` | `#33312A` | `#93C5FD` | Primary button hover |
| | `--on-accent` | `#FFFFFF` | `#0B1120` | Text on `--accent-fill` |
| | `--link` | `#1D4ED8` | `#60A5FA` | Links and positive states |
| | `--ok-fill` / `--ok-ink` | `#17160F` / `#FFFFFF` | `#60A5FA` / `#0B1120` | Confirmations and selected counters |
| **Status** | `--state-published` | `#17160F` | `#60A5FA` | Published / success |
| | `--state-scheduled` | `#1D4ED8` | `#93C5FD` | Scheduled / info |
| | `--state-review` | `#B45309` | `#FCD34D` | Review / warning (light text on `#FFFFFF` only) |
| | `--state-changes` | `#BE123C` | `#FB7185` | Error text and borders |
| | `--state-draft` | `#8A877C` | `#9C998E` | Draft dot / neutral |
| | `--danger-fill` | `#BE123C` | `#BE123C` | Filled danger button (always `#FFFFFF` text) |
| **Card** | `--card-face` | `#FFFFFF` | `#171714` | Matte-velvet card surface |
| | `--card-face-hover` | `#FFFFFF` | `#20201C` | Card hover surface |
| | `--card-edge` | `rgba(23,22,15,0.06)` | `rgba(255,255,255,0.045)` | `1 px` neutral card border |
| | `--card-edge-hover` | `rgba(23,22,15,0.18)` | `rgba(255,255,255,0.14)` | Card hover border |
| | `--row-hover` | `rgba(23,22,15,0.05)` | `rgba(255,255,255,0.065)` | List row hover fill |
| **Glass** | `--glass` | `rgba(255,255,255,0.72)` | `rgba(23,23,20,0.88)` | Floating top bars only |

### Verified Contrast Table (WCAG 2.1)

| Foreground / Background | Light | Dark |
|---|---|---|
| `--ink-primary` / `--bg-canvas` | `16.19:1` AAA | `17.27:1` AAA |
| `--ink-primary` / `--card-face` | `18.13:1` AAA | `16.17:1` AAA |
| `--ink-secondary` / `--bg-canvas` | `10.33:1` AAA | `11.56:1` AAA |
| `--ink-muted` / `--bg-canvas` | `6.26:1` AA | `6.73:1` AA |
| `--link` / `--bg-card` | `6.70:1` AA | `6.93:1` AA |
| `--on-accent` / `--accent-fill` | `18.13:1` AAA | `7.41:1` AAA |
| `#FFFFFF` / `--danger-fill` | `6.29:1` AA | `6.29:1` AA |

> Note: Never put white text on `--state-changes` in dark mode (`#FB7185`); always use `--danger-fill` (`#BE123C`) for filled destructive buttons and unread badges.

### Zero-FOUC Theme Switching

Set the default theme on `<html data-theme="dark">` (or `"light"`), apply saved preference synchronously in `<head>`, and temporarily add `.theme-switching` to suppress cross-element transition flicker during switches.

```js
// In <head> before first paint
try {
  const t = localStorage.getItem("app_theme");
  if (t === "dark" || t === "light") document.documentElement.setAttribute("data-theme", t);
} catch {}

// Runtime toggle with optional ViewTransition circular reveal
function applyTheme(next) {
  const root = document.documentElement;
  root.classList.add("theme-switching");
  root.setAttribute("data-theme", next);
  void root.offsetWidth;
  requestAnimationFrame(() => requestAnimationFrame(() => root.classList.remove("theme-switching")));
  try { localStorage.setItem("app_theme", next); } catch {}
}
```

---

## 3. Surface, Elevation & Layering

`[CORE]`

- **Matte-velvet cards:** Default surfaces use `--card-face` + `1 px solid var(--card-edge)` + `--card-depth`. Hover lift (`translateY(-2px)`) runs only on `(hover: hover) and (pointer: fine)`.
- **Restrained glass:** Apply `backdrop-filter: saturate(180%) blur(18px)` only to sticky bars, modal backdrops, and toast pills — never to every scrolling feed card. On `pointer: coarse` devices, disable blur and fall back to opaque `--bg-card`.

### Elevation Tokens

| Token | Light | Dark |
|---|---|---|
| `--card-depth` | `0 14px 30px -22px rgba(23,22,15,0.14)` | `0 18px 34px -24px rgba(0,0,0,0.65)` |
| `--card-depth-hover` | `0 22px 42px -22px rgba(23,22,15,0.22)` | `0 24px 44px -22px rgba(0,0,0,0.85)` |
| `--shadow-rest` | `0 1px 2px rgba(15,23,42,0.04)` | `0 1px 2px rgba(0,0,0,0.3)` |
| `--shadow-lift` | `0 1px 2px rgba(15,23,42,0.04), 0 8px 24px -6px rgba(15,23,42,0.10), 0 24px 48px -18px rgba(15,23,42,0.14)` | `0 1px 2px rgba(0,0,0,0.3), 0 10px 30px -8px rgba(0,0,0,0.55), inset 0 1px 0 rgba(255,255,255,0.04)` |

### `z-index` Ladder

| Layer | Role |
|---|---|
| `1–5` | Corner badges, tooltips, floating triggers inside cards |
| `10–30` | Inline popovers, mention menus, sticky settings header |
| `40` | Sticky desktop top bar and dropdown menus |
| `70` | Mobile bottom navigation bar and floating action triggers |
| `80` | Modal backdrop, dialogs, bottom sheets, slide-over drawers |
| `90` | Toast pills |
| `100` | Reading progress bar |
| `200` | Skip-to-content link and crop overlays |

---

## 4. Typography

`[CORE]` rules with `[BRAND]` font pairing (recommended: a geometric display grotesk for headings + a clean humanist sans for body, loaded with full diacritic support and `font-display: swap`).

| Role | Family | Mobile / Desktop | Weight | Line Height | Tracking | Color |
|---|---|---|---|---|---|---|
| Article `h1` | Display | `1.4` / `1.875rem` | `700` | `1.32` | `-0.015em` | `--ink-primary` |
| Article lead | Sans | `1.0625rem` | `400` | `1.6` / `1.7` | — | `--ink-secondary` |
| Article body | Sans | `1.0625rem` | `400` | `1.65` / `1.8` | — | `--ink-secondary` |
| Article `h2` | Display | `1.25rem` | `600` | `1.4` | — | `--ink-primary` |
| Feed card title | Sans / Display | `0.96875` / `1.125rem` | `600` | `1.45` / `1.35` | `-0.012em` | `--ink-primary` |
| Compact card title | Sans / Display | `0.90625` / `1.0625rem` | `600` | `1.32` / `1.35` | `-0.012em` | `--ink-primary` |
| Feed summary | Sans | `0.96875` / `0.90625rem` | `400` | `1.5` / `1.55` | — | `--ink-secondary` |
| Side card `h2` | Display | `1rem` | `600` | `1.3` | — | `--ink-primary` |
| Metadata | Sans | `0.72` / `0.8125rem` | `400` | `1.3` | — | `--ink-muted` |
| Image credit / badge | Sans | `0.6875rem` (`11 px`) | `600` | `1.2` | `0.02em` | `#F8FAFC` / `--ink-secondary` |
| Button | Sans | `0.8125–0.9375rem` | `600` | `1–1.2` | — | `--on-accent` / `--ink-primary` |

- **Wrapping & measure:** Use `text-wrap: balance` on desktop `h1`/`h2`, `text-wrap: pretty; max-width: 65ch` on body paragraphs. On narrow phones (`≤640 px`) and feed cards, switch to `text-wrap: wrap; max-width: none; hyphens: none`.
- **Numbers:** Always apply `font-variant-numeric: tabular-nums` to counters, rankings, prices, timers, and table columns. Format numbers with the user's locale.

---

## 5. Spacing, Radii & Breakpoints

`[CORE]`

- **Spacing scale (px):** `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 32`.
- **Radii:** `--radius-card: 18px`, `--radius-media: 14px`, `--radius-pill: 999px`, `50%` for avatars and circular icon buttons, `6–8px` for compact badges, `10–12px` for thumbnails and inputs.
- **Borders:** `1 px solid var(--card-edge)` on cards; `1 px solid var(--border-subtle)` for dividers.
- **Touch targets:** On `pointer: coarse`, inputs and selects stay `≥16 px` to prevent mobile auto-zoom; primary and icon buttons are `44×44 px` (min `40 px`).

### Breakpoints

| Range | Layout behavior |
|---|---|
| `≥1147 px` | Wide 3-column layout; full side rails visible |
| `883–1146.98 px` | Compact 3-column layout (`64 px` left icon rail, `260 px` right rail) |
| `≤882.98 px` | Single-column mobile shell (`max-width: 660px`); sticky opaque top bar + floating bottom pill navigation |
| `≤640 px` | Tight phone padding (`6–12 px`), `h1` wraps naturally, compact reader header |

---

## 6. Layout Blueprints

`[CORE]`

| Layout | `max-width` | Grid | Padding | Sticky behavior |
|---|---|---|---|---|
| Feed (`≥1147 px`) | `1412px` | `clamp(240px,22vw,316px) minmax(480px,1fr) clamp(240px,22vw,316px)` | `22px 24px 72px` | Left `top: 22px`, right rail sticks to bottom edge when taller than viewport |
| Feed (`883–1146.98 px`) | `100%` | `64px minmax(480px,1fr) 260px` | `16px 16px 72px` | Same as above |
| Mobile (`≤882.98 px`) | `660px` | `1fr` | `12px 14px calc(92px + env(safe-area-inset-bottom,0px))` | Top bar `60 px` opaque; floating pill bottom bar `64 px` |
| Reader / Detail | `720px` | `1fr` | `24px 32px 32px` (`10px 16px 24px` phone) | Fixed `3 px` top reading progress bar |
| Auth / Status | `440px` / `420px` | Centered card | `24px 16px` | None |

### Copy-Paste HTML + CSS: Stream Card

```html
<main class="stream">
  <header class="glass-bar topbar"><!-- Navigation --></header>
  <article class="card feed-card">
    <figure class="card-media">
      <img src="/cover.webp" alt="Cover description" />
      <a class="corner-pill" href="/topic/tech">Technology</a>
    </figure>
    <h3 class="card-title"><a href="/post/example">Clear, direct editorial headline</a></h3>
    <p class="card-summary">One concise summary line explaining why the story matters.</p>
    <div class="card-meta">Technology · 12 min ago · 2 min read</div>
  </article>
</main>
```

```css
.stream { display: flex; flex-direction: column; gap: 18px; max-width: 680px; margin: 0 auto; }
.topbar { position: sticky; top: 22px; z-index: 40; padding: 8px 16px; }
.feed-card { display: flex; flex-direction: column; gap: 10px; padding: 16px 18px; }
.card-media { position: relative; aspect-ratio: 12 / 5; overflow: hidden; border-radius: var(--radius-media); background: var(--bg-subtle); }
.card-media img { width: 100%; height: 100%; object-fit: cover; display: block; }
.corner-pill { position: absolute; left: 8px; bottom: 8px; padding: 3px 9px; border-radius: var(--radius-pill); background: rgba(10, 12, 16, 0.74); color: #F8FAFC; font: 600 0.6875rem/1.2 var(--font-sans); }
.card-title { font: 600 1.125rem/1.35 var(--font-display); letter-spacing: -0.012em; color: var(--ink-primary); }
.card-summary { font: 400 0.90625rem/1.55 var(--font-sans); color: var(--ink-secondary); }
.card-meta { font: 400 0.8125rem/1.3 var(--font-sans); color: var(--ink-muted); font-variant-numeric: tabular-nums; }
@media (max-width: 882.98px) {
  .topbar { top: 0; min-height: 60px; }
  .card-media { aspect-ratio: 16 / 9; }
}
```

### Copy-Paste HTML + CSS: Article Reader

```html
<div class="progress-bar" style="width: 35%"></div>
<article class="card reader">
  <nav class="reader-nav"><a href="/">← Back to feed</a></nav>
  <h1 class="reader-title">High-contrast headline designed for calm reading</h1>
  <p class="reader-lead">Concise lead paragraph introducing the core takeaway.</p>
  <figure class="reader-hero"><img src="/hero.webp" alt="Article hero" /><figcaption class="credit">Source credit</figcaption></figure>
  <section class="highlights"><strong>Key takeaways</strong><ul><li>One clear point per line.</li></ul></section>
  <div class="prose"><h2>Context</h2><p>Body text stays capped at 65 characters per line on desktop.</p></div>
</article>
```

```css
.progress-bar { position: fixed; top: 0; left: 0; height: 3px; background: var(--accent-main); z-index: 100; }
.reader { max-width: 720px; margin: 0 auto; padding: 24px 32px 32px; }
.reader-nav { padding-bottom: 16px; margin-bottom: 20px; border-bottom: 1px solid var(--border-subtle); font: 600 0.9375rem var(--font-display); }
.reader-title { font: 700 1.875rem/1.32 var(--font-display); letter-spacing: -0.015em; text-wrap: balance; margin-bottom: 14px; }
.reader-lead { font: 400 1.0625rem/1.7 var(--font-sans); color: var(--ink-secondary); max-width: 65ch; text-wrap: pretty; margin-bottom: 20px; }
.reader-hero { position: relative; border-radius: var(--radius-media); overflow: hidden; margin-bottom: 24px; }
.reader-hero img { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; display: block; }
.credit { position: absolute; left: 10px; bottom: 10px; max-width: calc(100% - 20px); padding: 3px 9px; border-radius: var(--radius-pill); background: rgba(10, 10, 8, 0.62); color: #FFFFFF; font: 600 0.6875rem var(--font-sans); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.highlights { margin-bottom: 24px; padding: 16px 18px; background: var(--bg-subtle); border-radius: 12px; display: grid; gap: 8px; }
.prose h2 { font: 600 1.25rem/1.4 var(--font-display); margin: 24px 0 10px; text-wrap: balance; }
.prose p { font: 400 var(--reader-font-size)/1.8 var(--font-sans); color: var(--ink-secondary); max-width: 65ch; margin-bottom: 16px; text-wrap: pretty; }
@media (max-width: 640px) {
  .reader { padding: 12px 16px 24px; }
  .reader-title { font-size: 1.4rem; text-wrap: wrap; }
  .reader-lead, .prose h2, .prose p { max-width: none; text-wrap: wrap; }
}
```

---

## 7. Icons & Media

`[CORE]`

- **Stroke icons:** `viewBox="0 0 24 24"`, `18×18 px` default, `stroke: currentColor`, `stroke-width: 1.85`, round caps/joins, `fill: none` (filled only for active likes/bookmarks). Always add `aria-hidden="true"` on decorative icons and `aria-label` on icon-only buttons.
- **Media ratios:** Feed card `12:5` (mobile `16:9`), compact thumbnail `16:11`, article hero `16:9`, avatars `50%` circle (`28–44 px`). Always use `object-fit: cover`.
- **Responsive loading:** Provide `srcset`/`sizes`, load the first above-the-fold hero with `fetchpriority="high"`, and hide broken media containers cleanly instead of showing browser broken-image icons.
- **Credits:** Keep photo credits short (`Author / Source`) on a single truncated line in the bottom-left corner of the hero image.

---

## 8. Components & Overlay Decision Matrix

`[CORE]`

| Overlay / Surface | When to use | Dismiss & focus behavior |
|---|---|---|
| **Modal** | Focused task (sign in, share, compose); background freezes | Backdrop click, `Escape`, `×`; body scroll lock, focus trap, return focus on close, `220 ms` exit |
| **Bottom sheet** | Phone (`≤882.98 px`) filter or picker | Drag handle `>70 px`, backdrop, selection, `Escape`; `visibility: hidden` when closed |
| **Inline popover** | Lightweight filter, sort, or view switcher without dimming | Outside click, `Escape`, toggle; page stays scrollable |
| **Slide drawer** | Account menu or mobile navigation | Backdrop, `Escape`, `×`, swipe close |
| **Toast pill** | Transient confirmation or status feedback | Auto-dismiss `~2600 ms`, `aria-live="polite"` |

### Core Controls

- **Buttons:** Primary (`.btn.btn-primary`), Secondary (`.btn`), Danger (`.btn.btn-danger` with `--danger-fill` + `#FFFFFF`).
- **Badges:** Neutral pill (`.badge`, `11 px`, `tabular-nums`); active counters never render `0`.
- **Pagination:** Numbered pill links spaced `6 px` (`5 px` on `≤640 px`); active page uses `aria-current="page"`.
- **Toggles:** `role="switch"`, `38×22 px` track (`18 px` knob), active fill `--ok-fill`, `::after` hit padding on touch.

---

## 9. Optional Admin Panel Patterns

`[CORE]` (skip if your product has no back office)

- **Shell:** Desktop `340px minmax(0,1fr)` sticky sidebar + main column (`max-width: 1080px`); mobile switches cleanly to full-screen index vs. detail view at `883 px`.
- **Single-purpose cards:** One card = one job (`18 px` radius, `1 px` `--border-subtle`, `14px 16px` padding). Place toggle, `?` help tooltip, status badge, and per-card `Save` button directly in the card header. Never nest bordered boxes inside a card.
- **Four-tier confirmation:**
  1. *Instant:* Reversible toggles, pins, and sorting.
  2. *Native confirm:* Trash, unpublish, delete non-critical record.
  3. *Inline phrase / target pick:* Merging categories or restoring backups.
  4. *Password gate:* Permanent destructive actions and revealing secrets.
- **Responsive tables:** Grid-based rows with `tabular-nums`, sticky headers, search (`/` shortcut), and automatic 2–3 line card reflow below `760 px`.
- **KPI tiles:** `grid-template-columns: repeat(auto-fit, minmax(130px, 1fr))`, `28 px` tabular value, `13 px` label.

---

## 10. Motion & Reduced Motion

`[CORE]`

| Curve | Value | Typical duration | Use |
|---|---|---|---|
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | `150–200 ms` | Color, hover, search, press feedback |
| `--spring` | `cubic-bezier(0.2, 0.9, 0.25, 1)` | `360–520 ms` | Modals, toasts, pops |
| `--glide` | `cubic-bezier(0.22, 1, 0.36, 1)` | `180–560 ms` | Card lift, exits, tab indicators, theme reveal |

- Press feedback scales buttons slightly (`scale(0.965)` desktop, `scale(0.94)` touch, `90 ms`).
- Modal enters softly (`260–460 ms`) and exits faster (`220 ms`).
- Scroll-reveal cards stay subtle (`translateY(8px) → 0`, max `120 ms` stagger) and respect `prefers-reduced-motion: reduce`, which collapses all animation/transition durations to `0.01ms` and switches scrolling to `auto`.

---

## 11. States & Accessibility

`[CORE]`

| State | Rule |
|---|---|
| **Loading** | Shimmer placeholders matching final aspect ratio; buttons `disabled` + `aria-busy="true"` |
| **Empty** | One calm sentence + at most one reset/action button; hide unrelated empty sections |
| **Error** | Centered status card (`role="alert"`) with single primary retry button + secondary home link; inline form errors persist until resolved |
| **Broken media** | Fall back cleanly to original URL or hide figure container |

### Pre-Delivery Checklist

- [ ] `0 px` horizontal overflow at `390`, `768`, `1024`, `1280`, and `1440 px`.
- [ ] Contrast verified in both light and dark modes (`≥4.5:1` normal, `≥3:1` large/icons).
- [ ] Visible inset `:focus-visible` ring on every control including text inputs.
- [ ] Touch targets `≥44 px` (min `40 px`) for primary/icon actions, `≥16 px` mobile inputs.
- [ ] No text under `11 px`, proper semantic heading order (`h1 → h2 → h3`), `aria-live="polite"` on toasts, `role="alert"` on errors.
- [ ] `prefers-reduced-motion: reduce` disables motion cleanly.

---

## 12. UI Copy Guidelines

`[CORE]` structure, `[BRAND]` voice & language.

- **Clarity first:** Short, direct, jargon-free sentences. Never stack subtitle beneath subtitle.
- **Casing:** Use Title Case for categories and page titles; use Sentence case for buttons, links, and helper copy (`Sign in`, `Back to feed`, `Try again`).
- **Consistency:** Pick one form of address (`you` / informal vs. formal in your language) and apply it across empty states, errors, and buttons.
- **Button patterns:** Action verbs (`Save`, `Send`, `Publish`, `Delete`), paired with honest loading labels (`Saving…`, `Sending…`).
- **Empty & error patterns:** `"No posts in this topic yet."`, `"Something went wrong. Please try again."`

---

## 13. Adapting This Template to Your Brand

`[CORE]`

Answer these 8 questions before handing `DESIGN.md` to your team or AI assistant:

1. Brand name, domain, and exact casing?
2. Default theme (light or dark) and surface warmth (warm paper vs. cool slate)?
3. Signature accent color + verified light/dark foreground text?
4. Display and body font pairing (with full language character coverage)?
5. Voice & form of address (3 adjectives + informal/formal tone)?
6. Do you need a multi-category color palette? How many pairs?
7. Do you want frosted glass on floating bars, or solid surfaces everywhere?
8. Target breakpoints and max content width?

### Ready-to-Use AI Prompt

```text
Adapt DESIGN.md and starter.css for my project.
- Keep all [CORE] rules intact (spacing scale, ≥11px type floor, WCAG contrast, 44px touch targets, inner focus rings, prefers-reduced-motion).
- Replace all [BRAND] tokens with my answers below and confirm WCAG AA/AAA contrast for both light and dark modes.
- Build every new screen strictly using starter.css tokens and components.

My answers:
1) Brand / domain: ...
2) Default theme & warmth: ...
3) Accent (light / dark): ...
4) Display & body fonts: ...
5) Voice & address: ...
6) Category palette: ...
7) Glass surfaces: ...
8) Breakpoints / max width: ...
```
