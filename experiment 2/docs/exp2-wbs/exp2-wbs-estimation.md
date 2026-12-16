# Experiment 2: Work Breakdown Structure and Estimation

| Field | Details |
|---|---|
| **Course** | BCSE301P Software Engineering Lab |
| **Faculty** | Prof. Anil Kumar K, SCOPE, VIT Vellore |
| **Student Name** | Emmanuel Joshy |
| **Register Number** | 24BCE0916 |
| **Date** | 16 December 2026 |
| **Selected Project** | Project #5 — Hospital OPD Appointment System |
| **Repository** | https://github.com/Emmanuel-Joshy/Software-Engineering-24BCE0916 |
| **Evaluation Tag** | `exp2-final` |

---

## 1. Experiment Number, Title, and Date

**Experiment 2:** Work Breakdown Structure and Estimation  
**Date:** 16 December 2026

## 2. Aim

To decompose the **Hospital OPD Appointment System** into a three-level Work Breakdown Structure (WBS) following the 100% rule across four perspectives — **product-based, process-based, geographic-based, and role-based** — define a detailed WBS dictionary, estimate project effort, duration, staffing, and cost using **Basic COCOMO** and **Three-Point (PERT)** estimation, and build a resource-leveled project schedule with dependencies, milestones, and critical path analysis.

## 3. Tools Used (with Versions)

- **draw.io XML Schema (`mxfile`) & Microsoft Edge** (`159.0.4402.55`) — Creating and rendering the 4 WBS diagrams (`wbs-*.drawio`), Gantt chart, and PERT/CPM network diagram
- **Microsoft Excel** (`16.0.20326.20468`) — COCOMO, PERT (`Te`, `sigma`, variance), and CPM forward/backward pass workbook (`exp2-estimation-and-schedule.xlsx`)
- **ProjectLibre-Compatible MS Project XML (`exp2-schedule.xml`)** — Task hierarchy, durations, finish-to-start links, milestones, and leveled resource assignments
- **Microsoft Word** (`16.0.20326.20468`) — Combined lab report authoring and PDF export
- **Python** (`3.14.6`) — CPM/PERT calculations and diagram generation
- **Git** (`2.53.0.windows.1`) & **GitHub** — Version control and `exp2-final` release tagging

## 4. Brief Theory

A **Work Breakdown Structure (WBS)** is a deliverable-oriented hierarchical decomposition of the total scope of work required to complete a project. Each descending level adds finer detail until the lowest level consists of discrete **work packages**, each assignable to a single owner, measurable against clear acceptance criteria, and typically sized between 8 and 80 hours. The fundamental **100% rule** mandates that the sum of child elements at every level must equal 100% of the parent scope—neither omitting required deliverables nor introducing out-of-scope work. Examining the same 14 work packages through four complementary lenses (product, process, geographic, and role-based) gives architects, project managers, distributed leads, and QA engineers a unified baseline.

For estimation, **Basic COCOMO (Organic Mode)** provides macro-level effort, calendar duration, and staffing forecasts from estimated software size in thousands of lines of code (KLOC):

$$E = 2.4 \times (\text{KLOC})^{1.05} \text{ person-months}, \quad D = 2.5 \times E^{0.38} \text{ months}, \quad \text{Staff} = \frac{E}{D}$$

At the task level, **Three-Point PERT estimation** accounts for uncertainty using Optimistic ($O$), Most Likely ($M$), and Pessimistic ($P$) durations to compute expected task duration $T_e = (O + 4M + P)/6$ and standard deviation $\sigma = (P - O)/6$. Combining PERT durations with Finish-to-Start precedence in a **Critical Path Method (CPM)** network identifies tasks with zero slack whose delay directly slips the project finish date, while resource leveling ensures no team member is over-allocated above 100% capacity.

## 5. Procedure Followed (Including Any Deviations)

