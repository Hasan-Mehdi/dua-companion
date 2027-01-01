# Changelog

Every commit to Dua Companion's private source repository, newest first: the title only. Written by the
source repository's `scripts/sync_showcase.py`, which makes one commit here for each one there, with
its date.

## 2027-01-01

- App: a last pass over everything: saved places follow the shortened texts, and a few vowel marks and readings
- Recognition: scored again before the release, and the decoder's Python brought in line with the page
- App: a check of every screen, and what it found put right
- Texts: 3,021 corrections to the Arabic, the readings, the translations and the titles, each checked by a second reader
- App: a du'a's page begins under its bar and ends with its last line

## 2026-12-28

- Docs: the README and the evaluation page brought up to date with today's app
- App: closing the search or a du'a's page no longer freezes the phone for a moment

## 2026-12-27

- Texts: the du'as of 27 Rajab and 3 Sha'ban; the Arabic read through and corrected
- Tests: the ones that run the page on every text make their own copy, so they pass on a fresh checkout
- Docs: the store papers brought up to date, the shorter explainer, and pictures of today's app
- App: learn by heart, share a line or report a mistake, layouts for tablets, folds and cover screens, kids mode by day and by night
- Texts: Urdu for every line of every text, not shown in the app yet

## 2026-12-24

- Docs: the store release's papers, the majlis and gathering measurements, the explainer and the demo with today's app
- App: the letter model for gatherings, a layout for the phone on its side, light and Arabic, the calendar, and a store build
- Texts: a second audit's corrections, three texts for the Nights of Qadr, the a'mal as programmes, Arabic names and notes
- Server: an idle or stalled connection ends quietly on Python 3.10 too

## 2026-12-21

- Docs: Tilawa v3's model tried as the stream decoder's ear; the stop check runs only when mirrored files change
- Page: a counter under lines and passages said several times; a Tonight card every night; fixes ahead of a store build
- Sayings finished before a du'a is named: a count from the letter frames, in Python and JavaScript

## 2026-12-20

- Docs: the layout tour moves from CLAUDE.md to docs/layout.md; a fast check script and blocked git commands for Claude Code

## 2026-12-16

- Docs: the faint-reader change measured again on other ordinary readers, with correct word times
- Docs: the page's search measured at last, and a night of agents' trials, checks and fixes
- Bench: word within one and within half a second, the delay to a word's highlight; hooks for trials
- Letter-model trainer: a gentler continuation, the teacher's weight, validation on held-out reciters; a tlog set
- Android: parity at the page's real steps, the letter model keeps its context after a failed run, no USB inspection
- Phone tracker: the predict step and the alignment about seven times faster, outputs unchanged
- Page: search every second only while speech is fresh; rooms keep their secret; session audio no longer piles up
- Server: limits on the ear socket and uploads, a host secret for rooms, local listening by default

## 2026-12-15

- Docs: a literature search and a code review by agents, and what to try next
- Training and harvest scripts: reading from an SSD copy, more voice sets, accented voices
- Android: the activity, manifest and icons; fonts from the APK; sessions pulled over USB
- App: home cards and search, a text's background sheet, settings, kids and practice polish
- Texts: closing du'as, Amman Yujib, Sahifa 7, the salaam after prayer, line fixes; the home lists' order
- Engine: stock phrases and repeated lines, naming by look-back, a decoder that notices a faint reader

## 2026-11-06

- Public showcase: commit titles copied to Hasan-Mehdi/dua-companion
- Docs: 549 texts, repeat counts, the decoder's du'a on screen, the Android app
- Android app: the page from the APK, its three models native
- Texts: the a'mal surahs, a ruqyah, the adhan and iqamah (549); repeated lines restart free

## 2026-10-28

- Docs: trusting the letter model less for ordinary readers, not adopted
- Page: energy-assisted speech gate by default

## 2026-10-27

- Sessions arrive in 5 s pieces; visits log and scripts/visits.py

## 2026-10-23

- Docs: sessions as bench and training data; ordinary readers write-up tightened
- Page: steady loading bar, no mode switch flash, mic stops on leaving the tab

## 2026-10-19

- Accent fold for ordinary readers, text fixes, taqibat duas, page updates
- Explainer: move the animation sources to docs/explainer and re-render

## 2026-10-07

- Demo films: recaptured at a phone's pace; docs/demo explained
- follow_eval: import stream_ctc where it is used (CI has no torch)
- README demo: today's page, with the streaming letter model
- Docs: today's numbers for the phone and server engines
- Phone engine: streaming CTC student, distilled Whisper, phone decoder defaults
- Server engine: whisper-turbo-srv2, 3 s CTC windows every 0.05 s, a server profile; noise bench

## 2026-10-06

- Explainer rounds 8 and 9: one recitation, start to end, with its sound

## 2026-10-05

