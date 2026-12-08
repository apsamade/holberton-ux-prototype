# Spotify UX Case Study — Helping Alex Find Focus Music
Empathizing with Alex, a student struggling to find focus music

## 📖 Introduction
As part of a UX research exercise, I was asked to explore the challenge: "Improve how Spotify users find music to listen to." The UX Research team provided three personas representing different user needs. I chose to focus on Alex, a student looking for music to help him study.
This post documents the project in 3 parts:

- Part 1 — Research ✅
- Part 2 — Prototype ✅ (Figma mockups + clickable prototype)
- Part 3 — Validate ✅ (persona-based walkthrough of the prototype, iteration 2 built with the fixes; real user test kit ready)

## 🧭 Overview
**Product:** Spotify, desktop app. Spotify is great at recommending music based on what you already like, but finding music *for an activity* (studying, focusing) still relies on guessing from playlist titles.

**Problem:** the business wants users to stream more content. The research team framed the challenge as *“Improve how Spotify users find music to listen to.”*

**User & audience:** Alex, a 28-year-old student who studies about 3 hours every evening and needs music without lyrics and with a motivating tempo. He stands for the large group of people who use music as a background for focus (students, developers, remote workers).

## 👥 Roles & Responsibilities
- **Me:** UX research (journey walkthrough, opportunities), ideation, storyboard, high-fidelity mockups, interactive prototype and this write-up.
- **Fellow students:** challenged my ideas during the group discussion in Part 1 and are invited to the remote user test that follows Part 3.
- **Provided by the brief:** the three personas and their user journey maps (Holberton UX research materials).

## 📏 Scope & Constraints
- **Platform:** desktop app only (the mobile layout is kept in mind but not prototyped).
- **No access to Spotify's data or code:** the tempo, energy and duration values shown in the mockups are realistic examples, not real Spotify data. Spotify does compute audio features such as tempo, energy and instrumentalness for its tracks, which is what would make the badges feasible.
- **Tools:** Figma for mockups and prototype; no development.
- **Time:** a short school project split into three parts (Research, Prototype, Validate), so the goal is one well-tested idea rather than a full redesign.

---

# Part 1 — Research

## 👤 The Persona: Alex

![Capture d'écran 2026-04-24 124147](<./images/Capture d'écran 2026-04-24 124147.png>)

**Alex — 28 yo, Seattle, WA**

- Student at Seattle University
- Music expertise: 2/3 · Software expertise: 3/3
- Lives in a dorm with a noisy roommate
- Studies ~3 hours per evening
- Recently bought noise-canceling headphones
- Gets distracted by song lyrics while studying
- Mellow music makes him feel sad → needs a motivating tempo

**Alex's goal**
Find a lyrics-free playlist with a good tempo in under 2 minutes to focus while studying.

---

## 🗺️ The User Journey Map

![Capture d'écran 2026-04-24 124401](<./images/Capture d'écran 2026-04-24 124401.png>)

The journey is split into 3 phases: Inquire → Compare → Decide, with pain points identified by the research team on the search results page and playlist selection steps.

---

## 🚶 Walking in Alex's Shoes
To understand Alex's experience, I reproduced his journey on the Spotify desktop app, step by step, setting aside my own habits.

**Context of the simulation:**
- 9pm, simulating a study session
- Noise-canceling headphones on
- Goal: find the right playlist in under 2 minutes

---

### Step 1 — Landing on Home

![Capture d'écran 2026-04-24 124609](<./images/Capture d'écran 2026-04-24 124609.png>)

I open Spotify. The Home screen shows "Made For You" recommendations, recently played items, and editorial carousels.

**Thinking:** "None of this tells me what's good for studying."
**Feeling:** 😐 unsure

⚠️ **Pain point:** Home is optimized for casual listening, not task-oriented use cases like studying.

---

### Step 2 — Hesitating between Browse and Search

![Capture d'écran 2026-04-24 124932](<./images/Capture d'écran 2026-04-24 124932.png>)

I hover over the left nav. "Browse" is no longer a dedicated tab — it's merged into Search.

**Thinking:** "Ok, Search it is."
**Feeling:** 😐 unsure → 🙂 confident

⚠️ **Pain point:** Entry points for intentional, activity-based discovery are not obvious.

