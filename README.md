# Intact

Tracked changes for AI-simplified health text. Paste an original health text and a simplified version, and Intact marks whether each limit, time and amount in the original appears the same way in the simplified text. Possible changes and unclear ones are marked for you to check.

Intact compares text. It doesn't decide whether either text is medically correct or easy to understand, and it isn't medical advice.

## Example

The example on the page, invented for illustration, not medical advice:

> **Original:** Take 1 tablet every 6 hours as needed. Do not take more than 4 tablets in 24 hours. Wait at least 2 hours after eating before the next dose. Store below 30 °C. Call your doctor if the fever lasts longer than 3 days.
>
> **Simplified:** Take 1 tablet every 6 hours if you need it. Don't take more than 4 tablets a day. Wait 2 hours after eating. Call your doctor if the fever lasts more than a week.

| In the original | In the simplified text | Reading | Why |
|---|---|---|---|
| 1 tablet every 6 hours | 1 tablet every 6 hours | Same detail found | Same amount, limit and time window |
| Do not take more than 4 tablets in 24 hours | Don't take more than 4 tablets a day | Same detail found | Same amount, limit and time window |
| at least 2 hours | 2 hours | Possible change, check this | Limit word dropped |
| below 30 °C | | Possible change, check this | Not identified in the simplified text |
| longer than 3 days | 2 hours | Couldn't tell, check this | A different amount of the same kind appears |

The last row shows a limit of the approach: "more than a week" has no number, so Intact sees only the other time in the text and can't tell. That's why "Couldn't tell" always says to check.

## Run it

Needs Node.js 26 and Python 3 (only to serve the page; any static server works).

```sh
npm ci
npm run build
python3 -m http.server 8000 --bind 127.0.0.1 --directory web
```

Open http://127.0.0.1:8000. The page needs a server because it loads JavaScript modules. A content security policy stops it from sending anything, and it stores nothing.

## Tests

```sh
npm test
node audit/page.ts --check
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest
```

`npm test` runs the Node tests, including checks that the page's copies of the matcher's rules match the frozen originals and that the frozen files match their fingerprints. `audit/page.ts --check` confirms the numbers on the methods page match the committed score files. The Python tests cover the word lists and the handout selection.

## How it was tested

The full results are on the methods page (`web/methods.html`), and the dated story is in [`docs/build-log.md`](docs/build-log.md).

- A script picked 20 short MedlinePlus health-topic sections once, from a saved snapshot: 10 to build the rules, and 10 test handouts that stayed sealed until the rules were locked.
- Each section was rewritten by free ChatGPT with one prompt: "Rewrite this health handout in simpler words for a general reader."
- None of the 75 tracked details was omitted or changed in the rewrites, by hand check.
- In the test handouts, Intact's extractor found 49 of the 52 details marked by hand. All 3 misses were limits written in ways its rules don't cover.
- On the real test rewrites, 6 of 6 change flags were false alarms, and 2 unchanged details read as couldn't tell.
- To see whether Intact notices real changes, a script changed 17 details in copies of the rewrites and left 21 untouched. Intact caught 8 of the 17 as possible changes and read the other 9 as couldn't tell. None read as same detail found, and there were 0 false alarms on the untouched details. It caught all 6 limit changes, but only 1 of the 6 changed numbers and units.

This is a small test: one chatbot, one prompt, short sections, three kinds of detail and one annotator.

## The audit trail

Each step was committed and pushed before the next could see new data. `git log --reverse` shows the order.

| Commit | Step |
|---|---|
| `91de96e` | Rule fingerprints recorded before any handout was picked |
| `5563f5c` | Handouts picked once from the saved snapshot |
| `cb74498` | Rule addendum recorded before any chatbot output |
| `a7bb3aa` | Matcher built and run on the 10 calibration handouts |
| `d65b222` | Extractor, matcher and predictions frozen (tag `day3-freeze`) |
| `339c79c` | Test handouts marked by hand before the extractor ran on them |
| `62f958c` | Predictions and extractor recall recorded before the test rewrites existed |
| `e133d5a` | Test rewrites saved before the matcher ran on them |
| `5724565` | Hand labels and scores |
| `e7bf1f2` | Seeded test written down before any edit existed |
| `37577d2` | Seeded edits made before the matcher ran |
| `570f0f8` | Seeded test scored |
| `65742a6` | Compare and methods pages |

`locks.txt` lists the SHA-256 fingerprint of each version of the written rules, appended at each step. The rule documents themselves aren't in this repo. `data/freeze_day3.sha256` lists the frozen files.

## What Intact can't see

- Sentences or advice added in the simplified text.
- Whether a detail still applies to the same thing. If "Take 1 tablet with food. Rest for 2 days." becomes "Take 1 tablet for 2 days.", both details read as same detail found. (Invented, illustrative.)
- Anything that isn't a limit, time or amount, such as percentages or "with food".
- Limits written in forms its rules don't cover, such as "3 or more servings" or "less than 10mg". (Invented look-alikes of the 3 misses.)

## Layout

| Path | What's there |
|---|---|
| `src/` | Extractor, matcher and page logic (TypeScript) |
| `web/` | Compare page, methods page and styles |
| `audit/` | Scripts that ran each audit step |
| `data/` | The audit record: source sections, chatbot rewrites, hand marks, labels, scores and seeded edits |
| `tests/` | Node and Python tests |
| `intact/` | The word lists in Python, kept with the handout-selection record |
| `docs/build-log.md` | Dated notes on decisions, failures and fixes |
| `loadtest/`, `web/probe.html` | The load tests that led from Pyodide to TypeScript |

## Credits

<<<<<<< HEAD
- Source sections: [MedlinePlus](https://medlineplus.gov) health topics, U.S. National Library of Medicine (public domain).
- Built with Claude Code. ChatGPT produced the rewrites under test and isn't part of the app.
=======
- Source sections in `data/`: health topic summaries, which MedlinePlus lists as public domain. Source: [MedlinePlus](https://medlineplus.gov), National Library of Medicine.
- Built with Claude Code, which wrote most of the code and tests to my specifications. ChatGPT produced the rewrites under test and isn't part of the app.
>>>>>>> 5e176a1 (Add where the source sections come from)