- Demo films: Kumayl and Ashura recaptured from cleaner starts; story film round 2
- README: du'a named within 10 s of the first words no other text shares
- README demo caption: what the gold and white boxes are
- README demo: the real page beside what each model hears
- README: today's results from the scenario bench, practice mode, an honest quick start, shorter
- CI: install the web extra; numpy fallbacks match the numba paths
- Docs: CLAUDE.md, and README, development, evaluation and how-it-works brought up to date
- Explainer round 7: two questions, two listeners; the stream decoder on a real go-back
- Demo films: five phones with audio, and the story film; the old recorder removed
- Harvest: Opus re-encode, ffmpeg decoding for labelling, no clips past a file's end
- Session log: battery level and charging; session_report shows drain and slowdown
- Page: practice mode, RemoteEar for the server engine, one capture at a time
- Server engine: the page's own engine, with Whisper and the CTC model on the server (/ws/ear)
- Practice mode: the line checker (Python and JS), its bench lane, the Tarteel research
- Popularity counts: a Mafatih block no longer shares every run with its own corpus text

## 2026-10-04

- Next line on evidence, on by default; shared-passage keep and B1 removed; write-up
- Fix the switch confirmation under two position() calls; same-text scoring by the tracker's spelling

## 2026-10-03

- Tracker: switch_sure (off), and same_as stays empty while the old du'a is held
- Next-line gate v2 (still off): compare the words reached, hold through ties, skip identical text
- Shared-passage rules for the tracker, B1 for the stream decoder, jump diagnosis (all off)
- Stream decoder: evidence gate into the next line (off), bench guard, page stream settings
- Write-up: finding the du'a, the perfect-ear split, prior adopted, harvest retrains
- Tracker prior by how often each du'a is recited, on by default (0.5)
- Popularity prior (off), fairer bench scoring, harvest clip cache for Whisper training
- English for the added Mafatih texts, from duas.org's older pages
- Add Du'a al-Sabah, al-'Adeelah, al-'Asharat and Munajat 2-15 from Mafatih
- The stream decoder is the page's default; focused start; real-page check
- Stream decoder: talk filler takes blanks free and resumes anywhere; follower timing in the log
- Stream decoder: blank bias, du'a-change guard, lapse during speech; bench write-up
- Scenario bench for every way people read; stream decoder; capture clock check

## 2026-10-02

- Phone word follower, latency, stops, repeats, jumps; data harvest tooling

## 2026-09-28

- README: a results chart, a tighter front page, the new demo's caption
- Explainer on the 505-text corpus, with current results
- Demo: the app finding and following a held-out reciter, beside the sound
- README in the shape of a project front page; the depth moves to docs/
- CI: declare yt-dlp; checkout and setup-python on Node 24
- README: 505 texts; the reliability write-ups and newer modules
- Reader: favourites, "for tonight", fonts and text size, share a line
- Reliability run, step 4: Tilawa's FastConformer vs wav2vec2; wav2vec2 stays
- Reliability run, step 3: where the word follower's line lag comes from
- Reliability run, step 2: measure the phone's speech gate; legacy stays
- Reliability run, steps 0-1: a frozen manifest and label provenance
- Cap debug-session uploads; a dropped upload leaves no .part behind

## 2026-09-27

- "I'm here": a tap on a line moves the tracker and the display there
- Shared passages spelled differently count as one, for the lock too
- Hold out test venues by channel name too; read holdout files once
- transcribe_windows: don't load CTC models through the Whisper loader
- Instruction lines out of the Arabic; the last untranslated lines found
- Mend duas.org's line slips: swapped fields, late readings, blank English
- Translations and readings for the duas.org and duas.pro texts

## 2026-09-26

- Show a passage several texts share instead of withholding it
- Names people recognise for the scraped texts; drop a font-test page
- One transliteration style for every line, from the vowelled Arabic
- Follower doc: measured GPU word-step latency on the phone server
- Follower round 2 results: gate failed on train, no test look; ?words=ctc live check
- Research notes: current-state review and execution plan (2026-09-26)
- Debug sessions and an opt-in CTC word follower in the app
- CTC word follower, round 2: lag diagnostics and line-onset options
- Fetch and cut majlis and ordinary-voice test audio
- Keep test venues and test voices out of training
- Held-out test sets beyond DuaPlayer: a registry, gold/silver tiers, review round-trip
- CTC word follower: an experiment, not wired in
- Tools for a real-user test set
- CTC stream dumps for the pause benchmark
- Harvest Al-Fatemah IC streams and cut the du'as out of them

## 2026-09-25

- README and results for the 506-text corpus and the new phone model
- Phone app: switch to the whisper-base fine-tune trained on more voices
- Write up the pause handling (docs/results/pauses.md)
- Grow the corpus from 91 to 506 du'as and ziyarat; more training audio
- Follow pauses, unknown du'as and ordinary voices; align 30x faster
- Rework the explainer: an introduction, then one idea at a time
- Research a noha mode: language ID, cross-script lyrics matching, fine-tunes
- Redo the explainer in 3Blue1Brown style
- Add feature demo and Manim explainer animations to the README
- Rebuild as a live du'a follower: HMM score-following tracker, fine-tuned Whisper, on-device web app

## 2026-06-28

- initial commit
