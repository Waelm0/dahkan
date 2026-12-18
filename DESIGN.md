---
name: مملكة ضحكان
description: Arabic (Levantine) fill-in-the-blank party card game for teams on a call. Midnight navy court, gold crown, cream cards. RTL only.
colors:
  court-night: "#0a1122"
  court-night-raised: "#0f1a31"
  panel-navy: "#14213d"
  panel-navy-high: "#192a4b"
  hairline: "#253758"
  hairline-strong: "#34497a"
  crown-gold: "#e9b949"
  crown-gold-light: "#ffd77a"
  gold-ink: "#2a1a00"
  card-cream: "#fbf5e6"
  card-ink: "#17140f"
  black-card: "#0b0d13"
  text: "#eef2fb"
  muted: "#a3b3d1"
  ok-green: "#4cc38a"
  bad-rose: "#ff6b7d"
  spotlight-blue: "#7fb7ff"
typography:
  display:
    fontFamily: "Reem Kufi, Tajawal, sans-serif"
    fontSize: "clamp(44px, 9vw, 72px)"
    fontWeight: 700
    lineHeight: 1.1
  headline:
    fontFamily: "Reem Kufi, Tajawal, sans-serif"
    fontSize: "clamp(26px, 5vw, 38px)"
    fontWeight: 700
    lineHeight: 1.3
  card:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "24px"
    fontWeight: 800
    lineHeight: 1.9
  title:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "19px"
    fontWeight: 800
    lineHeight: 1.4
  body:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  secondary:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "14.5px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "13px"
    fontWeight: 800
    lineHeight: 1.6
  numeric:
    fontFamily: "Tajawal, system-ui, Tahoma, sans-serif"
    fontSize: "20px"
    fontWeight: 800
    fontFeature: "tnum"
rounded:
  sm: "8px"
  md: "12px"
  lg: "18px"
  card: "16px"
  black-card: "22px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.crown-gold}"
    textColor: "{colors.gold-ink}"
    rounded: "{rounded.md}"
    padding: "8px 16px"
    height: "42px"
  button-secondary:
    backgroundColor: "#ffffff0c"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "8px 16px"
    height: "42px"
  button-danger:
    backgroundColor: "#ff6b7d14"
    textColor: "#ffd0d6"
    rounded: "{rounded.md}"
    padding: "8px 16px"
  button-small:
    rounded: "10px"
    padding: "4px 11px"
    height: "34px"
  panel:
    backgroundColor: "{colors.panel-navy}"
    rounded: "{rounded.lg}"
    padding: "16px"
  white-card:
    backgroundColor: "{colors.card-cream}"
    textColor: "{colors.card-ink}"
    rounded: "{rounded.card}"
    padding: "14px 14px 26px"
  black-card:
    backgroundColor: "{colors.black-card}"
    textColor: "#ffffff"
    typography: "{typography.card}"
    rounded: "{rounded.black-card}"
    padding: "28px 26px 40px"
  chip:
    backgroundColor: "#ffffff08"
    textColor: "{colors.muted}"
    rounded: "{rounded.pill}"
    padding: "6px 12px"
  tag-judge:
    backgroundColor: "#e9b9491f"
    textColor: "{colors.crown-gold-light}"
    rounded: "{rounded.pill}"
  tag-jester:
    backgroundColor: "{colors.card-cream}"
    textColor: "#2a1f12"
    rounded: "{rounded.pill}"
  input:
    backgroundColor: "#050b19aa"
    textColor: "#ffffff"
    rounded: "{rounded.md}"
    padding: "10px 12px"
    height: "44px"
  statebar:
    backgroundColor: "{colors.court-night-raised}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
---

# Design System: مملكة ضحكان

## Overview

**Creative North Star: "The Court After Hours"**

The game is a royal court at night: deep midnight navy rooms, one gold crown, and cards that look like physical cards. A coworker reads them aloud on a Teams call while everyone else watches their own screen. The interface works like the court's usher. It always says whose turn it is and what to do now, then gets out of the way so the jokes on the cards can land.

The surface is an **Operate** surface: players finish a short task each round (pick, read, vote). Clarity and speed come first, and the theatre is limited to a few earned moments: the crown appearing, the winning card arriving, and the end-of-game title. Everything is right to left and in Levantine Arabic. Copy is gender-neutral: say "اعتراض من X", not "X اعترض".

