# MHC-PMS Project Management

**Author:** Sokchea
**Based on:** Mental health care case study — Ian Sommerville, *Software Engineering*, 10th Edition (Ch. 22 Project Management, Ch. 23 Project Planning)

---

## 0. Important Note (Read First)

The book does **not** describe how the MHC-PMS project was managed. MHC-PMS is a requirements case study, not a project-management case study (same situation as our `software_process.md`).

So this document does what our professor asked: it takes the **general project management theory** from the book and the course (iron triangle, planning, scheduling, risk management, people management) and **applies it by reasoning** to our own MHC-PMS documents (URD, SRS, Architecture, Software Process).

> Any number in this document marked **(assumed)** is our own estimate for study purposes. The book gives no budget, team size or deadline for MHC-PMS.

---

## 1. Project Summary

| Item | Description |
| :--- | :--- |
| **Project name** | Mental Health Care Patient Management System (MHC-PMS) |
| **Customer / sponsor** | The regional health authority |
| **Goal** | Build a system that (1) gives medical staff timely patient information and (2) gives managers reports to measure performance against targets [S0] |
| **Main users** | Doctors, nurses, health visitors, receptionists, medical records staff, admin staff [see URD §2] |
| **Main deliverables** | Working system (central database + laptop offline version), user requirements (URD), system requirements (SRS), architecture design, test reports, user training material |
| **Process model** | Mixed: plan-driven for legal/safety parts, reuse for infrastructure, incremental for user-facing features [see `software_process.md`] |

---

## 2. The Iron Triangle (Scope, Time, Cost)

Every project is limited by three things. If you change one corner, the others move too. **Quality** sits in the middle — it suffers if the triangle is squeezed too hard.

```text
                 SCOPE
          (what we build)
               /\
              /  \
             / QUALITY \
            /__________\
         TIME          COST
   (how long)     (how much money / people)
```

### 2.1 Which corner is fixed for MHC-PMS?

This is the key idea for our case study:

* **Scope is mostly fixed.** Many requirements come from the law and from safety: patient privacy (UR-NF03, UR-NF06), sectioning records for judicial review (UR-F04), warnings for dangerous patients (UR-F07). We **cannot cut these** to save time or money. Doing so would break the law or put patients at risk.
* **Time and cost must flex instead.** If the project runs late, the health authority must either give more time or more budget, or cut only the non-legal "nice to have" features.

### 2.2 Scope

**In scope** (from URD/SRS):

| Area | Requirements |
| :--- | :--- |
| Individual care management | UR-F05, SR-F05, SR-F06 |
| Appointments (search all clinics, daily lists) | UR-F02, UR-F03 |
| Patient monitoring and warnings | UR-F07, SR-F08 |
| Access control and audit log | UR-F04, SR-F04 |
| Monthly management reports | UR-F01, SR-F01 |
| Offline laptop mode and synchronization | UR-F06, SR-F07 |
| Security, availability, privacy, usability | UR-NF01 to UR-NF06 |

**Out of scope** (from Architecture §4):

