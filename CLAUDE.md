# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Study games for one student's Grade 9 Geography course (Ontario CGC1D), served as a static site on GitHub Pages (`.nojekyll` at the root). There is no build, package manager, linter or test suite. Every page is a single self-contained HTML file with inline CSS and JS.

- `index.html`: Geo Review Base Camp, with 10-question quizzes and flip flashcards for Units 1, 2 and 3.
- `swipe/index.html`: Geo Swipe, a phone-first vertical card feed with lesson-by-lesson decks. Most new content goes here.
- `today/index.html`: Today's Geography, the exam-week checklist (Dec 12–17). **One subject per site**: the same file is in `english-games/today/` and `science-games/today/`, differing only in `SUBJECT` (and title/accent); keep the copies identical otherwise, `PLAN` included, and never show one subject's steps on another subject's site. The subjects' own day-by-day plans are hidden in favour of it, so change the plan here. `PLAN` links decks by hash (`swipe/#rm`, Base Camp `#quiz-mix`/`#cards-u1`). Tapping a step sets sessionStorage `fromToday`, and the linked app then points its back arrow at its own subject's list. A step ticks itself off when that device's app saved a finish of the deck on or after the step's day, wherever he opened it: `decks[id].fin` in each Swipe (Geography and English save it since Dec 12), `boss.last` in Science, `geo-runs` in Base Camp. Unfinished steps carry over until the exam: he isn't expected to follow the plan to the day.
- `diagrams/<topic>/index.html`: standalone animated explainers (SVG + CSS/SMIL), not linked from the decks or Today's list; the parent shares them directly. `break-move-drop/` covers weathering, erosion, deposition and glacial till, with six unsaved quick checks. `seasons/`, `landform-regions/`, `climate-numbers/`, `time-zones/` and `exam-morning/` (a one-page review of the whole course) follow the same pattern. Each one marks itself done in localStorage `diagrams.v1` once all its checks are answered (not in parent mode), with `<key>score` such as "5 of 6"; that ticks its step on Today's list and shows the score. Today's list has no hand ticks. They save and send nothing, so they don't load `sync.js`.
- `sync.js`: shared by both pages. It handles progress sync and parent mode.
- `sync/Code.gs`: the Apps Script receiver pasted into the private progress Sheet. It isn't served by the site.

To preview, serve the repo root, for example with `python3 -m http.server`, and open `/` and `/swipe/`. `sync.js` works out the app name from whether the path contains `/swipe/`, so serve from the root rather than opening the files directly.

## Content model

**Swipe** (`swipe/index.html`)
- `DECKS` maps a deck key to its name and subtitle.
- `CARDS` is one flat array built with `L(deck, topic, heading, bodyHtml, example, test)` for explainer cards and `Q(deck, topic, question, options, answerIndex, why, test)` for quick checks.
- The last argument labels which lesson or test the card is from. Files define shared label constants such as `LS` and `LW` for this.
- Missed checks get queued again a few cards later. The `missed` pseudo-deck replays them.

**Base Camp** (`index.html`)
- `DATA.questions` entries have `deck`, `prompt`, `correct`, `wrong[]`, `hint` and `explain`.
- `DATA.cards` entries have `deck`, `term` and `def`.
- `DECKS` lists `mix` (shown as "Exam practice"), `u3`, `u2` and `u1`. The `mix` quiz is 4 questions from `u1`, 3 from `u2` and 3 from `u3`.

**Ids are positional.** An item's id is `deck + "-" + index` in its array (`CARDS.forEach((c,i)=>c.id=c.deck+"-"+i)` and `q.qid = q.deck+"-"+i`). Saved progress and the Sheet depend on these ids, so:
- Always append new cards and questions at the end of the array.
- Never reorder, insert into the middle of, or delete existing items.
- Fix the wording of an existing item in place.

## Schedule

- Final exams run December 14–17, 2026, one exam a day. **Geography is Mon Dec 14 at 9:15** (school schedule); English is Tue Dec 15 and Science Thu Dec 17. Base Camp has a day-by-day exam plan (`#plan`, Dec 9–14) that links Swipe decks by hash (`swipe/#ex1`, `#missed`). Exam review exists: Swipe decks `ex1` and `ex2` plus `u3`, and Base Camp's Exam practice quiz. Add anything taught before the exam to them, and a Rematch deck from the progress Sheet's misses a few days before.

## Content rules (from the repo's history and comments)

- Content follows the teacher's slides, handouts, textbook pages and videos. The comment block above `DECKS` in Swipe logs which lessons are covered. Update it when you add a lesson.
- Keep everything plain geography study material: no video-game themes, characters or obstacle courses.
- Leave out answers to anything that is homework or gets handed in: worksheets, notebook questions, Apply It!/Viewpoints questions, research and discovery tasks. These games are study practice only.
- Keep the student's and teachers' names out of code, comments and commit messages; the repo is public. Refer to "the teacher".

## Progress sync and parent mode (`sync.js`)

- Both pages load `sync.js?v=N`. When you change `sync.js`, bump `N` in **both** `index.html` and `swipe/index.html` so devices don't keep a cached old copy.
- The pages call `Sync.log(kind, item, result, value)` with kinds such as `open`, `start`, `answer` and `finish`. Every field must match the strict patterns in `sync/Code.gs` (`WORD` / `LONG_WORD`: letters, digits and `_.:-` only), or the Sheet drops the row. That's why scores are sent as `"7of10"` and topics are slugified.
- Only a random device id, item ids, right/wrong, scores and timestamps are sent. Never send a name or anything the student typed.
- Events queue in localStorage (`geoSync.*`) and are flushed in batches. On first run, `backfill()` copies existing local progress from the `geoSwipe.v1` and `geo-best` keys. Renaming those localStorage keys breaks the backfill and resets saved progress.
- `sync/Code.gs`: `doPost` can only add rows. `doGet` returns a progress summary (per deck and per question, no device ids) and only to a request carrying the parent key, which is stored in the script's Script properties as `PARENT_KEY` (12+ characters or it is always refused; tell the parent this upfront; letters and numbers keep the browser test link working). Never put the key in the site's code, and never make `doGet` return raw rows.
- The parent needs to see progress from any device: that's the point of the Sheet. Swipe's Progress (for parents) panel shows "All devices" from `doGet` once the parent key is entered; the key is kept in that browser only under `parent.key`, a name SHARED with the English and Science apps (all three are on jnapoleone.github.io), so the parent types one key once per device. The same value is set as `PARENT_KEY` in each subject's Apps Script. A device with the key saved has sync fully off (no backfill, no sending), so a parent checking or testing never pollutes the record.
- `parents/index.html` is the combined parent page for all three subjects. Its `SUBJECTS` list holds each subject's Apps Script URL and the app pages to probe. Each app page sets `window.StudyManifest = {subject, app, title, decks:[{id,name,checks,quiz?,qids?}], items:{itemId: question text}}` (`qids` lists a deck's item ids when they aren't `deck-index`, as in Science), where `app` is the app name used in `Sync.log` and the Sheet. Keep `doGet`'s summary format and `StudyManifest` identical across subjects: the combined page depends on both.
- After changing `sync/Code.gs`, the parent has to paste it into Apps Script and redeploy as a new version of the same deployment (Deploy > Manage deployments > Edit > New version) so the URL stays the same.
- Sync is off while `ENDPOINT` is empty.
- Parent mode (`window.Parent`) is switched on from Swipe's parent panel and shared by both pages. While it's on, nothing is sent and neither page saves progress: both stores check `Parent.on()` before writing. It turns itself off after 30 minutes with no taps. Any new code that saves state must check `Parent.on()` the same way.