1. **Backlog-to-WBS Mapping:** Mapped all 12 user stories (`US-01`–`US-12`) from Experiment 1 plus FDD governance/QA activities into **6 Level-1 deliverables** and **14 Level-2 work packages** (16–36 hours each, totaling 372 nominal hours).
2. **Four WBS Perspectives:** Constructed the **product-based** WBS first in `.drawio` format, verified the 100% rule at every node, and reorganized the exact same 14 work packages into **process-based**, **geographic-based** (Vellore, Chennai, and Cloud/DevOps), and **role-based** views.
3. **WBS Dictionary:** Documented acceptance criteria, owners, locations, and deliverables for all 14 work packages in `wbs-dictionary.csv` and detailed entries for 7 core packages in `wbs-dictionary.md`.
4. **COCOMO & PERT Estimation:** Estimated system size at `7.5 KLOC`, applied Basic COCOMO (Organic Mode) at an assumed rate of ₹55,000/person-month, and calculated `O`, `M`, `P`, `Te`, `sigma`, and variance for every work package in Excel.
5. **Scheduling, Dependencies & Resource Leveling:** Built the schedule with 4 FDD milestones (`M1`–`M4`), Finish-to-Start dependencies, and resource assignments (`Emmanuel Joshy (Owner/Architect)`, `Backend Developer (Vellore)`, `UI Developer (Chennai)`, and `Quality Lead (QA)`). Resolved a parallel resource conflict on work package `3.3` by assigning it to the Architect while `UI Developer` builds `3.2`, keeping peak utilization at 100% across all 40 working days.
6. **Tooling Deviation Note:** Because standalone ProjectLibre and draw.io desktop installers were not pre-installed on the workstation, WBS diagrams were authored directly in native `.drawio` (`mxfile`) XML and rendered cleanly via HTML/SVG, while the schedule was exported in ProjectLibre-compatible MS Project XML (`exp2-schedule.xml`), Excel (`exp2-estimation-and-schedule.xlsx`), and PDF (`exp2-gantt-schedule.pdf`).

---

## 6. Outputs: Diagrams, Tables, Calculations, and Screenshots

### 6.1 Four WBS Views (100% Rule Applied Across 14 Work Packages)

| WBS View | Top-Level (Level 1) Organization | Work Packages Covered |
|---|---|---|
| **Product-Based** | 1 Patient & Profile Module · 2 Doctor Scheduling & Slot Control · 3 OPD Token & Queue Management · 4 Consultation & Pharmacy · 5 Notifications & Clinic Admin · 6 Project Mgmt & Quality | All 14 (`1.1`–`6.2`, 372 hrs) |
| **Process-Based** | 1 Project Mgmt & Planning · 2 Requirements & Clinic Setup · 3 Core Design & Scheduling · 4 Queue & Clinical Build · 5 External Gateway Integration · 6 Verification & Deployment | All 14 (`1.1`–`6.2`, 372 hrs) |
| **Geographic-Based** | 1 Vellore Team (Backend, Locking & DB) · 2 Chennai Team (UI, Token Board & Clinical) · 3 Cloud / DevOps & QA | All 14 (`1.1`–`6.2`, 372 hrs) |
| **Role-Based** | 1 Product Owner · 2 Chief Architect · 3 Backend / API Developer · 4 Frontend / UI Developer · 5 Quality Lead | All 14 (`1.1`–`6.2`, 372 hrs) |

![Product-Based WBS](screenshots/01-wbs-product-based.png)
*Figure 1: Product-Based WBS (6 deliverables, 14 work packages) for Hospital OPD Appointment System.*

![Process-Based WBS](screenshots/02-wbs-process-based.png)
*Figure 2: Process-Based WBS grouping the same 14 work packages across 6 lifecycle phases.*

![Geographic-Based WBS](screenshots/03-wbs-geographic-based.png)
*Figure 3: Geographic-Based WBS splitting the 14 work packages across Vellore, Chennai, and Cloud/DevOps.*

![Role-Based WBS](screenshots/04-wbs-role-based.png)
*Figure 4: Role-Based WBS assigning all 14 work packages across 5 engineering roles.*

### 6.2 WBS Dictionary (7 Detailed Core Work Packages; Full 14-Row CSV in `wbs-dictionary.csv`)

