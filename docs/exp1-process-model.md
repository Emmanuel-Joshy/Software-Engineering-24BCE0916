# Experiment 1: Analysis and Identification of Suitable Process Models

| Field | Details |
|---|---|
| **Course** | BCSE301P Software Engineering Lab |
| **Faculty** | Prof. Anil Kumar K, SCOPE, VIT Vellore |
| **Student Name** | Emmanuel Joshy |
| **Register Number** | 24BCE0916 |
| **Date** | 16 December 2026 |
| **Selected Project** | Project #5 — Hospital OPD Appointment System |
| **Repository** | https://github.com/Emmanuel-Joshy/Software-Engineering-24BCE0916 |
| **Evaluation Tag** | `exp1-final` |

---

## Aim, Tools, and Expected Outcomes

### Aim
To analyse the domain requirements, stakeholder interactions, and dataset characteristics of the **Hospital OPD Appointment System**, evaluate candidate software process models using a weighted decision matrix, and select and tailor the most suitable process model for iterative delivery across Experiments 2 to 10.

### Tools Used
- **Microsoft Word** (Version `16.0.20326.20468`) — Report drafting and PDF export
- **Microsoft Excel** (Version `16.0.20326.20468`) — Weighted decision matrix, `SUMPRODUCT` scoring, and OPD sample dataset analysis
- **Microsoft Edge** (Version `159.0.4402.55`) — Product backlog Kanban board rendering and verification
- **Python** (`3.14.6`) — Sample CSV dataset preparation and report automation
- **Git** (`2.53.0.windows.1`) & **GitHub** — Source control, backlog tracking, and release tagging (`exp1-final`)

### Expected Outcomes
1. Compare sequential, risk-driven, iterative, and feature-centric software process models in the context of outpatient hospital scheduling.
2. Identify domain-specific project factors, reference datasets, and weighted evaluation criteria that determine process fit.
3. Justify the selected process model quantitatively and define a tailored engineering workflow for Experiments 2–10.

### Actors and Responsibilities

| Actor | Category | Responsibilities in the Hospital OPD Appointment System |
|---|---|---|
| **Patient** | Primary User | Registers profile, searches doctors by department/specialty, books/reschedules/cancels OPD time slots, tracks live token status, and views issued digital prescriptions. |
| **Doctor** | Primary User | Configures weekly consultation hours and slot lengths, reviews daily patient queues, updates consultation status, records clinical notes, and issues e-prescriptions. |
| **Receptionist** | Primary User | Registers walk-in patients, handles emergency/priority overrides, checks in arriving patients, manages slot shifts during doctor delays, and monitors the lobby token display. |
| **Pharmacist (Pharmacy Staff)** | Primary User | Looks up verified e-prescriptions linked to completed OPD tokens, confirms medicine availability, marks prescriptions as dispensed, and flags out-of-stock alternatives. |
| **Hospital Administrator** | Admin User | Manages clinical departments, doctor onboarding, role permissions, hospital holidays, and daily OPD wait-time and no-show summary reports. |
| **SMS / Notification Gateway** | External System | Delivers booking confirmations, 24-hour and 2-hour appointment reminders to reduce no-shows, token-approaching alerts, and doctor delay broadcasts. |

---

## 1. Project Title, Team Members, and Roles

