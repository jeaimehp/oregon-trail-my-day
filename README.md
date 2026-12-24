# OREGON TRAIL: MY DAY

> **Press SPACE BAR to continue.**

Your workday, played as the 1985 Oregon Trail.

**Oregon Trail: My Day** turns a real day — your calendar, your email, your projects — into a wagon journey in the style of MECC's 1985 Apple II classic. Your calendar is the trail. Meetings are forts where you trade and restock. Consequential decisions are river crossings, with the same four choices emigrants faced in 1848. Deep project work is a hunting trip: you bring back what you can carry, and the rest waits for tomorrow. A laconic trail guide, voiced by a local AI model running on your own machine, rides beside you the whole way.

This is a design-and-build project, currently in planning. The first build session is **Friday, December 25, 2026**.

---

## THE CORE PRINCIPLE

**This is not a one-off built for one person.**

Oregon Trail: My Day is designed from day one as a **publishable, multi-user product**: a website anyone can sign up for and use with *their own* calendar and email.

- Per-user accounts. Per-user OAuth connections to each user's own calendar and mail.
- Nothing is hardcoded to the first user. The creator is account #1, not a special case.
- The guide runs on a **local** model at the user's own endpoint wherever possible — your day never has to leave your machine to be narrated.
- The game **proposes**; the human disposes. Email actions are drafts for approval, never auto-sends. That rule is architectural, not a setting.

---

## THE DAY AS A TRAIL — CONFIRMED MAPPING

Every mapping below is a confirmed design decision for this project (not a claim about the 1985 game — the 1985 facts are in the References and in `docs/research-1985-mechanics.md`).