Rejected directions: neon or glow effects, radial "halo" backgrounds, side accent stripes on rounded boxes, generic SaaS dashboards, and English-first layouts flipped to RTL as an afterthought.

**Key Characteristics:**
- Midnight navy with tonal layers, plus a single gold accent used for "your move" and for the crown.
- Two card materials: a cream white card (the answer) and a near-black card with a gold rim (the prompt).
- A sticky state bar that always states the round, the King, and your next action.
- Emoji work as the game's icon set, one fixed emoji per concept (see Components).
- Tap targets of at least 44px on touch devices; keyboard shortcuts for players on laptops.

## Colors

A night palette: navy does the structure, gold means "the crown / your turn", cream means "a card in your hand".

### Primary
- **Crown Gold** (#e9b949) and **Crown Gold Light** (#ffd77a): primary buttons (a light-to-base vertical gradient), headings inside panels, blanks on black cards, the selected-card ring, the "your turn" state bar, and the King's role tag. Text on gold is always **Gold Ink** (#2a1a00).

### Neutral
- **Court Night** (#0a1122): the page background. A flat vertical fade from #0f1a33 over the top 420px; never radial.
- **Panel Navy** (#14213d) → **Panel Navy High** (#192a4b): panel surfaces, drawn as a top-to-bottom gradient from high to base.
- **Hairline** (#253758) / **Hairline Strong** (#34497a): panel borders and dividers, and borders on secondary buttons and inputs.
- **Text** (#eef2fb) and **Muted** (#a3b3d1): body text and secondary text. Muted passes AA on every navy surface.
- **Card Cream** (#fbf5e6) with **Card Ink** (#17140f): white cards, and the Jester's role tag.
- **Black Card** (#0b0d13 core): the prompt card.

### Semantic
- **OK Green** (#4cc38a): submitted, winner points (+N chip), fresh cards.
- **Bad Rose** (#ff6b7d): leave/kick/end-game buttons, field errors, the betrayal action.
- **Spotlight Blue** (#7fb7ff): the King's "reading this one now" outline, and neutral info tags (host).

### Named Rules
**The One Gold Rule.** Gold means "act here" or "crown". If two gold buttons compete on one screen, one of them is wrong. In practice: the lobby's gold button is "انسخ رابط الدعوة" until 4 players have joined, then "بلّش اللعبة · N جولة"; the judge's per-answer "اختار الإجابة N" and the voters' "صوّت للإجابة N" are secondary (only the cast vote turns gold); a selected chaos card's confirm button takes the gold from "سلّم الإجابة" until it is played or cancelled. Scores and totals use the text colour, not gold.
**The Tint, Not Glow Rule.** States are shown with a solid outline or a translucent tint (e.g. `#e9b9491f`), never with a coloured blur shadow.

## Typography

**Display font:** Reem Kufi. Its geometric Kufi shapes carry the "kingdom" voice and are used only for the logo, the hero title, the end-game title and the round winner's name.
**Body font:** Tajawal (400/700/800), a clean Arabic grotesque that stays legible at 13px on a laptop during a call.

### Hierarchy
- **Display** (Reem Kufi 700, clamp(44px, 9vw, 72px), 1.1): the hero title "مملكة ضحكان" only.
- **Headline** (Reem Kufi 700, clamp(26px, 5vw, 38px), 1.3): end-of-game title, and the winner name (26–34px).
- **Card** (Tajawal 800, 24px, 1.9): the black prompt card. 18px for answer cards in the list, with the prompt text dimmed to #c3cde0 so the gold blank stands out.
- **White card** (Tajawal 800, 15.5px, 1.55).
- **Title** (Tajawal 800, 19px, 1.4, gold light): panel headings.
- **Body** (Tajawal 400, 16px, 1.6).
- **Secondary** (Tajawal 400, 14.5px): `.muted` help text.
- **Label** (Tajawal 800, 13px): tags, `.sub` meta lines, chips (14px).
- **Numeric** (800, tabular numbers): scores, the countdown clock and +N chips all use `font-variant-numeric: tabular-nums`, so digits don't jitter while they update. The room code uses a monospace stack, LTR, letter-spaced 8–12px.

Use Western digits (1, 2, 3) throughout. They match the room codes and timers.

## Layout

- **Container:** `.wrap` max 1180px, centred, 16px side padding.
- **Game layout:** a single column below 960px. From 960px up: `minmax(0,1fr) 320px` with the court/score sidebar (`aside`) on the left side of the RTL flow. Below 960px the compact score strip carries the scores, and the court panel folds into a closed `<details class="board-dock">` so scores are not shown twice.
- **Solo screens:** the lobby and the end screen use `.layout.solo` (one centred 780px column). They have no sidebar: in the lobby the log only repeated the player list, and on the end screen the log sits at the bottom of the column.
- **Hand grid:** auto-fill columns; 5 columns from 1180px; 2 columns at ≤640px.
- **Breakpoints:** 420px (chaos grid), 640px (phone: header collapses into a ⋯ menu, round chip hidden), 960px (two-column layout), 1180px (five-card hand). `pointer: coarse` raises every button to 44px.
- **Spacing scale:** 4 / 8 / 12 / 16 / 24px. Every section in a column is 16px from the next (state bar, notes, "who submitted" row, hints, answer list, panels); no negative margins. Grids inside a panel use 12px (chaos cards, awards) or 16px (answer list, history). Inline groups use 8px gaps. The last child of `main`/`aside` has no bottom margin, so the column gap stays 16px.
- **Sticky state bar:** `position: sticky; top: 0` at the top of the main column, so the turn message and the clock stay visible while a player scrolls their hand.

## Elevation & Depth

Depth comes from tonal layering (night → panel → panel high) plus a small set of soft, low-contrast shadows. Nothing glows.

**Shadow Vocabulary:**
- `0 12px 32px #02061466` (`--shadow`): panels and menus.
- `0 18px 40px #00000070` + inset rims `0 0 0 7px #ffffff05, 0 0 0 8px #e9b94914`: the black card.
- `0 3px 0 #a8791f, 0 8px 20px #e9b94926`: the gold button's "pressable" lip (it drops to `0 1px 0` on press).
- `0 4px 0 #d3c6aa` lip on white cards; when selected, a solid 4px ring `#e9b94966` and a 4px lift.
- `0 8px 18px #02061480`: the sticky state bar, separating it from content that scrolls underneath.
- `0 24px 60px #000000b0`: modal and crown overlay.

**The Lift Means Selected Rule.** A selected white card rests 6px up. On fine pointers, hovering a white card in your hand lifts it 3px and tilts it toward the pointer. Hover lifts are 1px for buttons and nothing for panels.

## Motion

**Cards behave like cards.** Motion only shows something that changed: a card is dealt, flipped, picked up, thrown onto the table, revealed, or a crown changes hands. Sections don't fade in and nothing loops on its own. The one exception is the landing deck, which follows the pointer.

**How it's built.** CSS 3D transforms and the browser's Web Animations API. No libraries and no build step. Only `transform` and `opacity` animate. Each animation is registered with `play(selector, keyframes, duration, {delay, ease, back})`. Because the screen repaints on every update, `mResume()` re-attaches every running animation to the fresh elements at its elapsed time. Animations are scoped to room|phase|round and dropped when the phase changes. `fx3d()` compares the new state with the last one it saw (`mo`) and only animates the difference.

**Card back** (`.cback`). The black card's back is a gold lattice on #0b0d13 with a framed "ضحكان" wordmark in Reem Kufi. The white card's back is the same lattice in navy on cream. The back is mirrored (`scaleX(-1)`) so it reads correctly at 180°, and it is swapped out at the edge-on midpoint (keyframe offset .5) on the same easing as the flip.

**Easing.** Settle: `cubic-bezier(.16,1,.3,1)`. Flip: `cubic-bezier(.33,.66,.2,1)`. Perspective is 1000–1200px for cards and 300–400px for small flaps.

| Moment | Motion | Time |
|---|---|---|
| Landing | The black card flips from its back, then the two white cards fan out from behind it. On fine pointers the deck tilts toward the cursor (±12°). | 900ms |
| Room code | Letters flap down one by one | 90ms apart |
| Player joins | Lobby row swings down from its top edge | 600ms |
| New black card | Flips over from its back | 780ms |
| Deal | New hand cards fly from the black card and flip face up | 760ms, 75ms apart |
| Select / deselect | Lifts with a 16° tip and settles 6px up / drops back | 440 / 300ms |
| Hover (fine pointers) | 3px lift plus a tilt toward the pointer (up to 8°) | 220ms |
| Submit | A copy of the card arcs onto its blank and shrinks away | 640ms |
| Reveal | Answers flip one by one; their buttons fade in after | 700ms, 200ms apart |
| Win | The winning card rises and tips forward; the +N chip and the score in the strip flap over | 880ms |
| New Jester | Overlay swings in and 🎭 spins like a coin (3 turns), then swings out | 2.65s |
| Chaos, duel, betrayal, alliance | A herald card drops from the top with its icon spinning, then leaves. It waits for the crown overlay. Other events stay toasts. | 2.9s |
| Rules dialog | Opens with a 14° swing | 420ms |
| End | Title swings in, the ranking flips in from last place to first, the first-place medal spins, the awards turn in | about 2.5s |

**Reduced motion.** With `prefers-reduced-motion`, nothing animates. Overlays appear and disappear in place and the herald falls back to a toast.

## Shapes

- Radii: 8 (small), 12 (buttons, inputs, banners, state bar), 16 (white cards, answer cards), 18 (panels), 22 (black card), 999 (chips, tags, clock, number badges).
- Borders are 1px hairlines. Selection and state use 2px (selected chaos card, winning card rim) or an outline with a 5px offset (picked answer = gold, read-now answer = 3px blue).
- Numbers sit in circles: answer number badges (34px gold), selection-order badges (28px), and rank medals at the end.
- No side stripes on rounded boxes, ever.

## Components

**Buttons.** One pair plus two variants:
- **Primary** `.btn.gold`: gold gradient, Gold Ink text, pressable lip.
- **Secondary** `.btn`: white 5% tint, hairline-strong border.
- **Danger** `.btn.red` (rose tint) and **Ghost** `.btn.ghost` (no fill, muted).
- Sizes: 42px default, 34px `.sm`, 48px `.wide`; 44px minimum on touch.
- States: hover raises 1px and lightens the tint; active presses down 1px and scales to .98; disabled is at 40% opacity; focus shows a visible 3px gold ring.
- Two-step destructive actions relabel to "أكيد؟ …" for 4 seconds.
- **Toggle on** `.btn.on`: a state, not an action (e.g. "✏️ خلصت تعديل"): gold tint `#e9b9491f`, gold border and gold-light text. Never the solid gold primary.
- **Equal choices get no primary:** alliance offer ("وافق على التحالف" / "ارفض"), the censorship targets ("بدّل البطاقة N"), the judge's answer picks and the voters' buttons are all secondary.

**State bar** `.statebar`: the round line (muted, 13.5px) above the action message (800, 17px) and the clock. Variants: `.turn` (gold border, gold tint, gold text: it's your move), `.done` (green: submitted, with "تراجع"), `.you` (King-informational). When the King is on stage, the whole main column gets `main.on-stage`.

**Cards.**
- **Black card** `.bcard`: the prompt (a linear 160° fade from #1b1f2b to #0b0d13, never radial), with blanks drawn as gold underlined slots; empty blanks are #ffffff8c.
- **White card** `.wcard`: a cream answer in your hand, with a faint "ضحكان" watermark. States are `.sel` (gold ring + lift + order badge), `.used` (muted cream #cfc6b2, no lip, labelled "بإجابتك", full-contrast text) and `.fresh` (green ring and label; replaced by a single note when the whole hand is new).
- **Answer card** `.ans`: a mini black card (no watermark) with a gold number badge; the number is not repeated as text (screen readers get `aria-label="الإجابة N"`). Outline states: picked = gold, spotlight = blue plus the "👉 عم تنقرا هلق" tag. In the result view the winner moves first, at full size, with a +N chip and the Reem Kufi name; the other answers drop to 62% opacity with author chips.

**Forms inside a panel** (واسطة, game settings) use the `.settings` grid with a visible `<label>` per field and a primary button that names the result ("بدّل البطاقة"), not "تأكيد".

**Score editing** (host, after "✏️ تعديل النقاط"): the court panel gets `.editing`, and each player's −/score/+/"🎭 اللقب" controls move to their own line under the name, so names and role tags never wrap.

**Announcements:** a new مهرّج البلاط is announced once, by the 🎭 overlay; the same news is not also sent as a toast.

**Panels** `.panel`: a navy gradient surface with an 18px radius and a gold 19px title. **Disclosure panels** (chaos dock, end-game log, rules sections) use `<details>`. The summary is at least 44px tall with a ▾/▴ (or +/−) marker, and nothing collapsible is open by default except the first rules section.

**Chips and tags.** `.chip` for header facts: room code and host. The round number lives only in the state bar. `.subchip` for "who submitted" (⏳ → ✅). Role tags: `.tag.judge` for "👑 الملك" (gold tint) and `.tag.jester` for "🎭 مهرّج البلاط" (solid cream pill). The default `.tag` is blue info.

**Inputs.** A dark translucent field with a hairline-strong border, 44px tall and 12px radius; on focus the border turns gold with a 3px gold ring. Errors set `aria-invalid`, a rose border and a `.field-err` line directly under the field.

**Header.** Logo mark (👑 tile) + Reem Kufi wordmark, chips, and actions (rules, leave; leave sits 14px apart). At ≤640px the actions move into a ⋯ `<details class="more">` menu.

**Rules dialog.** `role="dialog"`, rendered into `#modal-root`. It opens with focus on ✕, traps Tab, closes on Esc, and returns focus to its trigger. It starts with a 4-step numbered "how to play" grid, followed by collapsible sections.

**Icon vocabulary (emoji, fixed meanings).** Buttons, headings, banners and log lines use only these; anything else is written in words. The واسطة panel uses 🌀 (it is a chaos card), never 🤝 (alliance). Documented extras: ⏳/✅ in the "who submitted" chips, 👉 on the read-now tag, ✏️ on "تعديل النقاط", ✕ to close a dialog. The end-game title uses 🏆, never a large 👑 (👑 is the King role): 👑 the King (the round's judge) · 🎭 مهرّج البلاط (the title holder) · 🌀 chaos cards · ⚔️ duel · 🗡️ betrayal · 🤝 alliance · 🎲 bet · 🏆 round/game win · ⏰ timer · 🔔 your turn (also the tab favicon) · 📜 rules/log · 🚪 leave. 🃏 is reserved for deck content.

## Do's and Don'ts

### Do:
- **Do** keep every screen RTL and Levantine Arabic, with gender-neutral phrasing ("الجولة لـ X", "اعتراض من X").
- **Do** put the current action in the sticky state bar. A new phase changes the bar's message and nothing else should be needed to find your move.
- **Do** use `font-variant-numeric: tabular-nums` for anything that counts (scores, clock, points).
- **Do** use the 4/8/12/16/24 spacing steps and the existing radii (8/12/16/18/22/999).
- **Do** show state with outlines (`outline-offset: 5px`) and translucent tints such as `#e9b9491f`.
- **Do** keep touch targets ≥44px on coarse pointers and announce phase changes through `#sr-live`.
- **Do** honour `prefers-reduced-motion`: no animation at all (see Motion).
- **Do** give every new animation a state diff in `fx3d()` so it plays once per change, never on every repaint.

### Don't:
- **Don't** add glow shadows (`0 0 Npx <colour>`), radial halo backgrounds or text-shadows.
- **Don't** add a second accent colour or put gold on non-actionable decoration beyond headings and the crown.
- **Don't** use side-bar accent borders on rounded panels, or nest panels more than two deep.
- **Don't** swap the emoji meanings: 👑 is always the King, 🎭 is always the Jester.
- **Don't** show host-only editing controls (−/+/🎭 اللقب) unless the host has turned on "✏️ تعديل النقاط".
- **Don't** show the same fact twice on one screen (round number, a winner's points, the Jester title, the host reminder).
- **Don't** put a label only in a `title` tooltip: touch screens have no hover.
- **Do** write button labels that say what happens next ("ابدأ الجولة 3", "ثبّت الإجابة 2", "شوف النتيجة النهائية").
- **Don't** animate layout properties (top, left, width, height) or add idle loops; motion is transform and opacity only.
- **Don't** introduce paid services, external UI frameworks or build steps: the game is one `index.html` on GitHub Pages.
