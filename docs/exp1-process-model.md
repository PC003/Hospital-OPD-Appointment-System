<div align="center">

# Software Engineering Lab

### Faculty - Prof Anil Kumar K, SCOPE, VIT Vellore

### Student Name - Piyush Ajit Chavan  
### Reg No - 24BCE2330

<br>

## Experiment 1: Analysis and identification of suitable process models

</div>

---

## 1. Project Title
**Hospital OPD Appointment System**

## 2. Project Description
The Hospital OPD Appointment System is a web-based platform designed to streamline outpatient department workflows by replacing manual queues with digital slot booking and real-time token tracking. It serves patients, doctors, receptionists, and pharmacy staff by reducing waiting-room congestion and preventing double-booked consultation slots. Its core features include doctor slot scheduling, automated token generation with a live display board, walk-in queue management, digital prescription handoffs to the pharmacy, and automated SMS/email notifications.

## Actors and Responsibilities
| Actor | What they do in the Hospital OPD Appointment System |
| :--- | :--- |
| **Patient** | Registers an account, searches for doctors by specialization, books or cancels OPD slots, receives an appointment token, and views live token queue status. |
| **Doctor** | Manages daily OPD availability and slot durations, views the scheduled patient queue, calls the next token, and enters digital prescriptions. |
| **Receptionist** | Handles walk-in patient registrations, manages emergency slot overrides, reschedules appointments, and monitors the live token display board. |
| **Pharmacy** | Views digital prescriptions linked to completed appointments, checks medicine availability, and updates dispensing status. |
| **SMS / Notification Service (External System)** | Sends automated booking confirmations, slot reminders, and real-time queue alerts when a patient's token is approaching. |

## 3. Project Characteristics
Ratings are on a scale of 1 (low) to 5 (high):

* **Requirement clarity (3/5):** Core booking and prescription flows are well understood, but edge cases like emergency walk-in overrides and doctor delays need refinement.
* **Expected requirement change (4/5):** Clinic workflows, slot durations, and token-display rules frequently evolve once receptionists and doctors test the interface.
* **Technical risk (3/5):** Preventing concurrent double-bookings for the same doctor slot and keeping the live token display synchronized carry moderate concurrency risks.
* **Need for early delivery (4/5):** Delivering a working booking and token-display module early allows immediate usability feedback before adding pharmacy integration.
* **Availability of users for feedback (4/5):** Simulated end-users (students, peers, and faculty acting as patients and staff) are readily available for regular reviews.
* **Need for formal documentation or compliance (4/5):** Healthcare-adjacent systems require clear data handling, auditability, and structured UML/test documentation across the semester.

## 4. Models Considered
* **Waterfall:** Phases (requirements, design, code, test, deploy) run once in sequence; fits fixed, well-understood requirements but struggles when requirements change.
* **V-Model:** Extends Waterfall by matching each development phase to a corresponding test level; strong for regulated systems needing traceability, though changes are expensive.
* **Incremental:** Delivers the system in planned increments, each adding new features; works well when core requirements are known, though it requires upfront architectural planning.
* **Spiral:** Uses repeated cycles of planning, risk analysis, engineering, and evaluation; ideal for large, high-risk projects but heavy for small teams.
* **Scrum (Agile):** Uses fixed-length sprints to deliver working increments with a product backlog, daily stand-ups, reviews, and retrospectives; fits evolving requirements and frequent feedback.

## 5. Weighted Decision Matrix and Calculation
Weights sum to 100, and each model is scored from 1 to 5 per criterion. The weighted score is calculated as:

$$\text{Weighted Score} = \frac{\sum (\text{Weight} \times \text{Score})}{100}$$

| Criterion | Weight | Waterfall | V-Model | Incremental | Spiral | Scrum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Handles changing requirements | 20 | 1 | 1 | 3 | 4 | 5 |
| Early working release | 15 | 1 | 1 | 4 | 2 | 5 |
| Frequent user feedback | 15 | 1 | 1 | 3 | 3 | 5 |
| Risk control (concurrency & data) | 20 | 2 | 3 | 3 | 5 | 4 |
| Documentation & traceability | 20 | 5 | 5 | 3 | 4 | 2 |
| Fits a 4-person student team | 10 | 4 | 3 | 4 | 2 | 4 |
| **Weighted Score (out of 5)** | **100** | **2.30** | **2.40** | **3.25** | **3.55** | **4.10** |

