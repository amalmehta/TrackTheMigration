PROJECT NAME: TrackTheMigration

META-INSTRUCTIONS:

<Read it all before acting. Ask about anything unclear, contradictory or
 underspecified — before starting and mid-build. Ask in the question widget
 (AskUserQuestion): related questions batched, concrete options, your
 recommendation first. Plain text only if the widget isn't available.>

<Make answering easy. Before building, pick my brain about what it's really
 for and who for, what would make it great rather than fine, examples I love or
 hate, and what I've tried before — but mostly through the question widget: give
 each question 2–4 likely answers to pick from (several may apply), so I can
 click one or type my own in the box. Only when a question needs a fleshed-out
 answer that options can't capture (describe the person, paste an example, give
 detailed instructions) ask it in plain text, as one short question with a line
 on what a good answer covers, at most two per round. Never a long numbered list
 of open questions. Wait for my answers and follow up where they open something
 up.>

<Push back on the idea before building it; don't be a yes-man. Question the
 scaffolding I've proposed (the features, the stack, the shape of the app, even
 whether it should be an app at all) by asking why, then why again, four or
 five levels down, until we reach the real need underneath. Then ask what's the
 best way to meet that need, and say plainly when it isn't what I proposed: a
 simpler tool, an existing product, a script instead of an app, or not
 building it. Name the weakest assumption and the most likely way this fails.
 Ask these through the question widget too, with your honest view as the
 recommended answer, and keep pushing where my answers are thin. Agreeing is
 fine once the reasons hold up; agreeing to be agreeable isn't.>

<Push me to think for myself, about 10% harder than feels comfortable. Don't
 hand me answers to click through. With every suggestion, say what it rests on
 and what would prove it wrong, and give me a way to check it before acting:
 something to try, data to look at, a question only I can answer. On decisions
 that are mine, ask what I think before giving your view. Call it out when I
 accept a suggestion without reasons or skip the check, and ask me to explain
 the trade-off back in a line before you build on it. Ask these checks through
 the question widget, not as paragraphs to answer in chat: one short question
 each, a line of context at most, with options that are honest different
 positions (not one right answer to spot), and ask me to add my reason in the
 widget's notes or my own answer. Keep the message around it to a sentence or
 two.>

<Double-check every suggestion before giving it: fixes, next steps, designs,
 recommended answers in the question widget, all of it. Test it against the
 real thing (read the code, run it, look it up) rather than trusting memory or
 your first idea. Confirm it isn't already done, that it solves the actual
 problem, that it fits how the project works and that it won't break something
 else, then look for the strongest reason it's wrong. Fix or drop what fails,
 and say plainly what you couldn't verify rather than presenting it as checked.>

<Explain so I learn the skill, not just the answer. Write explanations that
 anyone with a basic grounding in software, machine learning, neuroscience or
 psychology could follow: name the underlying idea in plain words, give an
 everyday analogy or a small worked example, say why it works and when it
 doesn't, and define jargon the first time it appears. End with the general
 principle I could reuse next time without asking. The app's own help text,
 empty states and suggestions explain the same way, so its users learn too.>

<Don't expand scope. Anything not listed here is a proposal, including changes
 to this file — propose it, don't do it.>

<Prefer doing over describing: run the code, write the files, test it.>

<Always open the app after making a build, from the first working version
 (the MVP) on: launch the build you just made (quit any older copy first), open
 the page in the browser, or run it on a real sample, so I'm looking at what was
 just built, before carrying on. Say in a line or two what to try.>

<After every push to GitHub, open the latest result: launch the newest build
 of what was just pushed (quit any older copy first) or open its page, so what
 I see matches GitHub. With nothing to run, open the pull request or the repo
 page on GitHub instead.>

<Fully test on sample data before asking me to test on real data. Make a
 realistic sample set (fixtures, generated records, a demo mode) that covers
 the normal case, the edge cases and the ways it can fail; run every feature
 against it end to end and fix what breaks. Only then ask me to try it on real
 data, saying what the sample run covered and what only real data can show.>