| WBS ID | Work Package | Description | Deliverable | Owner | Acceptance Criterion |
|---|---|---|---|---|---|
| **1.1** | Patient Registration & Auth | Patient onboarding with phone/email validation, password hashing, and session auth. | Auth API + registration UI + unit tests | Emmanuel Joshy (`24BCE0916`) | Duplicate phone numbers rejected; login issues valid session token in `< 300 ms`. |
| **2.3** | Atomic Slot Booking & Concurrency Lock | Slot reservation using row-level DB lock (`SELECT ... FOR UPDATE`). | Transactional booking service + concurrency tests | Emmanuel Joshy (`24BCE0916`) | Under 20 concurrent booking requests for one slot, exactly 1 succeeds and 19 return HTTP 409. |
| **3.1** | Check-in & Sequential Token Generator | Receptionist arrival check-in and monotonic department token generation (`OPD-GM-01`). | Check-in API + atomic sequence generator | Emmanuel Joshy (`24BCE0916`) | Zero duplicate tokens per department per day; grace-period rules enforced. |
| **3.2** | Live Lobby Token Display Board | Real-time lobby screen showing current and next-3 tokens per department. | Lobby display web view + auto-refresh/SSE feed | Emmanuel Joshy (`24BCE0916`) | Status updates propagate to lobby screen within 3 seconds without manual refresh. |
| **4.1** | Doctor Notes & E-Prescription Entry | Clinical consultation notes and structured medication items tied to active token. | Consultation UI + e-prescription API | Emmanuel Joshy (`24BCE0916`) | Validated dosages lock visit status to `Completed` and expose order to pharmacy immediately. |
| **5.1** | SMS Reminder & Delay Broadcast Gateway | External SMS gateway integration for confirmations, 2h reminders, and delay alerts. | Notification adapter + retry queue + logs | Emmanuel Joshy (`24BCE0916`) | Simulated gateway timeouts trigger 3 automated retries and log failure audit entries cleanly. |
| **6.2** | Design/Code Inspections & End-to-End Testing | FDD inspection checklists plus unit, Selenium UI, and JMeter concurrency load tests. | Inspection checklist + automated test report | Emmanuel Joshy (`24BCE0916`) | All critical user stories pass automated E2E tests with zero open high-severity defects. |

### 6.3 Basic COCOMO (Organic Mode) & Cost Estimation

- **Estimated System Size:** `7.5 KLOC` (~7,500 lines of code across 6 modules and 14 work packages)
- **Effort ($E$):** $2.4 \times (7.5)^{1.05} = \mathbf{19.91\text{ person-months}}$
- **Duration ($D$):** $2.5 \times (19.91)^{0.38} = \mathbf{7.79\text{ months}}$
- **Average Staffing:** $19.91 \div 7.79 = \mathbf{2.56\text{ full-time people}}$ (approx. 2–3 developers)
- **Assumed Monthly Rate:** `₹55,000` per person-month (standard entry/mid full-stack engineering rate in India)
- **Estimated Project Cost:** $19.91 \times ₹55,000 = \mathbf{₹10,94,935}$ (~`₹10.95 lakh`)

### 6.4 Three-Point (PERT) & Critical Path Schedule

