# Spotify UX Case Study — Helping Alex Find Focus Music
Empathizing with Alex, a student struggling to find focus music

## 📖 Introduction
As part of a UX research exercise, I was asked to explore the challenge: "Improve how Spotify users find music to listen to." The UX Research team provided three personas representing different user needs. I chose to focus on Alex, a student looking for music to help him study.
This post documents the project in 3 parts:

- Part 1 — Research ✅
- Part 2 — Prototype ✅ (current, Figma mockups + clickable prototype)
- Part 3 — Validate (next)

## 🧭 Overview
**Product:** Spotify, desktop app. Spotify is great at recommending music based on what you already like, but finding music *for an activity* (studying, focusing) still relies on guessing from playlist titles.

**Problem:** the business wants users to stream more content. The research team framed the challenge as *“Improve how Spotify users find music to listen to.”*

**User & audience:** Alex, a 28-year-old student who studies about 3 hours every evening and needs music without lyrics and with a motivating tempo. He stands for the large group of people who use music as a background for focus (students, developers, remote workers).

## 👥 Roles & Responsibilities
- **Me:** UX research (journey walkthrough, opportunities), ideation, storyboard, high-fidelity mockups, interactive prototype and this write-up.
- **Fellow students:** challenged my ideas during the group discussion in Part 1 and will be the test participants in Part 3.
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

## 🔜 Next Steps
In **Part 3 — Validate**, I'll put this prototype in front of five people from other teams, run usability tests on the happy path, and measure whether Alex's under-2-minutes goal is reachable. Findings will feed back into a second iteration.
