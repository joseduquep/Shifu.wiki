# Sprint 0 — Master Product Definition

<details>
<summary><strong>Table of Contents</strong> (click to expand)</summary>

1. <a href="#deliverable-0">Context</a>  
   1.1 <a href="#repositories-and-wiki">Repositories and Wiki</a>  
   1.2 <a href="#client-agreements-summary">Client Agreements (summary)</a>  
   1.3 <a href="#ceremony-evidence">Ceremony Evidence</a>

2. <a href="#product-definition-rubric">Product Definition (Rubric)</a>  
   2.1 <a href="#1-project-overview">Project Overview</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.1.1 <a href="#11-problem-and-software-solution">Problem and software solution</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.1.2 <a href="#12-people-and-project-roles">People and project roles</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.1.3 <a href="#13-target-audience-and-context">Target audience and context</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.1.4 <a href="#14-description-of-the-interaction-process">Description of the interaction process</a>  
   2.2 <a href="#2-determining-needs">Determining Needs</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.2.1 <a href="#21-functional-requirements-from-backlog">Functional Requirements (from backlog)</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;2.2.2 <a href="#22-background-exploration">Background exploration</a>

3. <a href="#3-user-story-mapping-and-product-backlog">User Story Mapping and Product Backlog</a>  
   3.1 <a href="#31-story-mapping">Story Mapping</a>  
   3.2 <a href="#32-product-backlog">Product Backlog</a>  
   3.3 <a href="#33-sprint-1-planning">Sprint 1 Planning</a>

4. <a href="#architecture-design">Architecture Design</a>  
   4.1 <a href="#1-scope">Scope</a>  
   4.2 <a href="#2-system-dimensions-and-non-functional-requirements">System Dimensions and Non-Functional Requirements</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.1 <a href="#21-expected-usage">Expected Usage</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.2 <a href="#22-performance--availability">Performance &amp; Availability</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.3 <a href="#23-security-requirements">Security Requirements</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.4 <a href="#24-usability--accessibility">Usability &amp; Accessibility</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.5 <a href="#25-maintainability--scalability">Maintainability &amp; Scalability</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;4.2.6 <a href="#26-other-requirements">Other Requirements</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.6.1 <a href="#logical-database-requirements-ldr">Logical Database Requirements (LDR)</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.6.2 <a href="#usability-requirements">Usability Requirements</a>  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.6.3 <a href="#design-constraints-dc">Design Constraints (DC)</a>  
   4.3 <a href="#3-domain-modeling">Domain Modeling</a>  
   4.4 <a href="#4-component-description">Component Description</a>  
   4.5 <a href="#5-system-architecture-diagram-and-justification">System Architecture Diagram and Justification</a>

5. <a href="#interface-design">Interface Design</a>  
   5.1 <a href="#prototype-interactive">Prototype (interactive)</a>  
   5.2 <a href="#prototype-test-initial">Prototype test (initial)</a>

6. <a href="#presentation-sprint-0-pitch">Presentation (Sprint 0 pitch)</a>

7. <a href="#appendix--quick-links">Appendix — Quick Links</a>

</details>

---

<a id="deliverable-0"></a>
## **Context** 🧭

### **Repositories and Wiki** 📚
- **Repo:** https://github.com/joseduquep/Shifu  
- **Wiki:** https://github.com/joseduquep/Shifu/wiki

### **Client Agreements (summary)** 🤝
- **Scope & boundaries.** MVP includes **authentication** (students/professors/admin), **professor profiles**, **filters/semantic search**, **AI summaries**, and **admin metrics**. Social features, comments, and real-time chat are **out of scope** for MVP.  
- **Communication.** **Weekly** stakeholder checkpoints; ad-hoc syncs via **Teams/Meet**. Source of truth: **GitHub Projects + Wiki**.  
- **Cadence.** **Two-week sprints**; **Sprint Reviews** with stakeholders; **internal Retrospectives**.  
- **Acceptance.** Stories accepted against written **AC (Given/When/Then)** and **DoD** (code reviewed, tests pass, CI green, demoable).  
- **SLAs.** Stakeholder feedback **within 48h** after reviews; team responses **within 24h** on business days.

