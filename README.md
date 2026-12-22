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

**There is no question bank, no notes PDF and no slide deck for this course, and
the page says so** instead of inventing one. What it does have is the whole
syllabus, all 68 lectures, five walkthroughs, and the printed tutorial / CCA
material that the SEE is actually set from.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~179 KB) |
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
* **Nothing is invented.** No 1BMATCS301 question paper, question bank or
  notes PDF is claimed. The syllabus prints no theory question-paper pattern and
  the page says so; the tutorial list is the syllabus' own closest thing to a
  question bank and is presented as such.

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
   playlist, the module lecture counts, and the playlist link.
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
python3 verify_pds301.py http://127.0.0.1:8214/              # 358 checks
```

| You want to… | Change |
| --- | --- |
| Swap a walkthrough | `WALKTHROUGHS` (player, playlist button and YouTube link follow) |
| Feature a different video in the hero | `ROADMAP_VID` |
| Move a lecture to another module | that lecture's entry in `MODULES[…]["lectures"]` |
| Add a new lecture | append `{"code", "topic", "title", "url"}` to a module |
| Replace the syllabus PDF | `SYLLABUS_PDF` (the build also copies the file) |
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
