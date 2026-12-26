# Positioning Theory, Playtest & Demo Benchmarks, Case Tear-Downs & Channel Playbooks

Companion reference for [SKILL.md](../SKILL.md).

---

## 1. Foundational Sources Distilled

### A. Al Ries & Jack Trout — *The Positioning Era Cometh* (*Advertising Age*, 1972)
- Even in 1972, consumers lived in an **over-communicated society**: too many products, too much advertising, and tiny mental bandwidth. On modern Steam, App Store, Google Play, TikTok, X, and Reddit feeds, that overload is 1,000× worse.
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

### C. Kirill Oreshkin (`@KirillOresxma1`, CEO of Polden.gg) — *How to Market Your Indie Game on Steam* (`2026-12-23`)
Empirical rules across 19 shipped indie games (~$10M revenue) and 100+ marketing campaigns:
1. **Positioning Cannot Rescue an Overcomplicated Premise**:
   - Great pitches fit neatly on an existing mental shelf: *Contraband Police* = *"Papers, Please in 3D"*; *Totally Secure Airport* = *"Co-op Papers, Please in an airport"*; *Roadside Research* = *"Co-op gas station sim where aliens study humans."*
   - If the underlying idea awkwardly mixes too many unrelated genres together, no marketer can write good positioning for it.
2. **Similar Games ≠ Competitors**:
   - Players who love your closest 2–3 reference games are your exact buyers. Mine their store reviews for free user research (what they praise vs. complain about), mirror their store tags, pitch the creators who covered them, and partner with them for **Release Bundles**.
3. **Store Page & Capsule Mechanics**:
   - Opening a store page is a technical setup step, not a marketing beat by itself.
   - *Capsule*: Must reflect positioning, convey mood, remind players of loved genre peers (*"oh, another cozy game"*), and stand out via one instant character/emotion/object.
   - *Short Description*: `Positioning + 1 interesting detail`.
   - *Long Description*: `[Header] + [GIF] + [2 lines of text]` per core strength.
   - *Screenshots*: Make every screenshot **as visually distinct as possible** — each with a **different color palette and a different mechanic** so the game feels big rather than repetitive.
   - *1-Link Press Kit*: Host trailer, vertical-ready clips, screenshots, and press sheet in one clean Google Drive / cloud link.
