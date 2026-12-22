# 1BMATCS301 · Probability, Distributions and Statistics — static website

A single, self-contained study page for **VTU 1BMATCS301 Probability,
Distributions and Statistics** (Semester III, Scheme 2025, ASC). Every course
fact on it — credits, hours, CIE/SEE split, CO1–CO5, module topics and hours,
the fourteen tutorial topics, both CCA activities with both rubrics, the term-work
and self-learning tables and the passing gates — is quoted from the official
five-page 2025-scheme syllabus.

The page's job is different from its 1BCS302 sibling: this course has a **real
lecture series**. The playlist
(`PLI1xJ4PAOkpA`, 73 videos = **68 lectures + 5 module walkthroughs**) is filed
lecture by lecture under the 2025-scheme module that actually contains the
lecture's topic — **10 / 11 / 12 / 11 / 24** — and every one of the 68 cards
links straight to its video.

Same design system as the 1BCS302 / 1BCS303 / 1BCS304 / 1BCS305 pages — same
tokens, same components, same interactions. No build step, no framework, no
dependencies beyond Google Fonts.

**The practice material is real and linked**: the 9-page **January 2027
exam-preparation question book** — 52 worked questions (12 / 9 / 11 / 8 / 12 by
module), ten short-answer items and a formula sheet per module — sits on the page
with a per-module range (M1 Q1–Q12, M2 Q1–Q9, M3 Q1–Q11, M4 Q1–Q8, M5 Q1–Q12),
a card in the walkthrough section and a pill on every module. It is the
lecturer's own practice set: **not** an official paper, and the document itself
says no 2025-scheme 1BMATCS301 SEE paper was verified. There is still **no notes
book and no slide deck** for this course, and the page says so instead of
inventing them.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~183 KB) |
| `1BMATCS301-syllabus.pdf` | The supplied syllabus, 5 pages, served with the site |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy (`pds-1bmatcs301`) |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

Nothing else is required. Open `index.html` in a browser and it works offline
(only the YouTube players need a network).

---

## The documents this page is built from

| Document | What it is | How the page uses it |
| --- | --- | --- |
| `25 Scheme Maths.pdf` (shipped as `1BMATCS301-syllabus.pdf`) | 5 pages, scanned/image-only: ASC, 4 credits, 3:2:0, L:T:P:SL&TW:TH = 42:28:0:50:120, CIE 50 / SEE 50, CO1–CO5, five modules (8+8+9+8+9 h), fourteen tutorials, the CIE 25 + 25 split, both CCA rubrics, TW and SL tables, four textbooks, seven references, six e-resources | Quoted verbatim in the course facts, the module accordion, the tutorial section, the CO table, the exam guide and the FAQ |
| The VTU copy | Pages **1–5** of the 59-page VTU 2025-scheme Semester-3 bundle at `vtu.ac.in` (`34cscommsyll.pdf`; 1BCS302 is page 6) | The “Official syllabus — VTU, p. 1” button, deep-linked to that page |
| Semester-3 bundle, supplied copy | The same 59-page bundle, supplied as a Google Drive PDF on 10 Nov 2026 (`1Eo5jUpeWkPCzIcpZpIB34DvE0jJdKmgj`) — 1BMATCS301 is pages 1–5, the rest is the other Semester-3 courses | The “Semester-3 bundle (59 pp)” button in the facts panel |
| January 2027 question book | 9 pages, supplied as a Google Drive PDF on 10 Nov 2026 (`1aCJTfZmYhd9gFuDaUWvHBVmSSDBv9Fy6`): 52 worked questions with formula → substitution → calculation → conclusion, ten short-answer items, a per-module formula sheet and a source guide ([P1] BMATS101, [P2] BMATS101 model, [P3] 21MATCS41 model, [P4] BCS301, [P5] BCS301 model) | The practice card in the walkthrough section, a pill on every module card, the facts panel and the FAQ |
| The playlist | `youtube.com/playlist?list=PLI1xJ4PAOkpA` — “1BMATCS301 Probability, Distributions and Statistics \| VTU 2025 Scheme”, 73 videos | The 68 lectures in the accordion, the module counts, the playlist buttons |
| Five walkthroughs | M1 `gAEcMxdcHAE` · M2 `guIgjwfQrzQ` · M3 `UrNxQiKF8IY` · M4 `cGeCEnB0F14` · M5 `wR_s5LBp_Gs` | The hero player and the five in-page walkthrough players |
| Textbooks & references | Walpole 9e (TB-1), Spiegel & Stephens 6e (TB-2), Koshy 2e (TB-3), Lipschutz & Lipson 2e (TB-4); references Kreyszig 11e, Grewal 45e, Miller & Miller 8e, Gupta & Kapoor 12e, Hoel/Port/Stone 2003, Ross 6e, Burton 7e | Named, with each module printing the chapters the syllabus prescribes — **not** hosted |

---

## Labels — read this once

The course is **1BMATCS301, VTU 2025 scheme**: **ASC, 4 credits, 3:2:0,
42 lecture + 28 tutorial hours (8+8+9+8+9)**, CIE 50 / SEE 50, SEE theory 3 h.

