# indie-game-positioning

An agent skill that enforces **upstream single-wedge positioning**, **cognitive anchor clarity**, **3-second silent visual proof**, and **first-minute Time-to-Appeal alignment** before launching video game marketing, store pages (Steam, App Store, Google Play, itch.io), official websites, press releases, SEO/GEO comparison pages, trailers, or social campaigns.

Synthesizes Al Ries & Jack Trout's [*The Positioning Era Cometh*](https://adage.com/) (1972) and Jun Shen (`@junchgaming`)'s [*What If Figuring Out How to Sell Your Game Helps You Make a Better One?*](https://x.com/junchgaming/status/2136263949914161228) (`2026-12-25`) into an operational pre-promotion gate for AI coding and marketing agents.

## Why This Skill Exists

Most indie game marketing stalls for two upstream reasons — before copywriting or video editing even begins:

1. **The Feature-Buffet Trap (3 Years of Context vs. 3 Seconds of Attention)**: Developers carry years of world-building and systems in their heads and try to pitch 6–8 features at once. A stranger scrolling a feed or store page on Saturday afternoon gives you **3 seconds** and remembers zero of them.
2. **Burying the Hook Under 20 Minutes of Game**: Promising a compelling mechanic in an ad or post, then dropping first-time players behind login walls, lore dumps, or 20 minutes of early chores before they ever touch what got them to click.

This skill enforces:

- **5 Core Positioning Laws**:
  1. *Kill the Feature Buffet*: One asset = **one** entry wedge; save secondary systems for in-game discovery.
  2. *The "Un-Cola" Cognitive Anchor*: Frame through a genre/game strangers already understand + **1 rule-breaking twist** (the *Balatro* formula), separating personal dev inspirations from stranger-facing mental anchors.
  3. *3-Second Silent Visual Proof*: Prove the twist in a single screenshot, GIF, or 3–5s cursor-free clip with sound muted and zero text explanation.
  4. *Time-to-Appeal Alignment*: Route cold clicks directly to a `< 60s` playable experience of that exact hook (or flag onboarding friction as a design task).
  5. *Positioning as a Testable Prototype Hypothesis*: Judge positioning by specific mechanical questions, bookmark-to-like ratios, and 48-hour recall — not polite `"Looks cool!"` replies.
- **Mandatory 7-Question Pre-Promotion Gate**: Verifies current perception, 7-day single memory, cognitive anchor, switch/co-own wedge, silent visual proof, Time-to-Appeal path, and deliberately omitted sub-features.
- **48-Hour Stranger Recall Audit**: Structured diagnostic for marketing retrospectives when views fail to convert into retained players.

## Companion Skills Stack

Works upstream (Step 0) alongside:
- [`baryon/viral-video-storytelling`](https://github.com/baryon/viral-video-storytelling) — 5-stage video storytelling gate (`Stop → Stay → Feel → Finish → Send`).
- [`baryon/social-media-growth-writing`](https://github.com/baryon/social-media-growth-writing) — Stranger-first hooks and cross-platform anti-shadowban human pacing.

## Files

- `SKILL.md` — 5 Positioning Laws, Mandatory 7-Question Pre-Promotion Gate, and 48-Hour Stranger Recall Audit.
- `references/positioning-cases-and-playbooks.md` — Ries & Trout + Jun Shen source synthesis, Before/After launch tear-downs (single-wedge puzzle vs. multi-system game slicing matrix), and channel-by-channel single-wedge playbooks.

## Install

```bash
# Clone directly into your global skills directory
git clone git@github.com:baryon/indie-game-positioning.git ~/.agents/skills/indie-game-positioning
```

Or install via the skills CLI:

```bash
npx skills add baryon/indie-game-positioning
```

## Updating

Because `~/.agents/skills/indie-game-positioning` is a Git repository, edit `SKILL.md` or `references/` and `git commit && git push` anytime to keep your positioning rules versioned across machines.
