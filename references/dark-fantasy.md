# Direction: Dark Fantasy

AAA RPG interface: black + muted gold + glow, luxury through restraint. Reference DNA: Uldor, Diablo/Lost Ark-style mobile ARPGs, souls-like menus.

Two sub-variants sharing one token set — pick per game:

- **A. Cinematic Minimal** — near-invisible UI over an atmospheric scene. Thin serif caps, wide letter-spacing, translucent blurred panels, hairline gold dividers, keyboard hints. For menus-heavy games, souls-likes, story games.
- **B. Ornate Loot** — decorative frames, glowing equipment slots, rarity glow, engraved corner brackets. For loot-driven RPGs, inventories, card battlers, idle RPGs.

**Mood:** heavy, quiet, expensive, ancient. Nothing bounces. Nothing is saturated. Light is earned.

## Tokens

```css
:root {
  --bg-void:#0A0B0E;
  --bg-panel:rgba(12,14,18,.72);        /* + backdrop-filter:blur(10px) */
  --bg-slot:#15171C;
  --line:rgba(201,164,100,.35);         /* hairline gold borders/dividers */

  --gold:#C9A464;                        /* primary accent — muted gold */
  --gold-bright:#F0D48A;                 /* hover / active */
  --text:#E8E2D4;                        /* warm ivory — NEVER pure #FFF */
  --text-muted:#8A8578;

  --ember:#FF8A3C;                       /* fire glow accents (variant B) */
  --frost:#6BD6FF;                       /* arcane blue — use sparingly */
  --blood:#B32A2A;                       /* damage / boss / decline */
  --hp:#C13B3B; --mana:#3B7BC1; --xp:#C9A464;
  --buff:#7CC96B;                        /* positive stat deltas */

  /* Rarity is expressed as GLOW, not colored chips */
  --rar-rare:#3D8BFF; --rar-epic:#A44CF0; --rar-leg:#FFA51E;

  --radius:4px;                          /* max 6px anywhere */
  --font-display:'Libre Baskerville', 'Noto Serif', serif;  /* headers, buttons, item names */
  --font-body:'Newsreader', 'Noto Serif', serif;            /* body, stats, tooltips */
}
```

