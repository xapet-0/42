# 42 Curriculum Archive (Unified Chronological — Classic & 2026)

A curated, SHA-256-verified archive of the **42 School curriculum** — from the 4-week **C Piscine** and **Exams**, through the **unified Common Core** (preserving both Classic and 2026 projects in chronological learning order), into the **10 Outer Core specialization spines** (each starting with its matching specialized Piscine), **Classic Rushes**, and **Career & Internships**.

> **Quick links:** [`CURRICULUM_INDEX.md`](./CURRICULUM_INDEX.md) (complete clickable file tree) · [`CURRICULUM_HOURS_AND_OUTCOMES.md`](./CURRICULUM_HOURS_AND_OUTCOMES.md) (hours & CS equivalency) · [`STAGE_CAREER_AND_CS_MAP.md`](./STAGE_CAREER_AND_CS_MAP.md) (career paths & CS map) · [`curriculum_catalog.json`](./curriculum_catalog.json) (structured catalog) · [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf)

---

## Visual Holy Graphs (2026 & Classic)

### New Holy Graph (2026 Common Core + Outer Core)
![New Holy Graph (2026)](./00_Reference_Graphs_And_Handbook/01_New_Holy_Graph_2026_Dark.jpeg)

### Old Holy Graph — Classic v1 (Earlier Edition, includes `ft_containers`)
![Old Holy Graph Classic v1](./00_Reference_Graphs_And_Handbook/02_Old_Holy_Graph_Classic_v1_Dark.png)

### Old Holy Graph — Classic v2 (Updated Edition)
![Old Holy Graph Classic v2](./00_Reference_Graphs_And_Handbook/03_Old_Holy_Graph_Classic_v2_Light.webp)

### Hexagraph — Ancien vs Nouveau Tronc Commun (57 Weeks / ~2,000h)
![Hexagraph — Ancien vs Nouveau Tronc Commun](./00_Reference_Graphs_And_Handbook/04_Hexagraph_Old_vs_New_Common_Core.png)

---

## Repository Structure (`00_` – `06_` + `99_`)

| Folder | Contents |
| --- | --- |
| [`00_Reference_Graphs_And_Handbook/`](./00_Reference_Graphs_And_Handbook) | All 4 Holy Graph images + official [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) |
| [`01_C_Piscine/`](./01_C_Piscine) | **Admission C Piscine only** — `00_Core/` (`Shell_00`–`01`, `C_00`–`13`, `rush00`–`02`, `bsq_en.pdf`, `en.norm.v4.1.pdf`), `01_Extra_And_Reloaded/` (`piscine_reloaded`, `colle00`–`02`, `evalexpr`, `sastantua`, `match-nmatch`, Legacy Day 09 & Days 10–13, Norme history, helper tests), and `02_Dash/` |
| [`02_Exams/`](./02_Exams) | [`42_exam_subjects_with_prototypes.pdf`](./02_Exams/42_exam_subjects_with_prototypes.pdf) + `Exam_C_Piscine_Levels_0_to_5/` (34 practice exam exercises, Levels 0–5, EN/FR/RO subjects) |
| [`03_Common_Core/`](./03_Common_Core) | **Unified Chronological Common Core (Milestones 00–06)** — Classic and 2026 projects kept together in learning order with explicit status tags |
| [`04_Outer_Core_Holy_Graph/`](./04_Outer_Core_Holy_Graph) | **All 10 Holy Graph specialization spines**, each beginning with its matching `00_Piscine_*` entry folder(s) |
| [`05_Classic_Rushes/`](./05_Classic_Rushes) | Cursus weekend rushes (separate from the admission C Piscine) |
| [`06_Career_And_Internships/`](./06_Career_And_Internships) | Resumes, portfolios, part-time tracks, and internship subjects (`ft_resume`, `Part_Time_I/II`, `Startup_Internship`, `first_internship`, `final_internship`, `projet_cv`, `savoir_relier`) |
| [`99_Uncategorized_Needs_Review/`](./99_Uncategorized_Needs_Review) | [`GameIndex_GameDB_Spec.pdf`](./99_Uncategorized_Needs_Review/GameIndex_GameDB_Spec.pdf) |

---

## Common Core Status Legend & Chronological Map (`03_Common_Core/`)

In the **2026 curriculum update**, 42 transitioned Milestones 2–5 from C/C++ toward Python, algorithms, networking protocols, and AI/RAG engineering. Classic Common Core projects (`minitalk`, `pipex`, `so_long`, `FdF`, `fract-ol`, `minishell`, `Philosophers`, `miniRT`, `cub3D`, `CPP 00–09`, `ft_irc`, `webserv`) were **moved to the Outer Core** rather than removed from 42's pedagogy.

To preserve the clearest possible learning path, this archive keeps Classic and 2026 projects **side by side in chronological Milestone/Rank order** using three explicit tags:

