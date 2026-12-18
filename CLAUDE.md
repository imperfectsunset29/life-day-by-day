# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Name

The app is **Oedipa** (*life, day by day*), formerly LIFE. It's named for Oedipa Maas in Thomas Pynchon's *The Crying of Lot 49*, who sets out to sort someone's affairs and finds patterns everywhere: the same Pynchon voice the quotes use. Write it "Oedipa" (title case, never all caps), with "(life, day by day)" as the subtitle in the serif italic. The repo, Railway service, data files and `life-*` storage keys keep their old names; renaming them is optional and not needed for the brand.

## First Principles — Non-Negotiable

Every feature is checked against these. If it doesn't serve them, it doesn't ship, however clever. Each was distilled with the user, question by question; add new ones the same way.

**1. A kind mirror.** Oedipa only remembers what happened. It counts what you did, never what you didn't, and keeps it for when you want to look.
- **Only what you did.** Gaps, misses and time-since are never shown: no streaks, no "never worn", no "last done 5 days ago", no "worn 3 weeks ago".
- **Totals that only grow.** "Stretched 41 times", "worn 6 times". Nothing resets; nothing is lost. With nothing to count, show nothing (or the item's own details), never a zero.
- **Plain facts.** Reflections are numbers, not commentary. The Pynchon voice belongs to rewards (celebrations, ascensions), never to the mirror.
- **Waits to be looked at.** Small facts sit quietly on each item, plus one place for the bigger picture. Nothing is pushed at you.
- **Never judges.** It notices; the meaning is yours to make.
- **Absence may steer, never show.** Systems may use gaps privately (the outfit stylist favors pieces not worn lately), but a gap is never displayed.
- Already consistent: "Its story" (what happened, with dates), "Usually seen with", Acquired's "wanted for 4 months", habits without streaks.

**2. Off the hook.** Oedipa lets life decide. Hand it a choice from your lists and chance picks, playfully, so you don't have to. You can always spin again.
- **The gift is permission.** Life chose, so you're off the hook for choosing.
- **Only from what's yours.** Chance picks from your own lists (tasks, treats, hard things, clothes), never from outside them.
- **Only when asked.** Nothing is decided for you unprompted.
- **Honest chance.** Picks are truly random. Weighted odds are part of the game (treats and hard things at 20% each in Surprise me), but nothing is secretly chosen for you.
- **Playful, wordless.** The reveal is a little theater (a spin, a flourish). The Pynchon voice stays with rewards.
- **Saying no is free.** Re-spin anytime. Skips leave no visible trace (principle 1). After `SPIN_NUDGE_AFTER` (3) re-spins in a row, a plain line suggests going with it ("Life has picked 4 times. Maybe this one?"), in Surprise me and on the outfit card. A fresh spin resets the count; "Not my style" doesn't count as a re-spin.
- **Taste gets a wild card.** The outfit stylist chooses with taste, but with `WILD_CARD_ODDS` (0.25) chance picks one of your pieces at random and the stylist builds around it. It's unmarked, and the stylist is told not to mention it.

**3. Scaled ceremony.** Oedipa marks what you finish in proportion to what it took. Small things settle quietly; big things get a laugh, never the same twice. It never rewards what already rewards itself.
- **Scaled to the effort.** Size is the kind of thing (task < habit < cleared list < project) plus how long it was carried.
- **Small finishes settle.** Checking a one-off, habit, errand or project step, or doing a hard thing from Surprise me ("I'll do it"), plays `finish-beat`: a calm amber glow on the row, about 0.9s. No words, no overlay, no sparkle. Via `playBeat(selector, kind)` in `app.js`.
- **Big finishes get a laugh.** A project ascending or the whole one-off list cleared gets a Pynchon quote that blooms out of the waiting light, one continuous scene: while the quote is written, amber motes gather into a soft light (`startQuoteWait()`); when it lands, the light swells and fades, the motes scatter outward (`bloomQuoteWait()`), and the words surface from the centre out, amber and soft-focus settling into sharp ivory (`playCeremony()`, `.ceremony-word`). The user chose this (2026-11-07) over a block reveal, which clashed with the wait, and over the four rotating ceremonies (sand, ink, type, rise); both were removed. The words are always new.
- **Time carried shows in both.** The ascension response includes `carriedDays` (from the project's `createdAt`). The quote prompt says how long it was carried, and `ceremonyTierFor()` makes the ceremony grander: `ceremony-base` (under 30 days), `ceremony-long`, `ceremony-epic` (180+ days) slow the bloom and brighten the amber glow behind the words.
- **Rewards stay rare.** Only those two moments are big. Nothing else gets an overlay or a quote.
- **Pleasures need no applause.** Treats and shopping (Wishlist, Acquired) get no ceremony; they already reward themselves. The Acquired card states only "Wanted for 4 months." Errands are chores, not shopping, so they get the small beat.
- **Undoing is gently marked.** Unchecking, or restoring from Done or Olympus, plays `undo-beat`: a quieter sage outline, wordless.
- **Afterlife by size.** Big things are honored (Olympus, with their quote); small things are released (Done clears weekly).
- Reduced motion: beats and the epic glow don't animate, and ceremonies show the quote still.

**4. Fresh starts.** Oedipa's slate is what you finished: it clears on time's rhythm, and what's still waiting simply waits, without judgment.
- **The slate is finished things.** Done clears every Sunday 23:59 PT; checked Errands clear at the end of each day; habits uncheck at 5 AM PT. Unfinished things never expire.
- **Silent resets.** An unchecked habit resets with no trace. A turnover (day or week) is invisible: no marker, no "last week: 14 done".
- **No age on what waits.** A task never shows how long it has waited, not on the list and not on a card (principle 1).
- **Time does it.** No "fresh start" button, no "clear all". Resets belong to the rhythm.
- **The day begins at 5 AM PT,** not midnight: late nights still count as today.
- **Returning is just today.** Coming back after days away looks like any morning: no "welcome back", no sign you were gone.
- **The rhythm is felt, not explained.** No "resets at 5 AM" hints in the UI.
- **Cleared means gone from view.** Nothing visible survives a clear. The history stays in the data (`events*.json`) for a future bigger-picture place.
- **Beginning again is real.** Restoring from Olympus starts the project at 0%, and its old steps stay behind.
- **Each morning is a little new.** Every habit-day gets one of `DAWN_VARIANTS` (8) wordless background moods (`body.dawn-N`, chosen by `applyDawn()` in `app.js`; consecutive days always differ). Same palette, blooms drift; no words, no animation.

**5. Quiet design.** Oedipa never reaches out. It waits to be opened, and once open it stays calm: it explains itself once, speaks only when something fails, and asks only before what can't be undone.
- **Never reaches out.** No push notifications, no emails, no badge on the icon. Ever.
- **Calm lists.** Long lists show a few plus "– N more" (as now).
- **No pending counts.** No "One-off (12)". Counts of what you *have* stay (wardrobe "Tops (14)", "Acquired (6)"): that's the mirror, not pressure.
- **Empty is plain.** Every empty list says "Nothing here." (`.empty-state`), with no instructions and no illustration.
- **Explains once, then never.** One-time hints (`HINTS` in `app.js`: hold to reorder, tap a garment for its story, tap a step to edit) show on a first visit, stay for that visit, then never again (`hint-<key>` in localStorage). Use `placeHint()` / `hintHTML()`; new features may add a hint only when a gesture isn't discoverable.
- **Saving is silent.** Every tap saves itself. Only a failure speaks: `apiFetch()` shows "Didn't save. Try again." (`#save-status`) on a network error or a 5xx on a write, and reloads to undo the optimistic check.
- **Asks only before what can't be undone.** Deleting a project, garment or dream, or restoring from Olympus (which lets its quote go), goes through `askConfirm(text, okLabel, cancelLabel)` (`#confirm-overlay`: "Keep it" secondary by default, the action primary). Olympus restore reads: Send “X” back to Projects? It starts again at 0%, and its quote is let go. / "Cancel" · "Send back". The text names the action and what is lost; no "Are you sure?". Everything else just happens.
- **A soft haptic on small finishes.** `haptic()` fires at the tap of every finish-beat (`navigator.vibrate` on Android; on iOS, the native-switch tick via a hidden `<input switch>`). No sounds, ever.
- **Gentle ambient life.** At rest, the day's blooms drift slowly (`body::before`, `bloomDrift`, ~50s) and a faint amber light breathes behind each Olympus title (`olympusBreath`, 7s). Visible if you look, never pulling the eye. Nothing else idles or loops.
- **Every wait shows.** Whenever the app waits on something (the AI, the network, a photo being read) for more than a moment, the wait has a visible, wordless sign of life where the user is looking; a still screen while something happens reads as broken. New features that wait must add one, using these patterns: a button that started the wait gets `.is-waiting`; an overlay that opens before its content gets something happening where the content will appear (the ceremony's quote: amber motes gather into a pulsing light, `startQuoteWait()` on `.celebration-wait`, which blooms into the words when they arrive; a photo being read: the photo itself, an amber light passing down it, with results appearing as they're read). Never put the wait only on a button that can't be used yet, with an empty card above it. A faint glow alone isn't enough: on a phone it reads as an empty panel. Waits the user didn't start and isn't watching (looking up a wish's name in the background) need nothing.
- **Waiting is wordless.** While Oedipa thinks (stylist, photo analysis), the button keeps its label and an amber light sweeps across it, under the label (`.is-waiting`). On a sage primary ("Build outfit") the sweep is a brighter ivory-amber and an amber halo breathes around the pill, since plain amber vanishes on sage. No spinners, no "Loading…".
- Reduced motion: no drift, no breathing; the waiting button gets a still amber tint, and the waiting ceremony one still frame of the gathered light.

## Commands

```bash
npm install          # install dependencies
npm start            # start Express server on http://localhost:3000
```

No build step, no linting, no tests. The app is a single Express server serving static files.

## Architecture

Node.js/Express backend + vanilla JS frontend. No frameworks, no bundler.

```
server.js            → Express API: CRUD, randomizer, habit resets, done cleanup, oracle
public/index.html    → Single HTML page with 4 views (main, Olympus, Treats, Hard Things) + 2 overlays (randomizer, oracle)
public/app.js        → All frontend logic: rendering, event delegation, view switching
public/style.css     → Full stylesheet (no inline styles allowed)
tasks.json           → All persistent data (auto-created on first run)
```

**Data flow:** `app.js` fetches from Express API → `server.js` reads/writes `tasks.json` → responses drive re-render via `loadTasks()` → `render()`.

**View switching:** `<main>` elements toggled via `.hidden` class. `hideAllViews()` hides all, then the target view is shown.

**Event handling:** Single `document.addEventListener('click', ...)` with delegation based on CSS classes. A separate `dblclick` handles inline editing for one-offs and treats. Drag-to-reorder uses SortableJS — initialized via `initSortable(listId, category)` after each list render; admin-only. Touch: 300ms hold to drag.

**Auth:** Two profiles — VC and FG — each with its own data file (`tasks.json` / `tasks-fg.json`) and password (`ADMIN_PASSWORD` / `FG_ADMIN_PASSWORD`). Every request includes `X-Profile: vc|fg` header. `body.admin-mode` CSS class gates all write UI. Key functions: `isAdmin()`, `authHeaders()`, `apiFetch()`, `unlock(pw)`, `lock()`, `applyAuthUI()`. Profile stored in `localStorage` as `currentProfile`; password stored as `adminPassword-vc` / `adminPassword-fg`.

**Dev mode:** If a profile's password env var is not set, that profile is auto-unlocked (`requireAdmin` calls `next()` immediately; frontend auto-unlocks with `'dev'`).

**Profile selector:** Shown on first visit (`#profile-selector` main element). Clicking VC or FG sets `currentProfile` in localStorage and loads that profile's data. A switcher button in the header returns to the selector.

## Task Categories & Logic

- **One-offs:** Boolean done. Completing moves to "Done"; clears every Sunday 23:59 PT.
- **Habits:** Daily recurring. `doneToday` resets at 5 AM PT (checked on every `readTasks()`).
- **Projects:** Progress 0–100 via a slider: drag the circle along the bar (admin only; `.progress-slider`, `.progress-thumb`, `setProgress()`). Only the circle moves it, never a tap on the bar, so a stray tap can't ascend a project. The circle follows the finger continuously (grabbed where it was touched, drawn once per frame), the label counts by 1%, a soft `haptic()` tick at every 10%, the whole percent saved on release; it swells with a little spring when pressed and settles back on release. Arrow keys nudge by `PROGRESS_STEP` (5), Home / End go to the ends. Sortable ignores drags that start on it. Sub-steps (`steps[]`) are a pure checklist — don't affect progress. Auto-ascends to Olympus at 100% with a fresh Pynchon quote and a ceremony scaled to how long it was carried (principle 3). Route ordering in `server.js` matters: step routes must be registered before `/:category/:id`. Step text is edited inline by tapping it (admin only) — `startEditStep()` replaces the span with an input, same pattern as `addStep()`, reuses `.step-text-input` CSS.
- **Treats / Hard Things:** Stateless. 20% chance each in randomizer.
- **Done:** Completed one-offs; cleared every Sunday 23:59 PT.
- **Olympus:** Ascended projects. Restoring resets progress to 0; steps not restored.
- **Shopping:** One page, two lists (the nav has no room for a sixth item). **Errands** (`shoppingList`) is a quick checklist whose checked items clear daily. **Wishlist** holds longer-term wants that never clear; each can carry an optional one-line note the user writes in the edit overlay. Tapping a wish opens its card; "Bought it" moves it to **Acquired** (collapsed archive, newest first, showing how long it was wanted) and offers "Add to wardrobe", which prefills name, origin (the shop's domain), acquired date and memory (the note). Items move between Errands and Wishlist via the edit dropdown on phones or the "→ wishlist / → errands" action on desktop. API: `POST /api/wishlist/:id/acquire`, `POST /api/shopping/move`.
- **Wishlist names:** a wish's row reads as one chip: its name, the shop beneath, and the product photo in place of the shop icon when there is one (`wishTextHTML()`, `renderLinkChip(url, { title, image })`; a photo the shop won't serve falls back to the icon). The name comes, in order, from words typed with the link, the note (when the wish is only a link; the note then isn't repeated below), the name saved from the shop's page, then the link's own words (`urlSlugTitle()`, which drops product codes like "Kp228"), then the shop's name. `POST /api/wishlist/:id/resolve` reads the page once (`fetchLinkPreview()`: schema.org Product name, `og:title`, `twitter:title`, `<title>`; every character code decoded; shop-name suffixes, bot walls, "Product" and bare codes rejected by `cleanProductName()`) and saves `name`, `image` and `resolvedAt` on the wish; `lookUpWishNames()` asks for wishes with no name, again after `WISH_RELOOK_DAYS` (7) for shops that gave nothing. Changing a wish's link clears them. Acquired keeps `name` and `image`.
- **Wishlist fold:** only the first `WISH_VISIBLE` (3) wishes show; the rest sit behind "— N more" (`.show-more-btn`, the One-off pattern), open for the rest of the visit.
- **Photo → Errands:** the Errands **+** opens the add menu (see "Adding: type it or from a photo"): "type it" opens the "New errand..." row, "from a photo" opens the photo picker. A photo takes up to 4 photos of anything that says what to buy: a recipe, a screenshot of a text ("can you grab razors?"), a handwritten list, an empty package. `POST /api/shopping/read-photo` (Claude Opus 5.5, low effort, `SHOP_PHOTO_SCHEMA`, `SHOP_PHOTO_RULES`) returns `{ title, items: [{ text, staple, swap }] }`: lines written the way they're bought ("2 lemons", "razors (Venus, sensitive)"), recipe pantry staples flagged, and a swap where useful. `title` says what the photo was ("pork larb", "text from mom"). Photos are never saved. The review card (`#shop-photo-overlay`) shows the lines ticked and staples unticked under "Probably in your pantry"; "Add to errands" sends only ticked lines to `POST /api/shopping/from-photo`, which puts them together at the top of Errands. **The wait is the reading itself:** the card opens at once with the photo filling it (`#shop-photo-frame.is-reading`: dimmed, an amber light passing down it), and each line drops in below the moment it's read, the photo giving up the room, so the card never changes height. The route streams one JSON object per line (`{ title }`, `{ item }`…, `{ done }` or `{ error }`), read by `readJsonLines()`. "Add to errands" stays disabled until everything is read. × stops the reading (and the AI call). If it fails partway, the lines already read stay, with "Couldn't read the rest." The call uses `apiFetch(…, { quiet: true })`, since nothing is being saved and "Didn't save" would be wrong.
- **Swaps:** groceries always get a swap (a Trader Joe's product when there's one, else a common substitute); other things only when there's a real alternative. An errand with a `swap` shows "swap?" in its row actions; tapping reveals it in amber under the item (`openSwaps`, this visit only). "use this" (admin-only) makes the swap the item and clears it. Typed errands never have one.
- **Surprise Me:** `currentSurpriseTask` tracks the last spin. "I'll do it" marks oneOff/habit done; Treats/Hard Things close without checking off.

**Quote style — non-negotiable:** Both the one-off celebration quote (`GET /api/quote/celebration`, shown when all one-offs are cleared) and the project ascension quote (`reflection` field, shown when a project hits 100%) must be Pynchon-style: sardonic, paranoid, literary, darkly funny. No plain/minimalist/dry register for either.

**Quote freshness — non-negotiable.** Finishing should feel rewarding, so every quote must feel new. Entropy, hidden systems and "They" are a palette to draw from occasionally, never a checklist. `generatePynchon()` in `server.js` builds each prompt from three parts. The project's name gives specificity. A random entry from `PYNCHON_ANGLES` sets the doorway. The recent quotes go in as a do-not-echo list: the last 12 Olympus reflections, or for one-offs an in-memory list of the last 12 celebration quotes per profile. Don't reintroduce a pre-generated queue: it can't know the project or what was just said. The frontend opens the celebration overlay immediately and fills the quote in when it arrives.

## Public usage (iamvalentina.us)

`GET /api/public/usage` is the one route open to anyone: aggregate counts from VC's activity log for the Oedipa case study's live chart. Shape: `{ since, asOf, days: [{ date, actions, opened, finished }], totals: { daysUsed, daysTotal, habits, oneOffs, projectsFinished, surprisesOffered, surprisesTaken, longestRun, currentRun }, books: [{ title, finishedOn }] }`. Computed by `computePublicUsage()` in `usage.js` (pure, so `scripts/check-usage-window.js` runs the same code on an export), cached an hour, CORS only for `iamvalentina.us`, `www.` and `localhost:4321`.
- **No names, ever,** except book titles. A finished project becomes a book only when its name exactly matches a `project` in `public-books.json`, and the published title is that entry's `title`, never the project's own text. Finishing a new book means adding a line there.
- **Definitions** (checked against the Oct 16 export: 126/163 days, 345 habits, 170 one-offs, 14 projects, 34/125 surprises, longest run 25): a day is the LA calendar date; used = opened or something done; actions = habit, one-off and step check-offs plus first-time project finishes; a project counts once, on the day it first hit 100%.
- **Everything else is private.** `/api/tasks` returns an empty `locked: true` shape unless unlocked; `/api/random` and `/api/wardrobe/stats` need the password.

## Oracle

Single block of text (quote, I Ching, etc.) at the top of the main view. Stored as `oracle: { text, source, preview }` in `tasks.json`. Collapsed view shows source + preview (up to 3 lines, CSS line-clamp). Clicking opens `#oracle-overlay` with full text as clickable sentence spans. Admin can select up to 2 sentences as preview (tap to select; tapping a 3rd resets). Key functions: `renderOracle()`, `openOracleOverlay()`, `buildSentenceSpans()`, `updateOracleActionBtn()`. API: `PUT /api/oracle`.

## tasks.json Schema

```js
oneOff:     { id, text, done }
habits:     { id, text, doneToday, lastDoneDate }   // lastDoneDate: "YYYY-MM-DD" or null
projects:   { id, text, progress, steps }            // steps: [{ id, text, done }]
treats:     { id, text }
hardThings: { id, text }
done:       { id, text, completedAt }                // ISO string
olympus:    { id, text, completedAt, reflection }    // Pynchon quote
oracle:     { text, source, preview }                // single object, not an array
wardrobe:   { id, text, brand, color, material, pattern, occasion, season, wardrobeCategory, subcategory,
              origin, acquired, memory,                // optional, user-written: where it's from, when, a one-line memory
              openToe,                                 // boolean; true for an open-toe/open-back shoe (sandal, mule, slide) — set by photo analysis, a manual checkbox, or (for garments saved before this field existed) inferOpenToe()'s one-time guess from subcategory/name
              createdAt }
wearLog:    { id, date, wornAt, itemIds, prompt, weather } // one entry per "Love it"; date is the PT habit-day
outfitPasses: { id, date, itemIds, prompt }         // one entry per "Not my style"
recentSuggestions: { date, itemIds }                // last 10 outfits the stylist suggested (capped)
outfitTraces: { at, occasion, refine, weather, gates, candidates, chosenIndex, why } // last 5 real AI judgments (capped); only set when the AI call completes, never on a random-pick fallback
shoppingList: { id, text, done, createdAt, swap }    // Errands; done items clear at the end of each PT day; swap only on lines read from a photo
wishlist:   { id, text, note, createdAt, name, image, resolvedAt } // longer-term wants; never auto-clear; note is the user's optional one-liner;
                                                     // name/image saved from the link's page (image is a URL, never base64)
acquired:   { id, text, note, name, image, createdAt, acquiredAt } // bought wishes; createdAt→acquiredAt = how long it was wanted
shoppingSplit: true                                  // one-time migration flag (linked items moved from shoppingList to wishlist)
closetAudit20261113, closetAudit20261113b: true     // one-time flags: the approved closet audit fixes (CLOSET_AUDITS) were applied, VC only
nextId:     number                                   // shared counter for tasks, steps and wear entries
```

## Data Safety — Don't Remove

All data is plain JSON on the Railway volume (`/app/data`): `tasks*.json` per profile, `events*.json` activity logs. Safeguards in `server.js`:
- **All-or-nothing saves:** every write goes through `writeJsonAtomic()` (write `.tmp`, then rename), so a crash or deploy mid-save can't leave a half-written file. Never call `fs.writeFileSync` on a data file directly.
- **Daily snapshots:** `snapshotIfDue()` copies each profile's file into `/app/data/snapshots/` before the day's first save, keeping `SNAPSHOT_KEEP_DAYS` (14) days.
- **Self-repair:** if a data file can't be parsed, `readDataFile()` sets it aside as `*.damaged-<time>` and restores the newest valid snapshot (start of that day's state).
- **Volume check:** if `/app/data` is missing on Railway, the server logs a loud `STORAGE WARNING`; data would otherwise vanish on the next deploy. `GET /api/health` reports `persistent`, the latest snapshot, and counts (projects, olympus, garments, wears, wishlist).
- **Never hold data across an `await`:** read, change, write in one go. If a route must wait (e.g. the ascension quote), re-read with `readTasks()` after the wait and apply the change to the fresh copy, or edits made meanwhile are overwritten.
- **Dream photos are files, not data:** a dream's `image` is a URL like `/media/vc/dreams/<id>-<random>.jpg`, served read-only from `/app/data/media/`. `saveDreamImage()` turns an uploaded data URI into a file (a URL passed back is kept as-is, `''` removes the photo). Photos aren't deleted with their dream: the daily `sweepMedia()` removes a file only when it's over a day old and neither the current data nor any snapshot refers to it, so restoring a snapshot keeps its photos. Never store base64 images in a data file again.
- **Wardrobe audit trail:** garment edits log `garment_edited` with each changed field (`from`→`to`); deleting a garment logs the whole item, so it can be rebuilt from the activity log. Wears log `outfit_worn`.

## Render Scope

`render()` updates the main view and re-initializes SortableJS. Olympus, Treats, and Hard Things have their own render functions (`renderOlympus()`, `renderTreats()`, `renderHardThings()`) — call these explicitly when modifying that data.

## Mobile

Single breakpoint at `max-width: 480px` in `style.css`. When editing overlay or button styles, always audit the mobile block too — it reduces card padding but does not automatically scale button padding or font sizes.

**iOS auto-zoom guard — don't remove.** Inputs use text smaller than 16px, which makes iOS Safari zoom in on focus and stay zoomed, so overlays (e.g. Today's Outfit) spill off the right edge. Prevented by:
- `maximum-scale=1.0` in the viewport meta in `index.html` (iOS still allows pinch-zoom; Android loses it).
- `html { overflow-x: clip; text-size-adjust: 100% }`. Nothing can scroll the page sideways.
- `.overlay` uses `inset: 0` (not `100vw`/`100vh`); `.overlay-content` caps at `max-height: 90dvh` with `overflow-y: auto`.

New overlays should reuse `.overlay` / `.overlay-content` to inherit these guards.

**Status bar clearance — don't remove.** Installed to the home screen, the app draws under the iOS status bar (`black-translucent` + `viewport-fit=cover`), and iOS 26 blurs that strip. `body` top padding is therefore `calc(… + env(safe-area-inset-top))` so page titles start below the blur. Anything new pinned to the top must add `env(safe-area-inset-top)` too.

## Visual Identity — Non-Negotiable

- **Palette:** Near-black (`#130518`) radial gradient background with plum/indigo blooms, warm ivory `#f0e8e0` text, sage green `#b5c99a` accents, warm amber `#c8a87a` for highlights
- **Typography:** Instrument Serif for headings, Inter for body. All-caps with letter-spacing for labels/nav.
- **Geometry:** Dark-mode Liquid Glass (Apple iOS 26 / macOS Tahoe paradigm). Task cards and overlays are floating glass panels — `backdrop-filter: blur()`, `rgba(255,255,255,0.055–0.08)` fills, `1px solid rgba(255,255,255,0.09–0.14)` luminous borders, inner specular highlight via `box-shadow: inset 0 1px 0 rgba(255,255,255,0.10–0.18)`. Buttons are pill-shaped (`border-radius: 100px`). Cards use `border-radius: 16–28px`.
- **Feel:** Prada FW21 remains the colour and atmosphere reference — deep plum, warm ivory, sage green, editorial restraint. The geometry shifts from flat squares to Liquid Glass, but the palette and tone do not change.

**Legibility — non-negotiable.** Check size and contrast every time text or a control is added or restyled. Quiet is a design choice; hard to read is a defect. Express hierarchy through position, weight, fill and spacing, never by going below these floors:
- **Size:** at least `0.7rem` (~11px) for anything tappable or meant to be read, mobile block included. Purely decorative marks (a chevron, a count in parentheses) are the only exception.
- **Contrast** (WCAG AA), measured against the actual surface behind it (glass card over the plum background, not pure black): **4.5:1** for text under ~18px, **3:1** for large text and for a control's visible boundary. With ivory `#f0e8e0` on a glass card, that means roughly **≥ 0.6 opacity** for small text; `0.45` measures only 3.9:1. Compute it rather than eyeballing it, and note the ratio in a CSS comment when it's close.
- **Tap targets:** at least 44px tall, even when the visible text is small (use padding / `min-height`). Small icon controls keep their look and get an invisible `::after` tap area: the 24px + circles (`.add-btn`, `.wardrobe-add-btn`) reach a 44px square (`inset: -11px`, measured inside the 1px border, `z-index: 1` so the list below doesn't cover it); "— N more" (`.show-more-btn`) has `min-height: 44px`.
- **Pill buttons meet all three:** `.btn-primary`, `.btn-secondary` and `.btn-tertiary` labels are 0.7rem on every screen size. The tertiary label is 0.62 opacity (6.1–6.5:1; 0.45 was 3.9:1). An invisible `::after` extends each ~34px pill to a 44px tap area without changing its look.
- **Floors by color:** for 4.5:1 on every surface the app uses (page, plum bloom, glass card, glass row inside a card), text needs at least **ivory 0.58, sage 0.72, amber 0.82** opacity. Icon-only controls (×, +, ‹, the lock) need 3:1, roughly ivory 0.42 / sage 0.5. A container's `opacity` multiplies into its text: the Done and Acquired rows are 0.85, with their text tuned so the effective value still clears the floor.
- **Exempt:** the decorative ▸ category chevron (size), the separator dot between Treats and Hard Things, disabled controls, and the "(day by day)" title suffix, which is large text (3:1).
- **No debt:** as of the 2026-10-22 pass every text style meets the floors. The floating-nav labels are 0.7rem with 0.04em tracking in 68px slots (70px on desktop); expanded items don't clip (`overflow: visible`), so "WARDROBE" fits.

**Button hierarchy — non-negotiable.** Emphasis follows how central an action is to the screen, not how often it's built. At most **one** primary per screen or overlay.
- **Primary — `.btn-primary`** (filled sage pill with glow): the action the screen exists for. Home → "Surprise me"; Wardrobe → "What should I wear?"; overlays → the confirming action ("Got it", "Love it", "Save").
- **Secondary — `.btn-secondary`** (glass pill): alternatives next to the primary ("Re-spin", "Cancel", "Add photo").
- **Tertiary — `.btn-tertiary`** (ghost pill: no fill, no glow, dim ivory text): maintenance/admin actions such as "+ Add garment". Never sage-filled.
- Icon-only adds (`.add-btn`, `.wardrobe-add-btn`), edit links and `.back-btn` sit below tertiary.
- Buttons hug their label — never `width: 100%`. Size signals nothing; fill and glow carry the hierarchy. To give a button its own line, change its alignment, not its width.
- No one-off button classes. Every button is one of the three tiers (plus icon-only/back), or a text action.
- **Two buttons max per group.** An overlay, form or action row shows at most two pill buttons (still at most one primary). A third action is a **text action — `.btn-text`**: no fill, no border, uppercase Inter at 0.7rem and 0.62 opacity (~6:1 contrast) with a faint underline, 44px tap height. It sits on its own line, sharing the buttons' edge (one alignment per group, never centered under end-aligned buttons): end-aligned under the buttons in an `.action-text-row` (outfit card → "Not my style"). It can't share the buttons' row: two legible pills plus a text action don't fit the ~300px card width. or start-aligned directly under the thing it acts on with `.action-text-row-start` (dream editor → "Remove photo" under the photo). When a step changes what matters, demote rather than add: in the add-garment form, once a photo is in, "Analyze photos" (secondary) + "Save" (primary) are the buttons and "Add photo" becomes the text action "Add another photo" (`setWardrobeCameraBtn()`).

**Done treatment — non-negotiable.** Finished things are greyed out and sit at the end of the page, below everything still open. They're a quiet record, not something to act on.
- **Position:** a Done section is always the last list on its page (Home: after Projects, only the Treats / Hard Things links below; Shopping: after Wishlist and Acquired). New pages with finished items follow the same order.
- **Look:** a done row has no glass card (no fill, border, shadow or blur), just a hairline beneath it and tighter padding. Its name is struck through, and all its text (name, "4d ago", "undo") is ivory 0.58, the legibility floor. The checked box keeps its sage fill at 0.7 with no glow. The Done heading is ivory 0.58, not sage. Never use container opacity to grey a row: it multiplies into the text and breaks the floor.
- **Checked in place:** a checked habit (and anything else checked where it stands) gets the same row treatment via `.task-item.done`. Habits stay where they are rather than sinking, so your order holds when they uncheck at 5 AM. Done project steps keep their order too (sequence matters) and are just struck through and greyed.

**Adding: one + , a menu when there's more than one way in — non-negotiable.** When something can be added in two or more different ways (typing, reading a photo, or any input method added later), its + opens a small menu listing those ways, and nothing else: no extra links or buttons on the page, no second step hidden inside a form. Use `openAddMenu(btn, { onType, onPhoto })` (extend it with new options rather than building another menu): the `.action-dropdown` look, rows 44px tall, short lowercase labels ("type it", "from a photo"), opening under the +. Each option goes straight to its input: "from a photo" opens the camera / library, and the form or review card opens only once a photo is picked, already being read.
- **Where the + lives:** at the right end of its list's section header ("Errands", "Wishlist"), as the small `.add-btn` circle. On a page that is one list with no section header (Dreams), it ends the subtitle line (`.subtitle-add-row`). **Never on the page title's line, and never a floating action button over the content.**
- **Today:** Errands (`openAddErrandMenu()`) and Wardrobe, "+ Add garment" and every category + (`openAddGarmentMenu()`: the add-garment form opens with the photo in and `analyzePhotos()` running, so the fields fill themselves).
- **One way in, no menu:** a + with a single input method goes straight to it (One-off, Habits, Projects, Treats, Hard Things; Wishlist, where typing and pasting a link are the same text field). When a second method is added to any of them, it gets the menu.
- **Attached, not an input:** a photo that goes along with what you write rather than being read into it (a dream's photo, the outfit prompt's photo) isn't a way of adding; it stays an "Add photo" action inside its own form.

**App header is Home-only.** The `#header` block (Oedipa title, profile switcher, Surprise me, lock) shows only on the main view. Every `show*()` for a secondary view adds `body.secondary-view`, which hides `#header`; the view's own title (`.olympus-header`) is the page header. New views must add `secondary-view` too.

**Wardrobe IA.** Two sections, top to bottom: (1) outfit picker — just the "What should I wear?" primary, which opens the outfit sheet; (2) "My closet" — `.wardrobe-closet-header` with the serif subheader, then "+ Add garment" (tertiary, admin-only) on its own line beneath it, aligned right, then the categories. Categories start collapsed on every visit; saving a garment expands its category. Under the title, `#wardrobe-closet-line` shows a quiet summary (pieces · colors · most loyal).

**Wardrobe history.** "Love it" on a suggested outfit is the only way wears are recorded (`POST /api/wardrobe/wear`, admin-only). Re-spin and × record nothing. Everything else is derived on request by `computeWardrobeStats()` in `server.js` (`GET /api/wardrobe/stats`), never stored:
- **Rows:** a worn piece shows its total ("worn 6 times"); an unworn piece just shows its color. No time-since, no "never worn" (first principle: a kind mirror).
- **Garment card:** tapping a row opens `#garment-overlay`, showing the wear count (only when there is one), "Usually seen with" (pieces worn together at least `FRIEND_MIN_TOGETHER` times), "Its story" (the last `WEAR_STORY_LENGTH` wears with prompt and weather), and origin/memory.
- **Rotation nudge:** `rotationScore()` ranks candidate outfits by days-since-worn before the stylist ever sees them — see below.

**Outfit stylist — code builds and gates candidates, the AI call only judges.** `POST /api/wardrobe/suggest-outfit` splits the decision in two: everything that's a lookup, a number, or a dice roll happens in code first, and the AI call only judges the few things that are genuinely a taste call. This followed from reading [typesafe.ai's "Don't call it a decision model"](https://typesafe.ai/blog/dont-call-it-a-decision-model) — logged to Notion under [AI lab → Judgment vs. decision](https://app.notion.com/p/4134ee47dcf581a28bafc3cd55977c10).

1. **`buildOutfitCandidates(data, stats, weather, exclude)`** (code, no model involved) builds every structurally-valid combo — one top + one bottom, or a dress/jumpsuit alone, each with one pair of shoes if the closet has any — then applies three gates: a weather gate (below `LAYER_THRESHOLD_F` the combo must include outerwear), a shoe gate (below the same threshold, any shoe with `openToe: true` is excluded from the pool — the earlier version only gated outerwear and let open shoes through at any temperature, a real gap caught by testing, not a model quirk), and an exclusion gate (don't reuse a main piece already shown this re-spin). **All three gates relax instead of emptying the pool** if the closet is thin in that category (e.g. one coat, only open shoes owned, or every alternative already excluded) — a strict gate with no fallback can legitimately return zero candidates, which would otherwise mean no outfit at all on a cold week with few jackets. This also replaces the old "ask the model to retry if it reused a piece" round trip: the exclusion gate guarantees it up front.
2. **The wildcard roll** (principle 2, off the hook: `WILD_CARD_ODDS`, 25%) is a dice roll, not a judgment, so it's decided here too: a random unshown piece is picked, and the candidate list narrows to combos that include it — or stays as-is if none do, so the roll never forces an unsuitable piece in.
3. **The AI call** only judges color story, formality, setting (what the venue does to fabric — smoke at Korean BBQ rules out cashmere and silk, grass rules out thin heels; this outranks taste) and taste (loved/passed history) among the survivors, and, if a photo was attached, reads it for the occasion. `STYLIST_RULES` no longer mentions structure, weather or rotation, because code already decided those. `OUTFIT_SCHEMA` is `{ chosenIndex, why, occasion, scores }`, not `{ itemIds, why, occasion }` — the model picks among pre-built outfits by index, so it can't return something structurally broken. `scores` can't be schema-locked to exactly one entry per candidate (Anthropic's structured output only allows array `minItems`/`maxItems` of 0 or 1, not an arbitrary count — a `buildOutfitSchema(candidateCount)` attempt that tried this failed every live call with a 400 until caught and reverted); `STYLIST_RULES` asks for the exact count instead, and the trace-assembly code tolerates a missing or mismatched entry rather than crashing. Opus 5.5 at `effort: 'low'`, `fallbacks: 'default'` (beta `server-side-fallback-2026-07-01`) so a declined request is retried server-side.
4. If no candidates survive step 1 (e.g. the closet has no tops/bottoms/dresses at all), or the AI call fails or is unconfigured, it falls back to `randomOutfitPick()` with no `why` — same as before.

The occasion, weather, `refine` ("Say more?"), the last 6 loved outfits, and the last 6 "Not my style" outfits (`outfitPasses`, recorded by `POST /api/wardrobe/pass`, admin-only) go in the user message alongside the candidate list. The one-line `why` shows in amber under the pieces (`#outfit-why`). Nothing is trained: the model only learns from what each request includes. "Love it" and "Not my style" persist; Re-spin's exclusions live only in the browser for the current prompt. "Not my style" (a `.btn-text` text action on its own line under Re-spin / Love it) records the dislike and immediately spins a new outfit. "Love it" ends the flow and clears the prompt box; closing with × keeps the text so it can be tweaked and asked again. Photo analysis (`/api/wardrobe/analyze-photo`) still uses Haiku 4.5.

Accessories aren't part of candidate generation yet — the old prose rule ("add an accessory only when it helps") is dropped rather than half-ported. If that's missed, it'd need its own step, not a revert.

**The decision trace is real, not illustrative.** `scores` asks the model to rate *every* candidate (not just the winner) 0–1 on color/formality/setting/taste — diagnostic exhaust, not a formula the pick is derived from (the model's `chosenIndex` is still the holistic call; setting outranking taste, say, won't show up in a plain average). Whenever the AI judgment actually completes (not on a random-pick fallback), a trace object is assembled from data already in hand — the gate results from `buildOutfitCandidates` (`weatherGateApplied/Relaxed`, `shoeGateApplied/Relaxed`, `exclusionGateApplied/Relaxed`, `totalValidCombos`), each candidate's `rotationScore` and pieces, the model's per-candidate `scores`, the `chosenIndex`, and `why` — and pushed onto `outfitTraces` (capped at the last 5, same re-read-before-write block as `recentSuggestions`). If the wildcard roll lands, `rotationScores` is re-indexed in lockstep with the narrowed candidate list so the trace's scores don't point at the wrong candidate. `GET /api/wardrobe/last-trace` (admin-only) returns the most recent one, or 404 if none has been recorded yet. This isn't used by the app's own UI — it exists to pull a real decision out for display elsewhere (e.g. the public Oedipa page), after an earlier illustrative mockup of this exact trace shape was flagged as overclaiming what the app actually did.

**Outfit candidates.** `buildOutfitCandidates()` decides structure, weather and rotation in code; the stylist only judges among what it offers. Each spin offers `MAIN_LIMIT` (8) different main pieces (a dress or jumpsuit, or a top), each with up to `VARIANTS_PER_MAIN` (3) pairings that differ in bottom or shoes. Main pieces are ranked by their best rotation score, with one random draw per main piece for ties (most pieces tie, never logged as worn), so each main piece has the same chance whatever its number of pairings: dresses come up about as often as they fill the closet. Never let list order or group size break ties: that once made every spin one dress with eight pairs of shoes. When the wild card is rolled, the candidates are built around it (`mustInclude`); if nothing with it passes the gates, the roll doesn't land.

**Outfit weather.** The weather gates only work if weather arrives, so it always does: `getUserLocation()` falls back to the last location the phone gave (`lastLocation` in localStorage), and the server falls back to home (`HOME_LAT` / `HOME_LON`, default San Francisco). `fetchWeather()` reads now plus today (low, high, `rainChance`) from Open-Meteo, then MET Norway if that fails (Railway's shared IPs can hit Open-Meteo's free limit; MET needs the `WEATHER_UA` User-Agent and has no rain probability, so any two rainy hours left today make it wet), keeps each answer `WEATHER_CACHE_MS` (20 min) per place, and logs every failure. If both fail, the gates play safe as if cold and wet; a day is `wet` when something is falling now or rain is at least `RAIN_CHANCE_WET` (40%) likely. A wet day gates like a cold one (outerwear and closed shoes required) and adds the rain gate: no silk, satin, suede or velvet (`DELICATE_IN_RAIN`). Every gate relaxes rather than emptying the pool.

**Outfit sheet.** The whole ask-and-answer happens in one bottom sheet (`#outfit-overlay.sheet-overlay`, `.sheet-content`), never in a field on the page that jumps somewhere else. It rises from the bottom and sits on the keyboard (`liftSheetAboveKeyboard()` sets `--keyboard-inset` from `visualViewport`). Two states in the same sheet (`showOutfitState()`):
- **Asking** (`#outfit-compose`): the serif question "What's the day like?" as the sheet's title, a text box that grows with the words (`growOutfitBox()`, up to ~6 lines), "Add photo" / "Remove photo" (`.btn-text`) with the photo's preview, and **"Build outfit"** (primary). "What should I wear?" on the page opens it with the cursor already in the box. Words, a photo, both or neither: an empty ask means "just today" (weather and taste).
- **Answering** (`#outfit-result`): what you asked on one line with "edit" (back to Asking, words and photo kept), the weather, the pieces, the amber why, then **"Say more?"** (a one-line field: its words go with every re-spin as `refine`, "after seeing the last outfit, the user adds…"; Enter re-spins), Re-spin / Love it, and "Not my style". While a spin is asked for, the tapped button waits (`.is-waiting`).
- × or a tap outside closes and keeps the words and photo for next time; "Love it" records the wear and clears everything.

**Outfit photo.** In the sheet's Asking state, "Add photo" (a `.btn-text`) attaches one picture to the request: a party flier, an invitation, an outfit to echo. Words, a photo, or both are enough to ask. The app resizes it to 1568px JPEG (`attachOutfitPhoto()`) and sends it as `photo: { image, mimeType }` with every request for that occasion, so Re-spin sees it too; it is never saved (`uploadedPhotoFrom()` in `server.js`). The stylist works out what it is: a flier is read for the event, theme, dress code and time (current weather is then only a hint); a look is matched to the closest candidate in spirit. It returns `occasion`, its reading of the photo in under 8 words, which replaces the prompt echo and is saved as the wear's prompt when nothing was typed. A new or removed photo starts a fresh set of spins; "Love it" clears it, × keeps it.

**Dossier — removed.** Garments once had an AI-written Pynchon "dossier" on their card. It was removed: it ran long and crowded the card. Don't reintroduce it without asking. Wardrobe rows have no dblclick-to-edit; edit from the card's Edit button or the row's edit link.

**Back buttons:** Secondary views (Olympus, Treats, Hard Things, Shopping, Wardrobe, Dreams) use `.back-btn` — a bare `‹` chevron via `::before`, no label, no border. Context makes navigation legible without naming it.

**Floating nav:** A radial fan fixed at the bottom of every screen (`#floating-nav-dock` → `#floating-nav`). Closed, it's a single Liquid Glass circle (`#floating-nav-core`) showing the current view's icon in amber. Tapped, the core fills sage, its glyph turns 135° into an ×, and five 56px glass petals (Home, Olympus, Wardrobe, Shopping, Dreams, left to right), each with its name beneath (`.floating-nav-label`, 0.7rem uppercase), spring out in an arc above the 64px core, one after another (`NAV_FAN`: radius 128, −175° to −5°, the room the labels need; 45ms stagger open, 30ms close). The current page's petal and label are amber. While open, `#floating-nav-scrim` dims and softly blurs the page (plum 0.62 + 6px blur) so the menu is the only thing in focus; a tap on it closes the menu without reaching anything underneath. Folds back after `NAV_IDLE_MS` of no interaction, on any scroll, on a tap outside, on Escape, and `NAV_SETTLE_MS` after a jump. No demo loop: it never moves on its own. Key functions in `app.js`: `expandNav()`, `collapseNav()`, `setNavOpen()`, `setActiveNav(key)`. `setActiveNav(null)` (Treats, Hard Things) highlights nothing and the core falls back to the Home icon. Adding a destination = one `.floating-nav-item` in `index.html` + one entry in `NAV_DESTINATIONS` + a `setActiveNav()` call in its `show*()` function; five is the ceiling at this radius, so widen `NAV_FAN` before adding a sixth. Treats and Hard Things stay as `.tertiary-link` text at the bottom of the main view. Anything `position: fixed` near the bottom must sit above the core, and `body` bottom padding must clear it. No floating add buttons: every list's + sits at the end of its section header, or of the subtitle line on a one-list page (Dreams: `#dreams-add-btn`), never on the title's line.

**Profile selector logo:** `logo.jpg` displayed at 200px with `mix-blend-mode: screen`, radial `mask-image` fade, and amber `drop-shadow` — the brain emerges from the dark gradient rather than sitting as a distinct image.

## App Icon & Visual Reference — Non-Negotiable

`public/apple-touch-icon.png` (180×180) and `public/favicon.png` (32×32) are the canonical icons. **`public/logo.jpg` is the high-quality design reference** — consult it before making any visual decisions.

**Design (from logo.jpg):** Top-down anatomical brain on a near-black background (much darker than the UI's `#2d0a2e` — the brain floats in near-darkness). Golden amber continuous outline traces the full silhouette, with visible rounded gyral bumps along the edge.

- **Left hemisphere:** Bold, fluid sulci in sage green (`#b5c99a`) that bloom toward ivory/white at their peaks. Three prominent arcs — one large S-curve, one U near the top, one lower arc. A glossy specular highlight in the upper-left gives it a glassy, living quality. This side is defined, illuminated, present.
- **Right hemisphere:** Sulci present but ghosted — smaller, less defined, fading before they end. No specular highlight. Darker, more recessive. The dissolving quality is the point, not a defect.
- **Center fissure:** The warmest element. Amber-orange glow (`#d4902a` to near-white at peak) radiates from the base of the fissure upward, like an inner light source. This is the emotional center of the icon.

**Visual language to carry forward:** Any future illustration, loading state, overlay, or UI element should feel like it belongs in the same world as logo.jpg — near-black ground, amber inner light, the left-right split between the structured and the dissolving. The wabi-sabi asymmetry is a design principle, not a stylistic accident.

## Interaction Design Decisions

**Tap-to-edit vs. explicit edit buttons**
Project steps use tap-to-edit (click the text to edit inline) with no button. All other task categories (one-offs, habits, projects, treats, hard things) keep an explicit edit button. Rationale:

- Steps have no checkbox, so a tap on text is unambiguous. Edit buttons would clutter small rows.
- One-offs and habits sit next to a checkbox — a single tap on text to edit is too easy to confuse with completing the task. The existing `dblclick` handler is the right compromise there.
- Project titles and treats/hard things keep the button because discoverability matters; the button signals that editing is possible. It's low-opacity until hover so it doesn't clutter the UI.
- Removing edit buttons everywhere would look cleaner but risks accidental edits while scrolling on mobile, and new users would have no cue that text is editable.

Rule of thumb: **tap-to-edit is appropriate when there is no competing single-tap action on the same row.**

## Instructions for Claude

- **Non-coder friendly:** Explain logic changes in plain English.
- **Modular:** Don't overwrite existing CSS patterns or the `tasks.json` structure. Add to them.
- **No inline styles.** All styling in `style.css`.
- **Keep server.js for API/logic, app.js for DOM/UI.** Don't mix concerns.

## Deployment

- **Live app:** https://life-day-by-day-production.up.railway.app (Railway, Hobby plan)
- **GitHub:** https://github.com/imperfectsunset29/life-day-by-day
- **Persistence:** `tasks.json` / `tasks-fg.json` saved to Railway volume at `/app/data`. Falls back to `__dirname` for local dev.
- **Deploy workflow:** push to `main` → Railway auto-redeploys.
- **Env vars:** `ADMIN_PASSWORD` (VC), `FG_ADMIN_PASSWORD` (FG). Neither set = both profiles open in dev mode.

## Next Steps

- [ ] **Update Live Status on Notion page** each session. Format: `X projects active. Y ascensions. Olympus holds N.`
- [ ] **Append to The Chronicle** when a meaningful decision is made. Prune Notion to 3, append full log to `project_chronicle_log.md`.
