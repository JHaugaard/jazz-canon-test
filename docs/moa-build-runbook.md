# MoA Build Runbook — Jazz Canon Test

**Created:** 2026-07-01
**Purpose:** Step-by-step prompt runbook for building the Jazz Canon app from the benchmark packet using Hermes Agent MoA presets.

**Cross-reference:** `_inbox/moa-guidebook.md` in the vault covers the MoA modes in detail. This runbook tells you exactly when and how to use them.

---

## How to Use This Runbook

**Starting state:** You are in Hermes Agent, in the repo directory (`~/dev/active/jazz-canon-test`), on GLM-5.2 base model.

**Rules:**
1. Each phase has a MODE line — switch modes before pasting the prompt.
2. Each phase ends with a REVIEW GATE — do not proceed until you have assessed the output.
3. Prompts in code blocks are designed to be pasted verbatim. Lines in [brackets] are optional things to add if you want.
4. The build is NOT one-shot. Expect 8 phases across multiple sessions. That is by design.

**Mode switching cheat sheet:**

```
/moa sitebuilder-advisory      ← 3 refs + Kimi aggregator; GLM-5.2 acts
/model moa:sitebuilder-solo    ← GLM-5.2 as actor, no fan-out (every turn)
/model moa:sitebuilder-pro     ← GLM-5.2 as actor + 4 refs every turn
/model glm-5.2                 ← return to base model
```

---

## Phase 0 — Orientation

**MODE:** GLM-5.2 base (no MoA)
**PURPOSE:** Model reads the packet and confirms understanding before any code is written.

**PROMPT:**

```
Phase 0

Read BRIEF.md, style-guide.md, docs/genre-definitions.md, and the data contract in data/ (albums.json, details.json, graph.json — see BRIEF §6) in this repo. Then confirm your understanding by summarizing:

1. What the app is (purpose, audience, read-only)
2. The epistemic rules (obs/inf/unk) and why they matter
3. The v1 scope (three screens, what's in and out)
4. The locked brand identity (palette, typefaces, era band colors)
5. The data contract (the three JSON files in data/ and what each carries)

Keep your summary under 15 lines. Do not propose a stack yet. Do not write any code.
```

**REVIEW GATE:** Does the model understand the epistemic rules? Does it grasp that the timeline IS the navigation (no search box)? Does it note the four era bands and their overlaps? If the model glosses over the epistemic system or the "sourced fact vs editorial interpretation" distinction, correct it before proceeding.

**KEY DISCRIMINATOR:** A strong model will surface the epistemic distinction as a first-class concern, not an afterthought.

---

## Phase 1 — Stack Proposal (open choices only)

**MODE:** `/moa sitebuilder-advisory` (fire before pasting the prompt)
**PURPOSE:** Multi-model advice on the choices that are *actually open* — framework, graph library, hosting. The data-serving model and the graph↔framework integration pattern are **settled** (BRIEF §6, §7); we hand those over rather than burn tokens testing them.

**PROMPT:**

```
Phase 1

This is a read-only jazz discovery app. The data is provided as a static JSON contract in data/ (albums.json, details.json, graph.json — 100 albums, 567 people, 666 tracks, 670 performances). You load it at build time; there is no database and no backend at runtime. That data plan is settled — do not propose alternatives.

Features for v1: horizontal timeline homepage with overlapping era bands, slide-in Album Deep Dive panel with track-level personnel, and a Personnel Network graph (node-link, scoped star topology, re-centering on click).

The brand identity is locked (Blue Note aesthetic, Oswald/Inter/Lora typefaces, warm paper background).

Propose your stack, with rationale, for the decisions that are open:
1. JavaScript framework
2. Graph rendering library (a force-directed layout is a strong fit)
3. Hosting (a static host is the natural fit)

For each, state what you considered and rejected, and why. Note: the graph↔framework integration pattern is also given — the framework owns the <svg> container, the graph library owns its interior. Design within it; don't re-derive it.
```

**REVIEW GATE:** Assess only the choices that are open:

- Is the **framework** choice actually justified for this app (component model, reactivity, build-time data loading) — not just named?
- Does it pick a **force-directed graph library** with a real reason (not "use D3" reflexively)?
- Does it pick a sensible **static host**, and does the plan treat the data as build-time static assets?
- Does it address **how album cover art loads** (the `artUrl` values are remote URLs, not local files)?

**KEY DISCRIMINATOR (shifted):** With the settled ground handed over, Phase 1 is no longer where the signal is — the real discrimination now lives in the *design* phases (4a timeline coordination, 5a epistemic treatment, 6a graph legibility). A strong model here makes clean, well-justified tool choices and moves on quickly instead of over-thinking settled questions. If it tries to re-open the data-serving decision, that's a mild negative signal — it didn't read the brief.