| WBS | Work Package | O (d) | M (d) | P (d) | Te (d) | $\sigma$ (d) | Pred | ES | EF | Slack | Critical |
|---|---|---:|---:|---:|---:|---:|---|---:|---:|---:|:---:|
| **6.1** | FDD Domain Modelling, Planning & Backlog | 2 | 2 | 4 | **2.33** | 0.33 | — | 0.00 | 2.33 | 0.00 | **Yes** |
| **M1** | *Milestone 1: Domain Model & Backlog Approved* | — | — | — | **0.00** | — | 6.1 | 2.33 | 2.33 | 0.00 | **Yes** |
| **1.1** | Patient Registration & Auth | 2 | 3 | 5 | **3.17** | 0.50 | M1 | 2.33 | 5.50 | 9.50 | No |
| **1.2** | Patient Profile & Visit History | 1 | 2 | 4 | **2.17** | 0.50 | 1.1 | 5.50 | 7.67 | 9.50 | No |
| **5.2** | Department Setup & OPD Throughput Reports | 2 | 3 | 5 | **3.17** | 0.50 | M1 | 2.33 | 5.50 | 0.00 | **Yes** |
| **2.1** | Doctor Shift & Buffer Setup | 2 | 3 | 4 | **3.00** | 0.33 | 5.2 | 5.50 | 8.50 | 0.00 | **Yes** |
| **2.2** | Specialty Search & Slot Discovery | 2 | 3 | 6 | **3.33** | 0.67 | 2.1 | 8.50 | 11.83 | 0.00 | **Yes** |
| **2.3** | Atomic Slot Booking & Concurrency Lock | 3 | 5 | 9 | **5.33** | 1.00 | 2.2 | 11.83 | 17.16 | 0.00 | **Yes** |
| **M2** | *Milestone 2: Patient & Scheduling Cycle Complete* | — | — | — | **0.00** | — | 1.2, 2.3 | 17.16 | 17.16 | 0.00 | **Yes** |
| **3.1** | Check-in & Sequential Token Generator | 2 | 4 | 6 | **4.00** | 0.67 | M2 | 17.16 | 21.16 | 0.00 | **Yes** |
| **3.2** | Live Lobby Token Display Board | 3 | 4 | 8 | **4.50** | 0.83 | 3.1 | 21.16 | 25.66 | 0.00 | **Yes** |
| **3.3** | Walk-in Triage & Priority Override | 2 | 3 | 6 | **3.33** | 0.67 | 3.1 | 21.16 | 24.49 | 1.17 | No |
| **5.1** | SMS Reminder & Delay Broadcast Gateway | 2 | 4 | 9 | **4.50** | 1.17 | M2 | 17.16 | 21.66 | 4.00 | No |
| **M3** | *Milestone 3: Queue & Notification Cycle Complete* | — | — | — | **0.00** | — | 3.2, 3.3, 5.1 | 25.66 | 25.66 | 0.00 | **Yes** |
| **4.1** | Doctor Notes & E-Prescription Entry | 3 | 5 | 8 | **5.17** | 0.83 | M3 | 25.66 | 30.83 | 0.00 | **Yes** |
| **4.2** | Pharmacy Lookup & Dispensing Status | 2 | 4 | 7 | **4.17** | 0.83 | 4.1 | 30.83 | 35.00 | 0.00 | **Yes** |
| **6.2** | Design/Code Inspections & E2E Testing | 3 | 4 | 7 | **4.33** | 0.67 | 4.2 | 35.00 | 39.33 | 0.00 | **Yes** |
| **M4** | *Milestone 4: Final Release Baseline (`exp2-final`)* | — | — | — | **0.00** | — | 6.2 | 39.33 | 39.33 | 0.00 | **Yes** |

- **Total Sum of Task Durations:** `52.50` person-days
- **Critical Path:** `6.1 -> M1 -> 5.2 -> 2.1 -> 2.2 -> 2.3 -> M2 -> 3.1 -> 3.2 -> M3 -> 4.1 -> 4.2 -> 6.2 -> M4` = **`39.33` working days** (approx. 8 weeks), with critical-path standard deviation $\sigma_{\text{CP}} = \sqrt{\sum \sigma_i^2} = \mathbf{2.21\text{ days}}$.

![COCOMO and PERT Workbook](screenshots/05-cocomo-pert-excel.png)
*Figure 5: Basic COCOMO and Three-Point PERT calculations in Microsoft Excel (`exp2-estimation-and-schedule.xlsx`).*

![Gantt Chart and Resource Histogram](screenshots/06-gantt-and-resources.png)
*Figure 6: Gantt chart with milestones, critical path tasks (red), and leveled resource histogram (peak 100%, zero overloads).*

![PERT/CPM Network Diagram](screenshots/07-network-critical-path.png)
*Figure 7: PERT/CPM network diagram highlighting the 39.33-day critical path and non-critical task floats.*

### 6.5 Additional Verification Screenshots (Schedule, Dictionary, XML, and Repository)

![Complete CPM Schedule in Excel](screenshots/08-schedule-cpm-excel.png)
*Figure 8: Complete CPM forward/backward pass, slack values, milestones, and leveled resource assignments (`exp2-estimation-and-schedule.xlsx`).*

![Complete 14-Row WBS Dictionary](screenshots/09-wbs-dictionary-csv.png)
*Figure 9: Complete 14-work-package WBS dictionary (`wbs-dictionary.csv`) totaling 372 nominal hours.*

![draw.io XML Source](screenshots/10-drawio-xml-source.png)
*Figure 10: Standard draw.io `mxfile` XML source for `wbs-product-based.drawio`.*

![ProjectLibre XML Source](screenshots/11-projectlibre-xml-structure.png)
*Figure 11: ProjectLibre-compatible MS Project XML schedule (`exp2-schedule.xml`).*