- **`[Core — Classic & 2026]`** — Shared in both the Classic and 2026 Common Core
- **`[New 2026 Core]`** — Added in the 2026 Common Core
- **`[Classic Core → Moved to Outer Core in 2026]`** — Classic Common Core project moved to the Outer Core in 2026 *(preserved here in its original learning position)*

> **Note on `ft_containers`:** Listed in Old Holy Graph v1 and Handbook V8-1 (Rank 5 / Table 2 Rank 6), removed in Old Holy Graph v2, and not present as a PDF in this archive.

| Milestone | Project / Folder | Status |
| --- | --- | --- |
| **M00** | [`00_Milestone_00_Libft/`](./03_Common_Core/00_Milestone_00_Libft) | `[Core — Classic & 2026]` |
| **M01** | [`01_ft_printf/`](./03_Common_Core/01_Milestone_01/01_ft_printf) | `[Core — Classic & 2026]` |
| **M01** | [`02_get_next_line/`](./03_Common_Core/01_Milestone_01/02_get_next_line) | `[Core — Classic & 2026]` |
| **M01** | [`03_Born2beRoot/`](./03_Common_Core/01_Milestone_01/03_Born2beRoot) *(Rank 1 Classic / M2 in 2026)* | `[Core — Classic & 2026]` |
| **M01** | [`04_push_swap/`](./03_Common_Core/01_Milestone_01/04_push_swap) *(Rank 2 Classic / M1 in 2026)* | `[Core — Classic & 2026]` |
| **M02** | [`01_Piscine_Python_2026/`](./03_Common_Core/02_Milestone_02/01_Piscine_Python_2026) (`Python_00`–`Python_10` together) | `[New 2026 Core]` |
| **M02** | [`02_A-Maze-ing/`](./03_Common_Core/02_Milestone_02/02_A-Maze-ing) *(incl. `MLX_Python_Docs/`)* | `[New 2026 Core]` |
| **M02** | [`03_minitalk/`](./03_Common_Core/02_Milestone_02/03_minitalk) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`04_pipex/`](./03_Common_Core/02_Milestone_02/04_pipex) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`05_so_long/`](./03_Common_Core/02_Milestone_02/05_so_long) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`06_FdF/`](./03_Common_Core/02_Milestone_02/06_FdF) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`07_fract-ol/`](./03_Common_Core/02_Milestone_02/07_fract-ol) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M03** | [`01_Codexion/`](./03_Common_Core/03_Milestone_03/01_Codexion) | `[New 2026 Core]` |
| **M03** | [`02_Fly-in/`](./03_Common_Core/03_Milestone_03/02_Fly-in) | `[New 2026 Core]` |
| **M03** | [`03_Call_Me_Maybe/`](./03_Common_Core/03_Milestone_03/03_Call_Me_Maybe) | `[New 2026 Core]` |
| **M03** | [`04_minishell/`](./03_Common_Core/03_Milestone_03/04_minishell) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M03** | [`05_Philosophers/`](./03_Common_Core/03_Milestone_03/05_Philosophers) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`01_NetPractice/`](./03_Common_Core/04_Milestone_04/01_NetPractice) | `[Core — Classic & 2026]` |
| **M04** | [`02_Pac-Man/`](./03_Common_Core/04_Milestone_04/02_Pac-Man) | `[New 2026 Core]` |
| **M04** | [`03_RAG_Against_The_Machine/`](./03_Common_Core/04_Milestone_04/03_RAG_Against_The_Machine) | `[New 2026 Core]` |
| **M04** | [`04_miniRT/`](./03_Common_Core/04_Milestone_04/04_miniRT) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`05_cub3D/`](./03_Common_Core/04_Milestone_04/05_cub3D) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`06_CPP_00_to_04/`](./03_Common_Core/04_Milestone_04/06_CPP_00_to_04) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`01_Inception/`](./03_Common_Core/05_Milestone_05/01_Inception) | `[Core — Classic & 2026]` |
| **M05** | [`02_The_Answer_Protocol_TAP/`](./03_Common_Core/05_Milestone_05/02_The_Answer_Protocol_TAP) | `[New 2026 Core]` |
| **M05** | [`03_Agent_Smith/`](./03_Common_Core/05_Milestone_05/03_Agent_Smith) | `[New 2026 Core]` |
| **M05** | [`04_tree_nity/`](./03_Common_Core/05_Milestone_05/04_tree_nity) | `[New 2026 Core]` |
| **M05** | [`05_CPP_05_to_09/`](./03_Common_Core/05_Milestone_05/05_CPP_05_to_09) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`06_ft_irc/`](./03_Common_Core/05_Milestone_05/06_ft_irc) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`07_webserv/`](./03_Common_Core/05_Milestone_05/07_webserv) | `[Classic Core → Moved to Outer Core in 2026]` |
| **M06** | [`01_ft_transcendence/`](./03_Common_Core/06_Milestone_06_Capstone/01_ft_transcendence) | `[Core — Classic & 2026]` |