| 1985 Oregon Trail | Oregon Trail: My Day |
|---|---|
| Independence, Missouri — outfitting at Matt's General Store | **Morning outfitting** — pick the day's party (the people in today's meetings), allocate the day's real resources: **time and focus** |
| The trail between landmarks | Focus blocks, solo work, transit — where random events strike |
| Forts — trade, restock, talk, rest | **Meetings** — trade information, decisions, and commitments; restock notes, action items, and energy |
| River crossings — ford / ferry / wait / caulk & float | **Consequential decisions & blockers** — a priority decision email, an approval, a deadline call, waiting on someone who hasn't moved |
| Hunting — gain meat, capped at what you can carry | **Project work** — a deep-work session on a project; progress is real but partial, and you can always hunt again later |
| Fishing / small game at the riverbank | **Quick wins** — small opportunistic tasks, low cost, steady small yield |
| Party health (Good / Fair / Poor / Very Poor) | **Mental Energy and Physical Energy** meters — drained by pace and back-to-back forts, restored by meals, breaks, and rest |
| The Blue Mountains, then one last river | **End of day** — the mountain stretch is wrap-up; the final river crossing is the last decision of the day; then you arrive home |
| Oregon City — final score | End-of-day tally: commitments kept, rivers crossed clean, energy remaining |

### The guide

A named trail guide rides with you on every screen — a pixel portrait in the corner of the text window who narrates the day, offers hints, and warns you before you ford a decision on empty. He is voiced by a **local AI model** (a locally hosted Qwen, reached through an OpenAI-compatible endpoint such as Ollama or LM Studio). Deterministic game rules decide *when* he speaks and *what things cost*; the model only phrases it. If the local endpoint is down, he falls back to a bank of canned lines — the wagon never waits on the model. The guide never sends anything, never takes external actions, and never invents facts: he narrates only the state the game hands him.

### Energy, not dysentery

The 1985 game tracked a hidden party-health value from 0 (ideal) to 140 (the death threshold), displayed in bands — Good, Fair, Poor, Very Poor. My Day adapts that model honestly: two visible meters, **Mental Energy** and **Physical Energy**, fed by a quick morning self-report (and, optionally and per-user, wearable sleep/activity data). Grueling pace drains them; meals, breaks, and good forts restore them. Low energy raises the risk on river crossings, and your guide will tell you so. Hitting zero is not death — it's a forced wagon stop and a kind burnout warning. Nobody dies of dysentery in this game. (Fun fact: nobody did in the 1985 game either, in those exact words — see the research digest.)

---

## ARCHITECTURE

Three jobs, three different tools — deliberately not one tool doing all of them:

| Job | Who | Why |
|---|---|---|
| **Builder** — writes the game code | Claude Code (Qwen via OpenCode as alternate) | A coding agent's job is the build, not the daily run |
| **Resident host** — runs the game day to day | **Hermes** (self-hosted, open-source resident agent) paired with the local model | Lives on the user's machine, local-first, always on |
| **Data bridge** — calendar feed, email triage queue, draft creation | **Anna** (the creator's Muse assistant) | Already holds the calendar/Gmail connections, the triage rules, and the drafts-only guardrail |
| **Guide voice** — narration, hints, warnings | Local Qwen via an OpenAI-compatible local endpoint | Private, free per call, and flavor text is exactly what a local model does well |

**The drafts-only rule is absolute.** A "ford it" choice on an email river can *create a draft reply* for the user's review. It never sends. Calendar changes are likewise proposed, never applied silently.

**Data contract.** The game consumes one JSON "day feed" — `{ date, stops, legs, rivers, supplies, weather }` — so a sample day (Phase 1), a live bridge feed (Phase 2), or a future self-hosted feed are interchangeable behind the same interface.

**Rendering.** One HTML canvas at the Apple II's true internal resolution, **280 × 192**, scaled up with `image-rendering: pixelated`. Only the six hi-res colors: black, white, green, violet, orange, blue. Headings in Press Start 2P, body in a chunky terminal face. No smoothing — the chunk is the aesthetic.

---

## BUILD PHASES

- **Phase 1 — The trail, static.** Canvas renderer, six-color palette, travel / fort / river / event screens, the full game loop on a hard-coded sample day. Guide present with canned lines. *Done means:* you can play a whole fake day, start to score screen, and it feels like 1985.
- **Phase 2 — Live calendar.** The real day feed replaces the sample day: real meetings as forts, real attendees as the party, real legs between them. *Done means:* Friday's actual schedule renders as Friday's actual trail.
- **Phase 3 — Email rivers + the living guide.** The triage queue feeds river detection and trail encounters; a crossing choice creates a **draft** for approval — never a send. The guide upgrades from canned lines to the local model, with the canned bank as offline fallback. *Done means:* a real priority email appears as a river, the guide comments in character, and a choice leaves a draft awaiting the user's word.
- **Phase 4 (optional, later) — Self-hosted swap.** A resident agent (Hermes) can take over the data feed behind the Phase 2 contract, with OAuth and guardrail work scoped honestly at that time.

---

## STATUS

**Planning.** Design decisions confirmed December 23, 2026; deep research on the 1985 game completed December 24, 2026 (`docs/research-1985-mechanics.md`). First build session: **Friday, December 25, 2026**. Project site: `docs/index.html` (GitHub Pages).

Created by Je'aime (`@jeaimehp` on GitHub).

---

## REFERENCES — THE 1985 GAME

Every mechanics number in this project traces to one of these real sources. The full digest is in [`docs/research-1985-mechanics.md`](docs/research-1985-mechanics.md).

**Primary**

- MECC, *The Oregon Trail* manual no. A-157 (October 1985, Apple II) — including Appendix B, "Summary of the Underlying Model," which prints the actual simulation numbers. http://archive.org/stream/A2_MECC_A157_The_Oregon_Trail_manual/MECC-A157%20The%20Oregon%20Trail%20manual_djvu.txt
- R. Philip Bouchard (lead designer), "The Travel Screen." https://www.philipbouchard.com/oregon-trail/travel-screen.html
- R. Philip Bouchard, "The Hunting Activity." https://www.died-of-dysentery.com/stories/hunting.html
- R. Philip Bouchard, "Crossing Rivers." https://www.philipbouchard.com/oregon-trail/crossing-rivers.html
- R. Philip Bouchard, "Rafting Down the Columbia River." https://www.philipbouchard.com/oregon-trail/rafting-columbia.html

**Secondary / fan documentation of the Apple II version**

- Andrew Schultz, "Oregon Trail (Apple) FAQ/Walkthrough" v1.0.0 (2000) — leg distances, fort prices, animal yields, scoring. https://gamefaqs.gamespot.com/pc/224446-home-family-bundle/faqs/9660
- Wikipedia, "The Oregon Trail (1985 video game)." https://en.wikipedia.org/wiki/The_Oregon_Trail_(1985_video_game)
- Game script dump (port-era text set, © 1993 MECC — used only for message wording, mechanics cross-checked against the 1985 manual). https://gamefaqs.gamespot.com/pc/577345-the-oregon-trail/faqs/56073
- Modern mechanics compilation (used only where corroborated; known errors flagged in the digest). https://github.com/webrender/oregon-trail-wear-os/blob/HEAD/docs/reference/game-mechanics-1985.md
- UGA News, "Creating the classic 80s version of The Oregon Trail." https://news.uga.edu/creating-80s-oregon-trail/
- Bouchard on the dysentery phrase, via QuoteGeek. https://Quotegeek.com/games/the-oregon-trail/you-have-died-of-dysentery/

**Technical — Apple II hi-res graphics**

- "Apple II Hi-Res Graphics" notes — 280×192, six artifact colors. https://ciderpress2.com/formatdoc/HiRes-notes.html
- "Apple II Palette." https://www.pixelsynth.art/palettes/apple-ii
