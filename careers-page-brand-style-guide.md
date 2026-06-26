# Careers Page Brand Style Guide

**Code /+/ Trust, "Work With Us" (`/careers`)**
Visual, motion, and interaction design system, plus a light-theme variant.

This guide documents the design system behind the live careers page (`public/careers/index.html`) and defines a light-theme option that applies the same system. Every choice traces back to two source documents so the next person never has to guess intent:

- **Brand Voice** (`brand-voice.md`): consultative, plain-spoken, slightly swaggering. "The most capable person in the room who doesn't need to prove it."
- **Redesign Strategy**: the careers page is the canonical new careers experience, replacing the old inaccurate one. The brand is operator-forward, Charleston-based, AI-native, and earns its swagger with specifics, not adjectives.

The one-line test for any design decision on this page: would the most capable, least pretentious person at C+T ship this without flinching? If it feels like it is trying too hard, or like it is hiding thin substance behind motion, cut it.

---

## 1. Design philosophy

Three principles, each pulled straight from the voice doc, govern everything below.

**1. Confidence is the default register.** The page does not beg. Huge serif headline, generous whitespace, no stock-photo gloss. The layout behaves like someone who knows the work speaks for itself: it states the thing, then gets out of the way. This is why the hero is a single three-word line ("A small studio doing serious work.") at display scale, not a paragraph of positioning.

**2. Earn the swagger with specifics.** Where the page brags, it brags with a fact: unlimited PTO that the team actually takes (14 to 21 days/year), a real AI tools budget, named values, a four-step hiring process with no resume gate. The motion is allowed to be expressive precisely because the substance underneath is concrete.

**3. A little edge is good.** The custom cursor, the "rock-on" hand on click, the typewriter "We build Cool $#!+" CTA, the struck-through "don't apply if" column. These are the dry asides and confident jabs the voice doc calls for. Never punching down, never cynical, but unmistakably a studio with a point of view.

**What this is not:** not corporate, not loud, not over-animated for its own sake. Editorial quiet authority with a few sharp, intentional flourishes.

---

## 2. Color

### 2.1 Dark theme tokens (the live page)

All color is declared as CSS custom properties on `:root`. Components reference tokens, never raw hex, so the theme is swappable in one block.

| Token | Value | Role |
|---|---|---|
| `--paper` | `#130316` | Page background. Near-black plum, not pure black, so it reads warm and editorial rather than techy-cold. |
| `--ink` | `rgba(248,247,252,0.98)` | Primary text. Off-white, slightly cool. |
| `--ink-soft` | `rgba(248,247,252,0.72)` | Body copy, secondary text. |
| `--ink-faint` | `rgba(248,247,252,0.45)` | Captions, labels, meta. |
| `--ink-ghost` | `rgba(248,247,252,0.20)` | Large index numerals, hairline labels. |
| `--dark-bg` | `#141125` | Alternate dark band (`section.alt`) and the form section. |
| `--rule` | `rgba(248,247,252,0.1)` | Hairline dividers. |
| `--rule-soft` | `rgba(248,247,252,0.06)` | Even fainter dividers. |
| `--accent` | `#EB2E6B` | Brand pink. The single saturated color on the page. |
| `--accent-tint` | `rgba(235,46,107,0.12)` | Pink washes, pill backgrounds. |
| `--accent-warm` | `#da2560` | Pressed / active pink. |

### 2.2 Color rules

- **One accent, used sparingly.** Pink marks exactly one thing at a time: the active nav item, italic emphasis words in headlines, the primary button, focus underlines, and the typewriter highlight. If everything is pink, nothing is.
- **Opacity ladder, not new hex.** Text hierarchy is built entirely from one off-white at descending alpha (98, 72, 45, 20). This keeps the palette tiny and the page coherent. Add a tier by adding an alpha stop, never a new color.
- **Plum, not black.** `#130316` and `#141125` are warm near-blacks. They pair with the brand tan in the light theme and keep the pink from feeling neon.

### 2.3 Brand alignment note

