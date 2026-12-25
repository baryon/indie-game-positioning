# Positioning Theory, Empirical Case Tear-Downs & Channel Playbooks

Companion reference for [SKILL.md](../SKILL.md).

---

## 1. Foundational Sources Distilled

### A. Al Ries & Jack Trout — *The Positioning Era Cometh* (*Advertising Age*, 1972)
- Even in 1972, consumers lived in an **over-communicated society**: too many products, too much advertising, and tiny mental bandwidth. On modern Steam Next Fest, App Store, Google Play, TikTok, X, and Reddit feeds, that overload is 1,000× worse.
- **Positioning is not what you do to a product; it is what happens in the mind of the prospect** relative to everything else already occupying that space.
- **The 7-Up "Un-Cola" Move**: Coca-Cola and Pepsi owned "cola." Instead of inventing an abstract beverage philosophy, 7-Up leveraged the giant mental real estate cola already held (`"The Un-Cola"`): *"You already know what cola is, and what you want an alternative to. Here is that clear, crisp alternative."*
- **The Discipline of Sacrifice**: Maintaining a sharp position is hardest *after* you start building, because creators are endlessly tempted to add more features and become "many things to many people." Every extra claim dilutes the one claim that could have stuck.

### B. Jun Shen (`@junchgaming`) — *What If Figuring Out How to Sell Your Game Helps You Make a Better One?* (`2026-12-25`)
- **The Curse of Developer Context**: After months or years inside your own systems, being asked to describe your game in one sentence feels painful *because you understand it too well*. The stranger scrolling on Saturday afternoon has **3 seconds**, not 3 years.
- **Positioning Shapes Your Next 10 Hours of Dev Time**:
  - The exact same game prototype can often be described accurately in 2–3 different ways (e.g., an autobattler pitched around *"discovering game-breaking item synergies"* vs. *"anticipating and outsmarting lethal enemy encounters"*).
  - Whichever sentence you commit to immediately changes what you should spend your next **10 hours** building and playtesting.
- **Don't Bury the Best Mechanic Under 20 Minutes of Game**:
  - Many indie games lose players at minute 8 while hiding a genuinely brilliant mechanic at minute 20.
  - Asking *"How will I sell this?"* early forces you to ask *"How fast does a first-time player actually touch the thing I'm selling?"*

---

## 2. Empirical Launch Tear-Downs (Before & After)

### Case A — Why a Single-Wedge Tactile Puzzle Triggered Organic Questions in 10 Minutes

- **Single Wedge Chosen**: *"Fold the pages of an open hand-drawn notebook across the crease so broken stairs and roads on separate pages snap into one continuous path."*
- **"Un-Cola" Cognitive Anchor**: Tactile spatial storybook puzzle (*Paper Trail* / *Gorogoa* / *Monument Valley* mental shelf) + **clear switch/co-own wedge**: `$4.99` one-time purchase, zero ads, zero IAP, 100% offline, physical desk paper mechanics (washi-taped hints, two-sided foldable sticky notes, dual-character page relays, reactive creatures).
- **Silent 3-Second Visual Proof**: Cursor-free 4:3 tablet touch capture (`1600×1200`), Frame 0.0 bright open illustrated book on a wooden desk, showing a real page pull connecting a broken path within the first few seconds.
- **Time-to-Appeal Alignment**: On Page 1 of Chapter 1, the player hits a dead-end road, sees a wordless washi-taped fold sketch on the paper, and drags the first unlocked fold handle within **20 seconds** of starting.
- **Observed Signal**: Within 10 minutes of posting, strangers asked specific mechanical edge-case questions (*how first-fold touch onboarding works without text popups*, and *whether sticky notes fold with the page or stay on top*) — proving the 3-second clip transferred the exact mental model of the game.

### Case B — Why Multi-Feature Pitches Stall, and How Single-Wedge Slicing Fixes Multi-System Games

- **The Feature-Buffet Trap (What Fails)**:
  - Attempting to pitch *everything* in one general overview: virtual creature raising + gene-driven body morphs + ocean expeditions + arcade pinball dungeon + timing-based fishing + daily sliding puzzle + player-only economy (`0%` official gear shop) + AI agent co-play API.
  - Result: A tired stranger scrolling X, YouTube Shorts, or Reddit cannot categorize the game in 3 seconds, and visitors landing on a generic homepage face a gap between high-concept promises and first-minute screen actions.
- **The Single-Wedge Architecture (How to Promote Multi-System Games Properly)**:
  Instead of one muddled "everything" pitch, give **each distinct audience its own 1-wedge door and direct deep-link**:

  | Target Audience | Cognitive Anchor ("Un-Cola") | Single Entry Wedge (1 Memory Only) | Direct Time-to-Appeal Entry Path |
  |---|---|---|---|
  | **Daily Puzzle / Wordle Players** | Classic ice-sliding puzzle + daily Wordle cadence | *"One global 7×7 sliding chart every day at 00:00 UTC — zero signup, 1 click in browser."* | Direct deep-link to standalone daily puzzle mode (3 seconds to first move, zero login) |
  | **Idle RPG / Melvor Veterans** | *Melvor Idle* / PBBG second-screen idle progression | *"A calm browser idle world with 0% official gear shop — every item in the economy is found or crafted by players."* | Comparison page → 1-click guest save |
  | **Cozy Virtual Pet Fans** | Tamagotchi / desktop companion | *"Every gene organ you equip physically reshapes your creature's body — tap Try-On Preview to morph and swap back in 1 click."* | 3s before/after morph GIF → 1-tap try-on preview |
  | **AI Agent / Tool Builders** | Official MCP Registry / Claude & Cursor connectors | *"A zero-install remote MCP server that lets your AI agent co-play a live persistent game alongside you."* | Developer repo & MCP registry listing |

  **Key Rule for Multi-System Games**: Keep all deep systems inside the product for long-term retention, **never** inside the same 3-second cold acquisition pitch.

---

## 3. Channel-by-Channel Single-Wedge Rules

1. **Official Website Hero (`< 3s` Above the Fold)**:
   - H1 + Subtitle must state `[Familiar Genre Anchor] + [1 Core Mechanic Twist] + [Frictionless Access Model (e.g., Free Browser No-Login / $4.99 No-Ads Offline)]`.
   - Hero media must visually demonstrate that exact twist (never an abstract mascot wallpaper).
2. **App Store / Google Play / Steam / itch.io Storefront**:
   - First 80 characters (Short Description / Subtitle) carry 80% of conversion weight: state the tactile verb + category + business model cleanliness (`No Ads, Offline` or `No Pay-to-Win`).
   - Screenshot #1 and Preview Video seconds `0–4` must show the core verb in action without desktop cursor clutter.
3. **Press Release / Journalist Email Pitch**:
   - Editors scan 100+ pitches/day in 5 seconds. Subject line = `[Game Name] - [4-Word Familiar Genre + Twist] ([Platform Event], [Price/Model])`.
   - Include 1 direct lightweight `.mp4` / GIF gameplay link (`< 5 MB`) so an editor sees the hook in 1 click without sitting through a 90-second lore trailer.
4. **SEO / GEO Comparison Pillars (`/play/best-...` or `/play/games-like-...`)**:
   - Explicitly embrace Law 2: target real comparison queries players already type, compare reference titles fairly and factually, and highlight the exact structural wedge where your game serves an unmet preference.
5. **Social & Community Posts (X, Threads, Reddit, Shorts, TikTok, Bilibili)**:
   - One post = **one** mechanic or **one** design story. Save secondary mechanics for separate posts or let commenters discover and ask about them in replies.
