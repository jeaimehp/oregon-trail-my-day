# THE 1985 GAME — A RESEARCH DIGEST

*What made the 1985 MECC Apple II version of* The Oregon Trail *feel like* The Oregon Trail *— mechanics, numbers, and feel, with sources. This digest condenses a deep-research pass completed December 24, 2026. Everything here is about the **1985 Apple II version only** — not the 1971 teletype original and not the 1990s ports. Where versions differ, the difference is flagged, not blended.*

**Confidence: high** for the core numbers. The strongest sources are primary: MECC's own October 1985 manual (no. A-157), whose Appendix B prints the actual simulation model, and lead designer R. Philip Bouchard's own design-history essays. Fan documentation written specifically about the Apple II version (Andrew Schultz's 2000 FAQ) supplies leg distances and animal yields. Conflicts between sources are flagged in place.

---

## 1. THE OPENING / OUTFITTING

**Flow.** Main menu: travel the trail, see what lies ahead, see the Oregon Top Ten, toggle sound. Choosing Travel runs a fixed setup: pick a profession → name the wagon leader → name the other four party members (press RETURN on a blank and the program supplies names) → choose a departure month → shop at Matt's General Store → leave. The year is **1848**, and the party is always **5**.

**Professions = difficulty, and nothing else.** There is **no skill system** in 1985 — no repair bonus for carpenters, no healing bonus. The only differences are starting cash and the final score multiplier:

| Profession | From | Starting money | Score multiplier |
|---|---|---|---|
| Banker | Boston | **$1,600** | ×1 |
| Carpenter | Ohio | **$800** | ×2 |
| Farmer | Illinois | **$400** | ×3 |

> ⚠️ **Source trap:** a separate MECC classroom-activities booklet narrates a banker "with $2500" and a carpenter "with $1000." That is story text, **not** the game. Every game source agrees on **$1,600 / $800 / $400**. (The A-157 manual's prose also garbles the hometowns; the in-game menu and all other sources say Boston / Ohio / Illinois.)

**Departure month: March, April, May, June, or July.** Why it matters, from the manual's model appendix:

- **Too early (March):** cold weather, snow that can cut speed up to 100%, little grass for oxen, and **river levels start at their highest in March–April**, falling through summer — early crossings are the most dangerous.
- **Too late (June–July):** safer rivers, but a ~5-month trip now arrives in late autumn/winter, when snow accumulates in the Blue Mountains and deteriorating health compounds.
- There is **no hard game-over date** in 1985; winter weather and the health model punish dawdling instead. April/May is the sweet spot — mirroring history.

**Matt's General Store, Independence, Missouri.** Matt advises item-by-item and keeps a running bill ("Bill so far"). You may re-enter quantities; **press SPACE BAR to leave the store**.

| Item | Price at Matt's | Matt's recommendation / notes |
|---|---|---|
| Oxen | **$40 per yoke** (a yoke = 2 oxen; $20 per ox) | "At least 3 yoke" (6 oxen) |
| Food | **$0.20 per lb** | At least **200 lb per person** (1,000 lb for a party of 5). Wagon food capacity caps at **2,000 lb** |
| Clothing | **$10 per set** | At least **2 sets per person**; also the currency for the Snake River guide (§4); protects health in cold |
| Ammunition | **$2 per box of 20 bullets** | Tracked as individual bullets after purchase |
| Spare wagon parts | **$10 each** — wheels, axles, tongues sold separately | A breakdown without the matching spare can strand you |

Unspent cash is not wasted: it pays for ferries ($5) and fort resupply, and is worth points at the end (1 pt per $5).

## 2. THE TRAVEL LOOP

**Structure.** The trail is **16 landmark-to-landmark segments**. Between landmarks the game runs **automatically, day by day** — Bouchard's design is "a daily cycle inside a landmark-to-landmark travel cycle." On the travel screen the date advances roughly **every two seconds**; travel stops only at a landmark, on an important random event, or when you press **RETURN** — "Press RETURN to size up the situation."

**The 9-option trail menu:** 1. Continue on trail · 2. Check supplies · 3. Look at map · 4. Change pace · 5. Change food rations · 6. Stop to rest · 7. Attempt to trade · 8. Talk to people · 9. Buy supplies (towns/forts only). Hunting is a stop activity in the same flow and **costs a day**. Trading also **costs a day** per attempt.

**Pace** (default: steady — the settings "least damaging to health"):

| Pace | Speed |
|---|---|
| Steady | Base **20 mi/day** (party in good health, plains, ≥4 healthy oxen) |
| Strenuous | ×1.5 (≈30 mi/day) |
| Grueling | ×2.0 (≈40 mi/day) |

Fan framing of the same model: 50% / 75% / 100% of maximum speed, with observed maxima of ~**40 mi/day before Fort Laramie and ~24 mi/day after**. Modifiers from the manual's model: mountains ×0.5; fewer than 4 healthy oxen scales speed by (healthy oxen ÷ 4); a sick ox counts as ½ ox; each sick party member −10%; snow up to −100%.

**Rations** (default: filling): **Filling 3 lb / Meager 2 lb / Bare bones 1 lb** per person per day. Rations, pace, weather, and clothing all feed the health value daily (§6).

**Resting:** stop to rest **1 to 9 days**. Rest (and filling rations) is the main recovery lever — illness recovery ≈10 days, injury ≈30 days in the model. Resting still consumes food and calendar time.

**The travel screen.** Mostly black. At top, a tiny animated **ox pulling a covered wagon, animating in place on the right side**, against one of only **two terrain backdrops: green prairie (first half) / purple mountains (second half)**. A **tiny icon of the next landmark slides in from the left** as you approach. Below the animation, a **solid ground band encodes conditions: green = normal, orange = drought/dust, white = snow**. Then the prompt line, then a single centered data column: **Date · Weather · Health · Food · Next landmark (miles to go) · Miles traveled**.

**The map view.** "Look at map" opens a separate full-screen map (designed by Charolyn Kapplinger and Jay Miller) showing the whole route west from Independence with landmarks plotted — the planning view. Bouchard deliberately did *not* make the map the travel screen. *(Caveat: the map's existence, purpose, and credit are sourced; a glyph-by-glyph description of the position marker was not available in text sources — see §10.)*

## 3. LANDMARKS & FORTS

Leg distances (miles to the *next* stop) are from the Apple II FAQ's route table, corroborated by independent compilations. Cumulative mileposts shown via the Fort Bridger / Fort Walla Walla route.

| # | Landmark | Type | Leg to next (mi) | Cumulative (mi) |
|---|---|---|---|---|
| 0 | Independence, Missouri | Start / town (Matt's) | 102 | 0 |
| 1 | Kansas River Crossing | River — ferry available | 83 | 102 |
| 2 | Big Blue River Crossing | River — **no ferry** | 119 | 185 |
| 3 | Fort Kearney | Fort (+25%) | 250 | 304 |
| 4 | Chimney Rock | Landmark | 86 | 554 |
| 5 | Fort Laramie | Fort (+50%) — disk side change point | 190 | 640 |
| 6 | Independence Rock | Landmark | 102 | 830 |
| 7 | South Pass | Landmark — **BRANCH 1** | — | 932 |
| 7a | → Green River Crossing | River — ferry available (shortcut) | 144 | 989 |
| 7b | → Fort Bridger | Fort (+75%) (longer, resupply) | 162 | 1,057 |
| 8 | Soda Springs | Landmark (branches rejoin) | 57 | 1,133 via Green / 1,219 via Bridger |
| 9 | Fort Hall | Fort (+100%) | 182 | — |
| 10 | Snake River Crossing | River — guide available | 114 | — |
| 11 | Fort Boise | Fort (+125%) | 160 | — |
| 12 | Blue Mountains (Grande Ronde) | Landmark — **BRANCH 2** | — | — |
| 12a | → Fort Walla Walla | Fort (+150%) (detour, resupply) | 120 | — |
| 12b | → (direct cutoff) | No store | 125 to The Dalles | — |
| 13 | The Dalles | Landmark — **BRANCH 3 (final)** | — | — |
| 13a | → Barlow Toll Road | Toll road, overland | ~100 | — |
| 13b | → Raft the Columbia River | Rafting minigame (§7) | action sequence | — |
| 14 | Willamette Valley / Oregon City | **Destination** | — | ≈1,870–2,010 by branch |

Totals vary by branch; the game is universally described as a ~2,000-mile journey. The manual counts **17 landmarks** in the simulation; Wikipedia counts **16 segments**.

**At any landmark:** a full-screen color illustration, the date/weather header, "Would you like to take a closer look?" at scenic stops, and the stop menu. **Talk to people** is available at *every* landmark: Bouchard placed **three written characters per landmark** (~60 total); talking picks one at random, and the monologue often hides a *place-specific survival hint*.

**At a fort** (six sell supplies: **Kearney, Laramie, Bridger, Hall, Boise, Walla Walla**): buy supplies at a **linear markup of +25% per fort step west** — food rises $0.20 → $0.25 → $0.30 → $0.35 → $0.40 → $0.45 → $0.50/lb; clothing and parts $10 → $25; bullets $2 → $5/box; oxen $20 → $50 per ox. Plus talk, rest, trade, and the full stop menu. The two cutoffs trade distance for resupply: the Green River shortcut skips Fort Bridger; the Blue Mountains cutoff skips Fort Walla Walla.

## 4. RIVER CROSSINGS

**Only four rivers are fully modeled: Kansas, Big Blue, Green, Snake** (plus the Columbia rafting finale). On arrival you see the **date, weather, river width in feet, and depth in feet** (the Snake typically sits ~**1,000 ft wide and ~6 ft deep**, per the Apple FAQ). Depth = a per-river minimum **plus recent rainfall**; levels are highest in March–April. Bouchard's model uses four factors: **depth, width, swiftness of current, and river-bottom type** (rocky → overturn/broken parts; muddy → stuck).

**The crossing menu:**

1. **Ford the river** — oxen pull the wagon across on the bottom, still hitched. The game's own help teaches: ford only in **slow water under 2.5 ft**. The manual's model: low risk below 3 ft; **2.5–3 ft: goods get wet and a day is wasted drying out; past 3 ft the wagon swamps**, with losses scaling by depth. Also risks getting stuck (muddy) or overturning (rocky).
2. **Caulk the wagon and float it** — seal the wagon bed, float it like a boat, oxen swim. Requires **at least 1.5 ft** of water (in-game help phrases it as water more than 2.5 ft deep), **costs a full day**, and risk ranges low→very high with depth and swiftness.
3. **Take a ferry** — only where one historically existed in 1848: the **Kansas and Green rivers**. **Costs $5; you may wait up to 6 days** in the queue. Lowest risk: accident chance **0–10%** by swiftness. **No ferry runs below 2.5 ft** (it's fordable anyway).
4. **Hire an Indian guide** — **Snake River only** (Shoshone guides), paid in **clothing: 3 sets**. From the manual's model, a guide **reduces accident risk by 80%** and reduces losses if an accident happens. (Bouchard first tuned it to −50%; playtesters found it useless, so he raised it to −80%.)
5. **Wait to see if conditions improve** — rest day by day hoping the level falls; every waiting day still eats food and calendar time, and more rain can make it worse.
6. **Get more information** — explains each method and the current conditions.

**Failure** produces a text report headed **"You lost:"** — random quantities of food, clothing, bullets, wagon parts, and oxen (drowned) — **and party members can drown**. Drowning was historically the #1 accidental killer on the trail, and the game models it that way.

> ⚠️ **Threshold discrepancy, flagged not blended:** the *in-game help* teaches "ford under 2.5 ft"; the *manual's model appendix* says low-risk under 3 ft with a wet-goods band at 2.5–3 ft; Bouchard's algorithm description branches at 2.5 ft. Design-basis takeaway: **2.5 ft = the safe-ford line the player is taught; risk ramps steeply 2.5–3 ft; >3 ft = swamping.**

## 5. HUNTING

**The 1985 hunting game is a real-time shooting minigame — NOT typing.** (Typing "BANG" was the *1971* teletype game; do not blend.) Bouchard rebuilt it as an arcade activity, programmed in **assembly language by Roger Shimada** because Applesoft BASIC was too slow.

**How it plays:** a single mostly-black screen with **4–6 terrain obstacles** from the current terrain zone (five zones: Eastern forest, plains, Rocky Mountains, desert, Western forest). You control a **little hunter who aims and walks in 8 directions**: **RETURN = start/stop walking; arrow keys = point the rifle; SPACE BAR = fire**. Each shot **consumes 1 bullet**. Animals enter from the screen edges; species depend on where you are on the trail. A hit animal **flips upside-down, legs in the air** — a placeholder graphic playtesters loved, kept in the final game. Hunting **costs a day**, and repeated hunting in one area makes game scarce. Design history: Bouchard researched 18 species, shortlisted 11, but Apple II memory forced the shipped game down to **6 animal types**.

**Yields** (pounds of meat per kill, play-documented for the Apple version by the ASchultz FAQ; treat as ranges, not manual constants):

| Animal | Meat | Notes |
|---|---|---|
| Skunk | 1–3 lb | Slow; blocks your line of fire |
| Rabbit | 1–5 lb | Small, fast |
| Deer | 50–80 lb | Large, fairly fast |
| Bear | 100–250 lb | Large, slow; the big game of the second half |
| Buffalo / bison | **800–1,000 lb** | Largest, slowest; plains only, first half |

**The carry-back limit — the signature rule: at most 100 lb of meat per hunt**, no matter how much you killed. The end-of-hunt screen delivers the sting: *"However, you were only able to carry 100 pounds back to the wagon."* Bouchard imposed it deliberately — realism, and an unspoken lesson about waste. Wagon food still caps at 2,000 lb total.

> ⚠️ **Version flags:** (1) **Later versions raised the carry limit to 200 lb** — 100 lb is the 1985 rule. (2) The manual's narrative example of "a 400-pound bear" conflicts with the FAQ's play-measured 100–250 lb range. (3) Squirrel appears in Bouchard's shortlist and the manual's small-game list, but the Apple FAQ's field guide lists skunk instead — the exact shipped six-species roster is not documented consistently (see §10).

## 6. RANDOM EVENTS & HEALTH

**The health model (manual Appendix B — the actual numbers).** General party health is a hidden value **0–140, where 0 is ideal and 140 is the death threshold**:

- 0–34 = **Good** · 35–69 = **Fair** · 70–104 = **Poor** · 105–139 = **Very Poor** · ≥140 = the remaining party dies within a few days.
- Each day the value first **decays 10% toward recovery**, then today's factors are added: weather, pace (or resting), clothing (in winter), illnesses/injuries, rations (or no food), and random events.
- On any day, the chance a member contracts a disease or injury ranges **0%–40% depending on general health**. **If a person who is already sick or injured is struck again, that person dies.** Recovery takes **~10 days (illness) / ~30 days (injury)**.

**Named diseases & ailments in 1985** (a Bouchard innovation — the 1971/1975 game had generic sickness): **dysentery, cholera, typhoid fever, measles, fever, exhaustion**, plus **broken arm, broken leg, snakebite**. The message format is blunt and personal: *"[Name] has dysentery."* / *"[Name] has a broken leg."* / *"[Name] is well again."* / *"[Name] has died."*

> ⚠️ **The famous "quote" is a misquote for this version.** The exact sentence **"You have died of dysentery" appears nowhere in the 1985 Apple II game**, per Bouchard himself. That wording belongs to the earlier mainframe/teletype lineage and later cultural memory. In 1985, a named person gets a named disease, and later a plain notice that they died.

**Random events** (from the manual's list; probability is driven by circumstances — weather, terrain, health, pace — not a fixed table): snowbound · severe thunderstorm · severe blizzard · heavy fog · hail storm · bad water · very little water · inadequate grass · losing the trail · wrong trail · rough trail · impassable trail · lost party member · **ox wanders off** · injured party member · injured or dead ox · Indians help find food *(positive)* · finding wild fruit *(positive)* · passing a gravesite · **fire in the wagon** · **finding an abandoned wagon** (may hold scavengable supplies) · **thief comes during the night** · **wagon part breaks** (wheel/axle/tongue — auto-replaced if you carry the spare; otherwise you are stuck until you can trade for one) · ox is sick / ox died · strong winds.

**How people die:** a second ailment strike while sick/injured, drowning at crossings and in the rafting finale, and general-health collapse (≥140). There is **no medicine or doctor mechanic** in 1985 — the team deliberately removed the original's medicine system as historically inaccurate. Your only treatments are **rest, filling rations, and time**. The game ends when all five members are dead, or when you reach Oregon.

**Tombstones.** When the whole party dies, you get a **gravestone bearing the wagon leader's name**, and you **compose your own one-line epitaph**. The stone is **saved on the disk** (up to two are stored) and on **later playthroughs you pass your own previous gravestone at the spot where you died**. The most famous surviving example, preserved on a widely pirated disk: *"Here lies andy; peperony and chease."* Separately, "passing a gravesite" is a random trail event — death is ambient scenery, not just a fail state. *(Flag: some retrospectives describe an epitaph prompt on each individual death; Wikipedia and the manual support the party-wipe/leader tombstone as the 1985 behavior.)*

## 7. THE END

**Blue Mountains.** The last mountain barrier (160 mi from Fort Boise). Snow here is the late-calendar killer: deep snow can cut speed toward zero and wreck health. At the Blue Mountains the trail forks (**Branch 2**): detour 55 mi to **Fort Walla Walla** (last resupply, +150%), then 120 mi to The Dalles — or take the **125 mi cutoff straight to The Dalles** with no store.

**The Dalles — the final choice (Branch 3):**

- **Barlow Toll Road** — overland around Mount Hood, ~**100 mi** of ordinary (hard) travel to Oregon City. *(Distance flag: the Apple FAQ gives 100 mi, an in-game guide text calls it "a difficult 90 miles," and one modern compilation says 200 mi — reported here as ~90–100 mi.)*
- **Raft the Columbia River** — free, fast, and the game's second action minigame.

**The rafting sequence, as shipped in 1985.** Bouchard's grand original design (portages, hired guides, varying current) was cut in March 1985, then revived at the last minute under three constraints: extremely simple, written in **Applesoft BASIC** (not assembly — hence visibly **jerky** animation), programmed by **Steve Splinter**. What shipped: two instruction screens, then an abstract 45°-angle view of the river. The current carries the raft downstream automatically; you **steer with the left/right arrow keys** to dodge **rocks** and avoid the **banks**. Crashing causes **serious supply losses**. **Direction signs appear on the bank** as warnings; **after the third sign**, a squiggly path up the bank marks the **landing**. Land there and the game announces your arrival in Oregon; overshooting costs supplies. No guide hire, no portaging — those were cut design elements, not mechanics.

**Scoring.** Reaching the Willamette Valley triggers the tally:

| Item | Points |
|---|---|
| Each surviving member — health **Good** | 500 |
| — **Fair** | 400 |
| — **Poor** | 300 |
| — **Very Poor** | 200 |
| Wagon | 50 |
| Each ox | 4 |
| Each spare wagon part | 2 |
| Each set of clothing | 2 |
| Bullets | 1 per 50 bullets |
| Food | 1 per 25 lb |
| Cash | 1 per $5 |

The total is then **multiplied by profession: Banker ×1, Carpenter ×2, Farmer ×3**. The practical documented maximum is ≈ **2,690 raw points** (five survivors in good health = 2,500 of it), so a perfect farmer run approaches ~8,000. Results are rated **Greenhorn / Adventurer / Trail Guide** and entered on **The Oregon Top Ten**, pre-populated with real historical travelers (Stephen Meek, 7,650 — Trail Guide; Ezra Meeker; Celinda Hines…). Note what scoring rewards: **arriving with people healthy beats arriving fast or rich** — there is no speed bonus in 1985.

## 8. THE FEEL / PRESENTATION

- **The canvas:** Apple II **hi-res mode, 280×192 pixels, exactly six colors: black, white, green, violet (purple), blue, orange.** Color is an NTSC artifact — the Apple outputs a black-and-white dot stream and the display hallucinates hue from dot position. A pixel's possible color depends on its column parity and its byte's palette bit, so effective color resolution is ~140 px across, edges fringe, and green/purple can never share a 7-pixel byte with orange/blue. That constraint *is* the look.
- **The hardware:** an Apple II Plus / //e / //c with **64K**. Color is not required to play, but a color monitor is "suggested for a fuller appreciation" — and many school machines were monochrome green-screen, which is the "true" 1985 look for many players.
- **The art (Charolyn Kapplinger, lead artist):** **22 full-color landmark illustrations** based on period paintings, lithographs, photographs, and diary descriptions, with people in the scenes — a Kapplinger innovation. Landmark arrival is a full-screen picture plus name and date: a deliberate celebration beat against the minimal travel screen.
- **Text & prompts:** numbered menus everywhere ("What is your choice?"), all interaction by keyboard. Signature prompts: **"Press SPACE BAR to continue"**, **"Press RETURN to size up the situation"**, "Would you like to take a closer look?", and Matt's running bill. **Control-S** toggles sound on the trail; **Control-A** at the main menu opens management options.
- **Sound:** the Apple II's single-voice beeper. Landmark screens are introduced by **melodies that were popular by 1848** — music as historical texture, not a score. There is no continuous soundtrack. *(A tune-by-tune landmark list was not documented in the sources read.)*
- **Tone:** flat, factual, unsentimental. Diseases are named clinically; deaths are announced in one plain sentence with the victim's *player-chosen name* — the punch comes from the naming, not the prose. The humor is dry and systemic: dead animals flipping legs-up, the 100-lb carry-back sting, your own previous tombstone waiting for you on the next run.
- **Signature touches:** animated-in-place ox + sliding landmark icon · ground band turning white/orange with snow/drought · date ticking ~every 2 seconds · "Bill so far" at Matt's · the 3-yoke recommendation · ferry queue waits · a guide paid in clothing · flipped hunted animals · rafting's third sign · the Oregon Top Ten with real emigrants' names · epitaphs persisting across runs on the same disk.

## 9. DESIGN FACTS — DESIGNERS, MECC, RELEASE, PLATFORMS

- **What it is:** a ground-up reimagining. The 1985 product shares **no code, text, logic, or algorithms** with the 1971/1975 original; Bouchard kept only core concepts. It was MECC's **first game designed primarily for the home market** and became MECC's flagship until SoftKey bought MECC in 1995. The series has collectively sold 65M+ copies, and the game is in the World Video Game Hall of Fame.
- **Lineage (do not blend):** **1971** — invented by student teachers **Don Rawitsch, Bill Heinemann, and Paul Dillenberger** for an 8th-grade class (HP timeshare BASIC, teletype, typing-"BANG" hunting). **1975** — Rawitsch's expanded version on MECC's timeshare system (as *OREGON*). **1980** — John Cook's Apple II port in MECC's *Elementary Volume 6* (still essentially the text game, plus a map screen and a primitive graphical hunt). **1985** — this game.
- **The 1985 team** (MECC — the Minnesota Educational Computing Consortium, a Minnesota state agency founded 1973, St. Paul):
  - **R. Philip Bouchard** — lead designer / team leader; simulation model
  - **John Krenz** — lead programmer
  - **Charolyn Kapplinger** — lead artist (landmark art; the map with Jay Miller)
  - **Shirley Keran** — research and documentation (the manual's OCR renders her "Reran"; other MECC sources and Bouchard give **Keran**)
  - **Bob Granvin** — additional programming
  - **Roger Shimada** — hunting game (assembly language)
  - **Steve Splinter** — rafting game; wagon-animation contributions with **Bill Way** (who suggested the tiny animated ox-and-wagon) and Tim Anderson
- **Timeline:** development **October 1984 – end of July 1985 (10 months)**; manual dated **October 1985** (ISBN 0-87490-110-3, product no. A-157; companion booklet H-106, July 1985). Wikipedia lists the release as **1985, Apple II** (autumn); Bouchard says the team finished and released it at the end of July 1985 — "summer/autumn 1985" is the honest range.
- **Platforms of this design:** **Apple II first (1985)**. The same design was later ported — **MS-DOS 1990, Macintosh 1991, Windows 1993** — and those ports change input (mouse), hunting presentation, and (in the 1992 *Deluxe*) add professions/skills and a 200-lb carry limit. None of those changes belong to the 1985 baseline above.

## 10. COULD NOT VERIFY

- **Exact shipped hunting roster (the final 6 species).** Bouchard confirms the cut from 11 to 6 but does not list the final six; the Apple FAQ's field guide lists skunk/rabbit/deer/bear/buffalo, while the manual and Bouchard's shortlist name squirrel and pronghorn/antelope. The yields table in §5 is therefore documented play data, not a definitive species list.
- **Map-screen glyph-level detail.** The map's existence, full-route scope, landmark plotting, and Kapplinger/Miller credit are sourced; no text source describes exactly how the player's position marker is drawn.
- **Per-landmark music titles.** The manual establishes period tunes popular by 1848 and names the source recording ("Touch the Past," 22 traditional melodies) but does not map tune → landmark.
- **Barlow Toll Road leg distance:** 100 mi (Apple FAQ) vs ~90 mi (in-game guide text) vs 200 mi (one modern compilation). Reported as ~90–100 mi.
- **Oxen price presentation:** sources reconcile only read carefully — Matt's sells **$40/yoke**; fort price tables list **$20→$50 per single ox** under a confusing "Oxen (2)" header.
- **Guide price folklore:** one modern compilation repeats an uncorroborated claim that the Snake guide's clothing price varies (1–5 sets) with how many buffalo you've killed. The 3-sets figure is supported by the game script line and the Apple FAQ's accounting; the variable-price claim is **not** adopted.
- **Release month:** July 1985 (Bouchard) vs "autumn 1985" (Wikipedia). No day-level date was verified.
- **Source caveat:** the GameFAQs game-script dump used for a few message strings is labeled © 1993 MECC (a port-era text set). Every mechanic taken from it was cross-checked against the 1985 manual model; only its exact wording should be treated as port-era.

## SOURCES

**Primary**

1. MECC, *The Oregon Trail* manual no. A-157 (October 1985, Apple II) — Program Preview and Appendix B, "Summary of the Underlying Model." http://archive.org/stream/A2_MECC_A157_The_Oregon_Trail_manual/MECC-A157%20The%20Oregon%20Trail%20manual_djvu.txt
2. R. Philip Bouchard, "The Travel Screen." https://www.philipbouchard.com/oregon-trail/travel-screen.html
3. R. Philip Bouchard, "The Hunting Activity." https://www.died-of-dysentery.com/stories/hunting.html
4. R. Philip Bouchard, "Crossing Rivers." https://www.philipbouchard.com/oregon-trail/crossing-rivers.html
5. R. Philip Bouchard, "Rafting Down the Columbia River." https://www.philipbouchard.com/oregon-trail/rafting-columbia.html

**Secondary / fan documentation of the Apple II version**

6. Andrew Schultz, "Oregon Trail (Apple) FAQ/Walkthrough" v1.0.0 (2000). https://gamefaqs.gamespot.com/pc/224446-home-family-bundle/faqs/9660
7. Wikipedia, "The Oregon Trail (1985 video game)." https://en.wikipedia.org/wiki/The_Oregon_Trail_(1985_video_game)
8. Game script dump (port-era text, © 1993 MECC — flagged in §4 and §10). https://gamefaqs.gamespot.com/pc/577345-the-oregon-trail/faqs/56073
9. Modern mechanics compilation (used only where corroborated; known errors flagged in §3–§5). https://github.com/webrender/oregon-trail-wear-os/blob/HEAD/docs/reference/game-mechanics-1985.md
10. UGA News, "Creating the classic 80s version of The Oregon Trail." https://news.uga.edu/creating-80s-oregon-trail/
11. Bouchard on the dysentery phrase, via QuoteGeek. https://Quotegeek.com/games/the-oregon-trail/you-have-died-of-dysentery/

**Technical — Apple II hi-res graphics**

12. "Apple II Hi-Res Graphics" notes — 280×192, six colors, NTSC artifact color. https://ciderpress2.com/formatdoc/HiRes-notes.html
13. "Apple II Palette." https://www.pixelsynth.art/palettes/apple-ii