The official brand visual identity is **Libre Baskerville / Work Sans / JetBrains Mono, pink `#EB2E6B`, tan `#F5EFDF`**. This page keeps the **pink and the tan** (tan anchors the light theme) and the **mono voice (JetBrains Mono)**, but deliberately upgrades the type pairing to **Fraunces + Eudoxus Sans** for a more distinctive, editorial feel (see Typography). If the brand system is ever re-standardized, the swap point is the `font-family` declarations and the `:root` tokens, nothing structural.

---

## 3. Typography

### 3.1 Families

| Role | Family | Where |
|---|---|---|
| Display serif | **Fraunces** (variable: opsz, wght, SOFT, WONK) | The hero `<h1>` only. |
| Sans (everything) | **Eudoxus Sans** | All headings, body, UI, labels, buttons. |
| Mono voice | **JetBrains Mono** | The transmission marquee ticker; the "system voice." |

**Why Fraunces for the hero:** a high-contrast display serif with optical sizing. At `opsz 144` it gets dramatic, editorial, magazine-cover energy. The italic uses a different axis tuning (`wght 320, SOFT 100, WONK 1`) so emphasis words like *serious* feel hand-set, not just slanted.

**Why Eudoxus Sans for everything else:** geometric, warm, highly legible at small sizes. It does the plain-spoken heavy lifting so the serif can stay rare and special. One serif moment per page; the rest is calm sans.

**Why JetBrains Mono as accent:** it is the literal "system / mono voice" from the brand spec. Used only for the ticker, it reads as the studio's machine layer talking.

### 3.2 Type scale (dark theme)

| Style | Spec | Notes |
|---|---|---|
| Hero `h1` | Fraunces, `clamp(72px, 13vw, 200px)`, line-height `0.86`, letter-spacing `-0.045em` | Tight, oversized. Second line indented `clamp(40px, 9vw, 180px)` for an editorial stagger. |
| Section display `h2.display` | Eudoxus 700, `clamp(40px, 4.5vw, 60px)`, line-height `1.1`, letter-spacing `-0.02em` | `em` inside is set to pink, not italic. |
| Form / CTA headline | Eudoxus 700, `clamp(56px, 7vw, 96px)` to `clamp(48px, 7vw, 100px)` | The two big non-hero moments. |
| Perk title | Eudoxus 700, `28px` (38px for the featured tile) | |
| Value / FAQ / process title | Eudoxus 700, `clamp(20-24px, ~1.8-2.5vw, 28-36px)` | |
| Body | Eudoxus 400, `15-20px`, line-height `1.5-1.65` | |
| Section label | Eudoxus 600, `11px`, letter-spacing `0.14em`, uppercase | Quiet category label that opens each section. |
| Mono ticker | JetBrains Mono, `12px`, letter-spacing `0.3em`, uppercase | |

### 3.3 Type rules

- **Clamp everything.** Every headline is fluid (`clamp(min, vw, max)`) so the page never breaks between phone and 5K.
- **Negative tracking on display, positive on labels.** Big type tightens (`-0.02` to `-0.045em`); small uppercase labels open up (`0.1` to `0.3em`).
- **`em` means pink, not italic** (except the hero, where Fraunces italic is intentional). Emphasis is color, not slant, everywhere but the serif hero.
- **Numbered everything.** Perks (`01 - Time`), values, FAQ, compare rows, and process steps all carry an index numeral. A recurring motif that reads as precise and systematic.

---

## 4. Layout and spacing

- **Containers:** `.wrap` = `max-width 1320px`, `.wrap-mid` = `1080px`, both with `56px` side padding (`24px` on mobile). Mid-width is used for reading-dense sections so line length stays comfortable.
- **Section rhythm:** `section { padding: 140px 0 }`. Generous vertical air. Alternating `section.alt` bands (dark `#141125`) create chapter breaks without rules or boxes.
- **Grid, not centered mush.** Most sections use explicit CSS grid with asymmetric columns: hero bottom `1fr 460px`, values `80px 1fr 2fr`, process `120px 1fr auto`, form `1fr 1.2fr`. The asymmetry is what makes it feel art-directed instead of templated.
- **Hairlines over cards.** Lists are separated by `1px` rules, not card shadows. Cards appear only where grouping is the point (perks bento, compare table).
- **The geometry:** corner radii are either `999px` (pills / buttons) or `4px` (inputs, perk grid). Two radii, no in-between.