---

## Outer Core Holy Graph Branches (`04_Outer_Core_Holy_Graph/`)

Every specialized Piscine sits at the entry (`00_Piscine_*`) of its matching Holy Graph spine:

| Branch | Entry Piscine(s) |
| --- | --- |
| [`01_Kernel_And_Linux/`](./04_Outer_Core_Holy_Graph/01_Kernel_And_Linux) | — (`ft_linux`, `little-penguin-1`, `kfs1`–`kfsx`, `lk_filesystem`, `process_and_memory`, `driver_and_keyboard`) |
| [`02_Unix_Shells_And_Networking/`](./04_Outer_Core_Holy_Graph/02_Unix_Shells_And_Networking) | `00_Piscine_Go/` |
| [`03_Cybersecurity_And_Malware/`](./04_Outer_Core_Holy_Graph/03_Cybersecurity_And_Malware) | `00_Piscine_Cybersecurity/` |
| [`04_Algorithms_And_Math/`](./04_Outer_Core_Holy_Graph/04_Algorithms_And_Math) | `00_Piscine_Interview/` |
| [`05_Graphics_And_Games/`](./04_Outer_Core_Holy_Graph/05_Graphics_And_Games) | `00_Piscine_Unity/` |
| [`06_AI_ML_And_Data_Science/`](./04_Outer_Core_Holy_Graph/06_AI_ML_And_Data_Science) | `00_Piscine_Data_Science/`, `00_Piscine_Machine_Learning/`, `00_Piscine_Python_For_ML/` |
| [`07_Functional_OCaml/`](./04_Outer_Core_Holy_Graph/07_Functional_OCaml) | `00_Piscine_OCaml/` |
| [`08_OOP_And_Object/`](./04_Outer_Core_Holy_Graph/08_OOP_And_Object) | `00_Piscine_CPP/`, `00_Piscine_Java/` |
| [`09_Web_And_Cloud/`](./04_Outer_Core_Holy_Graph/09_Web_And_Cloud) | `00_Piscine_Python_Django/`, `00_Piscine_PHP/`, `00_Piscine_Ruby/` |
| [`10_Mobile/`](./04_Outer_Core_Holy_Graph/10_Mobile) | `00_Piscine_iOS_Swift/` |

---

## Official Curriculum Rules & Verified Handbook Data

All rules and tables below are transcribed directly from [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) (42 Abu Dhabi Student Handbook: Cursus, V8-1).

### Program Structure & Three Phases (p. 10)
1. **The Piscine** — Final selection phase (**4 weeks**).
2. **The Cursus (Levels 1–9)** — **Common Core / Foundational Phase**, organized into modules.
3. **The Cursus (Levels 10–21)** — **Mastery Phase / Outer Core**, organized into thematic clusters / outer spines.

### Two Learning Pathways (pp. 11–13)
- **École 42 Authentic Program (Completion Certificate):** 13 Common Core modules, no add-on modules. ~12 months typical / **~2,060 hours**; max 20 months.
- **Diploma in Software Development (QFEmirates 5):** 17 modules (13 core + 4 add-on modules: *Learning to Learn*, *Functional Mathematics*, *Introduction to the ICT Environment & Entrepreneurship*, *Career Planning and Internship*) + **6-month internship**. ~12 months typical / **~3,260 hours**; max 20 months.

### Black Hole & Freeze Rules (p. 18)
- The **Black Hole** begins at **77 days** in the future at the start of the Common Core.
- It becomes **inactive beyond Level 9**.
- Students may take up to **3 Freezes**, with a maximum cumulative duration of **6 months**.

---

### Handbook Table 1 — Levels & Experience Points (p. 14)

| Phase 1 (Levels 1–9) | XP | Phase 2 (Levels 10–21) | XP |
| --- | ---: | --- | ---: |
| Level 1 | 462 | Level 10 | 95,000 |
| Level 2 | 2,688 | Level 11 | 105,630 |
| Level 3 | 5,885 | Level 12 | 124,446 |
| Level 4 | 11,777 | Level 13 | 145,782 |
| Level 5 | 29,217 | Level 14 | 169,932 |
| Level 6 | 46,255 | Level 15 | 197,316 |
| Level 7 | 63,255 | Level 16 | 228,354 |
| Level 8 | 74,340 | Level 17 | 263,508 |
| Level 9 | 85,483 | Level 18 | 303,366 |
| | | Level 19 | 348,516 |
| | | Level 20 | 399,672 |
| | | Level 21 | 457,632 |

### Handbook Table 2 — Classic Common Core Project Ranks & XP (p. 16)