- **Project Title:** Hospital OPD Appointment System (Option #5 from the Lab Project List)
- **Team Member:** Emmanuel Joshy (`24BCE0916`)

Because this repository (`Software-Engineering-24BCE0916`) is executed individually, the four lab governance roles and Feature-Driven Development (FDD) responsibilities are consolidated under one owner with explicit stage checklists to maintain review discipline:

| Role | Assigned To | Responsibility |
|---|---|---|
| **Product Owner / Domain Expert** | Emmanuel Joshy (`24BCE0916`) | Maintains scope boundaries, prioritizes the 12-story OPD backlog, and validates clinical workflow assumptions against reference datasets. |
| **Chief Architect & Modeller** | Emmanuel Joshy (`24BCE0916`) | Builds the overall domain model, ERD/schema, DFDs, UML class/sequence diagrams, and system architecture across Experiments 2–8. |
| **Quality Lead** | Emmanuel Joshy (`24BCE0916`) | Runs design and code inspection checklists, ensures cross-experiment diagram consistency, and leads unit/UI/load testing in Experiment 9. |
| **Repository & Process Owner** | Emmanuel Joshy (`24BCE0916`) | Manages feature branches, commit conventions, Kanban board columns, and tagged releases (`exp1-final`, etc.) on GitHub. |

---

## 2. Project Description

The **Hospital OPD Appointment System** is a web-based outpatient scheduling and queue management platform built for patients, doctors, receptionists, and pharmacy staff in a multi-specialty clinic. It solves the everyday problems of overlapping doctor bookings, unpredictable walk-in congestion, high appointment no-shows, and disconnected prescription handoffs between consultation rooms and the pharmacy counter. Its core features include specialty-wise doctor slot booking with atomic double-booking prevention, automated SMS appointment reminders, real-time OPD token generation and lobby display, walk-in priority overrides by receptionists, digital e-prescription entry by doctors, and token-linked dispensing updates at the pharmacy.

---

## 3. Relevant Datasets and Selection Criteria

### 3.1 Reference and Sample Datasets

To ground the scheduling rules, wait-time targets, and validation scenarios in realistic outpatient data, three datasets were identified and integrated into the project workspace:

1. **Kaggle Medical Appointment No-Shows Dataset (Vitoria Public Health Clinics — Joni Hoppen, 110,527 records)**
   - **Key attributes:** `PatientId`, `AppointmentID`, `Gender`, `ScheduledDay`, `AppointmentDay`, `Age`, `Neighbourhood`, `Hypertension`, `Diabetes`, `SMS_received`, `No-show`.
   - **Relevance to criteria and design:** Roughly 20.2% of pre-booked outpatient appointments result in no-shows, with higher absenteeism on long lead-time bookings. This directly motivates including an automated SMS reminder feature (`US-08`) and configurable walk-in buffer slots per doctor (`US-04`) to avoid idle clinic time.
2. **Open Government Data (data.gov.in) — Hospital & OPD Specialty Directory**
   - **Key attributes:** Facility type, state/district, medical department categories (General Medicine, Pediatrics, Orthopedics, Dermatology, Cardiology, ENT, Ophthalmology), and outpatient capacity patterns.
   - **Relevance to criteria and design:** Guides realistic department taxonomy, shift blocks, and consultation slot durations (15 to 20 minutes per slot).
3. **Project Sample OPD Dataset (Committed in `data/`)**
   - [`data/doctor_schedules_sample.csv`](../data/doctor_schedules_sample.csv): 8 doctors across 7 OPD departments with consultation days, shift hours, slot durations, and `max_walkin_buffer`.
   - [`data/opd_appointments_sample.csv`](../data/opd_appointments_sample.csv): 20 sample appointment records covering Pre-booked vs Walk-in flows, department token numbers (`OPD-GM-01`), SMS status, and `wait_minutes` (average wait time of 12.5 minutes across checked-in/completed visits, 3 no-shows).

### 3.2 Project Characteristics (Six Factors, 1 = Low to 5 = High)

| # | Project Factor | Rating (1–5) | One-Line Reason |
|---|---|---|---|
| 1 | **Requirement clarity** | **4** | Core OPD booking, token issuance, consultation notes, and pharmacy dispensing follow well-established hospital workflows. |
| 2 | **Expected requirement change** | **3** | Walk-in priority thresholds, grace periods for late patients, and SMS timing rules may shift after clinic staff test early builds. |
| 3 | **Technical risk** | **3** | Moderate concurrency risk around simultaneous slot booking, real-time token display synchronization, and external SMS gateway reliability. |
| 4 | **Need for early delivery** | **4** | Clinics benefit from deploying slot booking and token display early before integrating pharmacy stock and administrative analytics. |
| 5 | **Availability of users for feedback** | **4** | Receptionists, doctors, and pharmacists work on-site daily and can review working feature increments at short intervals. |
| 6 | **Need for formal documentation or compliance** | **4** | Healthcare scheduling, patient queues, and e-prescriptions demand clear domain models, role access boundaries, and traceable test records. |

### 3.3 Selection Criteria and Weights (Referencing Page 5)

Following the weighted decision framework from the lab manual, six selection criteria were agreed upon with weights summing to **100**, tailored to healthcare OPD scheduling:

| Criterion | Weight | Rationale for Weight |
|---|---|---|
| **Domain & Object-Model Clarity** | **25** | Double-booking bugs or orphaned tokens break clinic trust; the process must build a solid domain entity model (`Patient`, `Doctor`, `Slot`, `Token`, `Prescription`) early. |
| **Incremental Feature Delivery & Early Release** | **20** | Each outpatient department can start using slot booking and token display while pharmacy integration is built next. |
| **Handles Evolving Clinical Workflow Rules** | **20** | Walk-in buffers, emergency priority flags, and no-show handling often need tuning after staff walkthroughs. |
| **Design & Code Quality Traceability** | **15** | Healthcare records require explicit design reviews, code inspections, and consistency across UML/ERD artefacts. |
| **Risk Control (Concurrency & Edge Cases)** | **10** | Slot locking race conditions and SMS delivery retries need structured validation per feature. |
| **Fits Solo / Small Engineering Team Overhead** | **10** | The process must remain practical without heavy ceremony overhead for a single developer across a 10-experiment semester. |
| **Total** | **100** | |

---

## 4. Process Models Considered

Six software process models were shortlisted for evaluation. Five represent classical, risk-driven, iterative, and flow-based baselines, while **Feature-Driven Development (FDD)** was included as a structured agile alternative focused on domain modelling and client-valued features:

1. **Waterfall:** Executes requirements, design, implementation, testing, and deployment in a single sequential pass. Easy to document upfront, but gives clinics no working software until the end and penalizes late rule changes.
2. **V-Model:** Extends Waterfall by pairing every development stage with a corresponding verification/test level. Strong on healthcare compliance and traceability, yet rigid when receptionist or token-queue workflows evolve.
3. **Spiral:** Organizes development into repeated cycles of planning, risk analysis, engineering, and evaluation. Strong at mitigating technical risks like concurrency, but introduces heavy risk-management overhead for a student-scale project.
4. **Unified Process (RUP):** A use-case-driven, architecture-centric iterative framework (Inception, Elaboration, Construction, Transition). Handles complex object models well, though its extensive artefact set can feel heavy for a solo developer.
5. **Kanban:** Visualizes work as a continuous pull-based flow with Work-In-Progress (WIP) limits. Adapts quickly to changing hospital rules with minimal overhead, but provides weak built-in structure for upfront domain modelling and design documentation.
6. **Feature-Driven Development (FDD):** An iterative agile model organized around five core activities: *Develop an Overall Model*, *Build a Features List*, *Plan by Feature*, *Design by Feature*, and *Build by Feature*. It combines a strong upfront domain object model with short, client-valued feature cycles and mandatory design/code inspections.

---

## 5. Weighted Decision Matrix and Calculation

Each shortlisted model was scored from **1** (poor fit) to **5** (strong fit) against the six criteria in Microsoft Excel (`docs/exp1-decision-matrix.xlsx`), using the formula:

$$\text{Weighted Score} = \frac{\sum (\text{Weight} \times \text{Score})}{100}$$

| Selection Criterion | Weight | Waterfall | V-Model | Spiral | RUP | Kanban | **FDD** |
|---|---:|---:|---:|---:|---:|---:|---:|
| Domain & Object-Model Clarity | 25 | 4 | 4 | 3 | 5 | 2 | **5** |
| Incremental Feature Delivery & Early Release | 20 | 1 | 1 | 3 | 3 | 4 | **5** |
| Handles Evolving Clinical Workflow Rules | 20 | 1 | 1 | 4 | 3 | 5 | **4** |
| Design & Code Quality Traceability | 15 | 4 | 5 | 4 | 4 | 2 | **4** |
| Risk Control (Concurrency & Edge Cases) | 10 | 2 | 3 | 5 | 4 | 3 | **4** |
| Fits Solo / Small Engineering Team Overhead | 10 | 4 | 3 | 2 | 2 | 5 | **4** |
| **Total Weight** | **100** | | | | | | |
| **Weighted Score (out of 5.00)** | | **2.60** | **2.75** | **3.45** | **3.65** | **3.40** | **4.45** |

### Calculation Verification
- **Waterfall:** $(25\times4 + 20\times1 + 20\times1 + 15\times4 + 10\times2 + 10\times4)/100 = 260/100 = \mathbf{2.60}$
- **V-Model:** $(25\times4 + 20\times1 + 20\times1 + 15\times5 + 10\times3 + 10\times3)/100 = 275/100 = \mathbf{2.75}$
- **Spiral:** $(25\times3 + 20\times3 + 20\times4 + 15\times4 + 10\times5 + 10\times2)/100 = 345/100 = \mathbf{3.45}$
- **RUP:** $(25\times5 + 20\times3 + 20\times3 + 15\times4 + 10\times4 + 10\times2)/100 = 365/100 = \mathbf{3.65}$
- **Kanban:** $(25\times2 + 20\times4 + 20\times5 + 15\times2 + 10\times3 + 10\times5)/100 = 340/100 = \mathbf{3.40}$
- **FDD:** $(25\times5 + 20\times5 + 20\times4 + 15\times4 + 10\times4 + 10\times4)/100 = 445/100 = \mathbf{4.45}$

---

## 6. Selected Process Model and Justification

**Selected Model:** **Feature-Driven Development (FDD)** — Top weighted score of **4.45 / 5.00**.

### Why FDD Fits the Hospital OPD Appointment System
1. **Upfront Domain Modelling Prevents Scheduling Bugs:** FDD begins with *Develop an Overall Model*, which establishes clean entity boundaries (`Patient`, `Doctor`, `ScheduleSlot`, `Appointment`, `OPDToken`, `Prescription`) before code is written. In a clinic system where double-booking or duplicate token numbers disrupt physical waiting rooms, getting the data model right upfront is critical.
2. **Client-Valued Feature Sets Match Hospital Subsystems:** FDD's *Build a Features List* naturally decomposes the OPD platform into cohesive two-week feature sets (*Doctor Scheduling & Slot Control*, *OPD Token & Queue Management*, *Consultation & Pharmacy Integration*, and *External Notification Gateway*), letting receptionists pilot booking and token display early.
3. **Built-in Design & Code Inspections Ensure Reliability:** Unlike lightweight flow models that skip formal review gates, FDD requires a *Design Inspection* and *Code Inspection* within every *Design by Feature* and *Build by Feature* cycle. This gives healthcare data handling and slot-locking logic structured verification without Waterfall's rigidity.
4. **Direct Alignment with Experiments 2–10:** FDD's progression from domain object model to feature list, sequence design, architecture, and feature-level testing maps one-to-one onto our lab sequence (WBS, ERD, DFD, UML diagrams, testing, and UI).

---

## 7. Tailoring FDD to Our Project and Lab Schedule

- **Iteration Length:** Two-week feature-set iterations, containing focused 2–3 day sub-cycles for individual features expressed in FDD's `<action> <result> <object>` format (for example, *Reserve appointment slot for patient* or *Generate OPD token at check-in*).
- **Workflow & Ceremonies (Tailored for Individual Execution):**
  1. *Cycle Planning (Start of Experiment):* Select priority user stories from `docs/exp1-backlog.csv` and verify prerequisites against earlier experiments.
  2. *Design Inspection (Mid-Cycle):* Cross-check ERD, DFD, and UML sequence/class diagrams for naming and cardinality consistency before coding.
  3. *Code & Test Inspection (Pre-Merge):* Run unit, concurrency, and UI checks on the feature branch before merging to `main` and tagging.
  4. *End-of-Cycle Review:* Update the Kanban board (`docs/exp1-board.html`) and export verified deliverables.
- **Artefacts Planned Across Experiments 2–10:**
  - **Exp 2:** Work Breakdown Structure and Gantt schedule (`.pod`, Gantt PDF) organized by FDD Feature Sets (*Plan by Feature*)
  - **Exp 3:** Entity-Relationship Diagram (`.mwb` & `schema.sql`) representing FDD's *Overall Domain Model*
  - **Exp 4:** Level-0/1/2 Data Flow Diagrams and Data Dictionary (`.drawio`)
  - **Exp 5:** State and Activity Diagrams for appointment and token lifecycles
  - **Exp 6:** Use Case and Class Diagrams
  - **Exp 7:** Sequence and Collaboration Diagrams (*Design by Feature*)
  - **Exp 8:** Layered Software Architecture Diagram
  - **Exp 9:** JUnit, Selenium, and JMeter test suites (*Build by Feature* verification)
  - **Exp 10:** Final OPD UI screens and end-to-end walkthrough
- **Tools:** Microsoft Excel, Microsoft Word, Git/GitHub (`main` + feature branches + release tags), Python/CSV data fixtures, and ProjectLibre / draw.io / Modelio in upcoming labs.

### Initial Product Backlog (12 User Stories)

The full backlog is committed in [`docs/exp1-backlog.csv`](exp1-backlog.csv) and visualized on [`docs/exp1-board.html`](exp1-board.html):

| ID | User Story | FDD Feature Set | Priority | Points | Status |
|---|---|---|---|---:|---|
| US-01 | Patient registration and profile management | Patient & Profile Management | High | 3 | Sprint |
| US-02 | Search doctors by specialty and available slots | Doctor Scheduling & Slot Control | High | 5 | Sprint |
| US-03 | Atomic OPD slot booking with concurrency lock | Doctor Scheduling & Slot Control | High | 5 | Backlog |
| US-04 | Doctor weekly shift and slot duration configuration | Doctor Scheduling & Slot Control | High | 3 | Backlog |
| US-05 | Receptionist patient check-in and token generation | OPD Token & Queue Management | High | 5 | Backlog |
| US-06 | Live OPD token display board | OPD Token & Queue Management | High | 5 | Backlog |
| US-07 | Walk-in registration and priority override | OPD Token & Queue Management | Medium | 3 | Backlog |
| US-08 | SMS confirmation and no-show reminder trigger | External Notification Gateway | Medium | 3 | Backlog |
| US-09 | Doctor consultation notes and e-prescription entry | Consultation & Pharmacy Integration | High | 5 | Backlog |
| US-10 | Pharmacy prescription lookup and dispensing status | Consultation & Pharmacy Integration | Medium | 3 | Backlog |
| US-11 | Doctor delay broadcast and slot rescheduling | External Notification Gateway | Medium | 3 | Sprint |
| US-12 | Admin department setup and OPD throughput summary | Administration & Reporting | Low | 2 | In Progress |

---

## 8. Risks of FDD and Mitigation Plan

| Risk in FDD | Impact on Hospital OPD System | Mitigation Strategy |
|---|---|---|
| **Delayed UI usability validation** | FDD prioritizes backend domain models before UI, risking awkward layouts for busy receptionists. | Create quick low-fidelity UI wireframes for patient slot booking and the token display board during *Plan by Feature* before coding. |
| **Single-owner bottleneck (no peer reviewer)** | Without a separate Chief Programmer or peer, design flaws in slot locking could slip through. | Enforce a written Design Inspection checklist and automated concurrency tests (`SELECT ... FOR UPDATE`) before merging any branch. |
| **Mid-cycle clinical rule changes** | Urgent requests from hospital staff during a feature build can cause scope creep. | Park incoming rule adjustments in the `Backlog` column and schedule them into the next 2-week feature cycle rather than interrupting active work. |
| **External gateway failure handling** | FDD's standard steps do not include a formal risk-analysis spiral for third-party SMS outages. | Build an asynchronous notification queue with retry logging and fallback on-screen confirmation numbers. |

---

## Screenshots and Verification Evidence

1. **Weighted Decision Matrix in Microsoft Excel (`docs/exp1-decision-matrix.xlsx`)**  
   ![Weighted Decision Matrix Excel](screenshots/01-decision-matrix-excel.png)

2. **Hospital OPD Sample & Reference Dataset (`data/opd_appointments_sample.csv`)**  
   ![OPD Dataset Sample Excel](screenshots/02-dataset-sample-excel.png)

3. **FDD Product Backlog & Kanban Board (`docs/exp1-board.html`)**  
   ![Product Backlog Board](screenshots/03-backlog-board.png)

4. **Git Repository History, Author Verification, and `exp1-final` Tag**  
   ![Git Repository and Tag](screenshots/04-git-repo-and-tag.png)

---

## Viva Voce Questions and Answers

1. **Why is the waterfall model a poor fit for most web applications today?**  
   Web applications operate in environments where user expectations, UI flows, and third-party integrations change frequently. Because Waterfall locks down all requirements upfront and delays working software until the end of the lifecycle, discovering a usability issue or misunderstood workflow late in testing becomes very expensive to fix.

2. **How does the V-Model link each development phase to a test level?**  
   In the V-Model, the left descending arm defines specification and design phases while the right ascending arm defines matching verification phases at the same abstraction level: Requirements Analysis maps to Acceptance Testing, System Design maps to System Testing, Architectural/High-Level Design maps to Integration Testing, and Detailed/Module Design maps to Unit Testing.

3. **What is the difference between incremental and iterative development?**  
   *Incremental development* builds and delivers the system piece by piece (for instance, delivering appointment booking first, then token display, then pharmacy dispensing), where each increment adds new functional scope. *Iterative development* refines an existing working version repeatedly across cycles based on feedback, improving accuracy, design, or usability over successive passes.

4. **Why is risk analysis central to the spiral model?**  
   Large or unfamiliar systems carry technical, schedule, or integration uncertainties that can derail a project if left unaddressed. The Spiral model evaluates the highest risks in every cycle—using prototypes, simulations, or feasibility checks—before committing major engineering effort to that cycle.

5. **When should a prototype be thrown away rather than evolved?**  
   A throwaway prototype should be discarded when it was built rapidly using shortcuts, hardcoded data, or non-production tools solely to clarify unclear UI or functional requirements. Evolving quick-and-dirty prototype code into production creates fragile architecture and mounting technical debt.

6. **Name the three Scrum roles, the five events and the three artefacts.**  
   - **Three Roles:** Product Owner, Scrum Master, Developers (Scrum Team).  
   - **Five Events:** Sprint (container event), Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.  
   - **Three Artefacts:** Product Backlog, Sprint Backlog, Increment.

7. **Which XP practices support quality, and how?**  
   *Test-Driven Development (TDD)* catches defects early by writing automated unit tests before production code; *Pair Programming* provides continuous real-time code review; *Continuous Integration* detects integration conflicts immediately; *Refactoring* keeps code clean and maintainable; and *Coding Standards* ensure consistency across the team.

8. **Can a team combine two process models? Give an example.**  
   Yes, engineering teams routinely tailor hybrid models to balance agility and structure. For example, a team can pair **Scrum** sprints for rapid feature delivery with a **Prototyping** Sprint 0 to lock down complex UI flows, or combine **Feature-Driven Development (FDD)** with **V-Model** traceability matrices in healthcare software so each feature undergoes formal verification against clinical requirements.