---

## 5. Components

### 5.1 Site header
Sticky, light (`#feffff`), mirrors the main marketing site nav so careers does not feel like an orphan microsite. Links: About, Our Process, Services, Clients, Events, Careers (active, pink), plus a pink-tinted Contact pill.

### 5.2 Buttons
- **`.btn-fill`** (primary): pink pill, white text, an arrow that slides right on hover, and a dark panel that sweeps in from the left (`translateX(-101%)` to `0`) on hover. Lifts `-2px` with a soft shadow.
- **`.btn-ghost`** (secondary): transparent, ink outline, fills from the bottom (`scaleY(0)` to `1`) with text inverting to paper.
- Both use `cubic-bezier(0.22,1,0.36,1)` for the lift and `cubic-bezier(0.65,0,0.35,1)` for the sweep.
- **CTA copy is fixed:** "Pitch yourself" (careers). Do not invent new CTA language.

### 5.3 Hero
Single Fraunces headline in three masked lines, a one-sentence sub, and the primary CTA. Three decorative shapes (`s1` ring, `s2` pink glow, `s3` rotated square) sit behind, each on a different parallax speed.

### 5.4 Compare table ("Who we hire")
Two columns: left = "Don't apply if you are" (dim, struck-through), right = "Do apply if you are" (solid, highlighted panel). Six numbered rows each. The strike-through is a visual jab that earns a smile without punching down.

### 5.5 Perks bento
3-column grid, hairline gaps, one featured 2-row tile (Unlimited PTO). Each tile: index label (`01 - Time`), title, one-line description, a tiny pink corner square.

### 5.6 Values list ("How we work")
Hairline rows, `80px 1fr 2fr` grid: index, name, body. Four values (Stewardship, Kindness, Adaptability, ImpaCT to Care). Hover shifts padding for a subtle lean-in.

### 5.7 Hiring process
Four numbered steps, big ghost numerals, right-aligned descriptions. On hover, an accent tick grows in from the left and the numeral warms to pink.

### 5.8 Pitch form
The conversion core. Stacked field groups on a dark surface, each with a focus underline that wipes in from the left. Repeatable "Links to your work" rows. Inline validation with pink error states. A warm, human confirmation message. **Security:** dual honeypot (`website` + `nickname`, off-screen), a `formRenderedAt` time-trap, and a Cloudflare Turnstile widget. All submissions POST to `/api/submissions` (`formId: careers-pitch`), the single chokepoint required by the Secure Form Standard.

### 5.9 FAQ accordion
Grouped, numbered, single-open behavior. Toggle is a `+` that rotates 135deg into an `x` and fills pink when open. Mirrored in `FAQPage` JSON-LD for rich results.

### 5.10 Typewriter CTA
"We [design|engineer|develop|build|create] Cool $#!+" with a blinking cursor and a pink highlight on the cycling word. The single biggest swing of attitude on the page, delivered once, at the end.

### 5.11 Footer
Dark plum, two contact values in pink, two nav columns, addresses, social row, copyright. Stays dark in both themes.

### 5.12 Transmission marquee
JetBrains Mono ticker, infinite horizontal scroll. The "system voice." Part of the system even when the element is not mounted.

---

## 6. Motion system

The throughline: **confident, weighted, expressive-out.** Things arrive decisively and settle. Nothing bounces. Heavy easing curves do the talking.

### 6.1 Easing vocabulary

| Curve | Character | Used for |
|---|---|---|
| `cubic-bezier(0.76, 0, 0.24, 1)` | Strong ease-in-out, dramatic | Line reveals, hero underline draw |
| `cubic-bezier(0.22, 1, 0.36, 1)` | Expo-out, quick then glide | Button lifts, arrow slides, magnet release |
| `cubic-bezier(0.16, 1, 0.3, 1)` | Hard ease-out, snappy settle | Padding / lean shifts, form focus underline, FAQ toggle |
| `cubic-bezier(0.65, 0, 0.35, 1)` | Symmetric in-out | Fill sweeps on buttons and submit |
| GSAP `expo.out` | Decelerate hard | Scroll reveals |
| `linear` | Constant | Parallax scrub, marquee |

