# LifeOS — Design System & UX (v0.1)

> Status: **proposed, 2026-12-22**. The visual mock-ups live on a design canvas:
> https://claude.ai/artifact/UwMBt6EFcoS3vYwnXpaz4N (private to the owner until shared).
> Tokens: [../design-tokens/tokens.json](../design-tokens/tokens.json). Web and mobile are both generated from this file.

## 1. Principles

| Principle | In practice |
|---|---|
| Calm over busy | One focus per screen, generous white space, no red badges competing for attention |
| Honest numbers | Progress and money are computed by code. Missing data shows "Not enough information", never 0 |
| No life score | Goal progress and self-reported feeling are shown side by side and never combined |
| The user decides | AI suggestions are cards: Approve / Edit / Not now. Nothing is saved without a tap; Undo is always offered |
| Private by default | Every AI answer lists the pillars it used. Sensitive pillars start locked; the journal is always private |
| Rest counts | No guilt copy, no streak penalties; pause and reschedule are one tap away |

## 2. Colour

**Brand:** indigo `#4338CA` (hover `#3730A3`, tint `#EEF2FF`). Neutrals use the slate scale.

**Pillars.** Each pillar has *fill* (charts, icons), *ink* (when the colour is text), *tint* (backgrounds) and *dark fill*.

| Pillar | Fill | Ink | Tint | Dark fill | Icon |
|---|---|---|---|---|---|
| Health | `#059669` | `#047857` | `#ECFDF5` | `#10B981` | heart |
| Career | `#0284C7` | `#0369A1` | `#F0F9FF` | `#0EA5E9` | briefcase |
| Financial | `#D97706` | `#B45309` | `#FFFBEB` | `#D97706` | wallet |
| Social | `#DB2777` | `#BE185D` | `#FDF2F8` | `#EC4899` | people |
| Personal | `#7C3AED` | `#6D28D9` | `#F5F3FF` | `#8B5CF6` | compass |

- Validation (2026-12-22, dataviz palette checker): light and dark palettes both pass the lightness band, chroma, adjacent colour-blind separation (worst ΔE ≈ 14) and the 3:1 contrast check against their surface.
- The spec suggested rose for Social. It was changed to **pink**, because rose and amber were too close for colour-blind users and in dark mode. Career uses **sky blue** so it stays distinct from the indigo brand.
- Fills are **not** used for body text. Use *ink*, which meets 4.5:1 on white.
- Colour is never the only signal: a pillar always has its icon and name too.
- Status colours (done / attention / error / unknown) are separate from pillar colours and always come with an icon and text. "Attention" is calm orange; red is only for real errors and destructive actions.

## 3. Typography

Inter for Latin script, with Noto Sans Devanagari and Noto Sans Tamil as fallbacks for Indian languages. Numbers use tabular figures.
The scale (px size / line height): Display 36/44 · H1 28/36 · H2 22/28 · H3 18/24 · Body 16/24 · Small 14/20 ·
Label 12/16 caps · Metric 32/36. Web uses rem so browser text-size settings apply. Flutter maps the scale onto the Material 3 text roles.

## 4. Layout, shape, motion

- 4 px base unit, 8 px rhythm: 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64.
- Corner radius: 8 for inputs, 12 for buttons, 16 for cards, 24 for sheets, fully round for chips.
- Depth comes from 1 px borders, plus at most one soft shadow on raised cards.
- Motion: 150 ms for small changes, 250 ms for panels, ease-out. Everything turns off when the user has reduced motion enabled.
- Breakpoints: 640 / 768 / 1024 / 1280. Below 768 the sidebar becomes the mobile bottom bar (Home · Pillars · Sage · Planner · Profile).
- Minimum touch target is 44 px.

## 5. Companion identity

The companion is an abstract orb (concentric circles) in brand indigo. Its states: **Idle** (soft), **Listening** (gentle pulse),
**Thinking** (slow breathing, dashed ring), **Responding** (solid), **Needs approval** (amber ring, "your turn").
Each state also has a text label for screen readers. The orb is not modelled on any film character or existing AI product.
The default name in the mock-ups is "Sage", and users can rename the companion during onboarding (step 7).

## 6. Screens designed (v0.1)

| Screen | Platform | Shows |
|---|---|---|
| Foundations | — | Principles, colour, type, spacing, orb states, core components, standards, dark theme |
| Home dashboard | Web | Greeting, energy check-in, five-pillar radar (goal progress) with self-rating shown separately, daily briefing with the data it used, today's plan (working checkboxes), coming up, wins, pillar cards, quick actions |
| Pillar page (Health) | Web | Template for all pillars: header with AI access level, tabs, metric tiles, 14-day chart, cross-pillar observation (what was seen, what's unknown, suggestion, effort), goals, habits (no streak penalties), upcoming, activity |
| AI Companion | Web | Conversation, structured proposal card (approve / edit / reject / undo), permission request when a pillar isn't shared, "What Sage can see" panel, memories marked as fact or guess |
| Planner | Web | Week grid coloured by pillar, Sage's balance suggestion as a dashed block until approved, unscheduled items, hours by pillar compared with priorities |
| Privacy Center | Web | Per-pillar None / Summary / Detailed with a live preview of exactly what the AI would see, AI toggles, access history, data rights (DPDP grievance officer, nominee) |
| Onboarding, step 4 | Web | Priority sliders that always add up to 100%, optional focus period, skippable |
| Home, Companion, Check-in | Mobile | Bottom nav with a raised companion button, progress rings, compact proposal card, 30-second check-in |

## 7. Standards

- **WCAG 2.2 AA**: 4.5:1 for text, 3:1 for UI parts, visible focus (2 px indigo ring with offset), full keyboard use, labelled controls, text alternatives for charts. Still needs testing with real assistive technology.
- **Platforms**: Material 3 (Flutter), Apple HIG patterns on iOS, PWA install on web.
- **Indian formats**: ₹ with lakh/crore grouping (₹1,24,500), "22 Dec 2026" dates, IST, 12-hour clock.
- **Data display**: no dual axes, no invented precision, no comparison with other users, demo data always labelled.
- **Copy tone**: short and kind. Never "You missed…"; instead "Want to move this to tomorrow?". The AI says when it's unsure.

## 8. Still to design

Goals list and goal detail · Habits & routines · Insights (trends, heatmap) · Journal · Weekly review ·
Remaining onboarding steps (1–3, 5–9) · Settings and notifications · Empty, error and loading states ·
Dark theme for each screen · Login / signup / MFA screens · Landing page.