**Calculation Breakdown:**
* **Waterfall:** $(20 \times 1 + 15 \times 1 + 15 \times 1 + 20 \times 2 + 20 \times 5 + 10 \times 4) / 100 = 230 / 100 = \mathbf{2.30}$
* **V-Model:** $(20 \times 1 + 15 \times 1 + 15 \times 1 + 20 \times 3 + 20 \times 5 + 10 \times 3) / 100 = 240 / 100 = \mathbf{2.40}$
* **Incremental:** $(20 \times 3 + 15 \times 4 + 15 \times 3 + 20 \times 3 + 20 \times 3 + 10 \times 4) / 100 = 325 / 100 = \mathbf{3.25}$
* **Spiral:** $(20 \times 4 + 15 \times 2 + 15 \times 3 + 20 \times 5 + 20 \times 4 + 10 \times 2) / 100 = 355 / 100 = \mathbf{3.55}$
* **Scrum:** $(20 \times 5 + 15 \times 5 + 15 \times 5 + 20 \times 4 + 20 \times 2 + 10 \times 4) / 100 = 410 / 100 = \mathbf{4.10}$

## 6. Selected Model and Justification
**Selected Model:** **Scrum (Agile)** (highest score: 4.10/5), tailored with structured documentation checkpoints.

1. **Adapts to evolving OPD workflows:** Rules for emergency walk-ins, doctor slot buffers, and token re-queuing are difficult to finalize upfront; Scrum's iterative sprints allow us to refine these rules after each review.
2. **Early validation of complex features:** The core design challenge—doctor slot scheduling and live token display—can be built and demonstrated in early sprints before integrating the pharmacy and notification modules.
3. **Fits the 4-person lab structure:** Scrum naturally aligns with the four rotating lab roles and maps cleanly to the semester's experiment-by-experiment delivery cadence.

## 7. Tailoring
* **Iteration Length:** 1-week to 2-week sprints aligned with the lab schedule, where each experiment acts as a sprint.
* **Ceremonies:** Sprint Planning (at the start of each lab to assign backlog cards), brief twice-weekly stand-ups (10 minutes via chat/in-person), Sprint Review (verifying deliverables before tagging), and Sprint Retrospective (identifying modeling or workflow improvements).
* **Artefacts (Experiments 2–10):** WBS and Gantt chart (Exp 2), ERD and `schema.sql` (Exp 3), DFDs and Data Dictionary (Exp 4), State and Activity diagrams for token/slot states (Exp 5), Use Case and Class diagrams (Exp 6), Interaction diagrams (Exp 7), System Architecture (Exp 8), Test suites (Exp 9), and UI prototypes (Exp 10).
* **Tools:** Git & GitHub (version control and PR reviews), GitHub Projects (Scrum board with *Backlog*, *Sprint*, *In progress*, *Review*, and *Done* columns), LibreOffice Calc/Writer, ProjectLibre (Exp 2), Modelio and draw.io (modeling), and JUnit/Selenium/JMeter (testing).

## 8. Risks of the Chosen Model and Mitigation
* **Risk 1: Weak documentation and traceability.** Scrum prioritizes working software over heavy documentation, which scored only 2/5 in our matrix.
  * *Mitigation:* Enforce a strict **Definition of Done** requiring every sprint's UML diagrams, data dictionaries, and test cases to be reviewed by the Quality Lead for consistency with earlier experiments before merging a Pull Request.
* **Risk 2: Scope creep during sprints.** Frequent feedback on the OPD booking UI or pharmacy features could cause the team to add unplanned features.
  * *Mitigation:* The Product Owner maintains a locked sprint backlog; any new ideas are placed in the general Backlog for future prioritization rather than added mid-sprint.
* **Risk 3: Concurrency bugs discovered too late.** Slot double-booking or token race conditions might be overlooked in early UI-focused sprints.
  * *Mitigation:* Dedicate an early technical spike during Sprint 2/3 to design the database locking strategy (`schema.sql`) and state transitions for appointment slots before full implementation.