* A complete medical record for other (non-mental-health) conditions
* Building new server hardware (the health authority's Linux servers are reused, UR-NF04)

**Scope that can be cut if needed** (lower priority):

* Extra report formats beyond the 4 required monthly reports
* Advanced search filters beyond "search by patient name across all clinics"
* Cosmetic user-interface improvements

### 2.3 Time

Estimated total duration: **about 12 months (assumed)**. The schedule follows our process model: plan-driven first, then reuse, then incremental releases.

| Milestone | Month (assumed) | Deliverable at this point |
| :--- | :--- | :--- |
| **M1** Project start | 0 | Project plan, team assigned |
| **M2** Requirements signed off | 2 | Approved URD and SRS |
| **M3** Architecture approved | 3 | Architecture document and diagrams |
| **M4** Infrastructure ready | 5 | Servers, smart card login, encryption working (reused components) |
| **M5** Increment 1 | 7 | Patient records, appointments, access control + audit log |
| **M6** Increment 2 | 9 | Warnings, monthly reports, offline laptop mode + sync |
| **M7** System and acceptance testing done | 11 | Test reports, sign-off from clinic staff and ethics manager |
| **M8** Go-live and training | 12 | System live in all clinics, staff trained (2-hour training, UR-NF05) |

**Gantt (bar) chart** — GitHub shows this as a chart:

```mermaid
gantt
    title MHC-PMS Project Schedule (assumed)
    dateFormat  YYYY-MM
    axisFormat  %b
    section Plan-driven
    Requirements (URD, SRS)        :a1, 2027-01, 2M
    Architecture design            :a2, after a1, 1M
    section Reuse
    Servers, smart card, encryption :a3, after a2, 2M
    section Incremental
    Increment 1 (records, appointments, audit) :a4, after a3, 2M
    Increment 2 (warnings, reports, offline)   :a5, after a4, 2M
    section Release
    System & acceptance testing    :a6, after a5, 2M
    Training & go-live             :a7, after a6, 1M
```

> Note: testing activities also happen inside each increment, not only at the end. The bar above is the final full-system and acceptance testing.

### 2.4 Cost

The book does not give a budget, so we estimate **effort** (person-months) instead of money.

**Assumed team:** 6 people for 12 months, so about **72 person-months**.

| Cost item | Why it is needed | Note |
| :--- | :--- | :--- |
| Staff salaries (biggest cost) | Developers, tester, project manager | Main cost of any software project [S7] |
| Standby / failover server | Needed for the 5-second downtime limit (SR-NF01) | Availability requirement raises cost |
| Smart card readers | Login with health authority ID card (UR-NF02) | One per clinic computer and laptop |
| Laptops for offline sites | Offline mode (UR-F06) | With full-disk encryption |
| Training | 2-hour training for all medical staff (UR-NF05) | Includes staff time away from patients |
| Maintenance after go-live | Bug fixes, law changes | Usually continues for years |

**Cost saved by reuse:** Linux servers in the data centre already exist (UR-NF04), and authentication/encryption use existing components (see `reuse-oriented.md`).

### 2.5 Trade-off examples (how the triangle moves)

| Situation | What happens to the triangle |
| :--- | :--- |
| The law on patient privacy changes during the project | Scope grows, so time **or** cost must grow |
| Health authority cuts the budget | Cut non-legal scope (extra report formats), **never** privacy or safety features |
| Deadline is moved earlier | Add people (more cost) or deliver offline mode in a later release (less scope now) |
| Team rushes to meet the deadline | Quality drops, and for a safety-critical system this is dangerous (e.g. a missed suicide-risk warning) |

---

## 3. Risk Management

### 3.1 Types of risk [S7]

* **Project risks** affect the schedule or resources (example: a key developer leaves).
* **Product risks** affect the quality or performance of the system (example: sync loses data).
* **Business risks** affect the organization buying the system (example: the law changes).

### 3.2 Risk management process [S7]

1. **Risk identification** — find the possible risks.
2. **Risk analysis** — judge the probability (low / moderate / high) and the effect (insignificant / tolerable / serious / catastrophic).
3. **Risk planning** — choose a strategy for each risk:
   * **Avoidance** — reduce the chance the risk happens.
   * **Minimization** — reduce the damage if it happens.
   * **Contingency** — have a backup plan ready if it happens.
4. **Risk monitoring** — check the risks regularly (for example, at every weekly meeting) and update the list.

### 3.3 Risk register for MHC-PMS

| ID | Risk | Type | Probability | Effect | Strategy | Related requirement |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R01** | A laptop with offline patient records is lost or stolen, so private data leaks | Product | Moderate | Catastrophic | **Minimization:** encrypt all local data (AES-256), download only the records needed for that day's clinic, require smart card to open | UR-F06, UR-NF06, SR-NF03 |
| **R02** | Two staff edit the same patient record offline, and sync creates a conflict or loses data | Product | High | Serious | **Avoidance:** design clear sync rules early and test them in Increment 2; **Contingency:** keep both versions and ask a clinician to choose | UR-F06, SR-F07 |
| **R03** | The system cannot meet the "max 5 seconds downtime per day" target | Product | Moderate | Serious | **Minimization:** standby server with automatic failover; offline laptop mode as backup | UR-NF01, SR-NF01 |
| **R04** | A warning about a suicidal or dangerous patient is not shown to staff | Product | Low | Catastrophic | **Avoidance:** test warning display on every screen that opens a patient record; clinical staff check it in acceptance testing | UR-F07, SR-F08 |
| **R05** | Mental health law or privacy standard (HStan-03-2006-priv) changes during the project | Business | Moderate | Serious | **Minimization:** keep legal rules in separate modules so they are easy to change; ethics manager reviews requirements | UR-NF03, UR-F04 |
| **R06** | Requirements are misunderstood (for example, the "search" ambiguity) | Project | High | Serious | **Avoidance:** incremental releases shown to real users; requirement IDs traced from URD to SRS | UR-F02, SR-F02 |
| **R07** | Doctors and nurses resist the new system or find it hard to use | Business | Moderate | Serious | **Avoidance:** involve clinic staff in testing; **Minimization:** 2-hour training, simple interface | UR-NF05 |
| **R08** | A key team member (e.g. the only security expert) leaves | Project | Moderate | Serious | **Minimization:** pair work, documentation in this repo, no single person owns a whole module | — |
| **R09** | Smart card readers or reused components arrive late or do not integrate | Project | Moderate | Tolerable | **Contingency:** temporary password login only in the test environment until cards are ready | UR-NF02, SR-NF02 |
| **R10** | Data exchange with other clinical systems does not work as expected | Product | Moderate | Tolerable | **Avoidance:** test the interface with the other system's team early | UR-F06 |
| **R11** | The size of the system is underestimated, so the project runs late | Project | High | Serious | **Minimization:** re-estimate after each increment; cut only non-legal scope (see §2.2) | — |
| **R12** | Health authority reduces funding | Business | Low | Serious | **Contingency:** deliver Increment 1 (core records + privacy) first so the most important part is already working | — |

### 3.4 Top risks to watch

The most important risks are the ones with **high probability** or **catastrophic effect**:

1. **R01** Laptop data leak (catastrophic) — this is the privacy vs availability conflict from the URD: more copies of data = better availability but worse privacy.
2. **R04** Missed safety warning (catastrophic) — the system is safety-critical.
3. **R02** Sync conflicts (high probability).
4. **R06** Misunderstood requirements (high probability).
5. **R11** Underestimated size (high probability).

---

## 4. People and Team Management

### 4.1 Team roles (assumed team of 6)

| Role | Main job in MHC-PMS |
| :--- | :--- |
| Project manager | Plan, schedule, risk monitoring, talk to the health authority |
| Developer (back end / database) | Central database, sync, audit log |
| Developer (front end) | Screens for clinicians and receptionists, warnings display |
| Developer (security) | Smart card login, encryption, access control |
| Tester | Test plans, test each increment, acceptance testing |
| Clinical advisor (part-time, from the clinic) | Checks the system matches real clinic work; with the medical ethics manager, checks privacy and legal rules |

### 4.2 Managing people [S7]

The book gives four factors for managing a team well:

* **Consistency** — treat all team members the same way.
* **Respect** — accept that people have different skills.
* **Inclusion** — listen to everyone's ideas, including junior members.
* **Honesty** — tell the team the truth about what is going well and what is not.

For MHC-PMS, **honesty** is extra important: if a developer finds a privacy or safety problem, they must feel safe to report it immediately, even if it delays the project.

### 4.3 Communication

* Weekly team meeting: progress against milestones and risk review (§3.2 step 4).
* Demo to clinic staff at the end of each increment (M5, M6).
* Monthly report to the health authority on time and cost.
* All documents kept in this GitHub repository with version control.

---

## 5. Quality and Acceptance

The project is "done" only when:

* Every SRS requirement (SR-F01 to SR-F08, SR-NF01 to SR-NF08) has passed a test.
* Clinic staff and the medical ethics manager sign off in acceptance testing (M7).
* The privacy rules are checked against HStan-03-2006-priv (UR-NF03).

---

## 6. Quick Study Summary (Q&A)

**Q: Does the book explain project management for MHC-PMS?**
A: No. We apply the general theory (Ch. 22, 23) to MHC-PMS by reasoning.

**Q: What is the iron triangle?**
A: Scope, time and cost. Changing one affects the others, and quality is in the middle.

**Q: Which corner is fixed in MHC-PMS, and why?**
A: Scope, because privacy, sectioning records and safety warnings are required by law and safety. So time and cost must flex.

**Q: What are the three types of risk?**
A: Project (schedule/resources), product (system quality), business (the organization).

**Q: What are the four steps of risk management?**
A: Identification, analysis, planning, monitoring.

**Q: What are the three risk strategies?**
A: Avoidance, minimization, contingency.

**Q: What is the biggest risk in MHC-PMS?**
A: Private patient data leaking from offline laptops (R01). It comes from the conflict between privacy (one copy of data) and availability (many copies).

**Q: Example of a product risk with a catastrophic effect?**
A: A warning about a suicidal patient is not shown to staff (R04).

**Q: What are the four factors for managing people?**
A: Consistency, respect, inclusion, honesty.

---

## References

* **[S0]** Sommerville, I. (2016) *Software Engineering*, 10th Edition, Pearson Education Limited, Boston — Mental health care case study
* **[S7]** Sommerville, I. (2016) *Software Engineering*, 10th Edition — Chapter 22 "Project Management" (risk management, managing people, teamwork) and Chapter 23 "Project Planning" (scheduling, milestones, estimation)
* **[S8]** Project Management Institute — *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* — triple constraint (scope, time, cost)
* Team documents in this repository: `URD/urd.md`, `SRS/srs.md`, `Architecture/architecture.md`, `software_process/software_process.md`
