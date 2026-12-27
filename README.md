# 42 Curriculum Archive — Complete Beginner's Guide & Chronological Roadmap

A curated, SHA-256-verified archive of the **42 School curriculum** — designed so anyone discovering 42 for the first time can understand **how the school works**, **practice with real local tools**, and follow the complete path from **Day 1 Onboarding** and the **4-week C Piscine**, through the **unified Common Core** (Classic & 2026 side by side), into the **10 Outer Core specialization branches** (each beginning with its own Piscine), **Classic Rushes**, and **Career & Internships**.

> **Quick navigation:** [`CURRICULUM_INDEX.md`](./CURRICULUM_INDEX.md) (complete clickable file tree) · [`CURRICULUM_HOURS_AND_OUTCOMES.md`](./CURRICULUM_HOURS_AND_OUTCOMES.md) (detailed hours, outcomes & CS equivalency) · [`STAGE_CAREER_AND_CS_MAP.md`](./STAGE_CAREER_AND_CS_MAP.md) (RNCP, career roles & CS map) · [`curriculum_catalog.json`](./curriculum_catalog.json) (structured JSON catalog) · [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) (official handbook)

---

## 1. What Is 42 School & How It Works

**42** is a tuition-free, project-based software engineering network built on a radically different model:

- **No teachers, no lectures, no traditional exams:** You learn by reading project specifications ("subjects"), researching documentation, building software from scratch, and debugging with peers.
- **Peer-to-peer evaluation (defense):** Every project is graded by other students in live, face-to-face code reviews (see [`peer_evaluation_EN.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/peer_evaluation_EN.pdf)). You must defend your design choices and prove you understand every line you submit.
- **Vogsphere (Git workflow):** All official submissions are pushed to **Vogsphere**, 42's internal Git server (see [`vogsphere_EN.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/vogsphere_EN.pdf)). Only required files belong in your submission repo.
- **The 42 Norm (v4.1):** C projects follow strict style constraints (max 25 lines/function, max 5 functions/file, max 80 columns, standard header, no `for` loops, etc.) to enforce clean, modular C code. Read [`en.norm.v4.1.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/en.norm.v4.1.pdf) before starting `C_00`.
- **The Black Hole & Freezes** *(official rules from [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf), p. 18)*:
  - The **Black Hole** countdown starts at **77 days** in the future at the beginning of the Common Core. Validating projects pushes your deadline forward.
  - It becomes **inactive beyond Level 9** (once you complete the Common Core).
  - Students may take up to **3 Freezes**, with a maximum cumulative duration of **6 months**.

### Program Phases (Handbook V8-1, p. 10)
1. **The Piscine** — Final 4-week intensive selection bootcamp (no prior coding required).
2. **Common Core (Levels 1–9)** — Foundational software engineering phase organized into Milestones/Ranks.
3. **Outer Core (Levels 10–21)** — Mastery phase organized into thematic specialization branches (each starting with its own mini-Piscine).

---

## 2. Essential Tools to Experience 42 Locally

If you are studying this archive independently, install these two tools to replicate the real 42 experience on your own machine:

| Tool | Repository | What It Does |
| --- | --- | --- |
| **Norminette** | [`https://github.com/42school/norminette`](https://github.com/42school/norminette) | Official **42 Norm v4.1** checker for C. Run it on every C Piscine and C Common Core file — a Norm error scores **0** in automated grading. |
| **Magrathea** | [`https://github.com/xapet-0/magrathea`](https://github.com/xapet-0/magrathea) | Local **Moulinette** grader & **Exam Sheet / Simulator** tools so learners can practice the real 42 Piscine grading loop and timed no-internet exams locally. |

---

## 3. Certificates, Diplomas & Levels (1–21)

Grounded directly in [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) (42 Abu Dhabi Student Handbook: Cursus, V8-1, pp. 11–17).

### Two Learning Pathways (pp. 11–13)

| Pathway | Modules | Duration & Hours | Credential |
| --- | --- | --- | --- |
| **Pathway 1 — Diploma Track** | 17 modules (13 Core + 4 add-ons: *Learning to Learn*, *Functional Mathematics*, *ICT Environment & Entrepreneurship*, *Career Planning & Internship*) + **6-month internship** | ~12 months typical / **~3,260 hours** (max 20 months) | **Diploma in Software Development** (QFEmirates Level 5) |
| **Pathway 2 — Authentic 42 Track** | 13 Common Core modules (no add-on modules) | ~12 months typical / **~2,060 hours** (max 20 months) | **École 42 Authentic Completion Certificate** |

> *In France/Europe, the Common Core maps toward **RNCP Level 6** (Bachelor-equivalent), and Outer Core Mastery specializations plus internships map toward **RNCP Level 7** (Master-equivalent). See [`STAGE_CAREER_AND_CS_MAP.md`](./STAGE_CAREER_AND_CS_MAP.md) for the full mapping.*

### Levels & Experience Points (Handbook Table 1, p. 14)

| Common Core (Levels 1–9) | XP | Outer Core (Levels 10–21) | XP |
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

---

## 4. Visual Holy Graphs (2026 & Classic)

### New Holy Graph (2026 Common Core + Outer Core)
![New Holy Graph (2026)](./00_Reference_Graphs_And_Handbook/01_New_Holy_Graph_2026_Dark.jpeg)

### Old Holy Graph — Classic v1 (Earlier Edition, includes `ft_containers`)
![Old Holy Graph Classic v1](./00_Reference_Graphs_And_Handbook/02_Old_Holy_Graph_Classic_v1_Dark.png)

### Old Holy Graph — Classic v2 (Updated Edition)
![Old Holy Graph Classic v2](./00_Reference_Graphs_And_Handbook/03_Old_Holy_Graph_Classic_v2_Light.webp)

### Hexagraph — Ancien vs Nouveau Tronc Commun (57 Weeks / ~2,000h)
![Hexagraph — Ancien vs Nouveau Tronc Commun](./00_Reference_Graphs_And_Handbook/04_Hexagraph_Old_vs_New_Common_Core.png)

---

## 5. Repository Structure (`00_` – `06_` + `99_`)

| Folder | Contents |
| --- | --- |
| [`00_Reference_Graphs_And_Handbook/`](./00_Reference_Graphs_And_Handbook) | All 4 Holy Graph images + official [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) |
| [`01_C_Piscine/`](./01_C_Piscine) | **Start here!** [`00_Onboarding_Norm_And_Culture/`](./01_C_Piscine/00_Onboarding_Norm_And_Culture) (Norm v4.1, Legacy Norme, Peer Eval, Vogsphere, Culture, README), [`01_Core/`](./01_C_Piscine/01_Core) (`Shell_00`–`01`, `C_00`–`13`, `rush00`–`02`, `bsq_en.pdf`), [`02_Extra_And_Reloaded/`](./01_C_Piscine/02_Extra_And_Reloaded) (`piscine_reloaded`, `colle00`–`02`, legacy days, helper tests), and [`03_Dash/`](./01_C_Piscine/03_Dash) |
| [`02_Exams/`](./02_Exams) | [`42_exam_subjects_with_prototypes.pdf`](./02_Exams/42_exam_subjects_with_prototypes.pdf) + [`Exam_C_Piscine_Levels_0_to_5/`](./02_Exams/Exam_C_Piscine_Levels_0_to_5) (34 practice exam exercises, Levels 0–5, EN/FR/RO subjects) |
| [`03_Common_Core/`](./03_Common_Core) | **Unified Chronological Common Core (Milestones 00–06)** — Classic and 2026 projects kept together in learning order with explicit status tags |
| [`04_Outer_Core_Holy_Graph/`](./04_Outer_Core_Holy_Graph) | **All 10 Holy Graph specialization branches**, each beginning with its dedicated `00_Piscine_*` entry folder(s) |
| [`05_Classic_Rushes/`](./05_Classic_Rushes) | Cursus weekend rushes (separate from the admission C Piscine) |
| [`06_Career_And_Internships/`](./06_Career_And_Internships) | Resumes, portfolios, part-time tracks, and internship subjects |
| [`99_Uncategorized_Needs_Review/`](./99_Uncategorized_Needs_Review) | [`GameIndex_GameDB_Spec.pdf`](./99_Uncategorized_Needs_Review/GameIndex_GameDB_Spec.pdf) |

---

## 6. Complete Chronological Roadmap (Hours & Topics Taught)

> **Honest Hours Policy:** Official hours come **only** from [`42-DIGITAL-HANDBOOK_V8-1.pdf`](./00_Reference_Graphs_And_Handbook/42-DIGITAL-HANDBOOK_V8-1.pdf) (Table 3, p. 17) and are shown in **bold** (e.g., **70h** *(official)*). Unlisted projects and Outer Core branches use clearly marked estimates (`~Xh` *(est.)*).

### Stage 0 — Onboarding, Culture, Norm & Tools

Start inside [`01_C_Piscine/00_Onboarding_Norm_And_Culture/`](./01_C_Piscine/00_Onboarding_Norm_And_Culture) (read its [`README.md`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/README.md) first):
- **Norm:** [`en.norm.v4.1.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/en.norm.v4.1.pdf) + [`Legacy_Norme/`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/Legacy_Norme) (`norme_1_8`, `norme_2_0_0`, `norme_2_0_1`)
- **Peer Evaluation:** [`peer_evaluation_EN.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/peer_evaluation_EN.pdf) / [`peer_evaluation_FR.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/peer_evaluation_FR.pdf)
- **Vogsphere & Git:** [`vogsphere_EN.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/vogsphere_EN.pdf) / [`vogsphere_FR.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/vogsphere_FR.pdf)
- **Culture & First Steps:** [`42_commandements.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/42_commandements.pdf), [`cursus_manual.en.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/cursus_manual.en.pdf), [`ft_debut.pdf`](./01_C_Piscine/00_Onboarding_Norm_And_Culture/ft_debut.pdf)
- **Local tools:** [Norminette](https://github.com/42school/norminette) & [Magrathea](https://github.com/xapet-0/magrathea)

---

### Stage 1 — C Piscine (~256h Core + ~20h Exams)

| Module / Track | File(s) | Est. Hours | Core Topics Taught |
| --- | --- | ---: | --- |
| **Shell 00 – Shell 01** | [`Shell_00.pdf`](./01_C_Piscine/01_Core/Shell_00.pdf), [`Shell_01.pdf`](./01_C_Piscine/01_Core/Shell_01.pdf) | ~22h *(est.)* | POSIX CLI, permissions, inodes/links, Git, pipelines (`awk`/`sed`/`tr`), regex |
| **C 00 – C 04** | [`C_00.pdf`](./01_C_Piscine/01_Core/C_00.pdf) – [`C_04.pdf`](./01_C_Piscine/01_Core/C_04.pdf) | ~44h *(est.)* | `write(2)`, ASCII, pointers, indirection, arrays, C strings, `atoi`, base conversion |
| **C 05 – C 06** | [`C_05.pdf`](./01_C_Piscine/01_Core/C_05.pdf), [`C_06.pdf`](./01_C_Piscine/01_Core/C_06.pdf) | ~16h *(est.)* | Recursion vs iteration, primes, N-Queens backtracking, `argc`/`argv` |
| **C 07 – C 09** | [`C_07.pdf`](./01_C_Piscine/01_Core/C_07.pdf) – [`C_09.pdf`](./01_C_Piscine/01_Core/C_09.pdf) | ~30h *(est.)* | `malloc`/`free`, heap ownership, headers, macros, structs, `ar` static libs, Makefiles |
| **C 10 – C 11** | [`C_10.pdf`](./01_C_Piscine/01_Core/C_10.pdf), [`C_11.pdf`](./01_C_Piscine/01_Core/C_11.pdf) | ~26h *(est.)* | POSIX file I/O (`open`/`read`/`close`, `errno`), function pointers, callbacks, dispatch tables |
| **C 12 – C 13** | [`C_12.pdf`](./01_C_Piscine/01_Core/C_12.pdf), [`C_13.pdf`](./01_C_Piscine/01_Core/C_13.pdf) | ~32h *(est.)* | Singly linked lists (merge/sort/reverse), binary trees (DFS/BFS traversal) |
| **Rushes 00 – 02** | [`rush00_en.pdf`](./01_C_Piscine/01_Core/rush00_en.pdf), [`rush01_en.pdf`](./01_C_Piscine/01_Core/rush01_en.pdf), [`rush_02_en.pdf`](./01_C_Piscine/01_Core/rush_02_en.pdf) | ~56h *(est.)* | Weekend team sprints: ASCII geometry, Skyscrapers backtracking, dict number-to-words |
| **BSQ (Capstone)** | [`bsq_en.pdf`](./01_C_Piscine/01_Core/bsq_en.pdf) | ~30h *(est.)* | 2D dynamic programming (`O(R×C)`), fast buffered map I/O, error handling |
| **Weekly & Final Exams (Levels 0–5)** | [`02_Exams/`](./02_Exams) ([`42_exam_subjects_with_prototypes.pdf`](./02_Exams/42_exam_subjects_with_prototypes.pdf) + 34 exercises) | ~20h *(est.)* | Exam 00 (~4h), Exam 01 (~4h), Exam 02 (~4h), Final Exam (~8h) — timed, no-internet C |
| **Extra Practice (Optional)** | [`02_Extra_And_Reloaded/`](./01_C_Piscine/02_Extra_And_Reloaded), [`03_Dash/`](./01_C_Piscine/03_Dash) | Optional | `piscine_reloaded.pdf`, `colle00`–`02`, `evalexpr`, `sastantua`, legacy Days 09–13, dashes |

*Breakdown: Shell 00 (~10h) + Shell 01 (~12h) + C00 (~8h) + C01 (~8h) + C02 (~10h) + C03 (~8h) + C04 (~10h) + C05 (~10h) + C06 (~6h) + C07 (~12h) + C08 (~8h) + C09 (~10h) + C10 (~14h) + C11 (~12h) + C12 (~16h) + C13 (~16h) + Rush00 (~12h) + Rush01 (~20h) + Rush02 (~24h) + BSQ (~30h) = **~256h core** + **~20h exams**.*

---

### Stage 2 — Common Core (Milestones 00–06, Unified Classic & 2026)

In the **2026 curriculum update**, 42 transitioned Milestones 2–5 from C/C++ toward Python, algorithms, networking protocols, and AI/RAG engineering. Classic Common Core projects (`minitalk`, `pipex`, `so_long`, `FdF`, `fract-ol`, `minishell`, `Philosophers`, `miniRT`, `cub3D`, `CPP 00–09`, `ft_irc`, `webserv`) were **moved to the Outer Core** rather than removed. Both tracks are kept side by side here in chronological learning order:

- **`[Core — Classic & 2026]`** — Shared across both editions
- **`[New 2026 AI/Python Core]`** — Added in the 2026 Common Core
- **`[Classic Core → Moved to Outer Core in 2026]`** — Preserved in its original learning position

> **Core Exams:** `Exam Rank 02–06` are **2h** *(official)* each (**10h total**, Handbook Table 3) and are tracked separately in [`02_Exams/`](./02_Exams).
> **Note on `ft_containers`:** Listed in Old Holy Graph v1 and Handbook V8-1 (Rank 5 / Table 2 Rank 6, **140h**), removed in Old Holy Graph v2, and not present as a PDF in this archive.

| Milestone | Project | Hours | Core CS Topics Taught | Language | Status |
| --- | --- | --- | --- | --- | --- |
| **M00** | [`Libft`](./03_Common_Core/00_Milestone_00_Libft) | **70h** *(official)* | Pointers, dynamic allocation, libc re-implementation, linked lists, static archive (`ar`), Make | C | `[Core — Classic & 2026]` |
| **M01** | [`ft_printf`](./03_Common_Core/01_Milestone_01/01_ft_printf) | **175h** *(official)* | Variadic functions (`stdarg.h`), format parsing, base conversion, `write(2)` buffering | C | `[Core — Classic & 2026]` |
| **M01** | [`get_next_line`](./03_Common_Core/01_Milestone_01/02_get_next_line) | **70h** *(official)* | File descriptors, `read(2)` syscall, static state, buffered streaming, heap lifecycle | C | `[Core — Classic & 2026]` |
| **M01** | [`Born2beRoot`](./03_Common_Core/01_Milestone_01/03_Born2beRoot) *(M2 in 2026)* | **40h** *(official)* | Linux VM, LVM & disk encryption, SSH, UFW/firewalld, AppArmor/SELinux, cron | Shell / Linux | `[Core — Classic & 2026]` |
| **M01** | [`push_swap`](./03_Common_Core/01_Milestone_01/04_push_swap) *(Rank 2 Classic)* | **60h** *(official)* | Stacks, sorting algorithms (radix/Turk/merge), Big-O complexity, greedy heuristics | C | `[Core — Classic & 2026]` |
| **M02** | [`Piscine_Python_2026`](./03_Common_Core/02_Milestone_02/01_Piscine_Python_2026) (`Python_00`–`10`) | ~20h *(M00)* / ~160h *(01–10 est.)* | Dynamic typing, type hints, OOP, PEP 8, decorators, packaging, modular Python | Python | `[New 2026 AI/Python Core]` |
| **M02** | [`A-Maze-ing`](./03_Common_Core/02_Milestone_02/02_A-Maze-ing) *(+ `MLX_Python_Docs/`)* | ~65h *(est.)* | Maze generation (DFS/Prim/Kruskal), BFS shortest path, config parsing, 2D MLX | Python | `[New 2026 AI/Python Core]` |
| **M02** | [`minitalk`](./03_Common_Core/02_Milestone_02/03_minitalk) | **50h** *(official)* | UNIX signals (`SIGUSR1`/`SIGUSR2`), bitwise serialization, `sigaction(2)`, IPC | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`pipex`](./03_Common_Core/02_Milestone_02/04_pipex) | **50h** *(official)* | `fork`/`execve`/`waitpid`, `pipe(2)`, `dup2(2)`, `PATH` lookup, exit codes | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`so_long`](./03_Common_Core/02_Milestone_02/05_so_long) | **60h** *(official)* | Tilemap parsing, flood fill BFS/DFS, sprites, event-driven 2D game loop | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`FdF`](./03_Common_Core/02_Milestone_02/06_FdF) | **60h** *(official)* | Wireframe 3D projection, Bresenham line algorithm, matrix transforms, MiniLibX | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M02** | [`fract-ol`](./03_Common_Core/02_Milestone_02/07_fract-ol) | **60h** *(official)* | Complex plane math, Mandelbrot/Julia escape-time fractals, pixel buffers | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M03** | [`Codexion`](./03_Common_Core/03_Milestone_03/01_Codexion) | ~80h *(est.)* | POSIX threads, mutexes/condvars, deadlock prevention, FIFO/EDF scheduling | C | `[New 2026 AI/Python Core]` |
| **M03** | [`Fly-in`](./03_Common_Core/03_Milestone_03/02_Fly-in) | ~85h *(est.)* | Multi-agent pathfinding, max-flow/min-cost routing, conflict resolution, graphs | Python | `[New 2026 AI/Python Core]` |
| **M03** | [`Call_Me_Maybe`](./03_Common_Core/03_Milestone_03/03_Call_Me_Maybe) | ~75h *(est.)* | Constrained LLM decoding, token logit masking, JSON Schema tool calling | Python | `[New 2026 AI/Python Core]` |
| **M03** | [`minishell`](./03_Common_Core/03_Milestone_03/04_minishell) | **210h** *(official)* | Lexing/parsing, quoting & expansion, pipelines, redirections, signals, builtins | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M03** | [`Philosophers`](./03_Common_Core/03_Milestone_03/05_Philosophers) | **70h** *(official)* | Dining Philosophers, pthreads, mutexes & semaphores, starvation & race freedom | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`NetPractice`](./03_Common_Core/04_Milestone_04/01_NetPractice) | **56h** *(official)* | IPv4/CIDR subnetting, subnet masks, static routing tables, default gateways | Networking | `[Core — Classic & 2026]` |
| **M04** | [`Pac-Man`](./03_Common_Core/04_Milestone_04/02_Pac-Man) | ~110h *(est.)* | Game loops, delta-time, finite state machines, ghost AI pathfinding, sprites | Python | `[New 2026 AI/Python Core]` |
| **M04** | [`RAG_Against_The_Machine`](./03_Common_Core/04_Milestone_04/03_RAG_Against_The_Machine) | ~120h *(est.)* | Vector embeddings, BM25 hybrid search, chunking, reranking, vLLM, RAG eval | Python | `[New 2026 AI/Python Core]` |
| **M04** | [`miniRT`](./03_Common_Core/04_Milestone_04/04_miniRT) | **300h** *(official)* | CPU ray tracing, ray-primitive intersections, linear algebra, Phong shading | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`cub3D`](./03_Common_Core/04_Milestone_04/05_cub3D) | **300h** *(official)* | DDA raycasting, texture mapping, 2D vectors, Wolfenstein-style 3D engine | C | `[Classic Core → Moved to Outer Core in 2026]` |
| **M04** | [`CPP_00_to_04`](./03_Common_Core/04_Milestone_04/06_CPP_00_to_04) | **40h** *(official, 8h×5)* | Classes, encapsulation, refs vs pointers, Canonical Form, inheritance, polymorphism | C++98 | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`Inception`](./03_Common_Core/05_Milestone_05/01_Inception) | **210h** *(official)* | Docker & Compose, custom Dockerfiles, NGINX TLS, WordPress, MariaDB, volumes | Docker / Shell | `[Core — Classic & 2026]` |
| **M05** | [`The_Answer_Protocol_TAP`](./03_Common_Core/05_Milestone_05/02_The_Answer_Protocol_TAP) | ~130h *(est.)* | TCP sockets, RFC wire protocol framing, concurrent server, CLI & GUI clients | Python / C | `[New 2026 AI/Python Core]` |
| **M05** | [`Agent_Smith`](./03_Common_Core/05_Milestone_05/03_Agent_Smith) | ~140h *(est.)* | Autonomous code agents, ReAct loops, MCP tool orchestration, sandboxing | Python | `[New 2026 AI/Python Core]` |
| **M05** | [`tree_nity`](./03_Common_Core/05_Milestone_05/04_tree_nity) | ~120h *(est.)* | Pub/sub message queues, producers/consumers, persistence, event-driven routing | Python / C | `[New 2026 AI/Python Core]` |
| **M05** | [`CPP_05_to_09`](./03_Common_Core/05_Milestone_05/05_CPP_05_to_09) | **32h** *(05–08)* + ~20h *(09 est.)* | Exceptions, C++ casts/RTTI, templates, STL containers, Ford-Johnson sort | C++98 | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`ft_irc`](./03_Common_Core/05_Milestone_05/06_ft_irc) | **210h** *(official)* | Non-blocking TCP sockets, `poll()` multiplexing, RFC 1459/2812 IRC server | C++98 | `[Classic Core → Moved to Outer Core in 2026]` |
| **M05** | [`webserv`](./03_Common_Core/05_Milestone_05/07_webserv) | **210h** *(official)* | HTTP/1.1 server from scratch, chunked encoding, CGI, virtual hosts, multiplexing | C++98 | `[Classic Core → Moved to Outer Core in 2026]` |
| **M06** | [`ft_transcendence`](./03_Common_Core/06_Milestone_06_Capstone/01_ft_transcendence) | **245h** *(official)* | Full-stack capstone: SPA, REST/WebSockets, auth/2FA, relational DB, containers | Full-Stack Web | `[Core — Classic & 2026]` |

*Common Core totals: 2026 track = **926h official + ~945h est. = ~1,871h** (plus 10h official Core Exams). Classic retired pool = **1,652h official + ~20h est.** across all PDFs (**~992h** single-path equivalent choosing 1 per OR-group).*

---

### Stage 3 — Outer Core Specializations (Levels 10–21)

After completing the Common Core, the Black Hole turns off and you specialize across **10 Holy Graph branches**. Every branch (except Kernel & Linux) begins with its own dedicated entry Piscine (`00_Piscine_*`):

| Branch | Entry Piscine(s) | Topics Taught | Flagship Projects | Est. Total Hours (Projects + Piscine) |
| --- | --- | --- | --- | ---: |
| [`01_Kernel_And_Linux/`](./04_Outer_Core_Holy_Graph/01_Kernel_And_Linux) | — *(direct entry after Core)* | LFS, x86 boot, GDT/IDT, paging, multitasking, Ring 3 syscalls, VFS, drivers | `ft_linux`, `little-penguin-1`, `kfs1`–`kfsx`, `lk_filesystem`, `process_and_memory`, `driver_and_keyboard` | **~1,155h** *(15 projs)* |
| [`02_Unix_Shells_And_Networking/`](./04_Outer_Core_Holy_Graph/02_Unix_Shells_And_Networking) | [`00_Piscine_Go/`](./04_Outer_Core_Holy_Graph/02_Unix_Shells_And_Networking/00_Piscine_Go) | POSIX shells, PTY/termios, ELF, `ptrace`, custom `malloc`, ASM, raw sockets, hardware emulation | `42sh`, `21sh`, `GBmu`, `ft_nmap`, `taskmaster`, `malloc`, `ft_ping`, `ft_traceroute`, `libasm` | **~1,470h** *(~1,430h + ~40h)* |
| [`03_Cybersecurity_And_Malware/`](./04_Outer_Core_Holy_Graph/03_Cybersecurity_And_Malware) | [`00_Piscine_Cybersecurity/`](./04_Outer_Core_Holy_Graph/03_Cybersecurity_And_Malware/00_Piscine_Cybersecurity) | Cryptography (MD5/SHA/DES/RSA), binary exploitation, OWASP web auditing, ELF packing, quines | `Death`, `famine`, `Tinky_Winkey`, `ft_ssl_rsa`, `override`, `rainfall`, `woody-woodpacker`, `snow_crash`, `darkly` | **~1,351h** *(~1,225h + ~126h)* |
| [`04_Algorithms_And_Math/`](./04_Outer_Core_Holy_Graph/04_Algorithms_And_Math) | [`00_Piscine_Interview/`](./04_Outer_Core_Holy_Graph/04_Algorithms_And_Math/00_Piscine_Interview) | Bytecode VMs, max-flow, SAT/CNF, symbolic math, linear algebra, Kalman filters, A*/IDA* | `corewar`, `computorv2`, `lem_in`, `rubik`, `ft_kalman`, `krpsim`, `matrix`, `ready_set_boole`, `npuzzle` | **~990h+** *(15 projs; Interview Piscine unlisted)* |
| [`05_Graphics_And_Games/`](./04_Outer_Core_Holy_Graph/05_Graphics_And_Games) | [`00_Piscine_Unity/`](./04_Outer_Core_Holy_Graph/05_Graphics_And_Games/00_Piscine_Unity) | Ray tracing, software rasterization, OpenGL/GLSL, voxels, rigid-body physics, OpenCL, Unity/C# | `doom-nukem`, `rt`, `zappy`, `Ft_vox`, `bomberman`, `GUImp`, `ft_newton`, `scop`, `ParticleSystem` | **~2,112h** *(~2,000h + ~112h)* |
| [`06_AI_ML_And_Data_Science/`](./04_Outer_Core_Holy_Graph/06_AI_ML_And_Data_Science) | [`00_Piscine_Data_Science/`](./04_Outer_Core_Holy_Graph/06_AI_ML_And_Data_Science/00_Piscine_Data_Science), [`00_Piscine_Machine_Learning/`](./04_Outer_Core_Holy_Graph/06_AI_ML_And_Data_Science/00_Piscine_Machine_Learning), [`00_Piscine_Python_For_ML/`](./04_Outer_Core_Holy_Graph/06_AI_ML_And_Data_Science/00_Piscine_Python_For_ML) | Classical ML, neural nets/CNNs, RL/DQN, Alpha-Beta game AI, EEG DSP, data pipelines | `gomoku`, `Machine_Learning_project`, `leaffliction`, `total-perspective-vortex`, `learn2slither`, `dslr`, `multilayer_perceptron` | **~770h** *(~530h + ~240h)* |
| [`07_Functional_OCaml/`](./04_Outer_Core_Holy_Graph/07_Functional_OCaml) | [`00_Piscine_OCaml/`](./04_Outer_Core_Holy_Graph/07_Functional_OCaml/00_Piscine_OCaml) | Algebraic data types, immutability, pattern matching, automata, functional state | `h42n42`, `ft_ality`, `ft_turing` | **~292h** *(~180h + ~112h)* |
| [`08_OOP_And_Object/`](./04_Outer_Core_Holy_Graph/08_OOP_And_Object) | [`00_Piscine_CPP/`](./04_Outer_Core_Holy_Graph/08_OOP_And_Object/00_Piscine_CPP), [`00_Piscine_Java/`](./04_Outer_Core_Holy_Graph/08_OOP_And_Object/00_Piscine_Java) | Object-oriented design, abstract containers, FIX protocol trading, MVC architecture, Java/C++ | `libftpp`, `abstract_data`, `fix-me`, `swingy`, `avaj-launcher`, `abstract-vm` | **~551h** *(~375h + ~176h)* |
| [`09_Web_And_Cloud/`](./04_Outer_Core_Holy_Graph/09_Web_And_Cloud) | [`00_Piscine_Python_Django/`](./04_Outer_Core_Holy_Graph/09_Web_And_Cloud/00_Piscine_Python_Django), [`00_Piscine_PHP/`](./04_Outer_Core_Holy_Graph/09_Web_And_Cloud/00_Piscine_PHP), [`00_Piscine_Ruby/`](./04_Outer_Core_Holy_Graph/09_Web_And_Cloud/00_Piscine_Ruby) | Kubernetes/K3s, GitOps/ArgoCD, Ansible, BGP/VXLAN, Docker, full-stack web apps, DBs | `music_room`, `hypertube`, `inception-of-things`, `matcha`, `Ft_services`, `red-tetris`, `BADASS_BGP`, `cloud-1` | **~1,347h** *(~1,035h + ~312h)* |
| [`10_Mobile/`](./04_Outer_Core_Holy_Graph/10_Mobile) | [`00_Piscine_iOS_Swift/`](./04_Outer_Core_Holy_Graph/10_Mobile/00_Piscine_iOS_Swift) | iOS/Swift, Android, OAuth2 REST APIs, mobile UX, 3D molecular visualization | `peace_break`, `swifty-proteins`, `ft_hangouts`, `swifty-companion` | **~367h** *(~255h + ~112h)* |

---

### Stage 4 — Classic Rushes & Career / Internships

- **[`05_Classic_Rushes/`](./05_Classic_Rushes)** — Cursus weekend rushes separate from the admission C Piscine (`alum1`, `arkanoid`, `cluedo`, `factrace`, `hotrace`, `puissance4`, `wong_kar_wai_2048`, `yasl`, `LLDB`, `wordpress`, etc.).
- **[`06_Career_And_Internships/`](./06_Career_And_Internships)** — Career readiness & industry practicums: `ft_resume`, `Professional_Portfolio`, `projet_cv`, `Startup_Internship` (~320h est.), `first_internship`, `final_internship`, `Part_Time_I` (**960h** Handbook `ADC_18` ref for 6-month internship), `Part_Time_II` (**960h** ref), `part_time`, `savoir_relier`.

---

## 7. Official Handbook Reference Tables (`42-DIGITAL-HANDBOOK_V8-1.pdf`)

### Table 2 — Classic Common Core Project Ranks & XP (p. 16)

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

### Table 3 — Official Module Hours (p. 17)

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