## Typography

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400..700;1,400..700&family=Newsreader:ital,opsz,wght@0,6..72,200..800;1,6..72,200..800&family=Noto+Serif:ital,wght@0,100..900;1,100..900&display=swap" rel="stylesheet">
```

- **Libre Baskerville** (`--font-display`): headers, buttons, item names — UPPERCASE, `letter-spacing:.12em–.2em`, weight 400 (700 reserved for the single primary CTA). It is a book serif, softer than an engraved capitals face — the wide tracking + caps is what makes it read "ancient", so never skip the tracking. Hierarchy comes from size and tracking, **not** boldness.
- **Newsreader** (`--font-body`): body text, stats, tooltips, flavor text — weight 400–500; use its italic for flavor/lore lines (it's beautiful). Stat numbers: `font-variant-numeric:tabular-nums`.
- **Noto Serif**: fallback for both roles.
- Text is warm ivory; muted labels `--text-muted`. Pure white only for rare peak emphasis.

## The atmosphere layer (mandatory, build first)

Web games have no concept art — recreate the mood in CSS. This cheap block delivers 80% of the direction:

```css
body{ background:var(--bg-void); overflow:hidden; }
.scene{ position:fixed; inset:0; z-index:-1;
  background:
    radial-gradient(ellipse 80% 60% at 50% 110%, #1A1410 0%, transparent 60%),
    radial-gradient(ellipse 60% 50% at 20% -10%, #10141E 0%, transparent 60%),
    var(--bg-void); }
.scene::before{ /* vignette */ content:''; position:absolute; inset:0;
  background:radial-gradient(ellipse at center, transparent 40%, rgba(0,0,0,.7)); }
.scene::after{ /* film grain */ content:''; position:absolute; inset:0; opacity:.045;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence baseFrequency='.85' numOctaves='2'/%3E%3C/filter%3E%3Crect width='120' height='120' filter='url(%23n)'/%3E%3C/svg%3E"); }
```

Plus 15–25 drifting embers — small divs, `background:var(--ember)`, `border-radius:50%`, `filter:blur(1px)`, `box-shadow:0 0 8px var(--ember)`, CSS animation rising with horizontal drift over 8–14s, randomized delays/positions via JS. For frost-themed games recolor to `--frost` and drift downward (snow).

## Signature components

### 1. Section header with diamond divider

```css
.hdr{ text-align:center; color:var(--text);
  font:600 22px var(--font-display); letter-spacing:.18em; text-transform:uppercase; }
.hdr::after{ content:''; display:block; margin:10px auto 0; height:1px; width:min(320px,80%);
  background:linear-gradient(90deg,transparent,var(--gold),transparent); }
/* centered ◆ : a nested 7px square, rotate(45deg), background:var(--gold), sitting on the line */
```

### 2. Buttons

Ghost (default, variant A):

```css
.btn{ background:transparent; color:var(--text); cursor:pointer;
  font:600 14px var(--font-display); letter-spacing:.15em; text-transform:uppercase;
  padding:12px 32px; border:1px solid var(--line); border-radius:var(--radius);
  transition:all .35s ease; }
.btn:hover{ border-color:var(--gold); color:var(--gold-bright);
  background:rgba(201,164,100,.1); letter-spacing:.19em; }  /* tracking ignites */
```

Primary CTA (the PLAY ribbon): full-width or wide band, `background:linear-gradient(90deg,transparent,rgba(201,164,100,.25),transparent)` behind large display-font text in `--gold-bright`, `text-shadow:0 0 24px rgba(240,212,138,.45)`, slow 3.5s bloom pulse. Destructive: same ghost but `--blood` border/text.

### 3. Panel

`background:var(--bg-panel); backdrop-filter:blur(10px); border:1px solid var(--line); border-radius:var(--radius)`. Variant B adds engraved corner brackets:

```css
.panel{ position:relative; }
.panel i.c{ position:absolute; width:14px; height:14px;
  border:1px solid var(--gold); }
.panel i.c1{ top:-1px; left:-1px; border-right:0; border-bottom:0; }
/* c2..c4 — remaining corners, mirror borders accordingly */
```

### 4. Equipment slot & inventory grid

```css
.slot{ position:relative; width:72px; height:72px; background:var(--bg-slot);
  border:1px solid var(--line); border-radius:var(--radius);
  display:grid; place-items:center; cursor:pointer; transition:all .3s; }
.slot:hover{ border-color:var(--gold); box-shadow:0 0 10px rgba(201,164,100,.25); }
.slot.empty>svg{ opacity:.15; }                    /* ghost silhouette of the slot type */
.slot.epic{ box-shadow:inset 0 0 18px rgba(164,76,240,.28), 0 0 12px rgba(164,76,240,.35); }
.slot.leg { box-shadow:inset 0 0 18px rgba(255,165,30,.30), 0 0 14px rgba(255,165,30,.40); }
.slot .qty{ position:absolute; right:3px; bottom:2px; font:700 11px var(--font-body);
  color:var(--text); text-shadow:0 1px 2px #000; }
```

Item art sits on a radial glow (`background:radial-gradient(circle,rgba(255,138,60,.25),transparent 70%)` behind the icon).

### 5. Item tooltip

Dark panel; item name in its rarity color (display font, letter-spaced); hairline divider; stats in a two-column grid — label left `--text-muted`, value right `--text`; bonuses in `--buff` with `+` prefix; flavor text italic muted at the bottom.

### 6. Stat panel

Two-column rows, `border-bottom:1px solid rgba(255,255,255,.05)` between rows, tabular numbers. Section title uses the diamond header at small size.

### 7. Quest tracker

Left ember-colored icon, quest text `--text`, progress `5/20` right-aligned in gold, thin 3px progress line underneath (`--gold` on `rgba(255,255,255,.08)`). Completed: checkmark, text struck at 50% opacity.

### 8. HP / resource bars

Thin (8–12px), squared (2px radius), dark trough `rgba(0,0,0,.5)` with 1px `--line` border. Fill is a subtle vertical gradient of the resource color with a faint 1px lighter top edge; a soft glow dot at the fill's leading edge. Boss bar: full-width top, name centered above in the display font, `--blood` fill, segmented by 1px dark ticks.

### 9. Keyboard hint

`[ESC] BACK` — instant "PC AAA" feel:

```css
kbd{ font:600 11px var(--font-body); color:var(--text-muted);
  border:1px solid rgba(255,255,255,.25); border-radius:3px;
  padding:2px 6px; letter-spacing:.05em; }
```

### 10. Mode-select card

Portrait card (~2:3), art/gradient placeholder, bottom gradient scrim to black, title in the display font over the scrim. Hover: 1px `--gold` border fades in + slight `scale(1.02)` + glow. Locked: `filter:grayscale(.9) brightness(.5)`, centered lock icon, "Available Soon" in muted caps.

### 11. Currency top-bar

Right-aligned row: icon (gold coin / gem SVG with subtle glow) + tabular number in `--text`, groups separated by `·` interpuncts or 16px gaps. No pills, no backgrounds — restraint.

## Icons

Inline SVG, thin strokes (1.5px), `stroke:var(--gold)` or `--text-muted`, geometric/runic shapes (diamonds, crossed swords, shields). Important icons may carry `filter:drop-shadow(0 0 6px rgba(201,164,100,.5))`. Never emoji — it is lethal to this direction.

## Motion language — "slow glow"

The opposite of candy bounce: **nothing overshoots, everything breathes**.

- Appear: fade + `translateY(8px)→0`, `ease-out`, 400–600ms; children stagger 60–80ms.
- Modals: `scale(.97)→1` + fade, 350ms ease-out.
- Hovers: glow ignition — transition `box-shadow`, `border-color`, `text-shadow` over 300–400ms.
- Primary CTA: slow bloom pulse, 3–4s cycle.
- Embers/snow drift constantly (the scene is alive even when idle).
- Damage numbers: rise + fade, `--blood` or white; crits larger in `--ember`.
- Screen shake allowed on heavy hits but short and small (3–4px, 120ms).
- Rarity reveal (loot): item fades in, then glow blooms outward 600ms.

**Never**: bounce easing, fast pops, hover `scale` beyond 1.02, spinning elements.

## SFX pairing (optional)

Low, soft: muffled thud for buttons, metallic shing for loot, deep boom for boss. Reverb-heavy, quiet.

## Anti-patterns for this direction

Pure white text; saturated bright colors (outside dosed ember/frost/blood); border-radius >6px; heavy rounded fonts; bounce animation; colorful gradient buttons; flat material shadows; emoji; **flat gray background without the atmosphere layer** — the direction dies without it.