---

### Step 3 — Typing "electro focus" in the search bar

![Capture d'écran 2026-04-24 125126](<./images/Capture d'écran 2026-04-24 125126.png>)

I type electro focus. Autocomplete suggests mostly songs and artists — no mood or activity-based suggestions.

**Thinking:** "This is gonna be easy."
**Feeling:** 🙂 confident

⚠️ **Pain point:** Search autocomplete doesn't propose activity/mood queries.

---

### Step 4 — Staring at the results page

![Capture d'écran 2026-04-24 125240](<./images/Capture d'écran 2026-04-24 125240.png>)

Results are ordered: Top Result → Songs → Artists → Albums → Playlists (far down the page).

**Thinking:** "Where are the playlists? I searched for a vibe, not a song."
**Feeling:** 😞 disappointed

⚠️ **Pain point:** Results hierarchy prioritizes Songs/Albums over Playlists, even for activity-based queries.

---

### Step 5 — Scrolling down to find playlists

![Capture d'écran 2026-04-24 125404](<./images/Capture d'écran 2026-04-24 125404.png>)

Only 3 playlists are visible by default.

**Thinking:** "3 results? That's it?"
**Feeling:** 😞 disappointed

⚠️ **Pain point:** Truncated playlist section forces extra navigation.

---

### Step 6 — Clicking "See all"

![Capture d'écran 2026-04-24 125458](<./images/Capture d'écran 2026-04-24 125458.png>)

Full grid appears.

**Thinking:** "Oh, there are more."
**Feeling:** 😌 relieved

---

### Step 7 — Reading playlist titles one by one

![Capture d'écran 2026-04-24 125458](<./images/Capture d'écran 2026-04-24 125458.png>)

I read titles: "Electronic Focus", "Deep Focus", "Chill Electronic", "Electro Mix"…
None of them tell me:
- If there are lyrics
- The tempo / BPM
- The energy level
- The overall mood

**Thinking:** "Why is this so difficult?! I'd have to click every single one."
**Feeling:** 😫 overwhelmed

⚠️ **Pain point (major):** Playlist titles carry no information about musical attributes.

---

### Step 8 — Opening a random playlist and previewing

![Capture d'écran 2026-04-24 130949](<./images/Capture d'écran 2026-04-24 130949.png>)

I click "Deep Focus". First track = present memory. Too slow.

**Thinking:** "This is not what I'm looking for."
**Feeling:** 😤 frustrated

⚠️ **Pain point:** No way to preview a playlist's overall vibe without manually playing tracks.

---

### Step 9 — Giving up and compromising

![Capture d'écran 2026-04-24 130949](<./images/Capture d'écran 2026-04-24 130949.png>)

After ~5 minutes of opening and closing playlists, I settle on one that's "good enough".

**Thinking:** "This one will do."
**Feeling:** 😮‍💨 exhausted

⚠️ **Pain point:** The cost of continuing the search outweighs the benefit → the user settles. The <2 min goal is completely missed.

---

## 📝 My Notes & Sketches

![rn_image_picker_lib_temp_25422004-6968-4b55-bedb-6bb3fe1b15c0](<./images/rn_image_picker_lib_temp_25422004-6968-4b55-bedb-6bb3fe1b15c0.webp>)

![rn_image_picker_lib_temp_1aaa54c8-f6a3-4af1-a9f7-90780f85f9fc](<./images/rn_image_picker_lib_temp_1aaa54c8-f6a3-4af1-a9f7-90780f85f9fc.webp>)

---

## 💡 Opportunities for Improvement
From the journey simulation, I identified 8 opportunities:

1. **Activity-first entry point on Home** — surface rows like "Focus", "Study", "Deep work" based on context (time of day, history).
2. **Smart autocomplete** — suggest mood/activity queries ("focus", "no lyrics", "instrumental study") as the user types.
3. **Intent-aware results hierarchy** — when the query signals an activity or vibe, prioritize Playlists above Songs/Albums.
4. **Playlist metadata badges** — display `Instrumental · ~120 BPM · High energy · 2h30` directly on the playlist card.
5. **Audio preview on hover** — a 10-second sample of the playlist's overall sound without opening it.
6. **Filter panel on search results** — tempo range, with/without lyrics, mood, energy, duration.
7. **Negative filters** — exclude lyrics, exclude slow tracks (`-slow`, `-vocals`).
8. **"Still searching?" smart rescue** — after 2 minutes without playing anything, offer a curated playlist matching detected intent.