### **Ceremony Evidence** 📸
- **Project kickoff / client discovery**

  <img width="1600" height="817" alt="Kickoff" src="https://github.com/user-attachments/assets/a7c5fdcd-b5ed-4a44-ad37-0e6f43dd365d" />

- **Story-mapping session**  
  <img width="1448" height="735" alt="User Story Map" src="https://github.com/user-attachments/assets/199eef52-425b-4100-a1cc-250f006052d8" />

- **Architecture workshop**  
  ![Architecture (Layered)](https://github.com/user-attachments/assets/ef11886d-3bde-4d0f-ae90-1c1fd6abca29)  
  ![Component Diagram](https://github.com/user-attachments/assets/b229194c-35a4-4bef-bc61-848bbc24addc)

- **Prototype review/test with users**  
  ![Landing page](https://github.com/user-attachments/assets/56b12bfa-79bc-411b-be72-39d1242f6beb)  
  ![Login](https://github.com/user-attachments/assets/b92890bc-e8c1-4c0a-abdc-847dcc7be2a9)  
  ![Sign up](https://github.com/user-attachments/assets/66ab21f5-0a36-4d71-9961-2f878de8835b)

---

## **Product Definition (Rubric)** 📘

### **1 Project Overview**

#### **1.1 Problem and software solution** 🎯
**Problem.** EAFIT lacks a centralized, up-to-date platform with comprehensive academic/professional information about all professors. Students struggle to choose courses/instructors, discover mentors, and build early professional connections.

**Solution.** **Shifu EAFIT – Academic Faculty Platform** consolidates verified professor profiles (**background**, **degrees**, **research interests**, **courses taught**, **schedules**, **links**), supports **filters** and **semantic search**, and offers **AI-generated summaries**. Students make informed choices and connect with professors; admins analyze usage to identify gaps.

#### **1.2 People and project roles** 👥
| GitHub user | Role |
|---|---|
| **@joseduquep** | Scrum Master / Architect |
| **@Arestrep12** | Programmer / UX |
| **@IsaM016** | Frontend Developer |
| **@CesarMontoyag1** | Backend Developer |
| **@NicoHurtado** | Tester / Product Designer |

#### **1.3 Target audience and context** 🧑‍🎓🧑‍🏫🛠️
- **Student:** browses, filters, and searches professor profiles using natural language; consumes AI summaries.  
- **Professor:** creates/edits profile (subjects, type, experience, links).  
- **Administrator:** reviews usage analytics (top viewed profiles, frequent searches, information gaps).

_Context diagram_  
![Context](https://github.com/user-attachments/assets/12fc29ae-26ad-4566-b6ae-da9bbff883ba)

#### **1.4 Description of the interaction process** 🔄
**Students**
1) Sign in with institutional credentials.  
2) Search/filter by name, area, program, keywords.  
3) View profile details (bio, subjects, contact, AI summary).  
4) Save favorites and provide moderated feedback.

**Professors**
1) Sign in with institutional credentials.  
2) Maintain profile (education, experience, research, subjects).  
3) Publish course information and availability.  
4) Receive mentoring/collaboration requests.

**Administrative staff**
1) Sign in with privileged access.  
2) Validate and moderate information.  
3) Manage professor database and changes.  
4) Generate usage reports and ensure policy compliance.

---

### **2 Determining Needs**

#### **2.1 Functional Requirements (from backlog)** ✅
| ID | Title | MoSCoW |
|---|---|---|
| FR01 | Register as professor | Must Have |
| FR02 | View all teacher profiles | Must Have |
| FR03 | Filters by degree program, course and semester | Must Have |
| FR04 | Verify teacher identity | Must Have |
| FR05 | Modern and accessible UI | Must Have |
| FR06 | Register as student | Should Have |
| FR07 | Manage profile changes | Should Have |
| FR08 | Add favourite teachers | Should Have |
| FR09 | Automatic profile summary | Could Have |
| FR10 | Semantic match between search and profiles | Could Have |
| FR11 | Advanced analytics dashboard | Won’t Have (this time) |
| FR12 | Detect information gaps | Won’t Have (this time) |
| FR13 | Authentication & Role-Based Access | Must Have |
| FR14 | External links in teacher profile | Should Have |
| FR15 | Web notifications for favourites | Should Have |
| FR16 | Share professor profile | Should Have |
| FR17 | Search by research area/keywords | Must Have |
| FR18 | Multi-language support (EN/ES) | Could Have |
| FR19 | Admin bulk import/update of professor data | Should Have |
| FR20 | Track and display profile view counts | Could Have |