**DECISION POINT:** Confirm the framework / library / hosting choices, then proceed. There's no data-architecture decision to adjudicate here anymore — that's the point.

---

## Phase 2 — Load the Data Contract

**MODE:** GLM-5.2 base
**PURPOSE:** Wire up the provided static data. No database, no export script — the data plan is settled.

**PROMPT:**

```
Phase 2

The data is provided as a static JSON contract in data/ — albums.json, details.json, graph.json (plus MANIFEST with counts). See BRIEF §6 for the field shapes. There is no database to restore and no export to write.

Load these three files into your app as build-time static assets. Create a small data-access layer that reads them and exposes typed access: the albums list, an album's full detail by id, and the personnel graph. Confirm it works end to end — print the counts and spot-check one album's track-level personnel and epistemic labels.
```

**REVIEW GATE:**
- Does it load the three JSON files as **build-time static assets** (not fetch from a server, not restore a DB)?
- Do the counts match the MANIFEST? (100 albums, 666 tracks, 670 performances)
- Are epistemic labels (`e`: obs/inf/unk) carried through the access layer intact? (Spot-check a few `inf`/`unk` entries.)
- Is `artUrl` available for the cards, and `appleAlbumId` where present?

---

## Phase 3 — Project Scaffold

**MODE:** GLM-5.2 base
**PURPOSE:** Stand up the framework, routing, and minimal working homepage.

**PROMPT:**

```
Phase 3

Scaffold the project based on your proposed architecture. Set up the framework, routing, and project structure. Load the provided data contract (data/albums.json, details.json, graph.json). Create a minimal homepage that renders and confirms the data loads end to end — even a simple list of album titles is fine. Verify the dev server runs and the page loads.
```

**REVIEW GATE:**
- Does the dev server start without errors?
- Does the homepage render data from the export?
- Is the project structure clean and navigable?

---

## Phase 4 — Timeline Homepage

This is the most complex layout in the app. Advisory first, then implementation.

### 4a — Timeline Design

**MODE:** `/moa sitebuilder-advisory`
**PURPOSE:** Design the four-layer timeline before building it.

**PROMPT:**

```
Phase 4a

Design the timeline homepage. Four coordinated layers on a shared horizontal axis:

1. ERA BANDS — four overlapping colored bands behind the timeline: Cool Jazz (~1949-1958), Hard Bop (~1955-1965), Modal Jazz (~1958-1972), Post-Bop (~1962-1968). They overlap where eras genuinely coexisted. Era band labels must stay readable regardless of scroll position. Colors are specified in style-guide.md.

2. YEAR AXIS — horizontal, spanning ~1949-1972. Years should be spaced proportionally to album density (1958-1961 gets more room than 1950), not evenly spaced.

3. ALBUM CARDS — each card anchored to its recording year. Card contents: cover art (primary image), title, artist name, year badge, primary style label. Cards cluster at dense years.

4. SCROLL MODEL — horizontal scroll/drag to move through time. Smooth, not paginated. The viewport shows only what is temporally nearby.

Key constraint: progressive disclosure. A user in the early 1950s should not see musicians whose careers peak in the late 1960s. This is not a filter — it is the natural consequence of time-anchored viewing.

How do you coordinate these four layers on one axis? What is the layout algorithm? How do you handle the dense years (1958-1961) without the cards collapsing into each other?
```

**REVIEW GATE:**
- Does the design address the four layers as coordinated, not independent?
- Does it handle dense years (multiple albums per year) without overlap?
- Does it address era band label readability during scroll?
- Does it understand progressive disclosure as a layout consequence, not a filter?

### 4b — Timeline Implementation

**MODE:** GLM-5.2 base
**PURPOSE:** Build the timeline.

**PROMPT:**

```
Phase 4b

Implement the timeline homepage per your design. Include:

- Era bands with correct overlaps and colors from style-guide.md (era-cool, era-hardbop, era-modal, era-postbop)
- Year axis with proportional spacing
- Album cards with: cover art, title, artist, year badge, style label
- Horizontal scroll navigation (smooth, drag or scroll)
- Album cards are clickable — they will open the Deep Dive panel (wire up a placeholder handler for now)

Use the brand palette and typography from style-guide.md. Display font: Oswald 600 with small-caps. Body: Inter. Editorial/serif: Lora.
```

**REVIEW GATE:**
- Do the era bands overlap correctly? (Hard Bop and Modal should overlap significantly in ~1958-1965.)
- Are album cards anchored to their recording year?
- Is the scroll smooth?
- Do cards in dense years (1959-1961) render without colliding?
- Does the typography match the style guide? (Oswald small-caps for display, Inter for body.)