---

## 🧭 Problem Statement

> Alex, a focused student, needs to find a lyrics-free playlist with an energetic tempo in under 2 minutes — because Spotify's search surfaces results by type (songs, albums, playlists) rather than by musical attributes (tempo, vocals, energy), forcing him to manually open and sample playlists one by one until he gives up and settles.

---

## ✏️ Ideation: Sketching Solutions

After identifying the opportunities, I ran a divergent brainstorming session.
The goal: generate as many ideas as possible — good, bad, and worst — without judgment.

![Capture d'écran 2026-04-24 143634](<./images/Capture d'écran 2026-04-24 143634.png>)

![Capture d'écran 2026-04-24 143649](<./images/Capture d'écran 2026-04-24 143649.png>)

From these 15+ ideas, I selected the most promising ones to prototype in Part 2.

---

## 🎯 Decide: Choosing the Idea to Explore

After presenting my ideas to the group, we discussed the pros and cons of each solution to determine which one best addresses Alex's pain points.

### All Ideas — Pros & Cons

| # | Idea | Pros | Cons |
|---|------|------|------|
| 1 | Filter panel (BPM, lyrics, energy) | Direct control, familiar UI pattern | Requires user to know exact values |
| 2 | Metadata badges on cards | Instant visibility, no extra clicks | Screen clutter, info overload risk |
| 3 | Hover = 10s preview | Quick audio feedback | Not mobile-friendly, requires patience |
| 4 | Smart autocomplete | Reduces typing, suggests intent | Depends on NLP accuracy |
| 5 | Home row "Focus / Study" | Contextual, zero search needed | May feel intrusive / too personalized |
| 6 | Mood wheel (Energy × Tempo) | Visual, intuitive | Learning curve, unfamiliar UI |
| 7 | "Study Mode" button | One-click solution | Too opinionated, no customization |
| 8 | Timer-based playlist | Matches study sessions | Complex to implement |
| 9 | Voice command | Hands-free | Privacy concerns, noisy environments |
| 10 | Activity onboarding | Personalized from start | Friction at signup |
| 11 | Negative search (-lyrics) | Power user feature | Not discoverable |
| 12 | Smart rescue after 2min | Proactive help | May feel intrusive |
| 13 | ❌ Spotify picks, no control | — | No user agency |
| 14 | ❌ 20-question form | — | Too much friction |
| 15 | ❌ Voice coach between songs | — | Annoying, breaks focus |

### Chosen Solution

![Capture d'écran 2026-04-24 144633](<./images/Capture d'écran 2026-04-24 144633.png>)

### Why I Chose This Idea

I decided to combine **#1 Filter Panel** and **#2 Metadata Badges** because together they address Alex's core pain points:

**Direct response to the main frustration:**
Alex's biggest problem is that playlist titles carry no useful information (tempo, lyrics, energy). Metadata badges solve this instantly — he can scan playlists at a glance without opening each one.

**User control without guessing:**
The filter panel lets Alex set his preferences upfront (no lyrics, high energy, 120+ BPM) instead of relying on Spotify's algorithm or trial-and-error sampling.

**Complementary solutions:**
- Badges = passive information (see attributes without acting)
- Filters = active control (narrow down results intentionally)

Together, they reduce the search time from 5+ minutes to potentially under 2 minutes — matching Alex's goal.

**Feasibility:**
Both solutions use familiar UI patterns (badges, sliders, checkboxes) that are easy to prototype in Figma and wouldn't require users to learn new interactions.