### 6.2 Duration and delay reference

| Motion | Duration | Delay / cadence |
|---|---|---|
| Scroll reveal (`.reveal`) | 0.85s | triggers at `top 86%` |
| Hero line-up | 1.1s | staggered 0.25 / 0.38 / 0.51s |
| Hero underline draw | 1.4s | starts at 1.4s |
| Button lift / arrow | 0.5s | on hover |
| Button fill sweep | 0.6s | on hover |
| FAQ toggle rotate | 0.4s | on open |
| Form focus underline | 0.4s | on focus |
| Cursor ring follow | lerp 0.13/frame | continuous |
| Magnetic pull | within 110px radius, strength 0.4 | continuous |
| Marquee | 60s | infinite linear |
| Typewriter | type 225ms / delete 120ms / hold 1800ms | per character |

### 6.3 Hero line reveal
Each headline line sits in a `.reveal-mask` (`overflow: hidden`) and starts at `translateY(110%)`, then animates up to `0` with the dramatic 0.76 curve, staggered per line. The hero underline draws separately (`scaleX(0)` to `1`, left origin) after the lines land.

### 6.4 Scroll reveals
GSAP `ScrollTrigger` fades + lifts every `.reveal` element (`opacity 0, y 32` to `1, 0`) once, `expo.out`, as it enters at 86% viewport. `toggleActions: play none none none` means play once, never reverse.

### 6.5 Parallax
Background shapes carry `data-parallax="0.3-0.65"`; GSAP scrubs them vertically against scroll (`scrub: 1.2`, ease `none`). Different speeds equal depth.

### 6.6 Ambient loops
The marquee scrolls 60s/loop and the typewriter cycles verbs. Slow and peripheral by design.

### 6.7 Reduced motion and touch
On `(hover: none), (pointer: coarse)` the custom cursor is removed and the native cursor returns. The system should gate the expressive reveals behind `prefers-reduced-motion: reduce`.

---

## 7. Interaction design

### 7.1 Custom cursor (luminance-aware)
A 4px dot tracks the pointer 1:1; a 44px ring trails it with a 0.13 lerp. On every `mousemove` the code samples the background luminance under the cursor and flips the cursor between light and dark so it stays visible over any section. This is what makes the cursor theme-agnostic.

### 7.2 Magnetic buttons
Within a 110px radius the element is pulled toward the pointer (strength 0.4, released with the 0.22 expo-out curve). Applied only to conversion actions, so it stays meaningful.

### 7.3 Hover ring states
Over interactives the ring grows to 64px and fills pink with a "Click" micro-label. Over `data-cursor="light"` elements the ring fills white instead. Over inputs the cursor hides so it does not fight the caret.

### 7.4 The "rock-on" click
On `mousedown` the body swaps the cursor to a rock-on hand image for 600ms. A pure character moment.

### 7.5 FAQ single-open accordion
Native `<details>` elements; a `toggle` listener closes every other open one when you open a new one. The `+` to `x` rotation (135deg) plus pink fill gives clear open-state feedback.

### 7.6 Form interactions
Focus underline wipes in from the left. Inline validation on submit with pink `has-error` states; the first error scrolls into center view. Repeatable links with add / remove. Submit lifecycle: "Sending..." then "Sent"; the human confirmation card slides in; after 6s everything resets without a reload.

---

## 8. Accessibility and performance

**In place:**
- Semantic landmarks, `aria-current="page"` on the active nav item.
- `aria-hidden` on decorative cursor / grain / honeypot; `role="status"` on the form confirmation; `aria-live` on the typewriter.
- Touch / coarse-pointer devices drop the custom cursor and restore native.
- Lazy-loaded images, `preconnect` to font hosts, metadata-only video preload.
- Full `Organization`, `CollectionPage`, and `FAQPage` JSON-LD.