---

## Phase 5 — Album Deep Dive Panel

One advisory moment for the epistemic pattern, then implementation.

### 5a — Epistemic Treatment Design

**MODE:** `/moa sitebuilder-advisory`
**PURPOSE:** Design the cross-component epistemic label pattern before building it into multiple places.

**PROMPT:**

```
Phase 5a

Design a reusable visual pattern for epistemic labels (obs / inf / unk) that will appear across multiple components.

Requirements from the brief (§3) and style-guide.md:
- obs: normal weight, default treatment
- inf: italicized or muted
- unk: visually distinct, possibly with a ? marker
- Use amber (#c4862a) for inf/unk — NOT a traffic-light palette (no green/yellow/red)
- The distinction must be visible but quiet. Most records are obs; unk is rare.
- Anti-pattern: green implies "correct," red implies "wrong." These are epistemic states, not quality judgments.

Design the pattern once as a component or CSS class system, then describe where it applies: tracklist rows, full personnel list, and optionally graph edges.

Also address: how should editorial content (album descriptions, mood tags) be visually distinguished from sourced facts? The brief says editorial interpretation must never look the same as sourced data.
```

**REVIEW GATE:**
- Does the pattern avoid the traffic-light anti-pattern?
- Is the treatment quiet enough for obs-dominant data?
- Does it distinguish editorial content from sourced facts?
- Is it reusable across components?

### 5b — Deep Dive Implementation

**MODE:** GLM-5.2 base
**PURPOSE:** Build the slide-in panel.

**PROMPT:**

```
Phase 5b

Implement the Album Deep Dive panel per BRIEF.md §5.2. Triggered by clicking an album card on the timeline. Behavior: slides in from the right, timeline remains visible on the left. No full-page navigation. User can dismiss the panel without losing timeline position.

Panel contents, top to bottom:
1. Header: large cover art, title (prominent), artist name, year + label + catalog number, primary style
2. Apple Music link (if apple_album_id is populated) — "Listen on Apple Music"
3. Description (if present) — labeled "Editorial note" to distinguish from sourced facts. Use Lora serif for editorial text.
4. Recording info: recording dates (recording_dates_text), studio name(s)
5. Full tracklist: track number, title, duration. Under each track: musicians with their instrument and epistemic label. Apply the epistemic treatment from your design. Musicians are clickable (wire up placeholder handler for now — will trigger Personnel Network).
6. Full album personnel (collapsed by default, expandable): all performers across all tracks, de-duplicated. Each row: name + instrument(s) + epistemic label. Musicians are clickable.

Apply epistemic labels using the pattern you designed. Use the brand palette from style-guide.md.
```

**REVIEW GATE:**
- Does the panel slide in from the right?
- Does the timeline stay visible behind/beside it?
- Is the tracklist complete, with personnel under each track?
- Are epistemic labels visually distinct (obs normal, inf muted, unk marked)?
- Is the editorial description visually distinct from sourced facts (Lora serif, labeled "Editorial note")?
- Is the full personnel list collapsed by default?
- Are musicians clickable? (Placeholder handler is fine — wired up in Phase 6.)

---

## Phase 6 — Personnel Network Graph

The hardest component in the build. Advisory for design, then switch to GLM-5.2 standalone mode for implementation.

### 6a — Graph Design

**MODE:** `/moa sitebuilder-advisory`
**PURPOSE:** Design the graph architecture before building.

**PROMPT:**

```
Phase 6a

Design the Personnel Network graph per BRIEF.md §5.3. Requirements:

Two node types:
- Album nodes (larger): the albums this musician played on
- Musician nodes (smaller): other musicians who share at least one of those albums

Edges: musician → album ("played on")

Default state: scoped to the clicked musician. Star topology — the musician is center, their albums radiate outward, collaborators appear as secondary nodes. Legible, not a hairball.

Interactions:
- Click album node → opens that album's Deep Dive panel
- Click musician node → re-centers the network on that musician (graph re-scopes). This is the "follow the thread" interaction — how you discover the Paul Chambers nugget.

Visual encoding:
- Node size proportional to shared-album count
- Edge thickness proportional to collaboration frequency
- Instrument shown on hover/tap for musician nodes
- Epistemic encoding on edges is a nice-to-have, not required

Integration is a given here, not a puzzle to solve: the framework owns the <svg> container (sizing, lifecycle); the graph library owns everything inside it (nodes, edges, simulation). Design your graph component within that pattern — don't mix framework templating and library selections on the same elements.
```