4. **80%+ Discovery Comes From Vertical Video News Creators**:
   - TikTok, Reels, and Shorts drive 80%+ of modern game discovery.
   - *Free outreach*: Search TikTok/Reels/Shorts for recently announced similar hits → collect **100+ gaming news creators** in a spreadsheet → send your 1-link kit **2 weeks before each beat**.
   - *Own channels*: Plan for **30–50 videos**, not 1–2. (If the visual hook itself lacks viral clarity, even 100 won't save it.)
   - *Trailer channels & Reddit*: 100k views on IGN rarely moves wishlists alone; Reddit matters less overall except for strategy/tactical/puzzle games (paid wishlist benchmarks: `$0.50–$1` when positioning clicks, `$3–$4` when weak; `7k–10k` wishlists in 1 day triggers Steam Discovery Queue).
5. **Closed Playtest Benchmarks (95% of First Builds Fail)**:
   - Prepare a 40–60 min build; run waves of ~2,000 testers (~50% play, ~1/3 answer survey ≈ 300 responses). **Auto-open the feedback survey in the browser on game exit** (otherwise response rates drop by 10–30×) and log funnel drop-offs.
   - *Median Playtime*: `< 30 min` = **disaster**; `~40 min` = passable Wave 1; `> 50 min` (`70–80 min`) = strong (algorithms reward high median playtime).
   - *Overall Rating*: Target **90% at 4/5 or 5/5**, with **more 5s than 4s**.
   - *95% Rule*: First playtests almost always fail because the game is **too hard and confusing**; wave 3–4 is usually where players start praising it. **Never send an unvalidated build to influencers — they won't like it and won't return.**
6. **The Treacherous Demo & Quiet-Week Timing**:
   - *Long-loop games (simulators, incremental, strategy, roguelikes)*: **Always release a demo** — players convert once the progression loop hooks them.
   - *Short 1–2 evening games*: **Demos can backfire severely.** (*The Final Sentence* reached Top 2 at Next Fest with 200k+ wishlists, yet underperformed at launch because its 20-minute median demo satisfied players' curiosity about the core gimmick for free.) Either gate short-game demos at a sharp cliffhanger or skip a demo once demand is high.
   - *Next Fest realism*: Usually adds only `+10–20%` to existing wishlists unless already viral online; launching a demo in a **quieter week** often earns more influencer coverage and *Trending Free* visibility.
7. **Release Multipliers**:
   - Ship a **Deluxe Edition** (Supporter Pack + Soundtrack at `+40–50%` over base price → typically adds **`+10%` revenue**), arrange **cross-game Bundles** with similar titles, run a final Discord bug/balance playtest, and follow up post-launch with a **Major Update + Daily Deal**.

---

## 2. Empirical Launch Tear-Downs (Before & After)

### Case A — Single-Wedge Tactile Puzzle: Fast Top-of-Funnel Clarity + Demo Guardrail

- **Single Wedge Chosen**: *"Fold the pages of an open hand-drawn notebook across the crease so broken stairs and roads on separate pages snap into one continuous path."*
- **"Un-Cola" Shelf Slot**: Tactile spatial storybook puzzle (*Paper Trail* / *Gorogoa* / *Monument Valley* shelf) + **switch wedge**: `$4.99` one-time purchase, zero ads, zero IAP, 100% offline, physical desk paper mechanics (washi-taped hints, two-sided foldable sticky notes, dual-character page relays, reactive creatures).
- **Silent 3-Second Visual Proof**: Cursor-free 4:3 tablet touch capture (`1600×1200`), Frame 0.0 bright open illustrated book on a wooden desk, showing a real page pull connecting a broken path within the first few seconds.
- **Time-to-Appeal Alignment**: On Page 1 of Chapter 1, the player hits a dead-end road, sees a wordless washi-taped fold sketch on the paper, and drags the first unlocked fold handle within **20 seconds**.
- **Observed Signal**: Within 10 minutes of posting, strangers asked specific mechanical edge-case questions (*how first-fold touch onboarding works without text popups*, and *whether sticky notes fold with the page or stay on top*).
- **PC/Steam Demo Rule Applied (Law 6)**: Because a 4-chapter puzzle adventure is a focused 1–2 evening experience, any PC demo must cut off right as multi-layer sticky-note + dual-character relays begin (creating hunger rather than giving away all four paper twists) and ensure store screenshots contrast warm paper, bright yellow/green sticky notes, postal routes, and crimson berry/crow scenes.

### Case B — Multi-System Persistent Browser Game: Fixing the Feature Buffet & First-30-Minute Funnel

- **The Feature-Buffet Trap (What Fails)**:
  - Pitching *everything* in one overview: virtual creature raising + gene-driven body morphs + ocean expeditions + arcade pinball dungeon + timing-based fishing + daily sliding puzzle + player-only economy (`0%` official gear shop) + AI agent co-play API.
  - Result: Strangers cannot place it on a mental shelf in 3 seconds, and cold visitors clicking a generic homepage face first-session complexity before feeling core progression pull.
- **The Combined Product + Marketing Fix**:
  1. **Product Gate (Laws 4–6)**: Because incremental/progression games **rely on playable trial pull**, measure first-session drop-off (`0–60s`, `5m`, `30m` median playtime), simplify Wave-1 confusion, add an exit/milestone micro-survey, and expose standalone zero-login slices for instant-hook mini-modes.
  2. **Single-Wedge Routing Matrix**: Give each distinct audience its own 1-wedge door and direct deep-link:

  | Target Audience | Shelf Anchor ("Un-Cola") | Single Entry Wedge (1 Memory Only) | Direct Time-to-Appeal Entry Path |
  |---|---|---|---|
  | **Daily Puzzle / Wordle Players** | Classic ice-sliding puzzle + daily Wordle cadence | *"One global 7×7 sliding chart every day at 00:00 UTC — zero signup, 1 click in browser."* | Direct deep-link to standalone daily puzzle mode (3 seconds to first move, zero login) |
  | **Idle RPG / Melvor Veterans** | *Melvor Idle* / PBBG second-screen idle progression | *"A calm browser idle world with 0% official gear shop — every item in the economy is found or crafted by players."* | Comparison page → 1-click guest save |
  | **Cozy Virtual Pet Fans** | Tamagotchi / desktop companion | *"Every gene organ you equip physically reshapes your creature's body — tap Try-On Preview to morph and swap back in 1 click."* | 3s before/after morph GIF → 1-tap try-on preview |
  | **AI Agent / Tool Builders** | Official MCP Registry / Claude & Cursor connectors | *"A zero-install remote MCP server that lets your AI agent co-play a live persistent game alongside you."* | Developer repo & MCP registry listing |

---

## 3. Channel-by-Channel Execution Playbook

1. **Official Website Hero (`< 3s` Above the Fold)**:
   - H1 + Subtitle = `[Familiar Genre Anchor] + [1 Core Mechanic Twist] + [Clean Access/Business Model]`.
   - Hero media = 3–5s silent cursor-free loop demonstrating that exact twist (never a static mascot wallpaper).
2. **Steam / App Store / Google Play / itch.io Storefront**:
   - Short Description = `Positioning + 1 distinctive splinter`.
   - Long Description = `[Header] + [GIF] + [2 lines]` blocks.
   - Screenshots = **distinct color palette + distinct mechanic** in every slot.
   - Add **Deluxe / Soundtrack Edition** (`+40–50%` price) and **cross-game Bundles** on PC storefronts.
3. **Creator & Press Outreach (2-Week Lead Time)**:
   - Build a `100+` vertical news creator list (TikTok / Reels / Shorts) + genre YouTubers/streamers from your 3 closest reference games.
   - Send **only** after playtest retention passes (`> 50m` median for PC long-loop / validated low early drop-off), attaching 1 cloud folder link + lightweight `< 5 MB` direct gameplay clip.
4. **SEO / GEO Comparison Pillars (`/play/best-...` or `/play/games-like-...`)**:
   - Target real comparison queries players already type, compare reference titles fairly, and wire the CTA straight to the `< 60s` playable slice matching that query.
5. **Own Short-Video & Social Cadence**:
   - Commit to **30–50 single-wedge clips** across a campaign (one mechanic, edge case, or visual contrast per clip), paced humanly across days/weeks.

---

## 4. 2026 Indie Game Distribution Matrix (98 Platforms Across 10 Categories)

Synthesized from Ryan Molina (`@ThatRyanMolina`, *Where to sell your indie game in 2026*, `2026-12-25`, `S = top picks · A = strong options · B = secondary markets · C = niche bets`), paired with build-compatibility guardrails:

### A. Master Tier Table by Category

| Category | `S` Tier (Primary) | `A` Tier (High-Leverage) | `B` Tier (Secondary / Community) | `C` Tier (Niche / Experimental) |
|---|---|---|---|---|
| **1. PC Desktop** | Steam (`partner.steamgames.com`) | Epic Games Store, itch.io, Microsoft Store, GOG | Mac App Store, Humble Store, Game Jolt, WeGame (CN), STOVE (KR), DLsite (JP) | IndieGala |
| **2. Browser & HTML5** | Poki (`developers.poki.com`), CrazyGames (`developer.crazygames.com`) | Yandex Games, GameDistribution, Coolmath Games (`coolmathgames.com/submit-a-game`), GamePix, itch.io HTML5 (`itch.io/games/html5`) | Newgrounds, Kongregate, Armor Games, Addicting Games, GX.games, Lagged, Construct Arcade, MarketJS | Miniclip |
| **3. Mobile & Tablets** | Google Play, Apple App Store | Samsung Galaxy Store, Huawei AppGallery | Amazon Fire Tablets, Epic Games Store Mobile, TapTap (`developer.taptap.io`), Xiaomi GetApps, ONE store (KR) | Indus Appstore, Aptoide |
| **4. Subscriptions & Cloud** | Xbox Game Pass (`ID@Xbox`), Apple Arcade | PlayStation Plus, Netflix Games, Google Play Pass | Amazon Luna, GeForce NOW (Steam opt-in), Blacknut | — |
| **5. Social & Embedded** | Roblox, Fortnite UEFN | Minecraft Marketplace, Discord Activities (`discord.com/developers`), WeChat Mini Games | Facebook Instant Games, Telegram Mini Apps, VRChat | Snapchat Lens Studio, Meta Horizon Worlds, Spawn.co |
| **6. Consoles** | Switch 2, Switch, PlayStation 5 | Xbox Series X/S | PlayStation 4, Xbox One, Playdate, Nex Playground | Evercade |
| **7. Smart TVs** | — | Amazon Fire TV, Android TV, Google TV, Apple TV | Samsung Smart TV, LG webOS, Roku | Vizio |
| **8. VR & Mixed Reality** | Meta Quest | SteamVR, PlayStation VR2 | PICO, SideQuest, VIVEPORT | Apple Vision Pro |
| **9. Direct Sales & Hosting** | — | Xsolla, Gumroad, Shopify, Cloudflare Pages | Lemon Squeezy, Payhip, Ko-fi, Patreon | — |
| **10. Fantasy & Alt Hardware** | — | — | PICO-8 | WOWCube (has puzzle dev grants), GameTank, Analogue Pocket, TIC-80, Arduboy, Thumby, Gamebuino |

### B. Operational Routing Rules (Avoiding Exclusivity & Monetization Traps)

1. **Persistent Live-Service / Player-Economy Games**:
   - **DO NOT** submit the full account/economy build to ad-SDK portals (`Poki`, `CrazyGames`, `GameDistribution`) — they prohibit external logins/checkouts and require ad-SDK exclusivity or revenue splits.
   - **DO** extract pure client-side, zero-login 5-minute puzzle or arcade modes into relative-path (`base: './'`) static HTML5 `.zip` bundles:
     - Upload playable `.zip` embeds directly to **`itch.io/games/html5`**, **`Newgrounds`**, and **`GX.games`** for top-of-funnel organic discovery with subtle end-screen brand attribution.
     - Pitch non-violent spatial/logic puzzles to **`Coolmath Games`** for non-exclusive licensing deals.
     - Adapt daily global-seed puzzles with shareable move/time cards into **`Discord Activities`** or **`Telegram Mini Apps`**.
2. **Paid One-Time-Purchase Tactile / Narrative / Puzzle Games (`$3–$15`, Zero Ads, Zero IAP)**:
   - **Zero-Code Mobile Upside**: Once live on Google Play as a paid, ad-free, IAP-free title, apply for **`Google Play Pass`**, publish a community store page on **`TapTap`**, and distribute the existing Android package to **`Amazon Fire Tablets`**, **`Samsung Galaxy Store`**, and **`Epic Games Store Mobile`**.
   - **Desktop Expansion**: Export Windows + macOS builds to **`Steam`**, **`itch.io`**, and **`Mac App Store`** (applying Law 6's tight cliffhanger rule on any public demo so a 20-minute free build never exhausts a 2-hour puzzle game's core novelty).