> *Note from Handbook V8-1:* p. 15 prose describes `libft` as Rank `0`, while Table 2 numbers `libft` as Rank `1` through `ft_transcedence` as Rank `7` (original Handbook spellings preserved verbatim).

| Rank | Project Name | Group / Solo | Exp Points | Course |
| ---: | --- | --- | ---: | --- |
| 1 | `libft` | solo | 462 | Intermediate Programming in C_1 |
| 2 | `ft_printf` | solo | 882 | Intermediate Programming in C_2 |
| 2 | `Born to be Root` | solo | 577 | Network and System Administration_1 |
| 2 | `get_next_line` | solo | 882 | Intermediate Programming in C_1 |
| 3 | `PushSwap` | solo | 1,855 | Intermediate Programming in C_3 |
| 3 | `fdf or fractol or so long` | solo | 1,000 | Programming Graphics_1 |
| 3 | `minitalk or pipex` | solo | 1,142 | Concurrent Programming |
| 3 | `Exam Rank 02` | solo | 0 | Intermediate Programming in C_3 |
| 4 | `minishell` | group | 2,814 | Systems Programming |
| 4 | `Philosophers` | solo | 3,360 | Intermediate Programming in C_3 |
| 4 | `Exam Rank 03` | solo | 0 | Intermediate Programming in C_2 |
| 5 | `CPP Module 00` – `CPP Module 07` | solo | 0 each | Object Oriented Programming #1 |
| 5 | `CPP Module 08` | solo | 9,660 | Object Oriented Programming #1 |
| 5 | `miniRT or Cub3D` | solo | 5,775 | Object Oriented Programming #1 |
| 5 | `NetPractice` | solo | 3,160 | Network and System Administration_1 |
| 5 | `Exam Rank 04` | solo | 0 | Systems Programming |
| 6 | `ft_irc or Webserv` | group | 21,630 | Network Programming |
| 6 | `ft_containers` | solo | 10,000 | Object Oriented Programming #2 |
| 6 | `Inception` | solo | 10,042 | Network and System Administration_2 |
| 6 | `Exam Rank 05` | solo | 0 | Object Oriented Programming #2 |
| 7 | `Exam Rank 6` | solo | 0 | Object Oriented Programming #2 |
| 7 | `ft_transcedence` | group | 24,360 | Capstone Project |

### Handbook Table 3 — Official Module Hours (p. 17)

*(`*` denotes elective/add-on modules required for the QFEmirates Level 5 Diploma. Printed Handbook spellings preserved verbatim.)*

| Module Number | Module Name | 42 Project Name | Hours |
| --- | --- | --- | --- |
| `ADC_01*` | Functional Maths | Weekly tasks (5), quizes (5), Peer evaluation (2) and Exam | 45 |
| `ADC_02*` | Learning to Learn | 3 tasks (Self Eval - Action Plan, Essay, Portfolio) | 45 |
| `ADC_03*` | Introduction to ICT Environment and Entrepreneurship | Case Study, Business proposal (x2) | 45 |
| `ADC_04*` | Career Planning and Internship | Employers & skills mapping. CV/ Linked In Profile. Cover letter/ micro interview. Log Book creation. Career plan and gap analysis | 105 |
| `ADC_05` | Intermediate Programming in C_1 | Libft (70) / qet_next_line (70) | 70 / 70 |
| `ADC_06` | Intermediate Programming in C_2 | ft_orintf (175) / Exam rank 3 (2) | 175 / 2 |
| `ADC_07` | Intermediate Programming in C_3 | PushSwap (60) / Exam rank 2 (2) | 60 / 2 |
| `ADC_08` | Intermediate Programming in C_3 | Mintalk or Pipex (50) / Philosophers (70) | 50 / 70 |
| `ADC_09` | Network and System Administration_l | Born to be root (40) / NetPractice (56) | 40 / 56 |
| `ADC_10` | Proaramming Graphics_1 | fdf or fractol or SoLong | 60 |
| `ADC_11` | Object Oriented Proaramming #1 | Cub3d or minirt | 300 |
| `ADC_12` | Systems Programming | Minishell (210) / Exam Rank 4 (2) | 210 / 2 |
| `ADC_13` | Object Oriented Proaramming #1 | Cpp 00 - Cpp 08 | 72 |
| `ADC_14` | Object Oriented Proaramming #2 | ft_containers (140) / Exam Rank 5 (2) | 140 / 2 |
| `ADC_15` | Network and System Administration_2 | Inception | 210 |
| `ADC_16` | Object Oriented Proaramming #2 | Webserv or IRC (210) / Exam Rank 6 (2) | 210 / 2 |
| `ADC_17` | Caostone Proiect | ft_transcedence | 245 |
| `ADC_18` | Internship 1 | Competency Matrix, log book, ratings (2) & video | 960 |