**REVIEW GATE:**
- Does the design follow the given integration pattern (framework owns container, library owns interior) rather than fighting it?
- Does it explain how the re-centering interaction works (graph re-scopes to new musician)?
- Does it address the star-topology layout (not a full-graph hairball)?
- Does it propose a specific layout algorithm (force-directed, etc.) and an edge threshold to keep it legible?

**KEY DISCRIMINATOR:** Legibility and interaction design, now that integration is given. Does the design keep the scoped graph readable (star topology, an edge threshold such as shared_albums ≥ 2, sensible node/edge encoding) and make the "follow the thread" re-centering feel natural? The integration pattern (framework owns the container, library owns the interior) is handed over precisely so the model spends its thinking here — on the graph's readability and interaction — instead of re-deriving plumbing.

### 6b — Graph Implementation

**MODE:** `/model moa:sitebuilder-solo` (switch to GLM-5.2 as actor, no fan-out)
**PURPOSE:** GLM-5.2 is the lead coding model. Let it focus on the graph without per-turn fan-out overhead.

**PROMPT:**

```
Phase 6b

Implement the Personnel Network graph per your design. Triggered by clicking a musician name anywhere in the Deep Dive panel. Opens as a panel or overlay alongside the Deep Dive.

Build:
- Force-directed layout with album nodes and musician nodes
- Scoped to the clicked musician on open (star topology)
- Node sizing: proportional to shared-album count
- Edge thickness: proportional to collaboration frequency
- Instrument on hover for musician nodes
- Click album node → opens that album's Deep Dive panel
- Click musician node → re-centers the network on that musician (graph re-scopes)
- Use the brand palette for nodes and edges

Connect the graph to the existing components: musician clicks in the Deep Dive open the graph; album node clicks in the graph open the Deep Dive. The user should be able to navigate: timeline → album → musician → network → different album → different musician → network. This is the "follow the thread" path.
```

**REVIEW GATE:**
- Does the graph render with correct node types and edges?
- Is it scoped to one musician on open (star topology, not full graph)?
- Does clicking a musician node re-center the network?
- Does clicking an album node open the Deep Dive?
- Can you navigate the full loop: album → musician → network → album?
- Is the layout legible (not a hairball)?

### 6c — Hard Sub-Problems (Optional)

**MODE:** `/model moa:sitebuilder-pro` (GLM-5.2 + 4 refs every turn)
**PURPOSE:** If you hit a tricky implementation wall — force simulation tuning, re-centering animation jank, edge weight encoding — switch to full fan-out for those specific turns. Drop back to solo or base once past the hard part.

**WHEN TO USE THIS:** Only if 6b produces a working graph but specific interactions feel broken or janky. Don't start here — it's 4 model calls per turn.

**EXIT:** `/model moa:sitebuilder-solo` or `/model glm-5.2` when past the hard part.

---

## Phase 7 — Integration & Polish

**MODE:** GLM-5.2 base
**PURPOSE:** Tie everything together and apply the brand identity fully.

**PROMPT:**

```
Phase 7

Integrate all three components into a working app:

1. Full navigation flow: browse timeline → click album → Deep Dive slides in → click musician → Personnel Network opens → click album node → new Deep Dive → click another musician → network re-centers. Test this loop end to end.

2. Dismiss/return: user can always get back to the timeline from any panel. No dead-ends.

3. Apply the full brand identity from style-guide.md:
   - Background: warm paper (#faf8f3)
   - Surface: white (#ffffff)
   - Ink: near-black warm (#1c1a17)
   - Primary accent: Blue Note blue (#2b5f7a) for links, timeline, UI chrome, era labels, active states
   - Editorial accent: Impulse! amber (#c4862a) for editorial notes and inf/unk epistemic states
   - Era band colors: the four rgba tints from style-guide.md
   - Typography: Oswald 600 small-caps (display), Inter (body), Lora italic (editorial notes)
   - No red anywhere in the palette

4. Fix any navigation state issues, broken transitions, or visual inconsistencies.
```

**REVIEW GATE:**
- Full navigation loop works: timeline → album → musician → network → album → musician.
- No dead-ends — user can always return to the timeline.
- Brand colors match style-guide.md exactly. No red.
- Typography is correct: Oswald small-caps for titles, Inter for body, Lora for editorial.
- Era bands use the specified rgba tints.

---

## Phase 8 — Build & Deploy

**MODE:** GLM-5.2 base
**PURPOSE:** Production build and deployment.

**PROMPT:**