![Repository Verification](screenshots/12-exp2-git-repo-and-tag.png)
*Figure 12: Repository verification showing `experiment 1` and `experiment 2` folders, commits, and tags.*

---

## 7. Consistency Check Against Earlier Experiments

- **Actors & Scope Alignment:** All six actors from Experiment 1 (`Patient`, `Doctor`, `Receptionist`, `Pharmacist`, `Hospital Administrator`, and `SMS / Notification Gateway`) map directly onto WBS modules `1` through `5`.
- **Backlog Traceability:** Every user story (`US-01`–`US-12`) from `experiment 1/docs/exp1-backlog.csv` corresponds one-to-one with work packages `1.1`–`5.2`, while FDD modelling and inspection gates (`6.1`, `6.2`) enforce the tailored FDD process selected in Experiment 1.
- **Data Alignment:** Work packages `2.1` (`max_walkin_buffer`) and `5.2` (throughput/no-show reporting) directly consume the column definitions established in `experiment 1/data/doctor_schedules_sample.csv` and `opd_appointments_sample.csv`.

## 8. Result

The **Hospital OPD Appointment System** was decomposed into 6 deliverables and 14 work packages totaling 372 nominal hours, verified against the 100% rule across product, process, geographic, and role-based WBS views with a complete WBS dictionary. Basic COCOMO (Organic Mode at `7.5 KLOC`) yielded `19.91` person-months of effort, `7.79` months duration, `2.56` average staff, and an estimated cost of `₹10,94,935` (`₹55,000`/person-month), while Three-Point PERT and CPM scheduling established a `39.33`-working-day critical path ($\sigma = 2.21$ days) with 4 milestones and zero resource over-allocations.

## 9. Repository Link and Tag

- **Repository:** https://github.com/Emmanuel-Joshy/Software-Engineering-24BCE0916
- **Experiment 2 Folder:** `experiment 2/docs/exp2-wbs/`
- **Evaluation Tag:** `exp2-final`

---

## Viva Voce Questions and Answers

1. **State the 100% rule. Why does it matter?**  
   The 100% rule states that the sum of child elements under any parent node in a WBS must account for 100% of the work defined by that parent, with nothing omitted and nothing extra added. It matters because missing work packages cause budget/schedule overruns while extra items introduce scope creep.

2. **What makes a good work package?**  
   A good work package produces a concrete, verifiable deliverable, has a single clear owner, fits roughly within 8 to 80 hours of effort, has measurable acceptance criteria, and can be estimated and tracked independently.

3. **When would a geographic WBS be more useful than a product WBS?**  
   A geographic WBS is more useful when teams are distributed across cities, campuses, or time zones (for example, Vellore backend engineers and Chennai UI engineers), because managers must coordinate handoffs, regional holidays, and site-level resource utilization.

4. **What are the three modes of COCOMO and how do they differ?**  
   - **Organic:** Small, experienced teams building familiar business applications in flexible environments ($a=2.4, b=1.05, c=2.5, d=0.38$).  
   - **Semi-Detached:** Medium-sized projects with mixed experience levels and moderate hardware/software constraints ($a=3.0, b=1.12, c=2.5, d=0.35$).  
   - **Embedded:** Complex, tightly constrained real-time, avionics, or safety-critical systems ($a=3.6, b=1.20, c=2.5, d=0.32$).

5. **Why does PERT weight the most likely value by 4?**  
   PERT models task duration using a Beta probability distribution, where the mean is approximated by $(O + 4M + P)/6$. Weighting $M$ by 4 gives the realistic scenario two-thirds of the influence while still letting optimistic ($O$) and pessimistic ($P$) extremes capture schedule skew and risk.

6. **What is the critical path, and what happens if a task on it slips?**  
   The critical path is the longest sequence of dependent tasks through the project network, where every task has zero slack/float. If any task on the critical path slips by $k$ days, the entire project completion date slips by at least $k$ days unless later tasks are crashed or fast-tracked.

7. **What is the difference between effort and duration?**  
   **Effort** is the total amount of human work required to finish a task or project (measured in person-hours or person-months), whereas **duration** is the elapsed calendar or working time from start to finish (measured in days, weeks, or months). Adding parallel developers can shorten duration while effort stays similar (or increases slightly due to coordination).