#### **2.2 Background exploration** 🔍
- **RateMyProfessors** — global professor ratings; our advantage is single-institution focus, moderation, and dual academic/professional purpose.  
  Link: https://www.ratemyprofessors.com/  
  ![RMP](https://github.com/user-attachments/assets/b24e6362-a826-4bd8-9ea0-cde98d08de62)

- **RegCourse** — student community (courses, marketplace, groups); we focus on verified professor profiles, moderation, analytics.  
  Link: https://regcourse.com/  
  ![RegCourse](https://github.com/user-attachments/assets/30d080af-4c8f-4a21-b8c8-c92ab3538b04)

- **Uniandes Law Faculty** — public faculty listing; our scope includes all professors and richer profile data.  
  Link: https://derecho.uniandes.edu.co/profesores/?_sft_tipo_de_profesor=profesores-de-planta  
  ![Andes 1](https://github.com/user-attachments/assets/ccf0d747-4d00-445f-b9b0-af005e7e7de5)  
  ![Andes 2](https://github.com/user-attachments/assets/021f5170-f710-4cad-949b-5fd28d9b2675)

---

## **3 User Story Mapping and Product Backlog** 🗂️

### **3.1 Story Mapping**
- **Miro board:** [Open board](https://miro.com/welcomeonboard/U3JSbkxCQXZYY1o1SDRYWnpFbU1keFltMXAvOUR2TjRBNFFVbEpHRlFPK3lvTmYxUlNWaVpMdDhqQzhBajJ0MWJiOFJzeXpUTm9sSnQ4RzNXaWFCbzVWMGk4eGZIeGsxY05Wc0F2TjdCVEdpZkcvR2lIb2tmQ0doWDdHSEM5ZlZBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=512668005349)  
  ![User Story Map](https://github.com/user-attachments/assets/005f9e02-c886-4838-a8c5-fb6167809f7c)

### **3.2 Product Backlog**
- Available in **GitHub → Projects** for this repo.  
  _Screenshot (for traceability):_  
  ![Backlog](https://github.com/user-attachments/assets/0b0c7eb3-4c4b-436e-a3ac-3fd0cbe8a89b)

### **3.3 Sprint 1 Planning** 🏁  
**Story point scale:** **Fibonacci** (1, 2, 3, 5, 8).

| Story | Why in Sprint 1 | Owner | Est. |
|---|---|---|---|
| **FR13 Authentication & RBAC** | Foundation for protected routes and roles | @joseduquep, @CesarMontoyag1 | 8 |
| **FR01 Register as professor** | Enables core data entry | @Arestrep12, @IsaM016 | 5 |
| **FR02 View all teacher profiles** | First value for students | @IsaM016 | 5 |
| **FR03 Filters by program/course/semester** | Essential discovery UX | @Arestrep12, @CesarMontoyag1 | 5 |
| **FR05 Modern & accessible UI** | UX baseline + accessibility | @NicoHurtado, @Arestrep12 | 3 |

**Tasks & Acceptance Criteria (summary)**

- **FR13 Authentication & RBAC (8)**  
  **Tasks:** Configure JWT auth; role model (Student/Professor/Admin); protected endpoints; session checks on frontend; basic login wiring; CI secrets handling.  
  **AC:** valid login issues a secure JWT; forbidden endpoints return 403; admin token grants `/admin/*`.

- **FR01 Register as professor (5)**  
  **Tasks:** Form with CC + EAFIT ID; validation (basic); profile baseline (name, subjects, bio, links); success page.  
  **AC:** valid CC/EAFIT ID creates profile; missing required fields show inline errors.

- **FR02 View all teacher profiles (5)**  
  **Tasks:** List endpoint; card grid; pagination; profile detail shell.  
  **AC:** list shows name/subjects/link to detail; large sets paginate correctly.

- **FR03 Filters (5)**  
  **Tasks:** Backend query params; UI filters; combined filters; empty state.  
  **AC:** results reflect filters; empty state rendered when no matches.

- **FR05 Modern & accessible UI (3)**  
  **Tasks:** Bootstrap baseline; responsive grid; contrast & keyboard navigation checks; reusable layout.  
  **AC:** responsive across devices; logical/visible focus order.

---

## **Architecture Design** 🏗️

### **1) Scope**
**MVP features:** authentication (students/professors/admin), professor profiles CRUD (professors), profile browsing/search (students), AI summary generation, admin metrics (basic).  
**Out of scope:** social features, comments, real-time chat (deferred).

### **2) System Dimensions and Non-Functional Requirements**

#### **2.1 Expected Usage**
- ~**900** professors; ~**8,000–10,000** students.  
- Peak usage at semester start; **50–100 requests/min** during peaks.

#### **2.2 Performance & Availability**
- **REST API p95 < 300 ms**; availability target **≥ 99.5%** during academic periods.

#### **2.3 Security Requirements**
- Institutional use; **JWT-based authentication**; **RBAC** (Student/Professor/Admin).

#### **2.4 Usability & Accessibility**
- **Responsive design**; clean UI; desktop & mobile web.

#### **2.5 Maintainability & Scalability**
- **Modular layering**; **PostgreSQL** (prod); **SQLite** (dev); cloud-ready scaling.

#### **2.6 Other Requirements**

##### **Logical Database Requirements (LDR)**
| Topic | Requirement |
|---|---|
| Normalization | 3NF for core entities (Student, Professor, Subject, ProfessorSubject, SearchLog). |
| Keys | Surrogate PKs (UUID/int), FKs with cascade on delete where appropriate. |
| Auditing | Timestamps (`created_at`, `updated_at`) on all main tables. |
| Retention | Logs kept 90 days; PII retained per institutional policy. |
| Backups | Daily snapshot; point-in-time recovery where supported. |

##### **Usability Requirements**
| Topic | Requirement |
|---|---|
| Responsiveness | Pages usable on ≥320px width without horizontal scroll. |
| Accessibility | Contrast ratio ≥ 4.5:1; keyboard-navigable primary flows. |
| Feedback | Inline validation and success toasts for CRUD actions. |
| Performance | First meaningful paint < 2.5s on stable connections. |

##### **Design Constraints (DC)**
| Topic | Constraint |
|---|---|
| Tech stack | Frontend: HTML/CSS/JS + Bootstrap 5. Backend: Node.js + Express. |
| DBMS | PostgreSQL (prod), SQLite (dev/testing). |
| API style | REST with JSON; versioned under `/api/v1`. |
| Hosting | Repo-driven deployment; CI/CD pipeline (GitHub Actions) recommended. |
| Compliance | Institutional privacy (Habeas Data) for PII; no production secrets in repo. |

### **3) Domain Modeling**
**Main entities:** **Student**, **Professor**, **Subject**, **SearchLog**, **ProfessorSubject**, **Admin**.

**Relationships**
- Student —(views via SearchLog)→ Professor (**1-to-many via SearchLog**).  
- Professor —(teaches)↔ Subject (**many-to-many via ProfessorSubject**).  
- Admin reads analytics from **SearchLog/aggregations**.

**Class Diagram**  
![Class Diagram](https://github.com/user-attachments/assets/0a309ff6-6a5c-41ac-869d-af20d4110b7b)

**Entity-Relationship Diagram**  
![ER Diagram](https://github.com/user-attachments/assets/30b0573d-dd50-48b1-81e4-c107def457da)

### **4) Component Description**
**Stack (visual)**  
![Stack](https://github.com/user-attachments/assets/0b0c7eb3-4c4b-436e-a3ac-3fd0cbe8a89b)

**Frontend (Client Web)**  
- HTML/CSS/JS + **Bootstrap 5**; **registration/login**; **profile browsing & search**; **admin dashboard access**.  
- Communicates with backend via **REST**.

**Backend (API Server)**  
- **Node.js + Express**; auth, profile CRUD, search, analytics endpoints; integrates external **AI services (GPT-4o & Embeddings)**.

**Database**  
- **PostgreSQL** (prod), **SQLite** (dev/testing); stores **Students, Professors, Subjects, SearchLogs, Admins**.

**External Services**  
- **OpenAI GPT-4o** for summaries; **OpenAI Embeddings** for semantic search.

### **5) System Architecture Diagram and Justification**
**Component Diagram**  
![Component Diagram](https://github.com/user-attachments/assets/b229194c-35a4-4bef-bc61-848bbc24addc)

**Architecture Overview & Justification**  
Layered **MVC**: presentation (web client), business logic (Express API), data (PostgreSQL), external AI services. Separation of concerns enables **maintainability**; API-first enables **future mobile apps**; analytics via **SearchLog** satisfies **observability**. PostgreSQL provides **ACID** guarantees and scalable queries; REST keeps integration **simple**.

---

## **Interface Design** 🎨

### **Prototype (interactive)**
**Live demo:** https://clever-conkies-2df221.netlify.app

_Screens (samples)_  
![Landing page](https://github.com/user-attachments/assets/56b12bfa-79bc-411b-be72-39d1242f6beb)  
![Login](https://github.com/user-attachments/assets/b92890bc-e8c1-4c0a-abdc-847dcc7be2a9)  
![Sign up](https://github.com/user-attachments/assets/66ab21f5-0a36-4d71-9961-2f878de8835b)  
![As a student](https://github.com/user-attachments/assets/ae45ec66-2025-4d40-b9b8-95505f58b248)  
![Professor Detail](https://github.com/user-attachments/assets/bc427c08-fae4-4c90-a8bf-29521a10e131)  
![As a Professor](https://github.com/user-attachments/assets/e48c868a-00d1-4d89-b858-66498c6095a5)  
![As an admin user](https://github.com/user-attachments/assets/2d35e148-b2b5-47d0-a021-74b23c3fb605)

### **Prototype test (initial)**
- **Participants:** 3 students, 2 professors (TBD).  
- **Method:** task-based walkthrough on the prototype; think-aloud; 15-min per participant.  
- **Key tasks:** register as professor; browse profiles; filter by program/semester; open profile detail; understand AI summary.  
- **Metrics:** task completion, errors, satisfaction (1–5).  
- **Decision:** iterate on filters clarity; ensure contrast and keyboard navigation.

---

## **Presentation (Sprint 0 pitch)** 🎤
In the live pitch, cover:
- The **problem** and supporting **figures/statistics**.  
- The proposed **solution** and how it resolves the problem.  
  - **Architecture overview**.  
  - **Technologies** (languages, frameworks, DBs, libraries).  
  - **Main functionalities** connected to the solution.  
  - **Interactive prototypes**.  
- **Similar applications** and our **competitive advantage**.  
- **Backlog** overview and **Sprint-1 plan**.
## **Team** 👥

| GitHub | Name | Role |
|---|---|---|
| **@joseduquep** | José Duque | Scrum Master / Architect |
| **@Arestrep12** | Alejandro Restrepo | Programmer / UX |
| **@IsaM016** | Isa Mendoza | Frontend Developer |
| **@CesarMontoyag1** | César Montoya | Backend Developer |
| **@NicoHurtado** | Nicolás Hurtado | Tester / Product Designer |


---

## **Appendix — Quick Links** 🔗
- **Repo:** https://github.com/joseduquep/Shifu  
- **Wiki:** https://github.com/joseduquep/Shifu/wiki  
- **Story map (Miro):** https://miro.com/app/board/uXjVJVEerQU=/?share_link_id=941811736096  
- **Live prototype:** https://clever-conkies-2df221.netlify.app