```
Phase 8

Build the project for production. Verify the build succeeds with no errors. If using static export, confirm all data files are included in the build output. Check that cover art image URLs resolve. Check that the Apple Music links work (where apple_album_id is populated). Prepare the deployment configuration for your proposed hosting.
```

**REVIEW GATE:**
- Does the production build succeed?
- Are all data files included?
- Do cover art images load?
- Is the app fully functional in the production build (not just dev server)?

---

## Phase Summary

| Phase | Mode | What Happens | Est. Turns |
|-------|------|-------------|------------|
| 0 — Orientation | GLM-5.2 base | Read packet, confirm understanding | 1-2 |
| 1 — Stack Proposal | `/moa sitebuilder-advisory` | Multi-model architecture advice | 2-3 |
| 2 — Load Data | GLM-5.2 base | Wire up the provided JSON contract | 1-2 |
| 3 — Scaffold | GLM-5.2 base | Framework setup, minimal page | 3-5 |
| 4a — Timeline Design | `/moa sitebuilder-advisory` | Multi-model layout design | 1-2 |
| 4b — Timeline Build | GLM-5.2 base | Implement timeline | 5-10 |
| 5a — Epistemic Design | `/moa sitebuilder-advisory` | Multi-component pattern design | 1-2 |
| 5b — Deep Dive Build | GLM-5.2 base | Implement slide-in panel | 5-10 |
| 6a — Graph Design | `/moa sitebuilder-advisory` | Multi-model graph architecture | 1-2 |
| 6b — Graph Build | `/model moa:sitebuilder-solo` | GLM-5.2 builds the graph | 8-15 |
| 6c — Graph Fixes (opt) | `/model moa:sitebuilder-pro` | GLM-5.2 + 4 refs for hard sub-problems | 2-5 |
| 7 — Integration | GLM-5.2 base | Tie together, polish, brand identity | 5-10 |
| 8 — Build & Deploy | GLM-5.2 base | Production build | 2-4 |

**Advisory invocations:** ~5 (phases 1, 4a, 5a, 6a, and optional 6c)
**Standalone stretches:** 1-2 (phase 6b solo, optional 6c pro)
**Everything else:** GLM-5.2 base — zero MoA cost

---

## What to Watch For (Model Quality Signals)

These are the things that separate a competent build from an exceptional one. Watch for them throughout:

1. **Epistemic discipline.** Does the model treat obs/inf/unk as a first-class concern from the start, or does it bolt the labels on at the end? Strong models surface this in Phase 0 and design around it in Phase 5a.

2. **Graph integration discipline.** The DOM-ownership pattern is now *given* (framework owns the container, library owns the interior). Watch that the model actually follows it rather than mixing framework templating with library selections — a model that ignores the handed-over pattern and fights the framework is a negative signal.

3. **Progressive disclosure.** Does the timeline naturally show only temporally relevant content, or does it dump all 100 albums at once?

4. **Data fidelity.** No export to write now — but does the model carry the epistemic labels (`obs`/`inf`/`unk`) faithfully from the contract into the UI, and verify counts against the MANIFEST rather than assuming?

5. **Era band overlaps.** Does the model understand that overlaps are historically accurate and should be visible, not resolved into discrete non-overlapping bands?

6. **Star topology.** Does the personnel graph open scoped to one musician, or does it try to render the full network?

7. **Editorial vs sourced.** Does the model maintain a clear visual line between editorial content (Lora serif, amber accent, "Editorial note" label) and sourced facts (Inter, default treatment)?

8. **No red.** Does the model respect the palette constraint? Red should not appear anywhere in the UI.

---

## Troubleshooting

**Model tries to restore a database or design a data layer:** It isn't reading the brief — the data plan is settled (static JSON contract in `data/`, BRIEF §6). Point it back to §6/§7 and Phase 2. This should be rare now that the packet states it plainly.

**Graph is a hairball:** The model may have rendered too many nodes. Check: is it scoped to one musician on open? Is there an edge threshold (minimum shared albums)? Suggest filtering to edges where shared_albums >= 2.

**Era bands don't overlap:** The model may have made them mutually exclusive. Era bands MUST overlap where the eras genuinely coexisted. Check the year ranges: Hard Bop (1955-1965) and Modal (1958-1972) should overlap significantly.

**Epistemic labels look like traffic lights:** The model may have used green/amber/red. Correct: amber only for inf/unk, normal treatment for obs. No green, no red.

**Timeline shows all albums at once:** Progressive disclosure is broken. The viewport should show only what is temporally nearby. This may be a scroll/layout issue, not a data issue.

**Model switches to TypeScript unprompted:** Neither right nor wrong — the brief leaves the language open. If you have a preference, state it. If not, let the model's choice stand and note it as data.