**Why not the others?**
- Hover preview (#3) is not mobile-friendly
- Voice command (#9) has privacy concerns in a dorm setting
- Study Mode (#7) is too opinionated — Alex wants control, not a "trust us" approach
- The "worst ideas" (13-15) were intentionally bad to push creative thinking

---

# Part 2 — Prototype

## 🎬 From Insights to Pixels
With Alex's problem and the chosen direction in mind (**Filter Panel + Metadata Badges**), Part 2 is about making the solution real enough to put in front of users in Part 3.

My approach:
1. **Storyboard** the new user flow as quick low-fi sketches: fast, cheap, throwaway.
2. **High-fidelity mockups** in Figma, in the look and feel of the Spotify desktop app (dark theme, left library, bottom player bar) so testers judge the idea and not an unfamiliar UI.
3. **Wire it up** into an interactive, clickable prototype that follows Alex's path from Home to Play.

## 🔗 Figma Links

- **Pixel-perfect mockups (Figma file, view only):** https://www.figma.com/design/5qmQEbGvEVzZ0JribbTIvT/Spotify-UX-Case-Study-%E2%80%93-Alex-Focus-Search--Prototype-?node-id=0-1
- **Interactive prototype (clickable):** https://www.figma.com/proto/5qmQEbGvEVzZ0JribbTIvT/Spotify-UX-Case-Study-%E2%80%93-Alex-Focus-Search--Prototype-?node-id=6-461&starting-point-node-id=6-461&scaling=scale-down&content-scaling=fixed
- **Storyboard (Figma page):** https://www.figma.com/design/5qmQEbGvEVzZ0JribbTIvT/Spotify-UX-Case-Study-%E2%80%93-Alex-Focus-Search--Prototype-?node-id=3-246

> How to try it: open the prototype link, then click the **search bar** → the **“focus · instrumental”** suggestion → the **No lyrics** switch → the **Electro Focus Flow** card → the green **Play** button. On the filtered results you can also open the **Length** dropdown to see the empty state.

---

## 🗒️ Storyboard: The New User Flow

Before building screens, I sketched the happy path as six low-fi panels to check that the flow solves Alex's problem end to end.

![Storyboard — the new flow in six low-fi panels](./images/storyboard-flow.png)

1. **Study time, 9 pm:** Alex sits down to study and wants upbeat music without lyrics, fast.
2. **Types “focus”:** search suggests activities & moods first; “focus · instrumental” is one click away.
3. **Filters on top:** playlists come first and a filter bar sits above the results (No lyrics, Tempo, Energy, Length).
4. **Scan the badges:** each card shows vocals · BPM · energy · length, so Alex rules out playlists without opening them.
5. **Open & play:** the playlist header repeats the badges; one click on Play.
6. **Back to studying:** the goal to validate in Part 3 is search → play in under 2 minutes.

**The redesigned flow: 5 clicks instead of the 9 painful steps of Part 1.**

---

## 🗂️ Information Architecture: What Changes on the Results Page

The storyboard panels also served as my low-fi wireframes: they fixed *what* goes on each screen before I worked on *how* it looks. The biggest change is the order of the search results when the query describes an activity or a mood.

| | Today (Part 1 walkthrough) | Redesign (activity or mood query) |
|---|---|---|
| 1 | Top result | Tabs, with **Playlists** selected |
| 2 | Songs | **Filter panel**: No lyrics · Tempo · Energy · Length |
| 3 | Artists | Active filter chips + Clear all |
| 4 | Albums | **Playlists grid with badges** (vocals · BPM · energy · length) |
| 5 | Playlists (3 visible, then “See all”) | Songs, artists and albums stay one tab away |

**User flow (happy path):**
`Home` → `Search: “focus”` → `Suggestion: focus · instrumental` → `Playlist results + filters` → `No lyrics / 110–140 BPM / High energy` → `Playlist page` → `Play`

**Alternative path:** too many filters → **empty state** → remove one filter → back to the results.

---

## 🧩 Key Screens in the Prototype

### Screen 1 — Home
Unchanged on purpose: Alex starts where he always starts. The only entry point he needs is the search bar.

![Home](./images/mockup-01-home.png)

### Screen 2 — Smart autocomplete
As soon as Alex types “focus”, the dropdown puts **Activities & moods** above the usual text suggestions. Each suggestion says it leads to **Playlists**, and a tip introduces the filters.

![Smart autocomplete](./images/mockup-02-autocomplete.png)

### Screen 3 — Results page with the filter panel
Because the query is an activity, **Playlists** is the selected tab. The filter panel is visible above the fold: **No lyrics** switch, **Tempo** range slider (BPM), **Energy** segmented control and a **Length** dropdown. Every card already shows its badges, so Alex can see that “Deep Focus” has vocals and a slow tempo.

![Results with filter panel](./images/mockup-03-filters.png)

### Screen 4 — Filtered results with metadata badges
Alex switches on **No lyrics**, sets the tempo to 110–140 BPM and picks **High** energy (in the prototype, one click on the switch jumps to this state). Active filters appear as removable chips with **Clear all**. Every remaining card reads `Instrumental · ~124 BPM · High energy · 3 h 05`.

![Filtered results with badges](./images/mockup-04-badges.png)

### Screen 5 — Playlist page
The playlist header repeats the badges, and the track list gets **Tempo** and **Vocals** columns, so Alex can confirm his choice before pressing Play.

![Playlist page](./images/mockup-05-playlist.png)

### Screen 6 — Now playing
Play → the first track starts and the player bar updates. Alex is back to studying.

![Now playing](./images/mockup-06-playing.png)

### Screen 7 — Empty state
If the filters are too strict (here: longer than 5 h), the page explains why there are no results and offers to remove the last filter or clear them all, instead of leaving a blank page.

![Empty state](./images/mockup-07-empty.png)

---

## 🎨 Design Decisions

**Look like the real product**
The mockups follow the current Spotify desktop app, rebuilt from my own screenshots of the app: Home button and search bar centred in the top bar, full-height “Your Library” panel with Create, result tabs (All, Playlists, Songs, Albums, Genres & Moods…), bottom player, dark theme and green accent. Testers in Part 3 should react to the new patterns, not to an unfamiliar interface.

**Badges, not labels**
Pill-shaped badges read as attributes, not copy. Each type has its own colour dot (green = vocals, blue = tempo, orange = energy, purple = length); a red dot flags vocals, which is the first thing Alex wants to exclude.

**Filters above the fold, not behind a button**
Hiding filters behind a “Filter” button would bury the very feature that solves Alex's problem. Keeping them visible signals “you can control this” the moment results load.

**Plain words over music jargon**
“No lyrics” instead of “instrumentalness”, “High energy” instead of a 0–1 score. BPM is the only technical value, and it comes with a slider so users never have to type a number.

**No new navigation**
I deliberately did **not** add a “Study Mode” or a separate “Focus” tab. Alex already knows how to use Search; the redesign makes Search smarter. Lower learning cost = higher adoption.

**Reusable components**
The playlist card and the badge are Figma components (title, description, badge labels and “show badges” are component properties), so the same card is used on Home (without badges) and in search results (with badges).

**Mobile considered, desktop prioritized**
The brief targets the desktop app. On a narrow screen the filter panel would collapse into a horizontal row of chips (kept in mind, not in scope to prototype).

---

## 📚 Key Learnings from Part 2

- **Sketch before pixels.** The storyboard showed that the empty state was missing: with several filters on, Alex can end up with zero results. I added screen 7 before building anything in high fidelity.
- **Reuse what users already know.** Badges and filters are familiar patterns, so the prototype only adds information and does not ask the user to learn a new way of searching.
- **A prototype is a set of hypotheses.** Every design decision above is a bet that has to be checked with real people, which is the job of Part 3.

## 🧪 What I Want to Validate in Part 3

The prototype is built around assumptions that need testing with real users:

1. **Do users understand the badges at a glance?** Are `~120 BPM` and `Instrumental` meaningful to a non-music-expert like Alex?
2. **Are the filters discoverable and used?** Or do users scroll past them?
3. **Does the new flow actually beat 2 minutes?** Measured time from search to play.
4. **Is putting playlists first disorienting** for users who *do* want a specific song?

These hypotheses become the test plan for Part 3 — Validate.

---

# Part 3 — Validate

## 🔍 Method: a Persona-Based Walkthrough
**Honest note first:** this round is an **expert review, not a user test**. No real participants took part. I walked through the clickable Figma prototype in the browser five times, once per persona, and acted the way each of them would: what they look at first, what they click, where they expect something to happen. Every observation below comes from actually clicking the prototype. There are no invented quotes, ratings or timings.

For each persona I noted:
- the **path** they would take and whether the prototype lets them finish the task;
- the **friction points**, checked against Nielsen's usability heuristics;
- what it says about the **four hypotheses** from Part 2.

**The task**, the same for everyone (it is also the scenario of the real user test):
> *It's 9 pm, you need to study and your flatmate is being noisy. Find a playlist with **no lyrics** that is **upbeat enough** to keep you going, and start it.*

**The five personas:**

| # | Persona | Who they are | Why they are in the test |
|---|---|---|---|
| 1 | **Alex** | The student from Part 1, uses Search every evening | The primary persona: does the happy path work? |
| 2 | **Inès** | A fast scanner who reads cards before touching any control | Do the badges alone let people choose? |
| 3 | **Karim** | Wants one precise track, not a mood | Hypothesis 4: is “playlists first” in the way? |
| 4 | **Lina** | Not a music person, French is her first language | Hypothesis 1: is the badge vocabulary clear? |
| 5 | **Hugo** | Never searches, browses Home and takes the most literal option | Does the solution reach people who don't search the way I expected? |

---

## 🚶 Walkthroughs

### Persona 1 — Alex, the searcher ✅
Alex clicks the search bar and the autocomplete opens with **Activities & moods** suggestions. He picks *focus · instrumental*. The results open on the **Playlists** tab with the filter panel above the fold, he switches **No lyrics** on, opens **Electro Focus Flow**, checks the Tempo and Vocals columns and presses **Play**.

![Filtered results](./images/mockup-04-badges.png)

- **Result:** task completed in **5 clicks and no typing** (search → suggestion → No lyrics → card → Play). In Part 1 the same task took him 9 steps and ended in a compromise.
- **Friction:** switching **No lyrics** on also sets **Tempo 110–140 BPM** and **High energy**. The chips under the panel show it, but Alex asked for one filter and got three. This breaks *user control and freedom*: a toggle should do what its label says.
- **Hypothesis 2 (filters):** supported for this persona. The switch is visible without scrolling and its label matches his words (“no lyrics”).

### Persona 2 — Inès, the scanner ⚠️ dead end
Inès ignores the filters and reads the cards on the first results page. The badges do their job: she spots **Electro Focus Flow** (Instrumental · ~124 BPM · High energy) and **Brain Food** (Instrumental · ~128 BPM · High energy) as the right ones, and rules out **Deep Focus** (Some vocals · ~70 BPM).

![Results with badges, before filtering](./images/mockup-03-filters.png)

- **Result:** she clicks **Electro Focus Flow** straight away… and **nothing happens**. In the prototype only the No lyrics switch leads forward, so the fastest user is the one who gets stuck. After filtering, **Brain Food** is still not clickable either.
- **What it means:** this is a **prototype flaw, not a design flaw**, but it would ruin a real test session. It is also good news for **hypothesis 1**: the badges were enough to choose without any filter.

### Persona 3 — Karim, looking for one track ❓ not testable
Karim wants a precise song. He clicks the search bar to type its title, but the field fills in with “focus” and only offers mood suggestions.

![Autocomplete](./images/mockup-02-autocomplete.png)

- **Result:** he cannot type his own query, and the **Songs** tab does not respond, so the prototype has no path for him.
- **What it means:** **hypothesis 4 (playlists first) cannot be validated with this prototype.** The design rule still needs writing down: the results page should switch to the **Playlists** tab only when the query is an activity or mood (“focus”, “study”, “workout”), and stay on **All** with the top track first for a title or an artist.

### Persona 4 — Lina, not a music person ⚠️ partial
Lina follows the same path as Alex, and reads the badges carefully because she is not sure what she is looking for.

- **Clear for her:** *Instrumental* (it is the same word in French) and *High energy*.
- **Not clear:** *~124 BPM*. She has no idea whether 124 is slow or fast, so the number does not help her choose between 118 and 132. The Tempo slider shows a range in BPM with no hint either. *Some vocals* versus *Vocals* is also ambiguous: how much is “some”?
- **Readability:** the badges use very small text inside a dark pill and sit four in a row under each card. They are readable on a laptop screen, but they are the smallest text on the page while carrying the most useful information.
- **Hypothesis 1 (badges understood):** **partly supported.** Words work, numbers don't. This matches the Part 2 decision “plain words over music jargon”: BPM was the one exception, and it is the one that fails.

### Persona 5 — Hugo, the browser ❌ not reached
Hugo starts from Home. **Lo-fi Beats** and **Peaceful Piano** are right there on the first screen, and he clicks them: nothing happens. When he does use search, he picks the suggestion that matches the task word for word, **study music · no lyrics**: nothing happens either. Only *focus · instrumental* is linked.

![Home](./images/mockup-01-home.png)

- **Result:** without help, Hugo never reaches the filters or the badges.
- **What it means:** the redesign only lives on the search results page, so people who browse never see it. Badges on Home cards and on library items would reach them. In the prototype, every suggestion that matches the task should lead to the results page.

### Also checked
- **Empty state (screen 7):** choosing a length makes the results drop to zero, and the page says why and offers **Remove “Longer than 5 h”** and **Clear all filters**. Both work, and this is the best-handled moment of the prototype (*help users recover from errors*). One catch: the Length dropdown jumps straight to “Longer than 5 h” without showing its options.
- **Inert controls:** the Energy segments, the Tempo slider, the Songs tab and the Play button of the bottom player do nothing. Each one is a place where a real tester could get stuck and blame themselves.

---

## 📊 Results Against the Part 2 Hypotheses

| # | Hypothesis | Verdict | Evidence |
|---|---|---|---|
| 1 | Users understand the badges at a glance | 🟡 **Partly** | *Instrumental* and *High energy* are clear; *~124 BPM* and *Some vocals* are not (Inès, Lina) |
| 2 | The filters are discoverable and used | 🟢 **Yes, with a fix** | Visible above the fold with plain labels (Alex); but No lyrics silently adds two more filters |
| 3 | The new flow beats 2 minutes | 🟢 **Likely** | The happy path is 5 clicks with no typing. Not timed: only real users can confirm the 2-minute goal |
| 4 | Playlists first doesn't disturb song seekers | ⚪ **Not testable** | No free typing and no Songs path in the prototype (Karim) |

**Outcome: partial success.** The core idea holds: badges and a visible No lyrics filter turn a 9-step guessing game into a 5-click flow, and they even let a fast reader choose without filtering. But the prototype only supports one exact path. Three of the five personas hit a dead end, and that would make a real user test measure the prototype's gaps instead of the design.

---

## 🔁 Changes for Iteration 2

| Priority | Change | Fixes |
|---|---|---|
| 1 | Make **every result card clickable**, before and after filtering | Inès's dead end |
| 2 | **No lyrics only sets Vocals**; Tempo and Energy stay untouched until the user changes them | Hidden filters (Alex) |
| 3 | Link **every relevant suggestion** (*study music · no lyrics*, *focus · electronic*…) and the Home tiles | Hugo never reaching the results |
| 4 | Translate tempo into words: **“Upbeat · ~124 BPM”**, with *Calm / Steady / Upbeat / Fast* on the slider | BPM jargon (Lina) |
| 5 | Larger badge text, and **“Mostly instrumental”** instead of *Some vocals* | Readability and ambiguity (Lina) |
| 6 | Add a **title query path** (e.g. typing an artist) that keeps the All tab and shows the top song first | Hypothesis 4 (Karim) |
| 7 | Wire up the Energy segments, the Songs tab and the bottom Play button | Inert controls |

---

## 🛠️ Iteration 2 — the Prototype with the Fixes
I rebuilt the prototype in a copy of the Part 2 file, so version 1 stays available for comparison.

- **Figma file (v2):** https://www.figma.com/design/wh68ECh8jRzcrib4aofIYQ/Spotify-UX-Case-Study-%E2%80%93-Alex-Focus-Search--Prototype-v2-?node-id=0-1
- **Interactive prototype (v2):** https://www.figma.com/proto/wh68ECh8jRzcrib4aofIYQ/Spotify-UX-Case-Study-%E2%80%93-Alex-Focus-Search--Prototype-v2-?node-id=6-461&starting-point-node-id=6-461&scaling=scale-down&content-scaling=fixed

| # | Change | How it looks in v2 |
|---|---|---|
| 1 | Every result card is clickable | Each of the 12 playlists now has its own page and its own “now playing” screen, with its own cover, badges and tracks. Every visible card, in every filter state, opens its page. |
| 2 | No lyrics only sets Vocals | The filters are independent. Switching No lyrics on or off, picking **High** energy or **Upbeat** tempo gives one of 8 result screens, each showing only the playlists that match. Each active filter has a chip you can remove, and **Clear all** resets everything. |
| 3 | Suggestions and Home tiles linked | All six autocomplete suggestions lead to results (*study music · no lyrics* opens the No lyrics results, *deep work · upbeat* the Upbeat ones). The Lo-fi Beats and Peaceful Piano tiles and library rows open their playlists. |
| 4 | Tempo in words | The BPM slider became a segmented control: *Any / Calm / Steady / Upbeat / Fast*, with a hint “Upbeat = 110–129 BPM”. Badges and track lists read “Upbeat · 124 BPM”. |
| 5 | Readable badges | Badge text is now 12 px with a larger colour dot and more padding, and *Some vocals* became **Mostly instrumental**. |
| 6 | A title query path | Clicking the search bar now shows recent searches. *neon circuit* opens a song result on the **All** tab: the top song with its badges and a Play button, the matching songs, and the playlists it is featured in. |
| 7 | Inert controls wired | Energy segments, the **Songs** tab (a song list you can play), the length menu (*Any length* / *Longer than 5 h* → empty state), and the Play button in the bottom player bar all work. |

### Screens

| | |
|---|---|
| ![Home](images/v2-01-home.png) **01 – Home** | ![Search opened](images/v2-02a-search-opened.png) **02a – Search opened (recent searches)** |
| ![Autocomplete](images/v2-02-autocomplete.png) **02 – Smart autocomplete** | ![Results, no filter](images/v2-03-results-no-filter.png) **03 – Results, no filter (12 playlists)** |
| ![No lyrics](images/v2-03-results-no-lyrics.png) **03 – No lyrics only** | ![No lyrics and Upbeat](images/v2-03-results-no-lyrics-upbeat.png) **03 – No lyrics + Upbeat** |
| ![Length menu](images/v2-03-length-menu.png) **03 – Length menu** | ![Empty state](images/v2-07-empty.png) **07 – Empty state** |
| ![Playlist page](images/v2-05-playlist.png) **05 – Playlist page** | ![Now playing](images/v2-06-playing.png) **06 – Now playing** |
| ![Song result](images/v2-08-song-result.png) **08 – Song result “neon circuit”** | ![Songs tab](images/v2-09-songs-tab.png) **09 – Songs tab** |

> How to try v2: click the **search bar** → **focus** → **deep work · upbeat** → switch **No lyrics** on → pick **High** energy → open the **Length** menu → **Longer than 5 h** → **Remove** → open any card → **Play**. Second path: search bar → **neon circuit** → **Play** on the top result.

**What v2 still does not do:** only the values the test needs are wired (*Any* and *Upbeat* for tempo, *Any* and *High* for energy). *Calm*, *Steady*, *Fast*, *Low* and *Medium* are shown but not linked. Typing is simulated with the suggestion and recent-search rows.

---

## 🧪 Next: the Real User Test
A walkthrough finds broken paths. It cannot tell how real people feel or how long they really take. The kit for five remote testers from other teams is ready: [a short Google Form](https://docs.google.com/forms/d/e/1FAIpQLSc-dlXLWIuL-VfDcs-xmFRgIzJHRPovuMkZAlozpI1ZV_bdSg/viewform) that links to the prototype, gives the same task and asks the four hypothesis questions (success, time, badges, filters, ease from 1 to 5, song seekers). Testers tick a consent box before being quoted. I will run it on iteration 2, so that the people's time goes into testing the design, not the gaps in the prototype.

---

## 📚 Key Learnings
- **Walk the prototype as someone else.** I knew the happy path by heart, so I never clicked the cards on the first results page. Playing a fast scanner found the worst dead end in a minute.
- **Words beat numbers.** Every badge written in plain words worked; the only number (BPM) was the one that confused.
- **A filter must do exactly what its label says.** Pre-setting tempo and energy felt helpful when I designed it, but it takes control away from the user.
- **A prototype limits what you can learn.** Hypothesis 4 could not be tested because the prototype had no path for it. Plan the paths for each hypothesis before building the screens.
- **Be honest about the evidence.** A persona walkthrough is a cheap and fast first filter, not a replacement for real users. The verdicts above are a starting point for the user test.