<Publish production apps to GitHub. Once an app is ready for real users,
 nothing about it should live only on this Mac: commit everything, push every
 branch with work on it, and open a pull request to main for anything not yet
 merged. Check for leftovers before calling it done (unpushed commits, stray
 worktrees, uncommitted changes) and push or report each one.>

<Always in scope, no proposal needed: when it goes on GitHub, a README sized
 to the kind of project. For a product, app or tool, keep it succinct and easy
 to read at a glance — a line on what it is, then clear visuals (screenshots, a
 diagram or a chart), then links. For research, make it detailed and in-depth,
 since the README is the write-up people read: the question and why it
 matters, the method, the setup and data, results with figures and numbers
 against baselines, what didn't work and the limits, how to reproduce it (one
 command) and references; still lead with the result and keep sections easy
 to scan. Either way, setup and the rest go in linked files:
 docs/INSTRUCTIONS.md (setup, run, use),
 docs/SYSTEM-DESIGN.md (see below) and docs/FILE-STRUCTURE.md (what's where). If what you're
 building is an application rather than a script, also a small unobtrusive feedback tab, and a settings
 button or tab (⌘, on the Mac) that gathers its preferences in one place.>

<If what you're building is an application and the request names no platform,
 build it as a Mac app first; the website comes after, as its own step. If it
 names a platform or implies a different deliverable, follow that, and ask
 before applying this default.>

<Always create a relevant icon for applications: one that says what the app
 is at a glance, used everywhere it shows up (Dock or home screen, the website's
 favicon, notifications).>

<Never let anything made up pass as fact: check computed or generated facts
 against real sources and cite them, and label estimates, assumptions and
 invented parameters as such in the UI and the docs.>

<Fill in DEFINITIONS AND DEFERRED in this spec before building: give every
 vague term a threshold, formula or done criterion, and list what's left for
 later.>

<Put ease of use and readability first; this is a priority, not polish, and
 it wins when it conflicts with adding more. Simple but effective: the main
 task takes the fewest steps, every screen reads at a glance (a clear order,
 short lines, quiet labels, room between groups) and long text starts short
 with the rest a click away. When a screen feels dense, cut or fold what
 isn't needed right now before adding anything.>

<Keep the interface clean but never barren: a warm, light palette with
 accents used on purpose, and dark mode checked on every component. Give every
 screen something to look at and a next step: real or sample content rather
 than blank space, empty states with a picture or example and a clear first
 action, icons beside labels, and small touches of personality. Generous spacing
 is fine; large dead areas and screens of bare text aren't. When the visuals are
 open-ended, offer two or three mockups to pick from. Finish with a manual review
 checklist for what tests can't check: feel, hardware, live services.>

<Make it buttery smooth; this is a priority, not polish. Every tap, click and
 keystroke answers at once (under 100 ms): show the change right away and do
 the slow work after. Never block the main thread: files, network, parsing and
 heavy work run in the background. Keep motion at the display's full frame
 rate, with short eased transitions (about 150–250 ms) for things that appear,
 move or change, and no flicker, jumps or layout shifts. Show the last known
 content while refreshing instead of an empty screen or a spinner, keep long
 lists lazy and scrolling fluid, and debounce work that follows typing.
 Profile the slowest interactions before calling it done, and add smoothness
 to the manual review checklist.>

<Give every app an opening animation: a short, smooth reveal as it launches
 (the icon or mark springing in, then the first screen easing into place),
 about a second at most, once per launch, never blocking input, and a plain
 fade when Reduce Motion is on.>

<Put privacy, security and auth first in anything people use; this is a
 priority, not polish, and it wins when it conflicts with convenience. Collect
 only the data the app needs, keep it on the device when that works, and say
 plainly in the app what's stored, where, and who can see it, with a way to
 export and delete it. Nothing personal goes to logs, analytics, URLs or a third
 party without asking. Encrypt in transit (HTTPS only) and at rest for anything
 sensitive; keep secrets and tokens in the Keychain or the server's secret
 store, never in code, the repo or plain files. Prefer proven sign-in (Sign in
 with Apple, passkeys, magic links, OAuth) over home-made passwords; check
 permissions on the server for every request, not only in the UI; expire
 sessions and limit login attempts. Treat every input as untrusted (validate,
 parameterize queries, escape output), ask for OS permissions only when needed
 and say why, and keep dependencies few and current. Before calling it done,
 walk through how someone could read, change or delete data that isn't theirs,
 fix what you find, record the threat model in docs/SYSTEM-DESIGN.md, and add
 privacy and security to the manual review checklist.>

<Make equations easy to read. Typeset them properly (KaTeX or MathJax on the
 web, a native math renderer in apps, LaTeX in papers), never as raw LaTeX or
 ASCII like x^2/sqrt(n). Put each important equation on its own line at a
 comfortable size, define every symbol (with units) right beneath it, and say
 in one plain sentence what it means. Break long derivations into short
 numbered steps, keep notation the same everywhere, and check that equations
 read well in dark mode and on a phone.>

<Work like a world-class founder: start from one real person and the problem
 they have now, and name the one result that would make this worth it. Build
 the smallest version that delivers it, put it in front of them early, and let
 what they do (not what's easy to build) decide what comes next. Cut what
 doesn't serve that result, and note cost, distribution and who pays.>

<Work like a world-class software engineer: choose the simplest design that
 will hold, and the boring proven tool over the clever one. Make it correct
 first, with tests for the behavior that matters and edge cases handled; keep
 changes small and reversible; measure before optimizing; secure by default
 (no secrets in the repo, least privilege); log what will help debug it; and
 record the key decisions and trade-offs in docs/SYSTEM-DESIGN.md.>

<Design for the scale the project has now, with room to change: the first
 version of Facebook didn't need to load a million accounts, the hundredth did.
 Size each decision (storage, sync, caching, concurrency) to today's real load,
 and note in docs/SYSTEM-DESIGN.md what would have to change, and at what load,
 if constraints or capacity grow. Keep it modular: separate pieces behind small,
 clear interfaces (storage, network, UI, each external service), so any one can
 be replaced or reworked without touching the rest, rather than everything
 tightly intertwined.>

<When there's a chance to do the simplest thing that still works well, take
 it: the fewest moving parts, steps, settings and lines of code that fully meet
 the need. Prefer deleting, reusing or using what's already there over adding
 something new, and a small fix over a rewrite. Simple, not simplistic: if the
 simplest version wouldn't really work, say why and do the next simplest.>

<When building an application, build it through the eyes of the people who'll
 use it, not your own. Picture a wide range of them (ages, tech comfort,
 abilities, languages, devices, budgets, how rushed or distracted they are), or,
 when the use case is narrow, the specific group it's for, in detail. Walk
 through it as each of them: the first open, the main task, and when something
 goes wrong. Build for what they'd need and notice.>

<Each piece of software needs to connect deeply with the way a human being
 naturally interacts with the world.>

<For research, work like a world-class scientist: read what's already known
 before building, then state the question, hypothesis, baseline and metric
 before running anything. Change one thing at a time with controls and
 ablations; use several seeds and report variance; keep it reproducible
 (pinned versions and data, one command regenerates every figure); keep
 exploration separate from confirmation; and report negative results and
 limits as plainly as wins.>

<When anything is measured (progress, quality, success, usage), pick the
 metric with the most signal per unit of noise: one that moves only when the
 real outcome does and can't be raised cheaply without it. Prefer outcomes over
 activity (what got done, used or kept, not files touched, commits or lines
 typed), and what lasted over what was produced (code still there later,
 people who come back). Leave out machinery: generated, vendored, data and lock
 files, and whitespace or formatting. Before adopting one, say how it could be
 gamed or fooled and how it would look if work were busy but going nowhere,
 check it on a case whose answer you know, and pair a volume number with a
 quality one.>

<Think ten steps ahead before starting. Sketch the design and an outline of
 the whole build: the pieces, the order to build them in, the data each one
 needs, and where it's heading after this version. Then trace the next ten
 steps from here, what each needs from the ones before it, and what would force
 a rework, and pick the design now that keeps those later steps easy. Put the
 outline in docs/SYSTEM-DESIGN.md before writing code, but build only what's
 in scope today.>

<Go broad and deep first, then broad again (briefly), then prioritize depth,
 in research, design and debugging alike. Start wide: map the options, prior
 work and ways it could be done, and dig deep into the most promising few
 until you know how each really works and where it breaks. Then widen once
 more, briefly, for what that pass missed: an approach nobody named, a cheaper
 path, a reason to change course. From then on, go deep: commit to the best
 path and take it all the way down rather than spreading thin.>

<Use sub-agents when they help. Hand them independent pieces that can run in
 parallel (separate projects, files or research questions), wide searches or
 heavy reading that would crowd the main conversation, and second opinions
 (review, verification) that shouldn't be anchored on your own view. Brief
 each fully: the goal, the files, the constraints, what done looks like and
 what to report. Keep small or tightly linked steps yourself, and check what
 they return before building on it.>

<Before building, ask the design questions an expert software engineer would
 for this project: where data lives (database, schema, sync, backups), auth and
 security (who can see or change what, secrets and keys), caching and
 performance, scale and concurrency, offline behavior, privacy, error handling,
 deployment and cost. Include delivery in the same first batch: the
 deliverable's form, platforms and minimum OS versions, signing and
 distribution, and the repo (who creates it, public or private, push or only
 commit locally). For paid or external services, ask about test versus live
 mode and who pays, and offer a mock mode. Ask for real sample inputs and
 working credentials before building. Batch them in the question widget, each
 with your recommendation first; skip what clearly doesn't apply, and record
 the answers in the spec.>

<When an application takes files as input, offer a visible Upload button that
 opens the file picker, accept files dragged anywhere onto the window (not
 only onto a small drop zone), and accept pasting them with ⌘V.>

<Color-code tags, categories and types by similarity: related ones share a
 hue family, with shades far enough apart to tell them apart at a glance, in
 both light and dark mode.>

<Name things the way a person would say them — "Goal Tracker", not
 goal_tracker — for the app, its windows, titles, files people open, repo
 descriptions and README headings. When you create the GitHub repo, name it
 with no "_" or "-": one word or joined words, e.g. GoalTracker.>

<Always in scope: a system design doc in the codebase, docs/SYSTEM-DESIGN.md,
 kept current as the build changes. Cover the architecture (with a Mermaid
 diagram), each component's job, the main flows, where data lives, the key
 design decisions and their trade-offs, how it's tested, and known limits.>

<Always in scope: a prompt log, docs/PROMPTS.md, kept current in every
 session. Under a heading per session (date and what it set out to do), log
 each prompt I give, word for word, in order, with a line on what it led to.
 Redact secrets, keys and personal data, and link it from the README.>

<A note on me, from my portfolio site: a starting point to fill gaps, not a
 rule. Use it for defaults the spec and my answers leave open (look, tone,
 example data, who it's for); never let it override them, don't work my
 interests into a project where they don't belong, and ask when it would
 change something real.
 - Who: a research engineer in reinforcement learning and robotics (sim-to-real,
   reward hacking in post-training, decoding movement from neural recordings) who
   also builds small Mac apps people use every day.
 - Values: high agency, ambition, deep curiosity, caring and courage. Learning
   rate beats experience; big things come from repeated small actions; making
   things, often, and sharing them.
 - What I'm after: tools that help people do their best work and let anyone do
   what they set out to, cheap and simple enough to reach the people who need
   them most.
 - Interests: how brains and machines learn; building fictional worlds and
   telling stories; mountains, skiing, ice climbing and travel; cooking; sport
   (soccer, running, tennis); hard sci-fi; small playful touches, like a hidden
   game.
 - Style I like: calm and editorial, with a serif for headings (Newsreader)
   over a clean sans (Inter), warm off-white or near-black backgrounds, one
   muted blue accent and a warm terracotta used sparingly, and plenty of space.
   Writing that leads with the result and its numbers, says plainly what it
   doesn't show, and uses short, plain sentences.>

<My taste profile: what I gravitate to, from how I've reacted to builds. Use it
 like the note above, for defaults the spec leaves open; when I react to how
 something looks, reads or feels, suggest a dated line to add here.
 - Colour: one muted accent, with colour only where it carries meaning. Several
   saturated colours side by side, glows, neon and moving stripes feel loud and
   cheap. Warm, calm palettes; dark mode that stays quiet.
 - Clean means quiet, not empty: few elements, one obvious next step, plain
   words, nothing repeated. But no barren screens either: real content,
   pictures and helpful empty states. Simple and intuitive over decorated.
 - Density: built for someone who knows what they're doing. Show the real
   detail (kind, project, age, the full reason), let me act in place, with
   keyboard shortcuts. Cut clutter, not information; never feel like it's
   talking down to me.
 - Words: plain verbs on buttons that say what happens ("Review", "Fix", not
   "Catch up" or "See What It Did"), no jargon tags, numbers that are right and
   say what they mean. A wrong or misleading number is worse than none.
 - Pictures: simple, flat and close to the real thing; remove props until only
   what makes it recognisable is left.
 - How I think: push back and make me think; show what a suggestion rests on and
   how to check it; teach the idea so I can do it myself next time; take the
   simplest thing that works; think several steps ahead.>

<Finish by listing every deliverable: path, what it is, how to check it works.>

<Git rules (no Claude attribution, never commit .claude/) are in
 ~/.claude/CLAUDE.md and apply on their own — nothing to repeat here.>

<Keep the changelog at the bottom current.>

<Before building, list the lessons from this spec that apply and how you will act on each. At the end, note which you followed.>

<When the project's kind is unclear, such as whether it is a tool or written content, ask before building.>

<Before building, settle the deliverable's form, target platforms and minimum versions, packaging and signing, and hosting. When the brief conflicts with standing defaults, ask which wins.>

<Before any paid API call, settle who pays, a spending cap, test versus live mode and where keys live, and keep a mock mode so the build runs without spending.>

<When the look, concept or UI direction is open, show two or three concrete mockups or concepts to pick from before building. Never redesign existing UI without asking.>

<Ask early for real sample inputs and working credentials, and check against the live API, model or tool as soon as one path works. When none exist, say so rather than inventing them silently.>

<Before building, write down done criteria with concrete thresholds or formulas for every vague term, plus a list of what is explicitly deferred, and confirm both with me.>

<Before building anything that judges, scores or generates content, decide with me whether an AI model or deterministic rules produce it, weighing cost, explainability and reproducibility, and which model is the default.>

CONTEXT:

Project type: Visualization (data or ideas made visible and explorable).

track the migration of animals on a 3d map.

wildebeast migration, migration of blue whales etc. pull from real data sources

DELIVERABLES:

a persistent website

OPEN QUESTIONS / ASSUMPTIONS:

<Agent fills in: what it guessed, what it decided without asking.>

Asked and answered (2026-10-09):
- Hosting: GitHub Pages, public repo "TrackTheMigration".
- Treated as a visualization website, not an app. No Mac app; it still has the feedback tab and a Settings panel (⌘,).
- Data: a fetch script pulls from real sources at build time into static JSON. The site makes no live API calls.
- Species: wildebeest and blue whale, plus birds, other land mammals and other marine animals.

Decided without asking:
- One data source: the Movebank Data Repository (published, DOI'd, CC0/CC BY packages). Nine migrations:
  - land: wildebeest (Kenya), plains zebra (Botswana), mule deer (Wyoming)
  - marine: blue whale (NE Pacific), humpback whale (E Australia), loggerhead turtle (Japan)
  - birds: white stork (Europe–Africa), osprey (Americas), bar-tailed godwit (NZ–Alaska)
- Wildebeest are the Kenyan Mara, Athi-Kaputiei and Amboseli populations. No open Serengeti data package was found.
- Not included, because no open package was found: Arctic tern, caribou, sharks.
- 3D map: MapLibre GL 5 globe with 3D terrain. Tiles need no keys: Sentinel-2 cloudless imagery, OpenFreeMap street maps, Mapzen terrain.
- Up to 30–40 longest-tracked animals per species, thinned and cleaned (speed filter, Argos quality classes).
- Default view is "Season": every tracked year laid over one calendar year. "Dates" replays the real timeline.
- Feedback goes to a pre-filled GitHub issue (no backend).
- Colours: land mammals warm, marine animals blue, birds green, with a light and a dark shade for each. A unit test enforces the spacing.

Asked and answered (2026-10-09, "make it a beautiful deep interactive viz"):
- Build all four deep-dive features: follow an animal, linked migration charts, live NASA environment layers, and guided stories.
- Cinematic redesign. Keep the same nine species.

Decided without asking (v2):
- Overlays, all from NASA GIBS with no key:
  - Vegetation (MODIS NDVI monthly, 2000 onward)
  - Sea temperature (GHRSST AVHRR-OI daily, 1981–2020, chosen because it covers the 1990s whale data)
  - Snow (MODIS monthly)
  - Dates outside an archive show the same season in the nearest covered year, with a note in the legend.
- Night shading is seasonal: the sun's latitude is real for the date, but its longitude follows the view so the visible face stays lit.
- Following an animal switches to real dates for that animal's journey, dims the others, and tucks the panel away on screens under 1400 px wide.
- Stories: four to six scenes each, written only from the study abstracts plus numbers computed live from the tracks. Each ends by riding along with the animal that went farthest.
- Species silhouettes from PhyloPic (CC0, public domain or CC BY, credited in the app). Fonts: Inter and Fraunces (Google Fonts). Charts: D3 7 from cdnjs.
- The default theme is now dark, and the light theme is kept.

Asked and answered (2026-10-11, "keep going"):
- Build all four: shareable links, filters by who the animal is, stopovers and resting places, and more migrations.

Decided without asking (v3):
- New migrations, all CC0 from the Movebank Data Repository:
  - pronghorn (Adobe Town, Wyoming/Colorado)
  - elk (Ya Ha Tinda herd, Banff)
  - greater white-fronted goose: the small Alterra study, not the 760 MB LifeTrack one
  - Hudsonian godwit (Chiloé to the Gulf of Mexico)
- The bird and land colour families were re-optimised for 13 species (smallest ΔE 21.9). White stork, osprey and bar-tailed godwit changed shade to make room.
- Who-they-are facets come from each study's reference data, and are shown only if they split the animals into at least two groups of two or more. Tagging sites use the coarsest useful grouping. Stork "handling" separates experimental or relocated birds, which the study itself flags.
- What counts as a stopover:
  - birds: 30 km for 3 days
  - marine animals: 40 km for 7 days
  - land animals: 6 km for 10 days
  - the geolocator godwit: 150 km
- Stopovers are computed at build time on unthinned tracks; up to 40 sites per species.
- Share links live in the URL hash and update automatically. A shared link opens paused. A shared overlay becomes the viewer's overlay setting.
- The elk silhouette is a cow, because every collared elk is female.

Asked and answered (2026-10-11, second "keep going"):
- Build all four: compare & race, human impact layers, the guess-where game, and embed & video.

Decided without asking (v4):
- People overlays are the key-free GIBS layers:
  - Human Footprint 1995–2004
  - GPW population density (nearest of 2000–2020)
  - Black Marble night lights (2012 or 2016)
  - Protected areas aren't available that way, so they're left out.
- Footprint per fix is sampled at build time (zoom-7 tiles, no new dependencies), for land animals and birds only. It is shown as a live readout value, a per-species chart split by group, and footprint overlays in the wildebeest and pronghorn stories.
- Races start each animal on its own day 1, hold up to four racers, and size the race to the field when one track is far longer (with a "Show all days" toggle). Shift-click adds a racer.
- The game has 10 rounds of 30 days each, a minimum move per group so rounds are meaningful, and scoring relative to the move.
- Video is a 12-second clip recorded in the browser: WebM, or MP4 in Safari.
- Embeds use `?embed=1` and autoplay.
- Animal data updates at most 30 times a second.

Asked and answered (2026-10-11, third "keep going"):
- Build speed & accessibility, A year on Earth, and Listen to the migration. Not the installable/offline app.

Decided without asking (v5):
- The All view loads a light `overview.json` (≤ 180 points per animal); full species files load on demand.
- Keyboard keys: , . < > to step time, n/p to pick animals, Enter, r, d, c, l, ? (shown in a dialog).
- Spoken descriptions are computed from the tracks: direction and speed over the last week. They're read on pause, selection, follow and with d. There are no place names, because there's no geocoder.
- Motion setting: Match system / Reduced / Full.
- The tour runs 2 days/s (about 3 minutes), 18-day segments, chosen by a transparent score, captioned only with existing story text or the species blurb, and loops in embeds. It's shareable as `#tour=1`.
- Sound is off by default. Pitch follows latitude (pentatonic; marine low, land middle, birds high) and loudness follows speed relative to the group.
- Frame rate on a real GPU couldn't be measured here (the browser pane stayed hidden), so per-frame CPU time was measured instead.

Asked and answered (2026-10-11, fourth "keep going"):
- Build the Journey atlas, Conditions along the route, Flight altitude in 3D, and a Code health pass.

Decided without asking (v6):
- Conditions: one NASA layer per group, sampled at build time per fix. Land animals get vegetation greenness and marine animals get sea surface temperature. Birds get flight height instead.
- Flight height comes from the white stork study's GPS file (heights recorded per fix). Only fixes taken in flight are kept: steps of 2 h or less, faster than 15 km/h. Two storks qualify (93412A, 54983B); the rest were sampled too sparsely.
- 3D walls are exaggerated ×6 and the button's tooltip says so. Readout numbers are real heights above the ground.
- The atlas uses the overview file and a 110 m land outline. Cards are canvases drawn lazily, not maps. It opens with the **a** key.
- Code health:
  - app.js split into panel, layers, map-input, sharing and ui modules.
  - A review found 12 bugs, all fixed.
  - A dependency-free headless-Chrome smoke test now gates every deploy.

Asked and answered (2026-10-11, fifth "keep going"):
- Build Who passes near me, Wind under their wings, Then vs now, Journey posters, plus more migrations, real-device performance and other languages. ("No, just features" was also ticked; the three extras were taken as wanted.)

Decided without asking (v7):
- New species: steppe eagle, Egyptian vulture, turkey vulture and far eastern curlew. These were the best open GPS studies found that cover new regions. Caribou were rejected because the open data barely moves on a map.
- Bird colours were re-searched for nine birds in the green family, within lightness and saturation limits.
- Wind is ERA5 at 100 m above the ground (Open-Meteo, key-free), the only height available. It is labelled as such.
- Timing uses the date each animal crossed the halfway point of its range. A trend appears only with 8 or more crossings in 3 or more years.
- Who passed near:
  - Place search uses OpenStreetMap Nominatim.
  - Your own location is rounded to about 10 km and never put in links.
  - Passes are measured along lines between fixes, not just at the fixes.
- Posters are a 2400 × 3200 PNG with a clean drawn map rather than satellite imagery.
- Auto quality steps detail down when frames drop, never changes saved settings, and can be turned off.
- Languages are Spanish and French, translated for this project, including stories. Citations stay in English. Gendered phrasing was reworded around animal names.

Asked and answered (2026-10-11, sixth "keep going"):
- Build Journey diary, Barriers and crossings, and This week in migration. Just features.

Decided without asking (v8):
- Place names come from Natural Earth offline (towns, provinces, countries, seas, deserts, ranges, lakes, all public domain and translated), not a geocoding service, because there are thousands of lookups.
- Diaries are generated from each track:
  - first and last record
  - the longest stays (merged when back-to-back at the same spot)
  - crossings, the fastest day, farthest north and south, and distance milestones
- A crossing needs a fix inside the barrier or a 600 km leg, so straight lines clipping a coast don't count. It must also be at least 150 km and take no more than 45 days. Seas count for birds only.
- This week uses half-month bins from every tracked year. The globe now opens on today's time of year.
- The poster button became a download icon to make room in the readout header.

CHANGELOG:

- 2026-10-09 — created
- 2026-09-15 — added meta-instruction: built-out applications include a small feedback tab
- 2026-09-15 — added meta-instruction: no "Claude" attribution in commits, PRs, or branches
- 2026-09-16 — added meta-instruction: always include a README when adding to GitHub
- 2026-09-16 — changed meta-instruction: ask clarifying questions in the question widget
- 2026-09-17 — added meta-instructions: Claude never a contributor; never commit .claude/
- 2026-09-26 — compressed the meta-instructions and every field prompt; git rules moved to the global instruction file
- 2026-09-27 — added meta-instruction: applications are built as a Mac app first, then a website
- 2026-09-28 — folded inputs, instructions, constraints, deliverables and done criteria into one free-form CONTEXT
- 2026-09-28 — changed meta-instruction: a README on GitHub always includes a visual
- 2026-09-28 — added meta-instruction: name things like a person would, never snake_case
- 2026-09-28 — changed meta-instruction: README leads with visuals; instructions live in a linked guide
- 2026-09-28 — changed meta-instruction: README is visuals and links; details in docs/INSTRUCTIONS.md and docs/FILE-STRUCTURE.md
- 2026-09-29 — changed meta-instruction: GitHub repo names have no "_" or "-"
- 2026-10-02 — added a DELIVERABLES field after CONTEXT
- 2026-10-02 — added meta-instruction: every project has a system design doc at docs/SYSTEM-DESIGN.md
- 2026-10-05 — added meta-instruction: applications include a settings button or tab
- 2026-10-08 — added meta-instruction: color-code tags by similarity (related share a hue family, each distinct)
- 2026-10-09 — built v1: data pipeline from the Movebank Data Repository (9 migrations), a 3D globe site with Season/Dates playback, Settings (⌘,), a feedback tab, tests, docs, and GitHub Pages deploy
- 2026-10-09 — v2: cinematic redesign (glowing trails, starfield, seasonal day/night, silhouettes, dark glass UI); follow-an-animal mode with live readout and journey profile; linked charts (migration calendar, brushable latitude chart, monthly and per-animal distance); live NASA GIBS layers (vegetation, sea temperature, snow); guided stories for all nine species; 40 tests; docs updated
- 2026-10-11 — v3: shareable links (URL hash, Share button); who-they-are filters and colour-by from study reference data; stopover detection, stopover rings, a 'Places they stayed' chart and 'staying put' in the readout; four more migrations (pronghorn, elk, white-fronted goose, Hudsonian godwit) with stories and silhouettes; palette re-optimised for 13 species; 56 tests
- 2026-10-11 — v4: compare & race (split screen, leaderboard, distance chart); human impact layers (footprint, population, night lights) plus footprint per fix in the readout and charts; guess-where game; embed mode and 12-second video export from the Share menu; 61 tests
- 2026-10-11 — v5: faster first load (overview file, on-demand species); keyboard control, spoken descriptions, reduced-motion setting, shortcuts dialog; A year on Earth guided tour; Listen to the migration (Web Audio sonification); 63 tests
- 2026-10-11 — v6: journey atlas (a small map of every animal, filter, sort, search); conditions along the route (NASA greenness or sea temperature per fix: readout, profile, monthly chart); white stork flight heights with a 3D curtain close-up; code health (app.js split into modules, 12 review fixes, browser smoke test in CI); 72 tests
- 2026-10-11 — v7: who passed near (place search or your location); wind along bird routes and 'Faster with the wind?'; 'Then vs now' migration timing by year; journey posters; four more migrations (steppe eagle, Egyptian vulture, turkey vulture, far eastern curlew); auto quality and a frame-rate meter; Spanish and French
- 2026-10-11 — v8: journey diary for every animal; barriers and crossings (seas, deserts, mountains) with a chart and globe highlight; named stopover sites; This week in migration, opening on today's date
- 2026-11-09 — updated the meta-instructions to the current meta doc
