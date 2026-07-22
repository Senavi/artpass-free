# Direction: Juicy Cartoon

Glossy mobile-casual game UI. Every element looks like candy: rounded shapes, vertical gradients (lighter on top), a dark bottom edge acting as 3D extrusion, chunky rounded typography with dark outline. Reference DNA: Thetan Arena, Brawl Stars, Layer Lab "Fantasy Hero" GUI kits.

**Mood:** playful, energetic, tactile, satisfying. Nothing is flat, nothing is thin, nothing is gray.

## Tokens

```css
:root {
  /* Backgrounds — pick ONE variant per game */
  --bg-vivid: #8A5CF5;            /* bright variant: saturated purple stage */
  --bg-dark: #322D4E;             /* dark variant: muted navy-purple */
  --panel: #262041;               /* containers, tab bars, list wrappers */
  --panel-light: #FFFFFF;         /* white cards: leaderboard rows, tooltips */
  --track: #1E1A35;               /* progress-bar troughs, empty slots */
  --text-on-dark: #FFFFFF;
  --text-on-light: #2A2540;
  --text-muted: #9A93B8;

  /* Buttons — always vertical gradients light→saturated */
  --btn-gold:  linear-gradient(180deg,#FFD84D 0%,#F5A623 100%);
  --btn-green: linear-gradient(180deg,#7BE05A 0%,#3CB82E 100%);
  --btn-red:   linear-gradient(180deg,#FF7A6B 0%,#E5372B 100%);
  --btn-blue:  linear-gradient(180deg,#5FA8FF 0%,#2D6BE0 100%);
  --btn-navy:  linear-gradient(180deg,#3A3562 0%,#262048 100%);  /* secondary */
  --btn-gray:  linear-gradient(180deg,#9A96A8 0%,#6E6A7C 100%);  /* disabled/owned */
  /* Matching bottom-edge colors (the 3D lip) */
  --edge-gold:#B36F0E; --edge-green:#2A8420; --edge-red:#A31E15;
  --edge-blue:#1E4AA8; --edge-navy:#171331; --edge-gray:#4E4B58;

  /* Progress fills */
  --fill-cyan:    linear-gradient(180deg,#7FE9FF 0%,#28C4F0 100%);
  --fill-gold:    linear-gradient(180deg,#FFE96B 0%,#FFB824 100%);
  --fill-magenta: linear-gradient(180deg,#FF8AE0 0%,#E03CB8 100%);
  --fill-hp:      linear-gradient(180deg,#8AE06B 0%,#3CB82E 100%);

  /* Rarity */
  --rar-common:#8E8A9E; --rar-uncommon:#4CBF3F; --rar-rare:#3D8BFF;
  --rar-epic:#A44CF0; --rar-legendary:#FFA51E; --rar-mythic:#FF3D8A;

  --radius-btn:14px; --radius-panel:18px; --radius-pill:999px;
  --font-display:'Boogaloo', 'Nunito', sans-serif;   /* headers, buttons, big numbers */
  --font-game:'Nunito', sans-serif;                  /* body, labels, lists */
}
```

## Typography

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Boogaloo&family=Nunito:ital,wght@0,200..1000;1,200..1000&display=swap" rel="stylesheet">
```

- **Boogaloo** (`--font-display`) for headers, buttons, big numbers, banners — it has one weight (400) but reads chunky by design; do NOT fake-bold it. Add `letter-spacing:.02em` at large sizes.
- **Nunito** (`--font-game`) for everything else — body, labels, list rows, tooltips — weight 700–900. Never below 600.
- Body/UI text: white on dark, `#2A2540` on white cards.
- **Outlined text** (buttons, big numbers, headers) — dark outline via stacked shadows, NOT `-webkit-text-stroke` (renders dirty on heavy weights):

```css
.txt-outline{
  color:#fff;
  text-shadow:
    -2px -2px 0 var(--o,#171331), 2px -2px 0 var(--o,#171331),
    -2px  2px 0 var(--o,#171331), 2px  2px 0 var(--o,#171331),
     0    4px 0 var(--o,#171331);           /* extra drop below = depth */
}
/* set --o per context to the button's edge color */
```

- Numbers are always bold, usually paired with an icon on the left.

## Signature components

### 1. The 3D button (the heart of this style)

```css
.btn{
  font:400 20px var(--font-display); color:#fff; text-transform:uppercase;
  letter-spacing:.03em;
  padding:12px 28px; border:none; cursor:pointer;
  border-radius:var(--radius-btn);
  background:var(--btn-gold);
  border-bottom:4px solid var(--edge-gold);
  box-shadow: inset 0 2px 0 rgba(255,255,255,.35),  /* top gloss */
              0 4px 10px rgba(0,0,0,.25);
  transition:transform .08s, border-bottom-width .08s;
}
.btn:hover{ transform:scale(1.04); }
.btn:active{ transform:translateY(3px); border-bottom-width:1px; }
.btn.is-disabled{ background:var(--btn-gray); border-bottom-color:var(--edge-gray);
  filter:saturate(.6); pointer-events:none; }
```

Color variants swap `background` + `border-bottom-color` pairs. Gold = primary CTA, green = purchase/confirm, red = destructive, blue = social/info, navy = secondary.

### 2. Glossy progress bar

