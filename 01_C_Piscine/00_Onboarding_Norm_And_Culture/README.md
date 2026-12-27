# Stage 0 — Onboarding, 42 Norm & Culture

**Start here before opening `Shell_00` or `C_00`.** This folder brings together the rules, tools, and culture every 42 learner needs on Day 1 of the C Piscine — so you understand *how* 42 works before writing your first line of C.

---

## Documents in This Folder

| Category | File | Description |
| --- | --- | --- |
| **42 Norm (Current)** | [`en.norm.v4.1.pdf`](./en.norm.v4.1.pdf) | Official **42 Norm v4.1** C coding standard (required for all C Piscine & C Common Core projects) |
| **Norm History** | [`Legacy_Norme/`](./Legacy_Norme) | Historical editions: [`norme_1_8.pdf`](./Legacy_Norme/norme_1_8.pdf), [`norme_2_0_0.pdf`](./Legacy_Norme/norme_2_0_0.pdf), [`norme_2_0_1.pdf`](./Legacy_Norme/norme_2_0_1.pdf) |
| **Peer Evaluation** | [`peer_evaluation_EN.pdf`](./peer_evaluation_EN.pdf) / [`peer_evaluation_FR.pdf`](./peer_evaluation_FR.pdf) | *The Art of Peer Evaluation* — how to give and receive rigorous, constructive defenses |
| **Git & Vogsphere** | [`vogsphere_EN.pdf`](./vogsphere_EN.pdf) / [`vogsphere_FR.pdf`](./vogsphere_FR.pdf) | How to clone, structure, commit, and push submissions on 42's Vogsphere Git server |
| **42 Culture** | [`42_commandements.pdf`](./42_commandements.pdf) | The classic 42 culture commandments and mindset guide |
| **Cursus Manual** | [`cursus_manual.en.pdf`](./cursus_manual.en.pdf) | Overview of the 42 Cursus structure, progression, and expectations |
| **First Steps** | [`ft_debut.pdf`](./ft_debut.pdf) | French introductory onboarding guide for new Piscine starters |

---

## Essential Tools for Local Practice

### 1. 42 Norm v4.1 & Norminette
42 enforces a strict C style guide (**Norm v4.1**) to encourage clean, readable, modular code (e.g., max 25 lines per function, max 5 functions per file, max 80 columns, standard 42 header, no `for` loops, restricted variable declarations).

- **Official Norm Checker:** [**Norminette**](https://github.com/42school/norminette) (`https://github.com/42school/norminette`)
- **Rule of thumb:** Always run `norminette -R CheckForbiddenSourceHeader` before submitting any C exercise. A single Norm error automatically scores **0** in automated grading.

### 2. Moulinette & Exam Experience — Magrathea
At 42, your C Piscine exercises are graded by **Moulinette** (an automated test runner that compiles with `-Wall -Wextra -Werror`, checks the Norm, and runs edge-case tests), and you sit weekly **timed exams** with no internet and no external references.

- **Local Grader & Exam Simulator:** [**Magrathea**](https://github.com/xapet-0/magrathea) (`https://github.com/xapet-0/magrathea`) — provides a local Moulinette-style grader and Exam simulator/sheet tools so any self-learner can practice the real **42 Piscine & Exam experience** locally.

---

## Peer-to-Peer Evaluation Culture

42 has **no teachers, no lectures, and no multiple-choice tests**. You learn by building projects and explaining them to fellow students:

1. **Before an evaluation:** Push your final work, confirm it compiles cleanly with `-Wall -Wextra -Werror`, check for memory leaks, and verify Norminette passes.
2. **During a defense:** Walk your peer through *why* your code works, trace edge cases live, and answer questions honestly. If you cannot explain code you submitted, you do not pass.
3. **As an evaluator:** Read [`peer_evaluation_EN.pdf`](./peer_evaluation_EN.pdf) first. Be thorough, fair, and kind — test edge cases, point out bugs clearly, and never rubber-stamp broken work (or withhold points unfairly).

---

## Vogsphere Git Workflow

All official 42 submissions live on **Vogsphere**, 42's internal Git server (see [`vogsphere_EN.pdf`](./vogsphere_EN.pdf)):

1. Clone the repository assigned to your project/day (SSH key configured).
2. Keep **only** the required submission files inside each `exXX/` folder — no test `main.c` files, compiled binaries, or `.o` artifacts unless requested.
3. Commit and push cleanly, then re-clone into a temporary directory to verify exactly what Moulinette and your peer evaluator will see.
4. **Never force-push or push after the deadline** — grading evaluates the latest pushed commit on the default branch at close time.

---

## The 4-Week C Piscine Rhythm

Once you finish reading this folder, move into [`../01_Core/`](../01_Core) and [`../../02_Exams/`](../../02_Exams):

1. **Days 1–3 — Shell (`Shell_00` → `Shell_01`):** POSIX navigation, permissions, links, pipelines (`awk`/`sed`/`tr`), regex, and Git basics.
2. **Weeks 1–4 — C Days (`C_00` → `C_13`):** Progressive C mastery from `write(2)` and pointers (`C_00`–`C_04`), recursion & CLI (`C_05`–`C_06`), `malloc`/headers/Make (`C_07`–`C_09`), POSIX file I/O & function pointers (`C_10`–`C_11`), to linked lists and binary trees (`C_12`–`C_13`).
3. **Weekend Rushes (`rush00` → `rush02`):** 48-hour team coding sprints judged live by peer/staff defense (ASCII rectangles → Skyscrapers backtracking → dictionary number-to-words).
4. **Weekly Exams (`Exam 00` → `Exam 01` → `Exam 02`):** Timed, isolated coding exams in `../../02_Exams/` (Levels 0–5 practice bank + `42_exam_subjects_with_prototypes.pdf`). Practice locally with [Magrathea](https://github.com/xapet-0/magrathea).
5. **Final Week — BSQ & Final Exam:** [`bsq_en.pdf`](../01_Core/bsq_en.pdf) (Biggest Square dynamic programming team capstone) + the 8-hour cumulative Final Exam.

*Optional extra practice:* [`../02_Extra_And_Reloaded/`](../02_Extra_And_Reloaded) (`piscine_reloaded.pdf`, legacy days, helper tests) and [`../03_Dash/`](../03_Dash) (speed/puzzle dashes).