**Action items (carry into any new build on this system):**
1. Honor `prefers-reduced-motion: reduce`: disable the GSAP reveals / parallax, the line-reveal, the typewriter, the marquee, and the magnetic pull.
2. Focus-visible styling: add clear `:focus-visible` outlines on all links, buttons, inputs, and `summary`.
3. Color contrast in the light theme: verify `--ink-faint` (40% on tan) meets at least AA for any text that carries meaning; promote to `--ink-soft` where it does not.
4. Pointer-luminance cost: the cursor samples the DOM on every `mousemove`. Keep heavy work off that handler.
5. Reading-region em dashes: per repo policy, body copy avoids the U+2014 character; use commas, colons, or spaced hyphens.

---

## 9. The light theme

The light variant (`public/careers-light/index.html`) applies this exact system with an inverted palette grounded in the brand tan. Same structure, same copy, same motion, same JS: only color changes.

### 9.1 Light tokens

| Token | Light value | Note |
|---|---|---|
| `--paper` | `#F5EFDF` | Brand warm tan. The reason a light version feels on-brand and not generic-white. |
| `--paper-2` | `#FBF7EC` | Lighter cream for alternating bands. |
| `--paper-mute` | `#ECE3CF` | Image placeholder fill. |
| `--ink` | `rgba(26,18,34,0.96)` | Near-black plum, inverted into text. |
| `--ink-soft` | `rgba(26,18,34,0.64)` | Body. |
| `--ink-faint` | `rgba(26,18,34,0.40)` | Meta. |
| `--ink-ghost` | `rgba(26,18,34,0.16)` | Index numerals. |
| `--surface` | `#FFFFFF` | Cards. |
| `--dark-bg` | `#16111F` | The single dark anchor (footer) and button hover-fill. |
| `--rule` | `rgba(26,18,34,0.12)` | Hairlines. |
| `--accent` | `#EB2E6B` | Pink, unchanged. The constant across both themes. |

### 9.2 Section rhythm and the one dark anchor
Default sections: tan (`--paper`). Alternating `.alt` bands: cream (`--paper-2`). The footer stays dark plum on purpose: a single dark anchor at the very bottom frames the end of a light page and gives the pink contact links somewhere dramatic to live. The luminance-aware cursor flips to its light state automatically over this band. The compare table inverts its rhetoric correctly so the affirmative "Do apply" column stays the hero.

### 9.3 Texture and glow adjustments for light
- **Grain** switches from `mix-blend-mode: screen` to `multiply` (and a touch more opacity) so the noise reads as subtle paper grain on the tan.
- **Hero and form glows** switch from `screen` to `normal` at low opacity with heavy blur, becoming soft pink washes on the tan.

### 9.4 What does not change
Type families and scale, all spacing and grid, every motion curve and duration, the entire interaction layer, the accent pink, and all copy. The light theme is a reskin of one system.

### 9.5 Choosing between the two
- **Dark** is the default. The more distinctive, more "studio with an edge" expression, and it makes the pink and the serif sing.
- **Light** reads warmer, calmer, more approachable, and aligns most literally with the brand tan. Reach for it where the dark theme feels too aggressive.

Both are correct. They are the same voice at two volumes.

---

## 10. Quick-reference checklist for new sections

When adding anything to either theme, it should:

- [ ] Open with a quiet uppercase section label (no number, no tick).
- [ ] Use tokens for every color. No raw hex in components.
- [ ] Use Fraunces only if it is the hero; Eudoxus otherwise; mono only for "system voice."
- [ ] Clamp every headline size.
- [ ] Mark emphasis with pink `<em>` (not italic, outside the serif hero).
- [ ] Carry an index numeral if it is a list.
- [ ] Animate in with `.reveal` (once, no reverse) and reuse an existing easing curve.
- [ ] Add `[data-magnet]` only to a genuine conversion action.
- [ ] Pass the voice test: specific, plain-spoken, confident, no banned words.
- [ ] Honor reduced-motion and provide focus-visible states.
- [ ] Avoid the U+2014 em dash in copy.