```css
.bar{ position:relative; height:22px; background:var(--track);
  border-radius:var(--radius-pill);
  box-shadow:inset 0 2px 4px rgba(0,0,0,.5); overflow:hidden; }
.bar>i{ position:absolute; inset:2px auto 2px 2px; width:var(--p,50%);
  background:var(--fill-cyan); border-radius:var(--radius-pill);
  transition:width .4s cubic-bezier(.34,1.56,.64,1); }
.bar>i::after{ content:''; position:absolute; left:6%; right:6%; top:3px;
  height:34%; border-radius:var(--radius-pill);
  background:rgba(255,255,255,.35); }   /* the candy gloss stripe */
.bar>b{ position:absolute; inset:0; display:grid; place-items:center;
  font:800 13px var(--font-game); color:#fff;
  text-shadow:0 2px 0 rgba(0,0,0,.45); }
```

Usage: `<div class="bar" style="--p:40%"><i></i><b>200/5000</b></div>`. Trophy/XP variants put an icon absolutely positioned overlapping the left edge.

### 3. Currency pill

Dark pill, icon breaking out of the left edge, optional green "+" circle on the right:

```css
.pill{ position:relative; display:inline-flex; align-items:center;
  gap:8px; padding:6px 14px 6px 34px; background:var(--track);
  border-radius:var(--radius-pill);
  font:800 16px var(--font-game); color:#fff; }
.pill>svg,.pill>img{ position:absolute; left:-6px; width:34px; height:34px;
  filter:drop-shadow(0 2px 2px rgba(0,0,0,.4)); }
.pill>.plus{ margin-left:4px; width:20px; height:20px; border-radius:50%;
  background:var(--btn-green); display:grid; place-items:center;
  color:#fff; font-weight:800; box-shadow:0 2px 0 var(--edge-green); }
```

### 4. Tab bar

Dark rounded container (`--panel`), tabs are transparent; the active tab is a filled rounded pill (blue gradient or gold) that visually pops. Optional tiny "New"/"Free" badge — small red/green pill sticking out of the tab's top-right corner (`position:absolute; top:-8px; right:-6px; rotate:6deg`).

### 5. Leaderboard row

White rounded row (`--panel-light`), left rank block with a diagonal cut:

```css
.row{ display:flex; align-items:center; gap:12px; background:#fff;
  border-radius:12px; overflow:hidden; color:var(--text-on-light);
  font:800 15px var(--font-game); }
.row>.rank{ width:56px; align-self:stretch; display:grid; place-items:center;
  color:#fff; font-size:20px; font-style:italic;
  clip-path:polygon(0 0,100% 0,78% 100%,0 100%); }
.rank.r1{ background:repeating-linear-gradient(45deg,#3D8BFF 0 8px,#2D6BE0 8px 16px); }
.rank.r2{ background:#5FA8FF; } .rank.r3{ background:#8A5CF5; }
.row.me{ background:var(--fill-gold); }  /* the player's own row is gold */
```

Top-3 get striped/бright rank blocks; the player's own row is highlighted gold.

### 6. Rarity tag & hex badge

Rarity tag = small pill, solid rarity color, white 800 uppercase 11px text. Item hexagons: `clip-path:polygon(25% 3%,75% 3%,100% 50%,75% 97%,25% 97%,0 50%)`, 3px white inner border (nested element), drop shadow of the rarity color.

### 7. Speech-bubble tooltip

White rounded panel, dark text, diamond tail (`::after` — 12px square, `rotate(45deg)`, positioned at the bottom edge). Key values inside colored (orange numbers, blue keywords).

### 8. Wave / Boss banner

Full-width translucent dark ribbon `rgba(20,16,40,.75)`, centered emblem + text, thin horizontal light rays on both sides (gradient lines). Boss variant: red palette + slow pulse `scale(1→1.03)`.

### 9. Toggle

Pill track 52×30px (`--track` off, `--btn-green` on), white knob with `0 2px 3px rgba(0,0,0,.35)` shadow, knob slides with the bounce easing.

## Icons

Inline SVG, thick strokes (`stroke-width:2.5`, `stroke-linecap/linejoin:round`), white fill with dark outline, or flat white on dark surfaces. Give reward/currency icons a subtle drop shadow. Never emoji.

## Motion language — "candy bounce"

The single most important rule: **everything overshoots**.

```css
:root{ --bounce:cubic-bezier(.34,1.56,.64,1); }
```

- Elements appear: `scale(.6)→1` + fade, 300–350ms, `--bounce`.
- Modal/panel: same, slight stagger for children (40ms steps).
- Buttons: hover `scale(1.04)`; press = the translateY/edge trick above.
- Numbers change: count-up + quick `scale(1→1.25→1)` pop on the number.
- Rewards: pop in with bounce + 6–10 star/spark particles flying outward (small absolutely-positioned SVGs, random angles, fade+scale out over 600ms).
- Progress fills animate width with `--bounce`.
- Idle attention: primary CTA may slowly pulse `scale(1→1.03)` every 2.5s.
- Screen shake on impact (if game has hits): container `translate` jitter 4–6px, 150ms.

**Never**: plain linear fades, ease-in-out only, elements appearing without motion.

## SFX pairing (optional but recommended)

Short synthesized pops: button = 60ms square-wave blip pitched up; reward = quick ascending arpeggio; error = low buzz. Web Audio inline or tone.js CDN.

## Anti-patterns for this direction

Flat buttons without the bottom edge; font weight <600; pure black text; sharp corners; emoji; solid-color fills where gradients belong; gray page background; thin 1px-style icon strokes; linear animations. Any of these instantly breaks the candy illusion.
