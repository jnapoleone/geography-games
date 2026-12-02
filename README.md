# Geography Games

Study games for Grade 9 Geography (CGC1D).

## Geo Review Base Camp

`index.html` is a quiz and flashcard site for Unit 1 (maps, latitude and longitude, time zones, seasons, plate tectonics), Unit 2 (landform regions of Canada, weather and climate, climate graphs) and Unit 3 (natural resources, water, forestry and fishing, Canada's forests, sustainable development, fisheries history, mining). Exam practice mixes all three units (4 questions from Unit 1, 3 from Unit 2, 3 from Unit 3) for the December exams.

- Quizzes are 10 questions. Missed questions come back at the end until they're answered correctly.
- Flashcards: tap to flip, then mark each card "Got it" or "Again".
- Best scores are saved in the browser on the device you use.

## Geo Swipe

`swipe/index.html` is a phone-first card feed (same format as English Swipe) with a deck for each lesson from Oct 16 to Dec 1 (earthquakes and volcanoes through forests and sustainable development), exam review decks for Units 1 and 2, a Unit 3 review deck, Unit 2 test prep, Rematch decks built from the progress Sheet, and mixed review decks.

- Swipe up through explainer cards and quick checks. Missed checks come back a few cards later.
- "Ones I've missed" replays only the questions answered wrong.
- "Progress (for parents)" in the deck menu shows sessions, best scores and weakest topics. Saved on the device only.

## Progress sync

`sync.js` (loaded by Base Camp and Geo Swipe) sends right/wrong results to a private Google Sheet so reviews can target what gets missed. Same setup as English Games.

- Sends only a random device id, card/question ids, right/wrong, scores and timestamps. No name and nothing typed.
- The first time it runs on a device, it copies the progress already saved there. Results wait on the device while it's offline.
- `sync/Code.gs` is the Apps Script for the Sheet. Posting can only add rows. Reading gives back a progress summary, and only with the parent key (Script properties > `PARENT_KEY`).
- Progress (for parents) in Geo Swipe shows **All devices** once the parent key is entered on that device. A device with the key saved never sends answers.
- `parents/` is one page for all subjects (Geography, English, Science) from all of his devices. It uses the same parent key.
- Sync is off while `ENDPOINT` in `sync.js` is empty.
- Item ids: Swipe = `deck-index`, Base Camp = `deck-index` in `DATA.questions`. Always append new cards and questions at the end so the ids stay stable.

Study practice only. Not for handing in.