Four things are kept honest on the page rather than smoothed over:

* **The SEE minimum is printed twice and differently.** The assessment structure
  says “at least 35 % of 50 marks, i.e. 18 marks”; the passing requirements say
  “a minimum of 35 marks out of 100”. Both are quoted; neither is averaged away,
  and the page tells you to ask your department which one the paper follows.
* **The CCA rubric scale has no 3.** Superior (5), Good (4), Fair (2), Needs
  Improvement (1) — reproduced exactly as printed, not renumbered.
* **The lecture titles say BCS301.** The series was recorded before this
  syllabus existed, against the earlier *Mathematics for Computer Science*
  course. Every printed title is kept as the channel uploaded it; the topic line
  above it is the 2025-syllabus topic, and each lecture is filed under the module
  that contains that topic — nothing is reassigned silently.
* **Nothing is invented.** No 1BMATCS301 question *paper* is claimed — the
  practice set is labelled as independent practice material with editorial marks
  and Bloom levels, adapted partly from older BMATS101 / 21MATCS41 / BCS301
  papers, and it repeats the document's own statement that no 2025-scheme
  1BMATCS301 SEE paper was verified. The syllabus prints no theory question-paper
  pattern and the page says so. No notes book or deck exists and none is faked.

---

## Sections

1. **Hero** — the Module 1 walkthrough player, the facts, module chips that open
   the matching accordion item.
2. **Why** — what the page is built around, plus the one flag box.
3. **The series** — a five-module accordion: syllabus topics, prescribed
   chapters, all of that module's lectures (real titles + YouTube links),
   the walkthrough, resource pills, and a tick-box that moves `0 / 68 watched`;
   a search box filters the whole series. Beside it the course-facts panel and
   the five-module syllabus table.
4. **January 2027** — the five walkthroughs in one shared player with an M1–M5
   playlist, the module lecture counts, the playlist link, and the **practice
   card**: 9 pages / 52 worked questions / 10 short answers with the per-module
   Q-ranges and the “not an official paper” caveat.
5. **Tutorials & CCA** — the fourteen printed tutorial topics, the CIE 25 + 25
   split, both CCA activities, both rubrics (5 · 4 · 2 · 1), the term-work
   30 h and self-learning 20 h tables, and the 20/50 eligibility gate.
6. **Study time planner** — days, hours per day, module selection, day-by-day
   schedule with an honest “this is not enough time” warning.
7. **Course outcomes** — CO1–CO5 verbatim, the four prescribed books and seven
   references, and the six e-resources the syllabus prints (NPTEL 111105090,
   Class Central, MIT OCW 18.05, ProbabilityCourse.com, Class Central ×2,
   GeeksforGeeks).
8. **Exam guide** — the printed assessment structure, the twice-printed SEE
   minimum, a four-step routine, a final-day plan and marks people leave behind.
9. **Teacher**, **FAQ** (11 questions), **start CTA**, **footer**.

---

## Editing

Everything lives in `pds301_data.py`; `build_pds301.py` turns it into
`pds-site/index.html`.

```bash
python3 build_pds301.py                                      # rebuild
python3 -m http.server 8214 --bind 0.0.0.0 --directory pds-site
python3 verify_pds301.py http://127.0.0.1:8214/              # 394 checks
```

| You want to… | Change |
| --- | --- |
| Swap a walkthrough | `WALKTHROUGHS` (player, playlist button and YouTube link follow) |
| Feature a different video in the hero | `ROADMAP_VID` |
| Move a lecture to another module | that lecture's entry in `MODULES[…]["lectures"]` |
| Add a new lecture | append `{"code", "topic", "title", "url"}` to a module |
| Replace the syllabus PDF | `SYLLABUS_PDF` (the build also copies the file) |
| Move the question book elsewhere | `EXAM_PREP["url"]` — every link, pill and card follows |
| Move the Sem-3 bundle copy elsewhere | `SEM3_BUNDLE["url"]` |
| Change a practice range / count | `EXAM_PREP["ranges"]`, `EXAM_PREP["counts"]` |
| Point the official link elsewhere | `OFFICIAL_SYLLABUS` (currently `…34cscommsyll.pdf#page=1`) |
| Change a tutorial | `TUTORIAL_TOPICS` (fourteen, syllabus order) |
| Change a rubric row | `RUBRIC_LA1` (three criteria) / `RUBRIC_LA2` (two) |
| Change a CO | `OUTCOMES` |
| Change module topics / hours / chapters | that module in `MODULES` |
| Change the site URL | `SITE_URL` (canonical + JSON-LD + share links) |

The build is guarded: it refuses to write the page if a stale course code, a
wrong lecture count, a missing walkthrough id or an unlinked syllabus appears.

---

## Licence / reuse

Teaching material for students. The videos are the channel's own; the syllabus
is VTU's official 2025-scheme document and is also linked at `vtu.ac.in`
(pages 1–5 of the Semester-3 bundle).
