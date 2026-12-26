# indie-game-positioning

An agent skill that enforces **upstream single-wedge positioning**, **3-second silent visual proof**, **first-minute Time-to-Appeal alignment**, **playtest retention gates**, and **genre-matched demo & creator launch strategy** across video game development and marketing (Steam, App Store, Google Play, itch.io, web games, landing pages, press kits, and social/creator campaigns).

Synthesizes four battle-tested frameworks into one operational gate for AI coding and marketing agents:
- **Al Ries & Jack Trout**, *The Positioning Era Cometh* (1972) — mental shelf slots, the 7-Up *"Un-Cola"* cognitive anchor, and sacrificing feature clutter.
- **Jun Shen (`@junchgaming`)**, [*What If Figuring Out How to Sell Your Game Helps You Make a Better One?*](https://x.com/junchgaming/status/2136263949914161228) (`2026-12-25`) — 3 years of dev context vs. 3 seconds of player attention, Time-to-Appeal (*"don't bury the best part under 20 minutes of game"*), and positioning as a 10-hour dev priority filter.
- **Kirill Oreshkin (`@KirillOresxma1`, CEO of Polden.gg)**, [*How to Market Your Indie Game on Steam*](https://x.com/KirillOresxma1/status/2135688289533210785) (`2026-12-23`, 19 shipped indie games / ~$10M revenue) — playtest median-playtime benchmarks, the treacherous demo asymmetry, store screenshot palette/mechanic diversity, 100+ vertical creator outreach, and release revenue multipliers.
- **Ryan Molina (`@ThatRyanMolina`)**, [*Where to sell your indie game in 2026*](https://x.com/ThatRyanMolina/status/2136500369614348742) (`2026-12-25`, 98 platforms across 10 categories rated `S / A / B / C`) — storefront & HTML5 portal channel-fit matrix, core build vs. standalone HTML5 `.zip` slice routing, and subscription/tablet store expansion.

## What This Skill Enforces

- **8 Core Product + Positioning + Distribution Laws**:
  1. *Kill the Feature Buffet*: 3 years of dev context vs. 3 seconds of stranger attention — one asset = **one** entry wedge.
  2. *"Un-Cola" Shelf Slot & Similar Games ≠ Competitors*: `[Familiar Game] + [1 Twist]`; mine similar games' reviews, mirror their tags, pitch their creators, and bundle with them at launch.
  3. *3-Second Silent Visual Proof & Screenshot Diversity*: Every store screenshot must show a **different color palette + different mechanic**; long copy uses `Header + GIF + 2 lines`.
  4. *Time-to-Appeal Alignment*: Connect cold clicks to the exact promised mechanic in `< 60s` via zero-friction deep-links.
  5. *Playtest Retention Gate (95% First-Build Rule)*: 95% of first builds are too hard/confusing; validate median playtime (`<30m` disaster, `>50m` strong) and `90%` 4–5★ ratings with exit surveys **before** sending builds to influencers.
  6. *The "Treacherous Demo" Asymmetry*: Always ship demos/trials for long-loop incremental/strategy/sim games; tightly cliffhanger or skip demos for 1–2 evening concept/puzzle games to avoid satisfying curiosity in 20 minutes.
  7. *80/20 Distribution & Release Multipliers*: 100+ vertical gaming news creators (TikTok/Reels/Shorts), 30–50 single-wedge own clips, quiet-week demo timing over crowded festival noise, and Deluxe/Soundtrack (`+10%` revenue) + cross-game Bundles.
  8. *Storefront & Portal Channel-Fit (98-Platform Matrix)*: Never force persistent account/economy games into ad-SDK portals (`Poki` / `CrazyGames`); instead ship standalone zero-backend HTML5 `.zip` slices to `itch.io/games/html5`, `Coolmath Games`, `Newgrounds`, `GX.games`, and `Discord Activities`, while stacking `Google Play Pass`, `TapTap`, `Amazon Fire` / `Samsung` tablet stores, and `Steam` for zero-ad paid titles.
- **Mandatory 10-Point Pre-Promotion & Product Readiness Gate**
- **Combined Game + Marketing Diagnostic Protocol** for retrospectives and overhaul plans.

## Companion Skills Stack

- [`baryon/viral-video-storytelling`](https://github.com/baryon/viral-video-storytelling) — 5-stage video storytelling gate (`Stop → Stay → Feel → Finish → Send`).
- [`baryon/social-media-growth-writing`](https://github.com/baryon/social-media-growth-writing) — Stranger-first hooks and cross-platform anti-shadowban human pacing.

## Files

- `SKILL.md` — 7 Core Laws, 9-Point Readiness Gate, and Combined Game + Marketing Diagnostic Protocol.
- `references/positioning-cases-and-playbooks.md` — Full source synthesis (Ries & Trout, Jun Shen, Polden.gg 7-stage metrics), Before/After launch tear-downs, and channel playbooks.

## Install

```bash
git clone git@github.com:baryon/indie-game-positioning.git ~/.agents/skills/indie-game-positioning
```

Or via the skills CLI:

```bash
npx skills add baryon/indie-game-positioning
```
