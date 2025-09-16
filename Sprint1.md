
# Sprint 1 - Business Plan, Implementation, Test Cases, Software Quality and MVP Development

This document corresponds to **Sprint 1** Business Plan, Implementation, Test Cases, Software Quality, and MVP Development.

---

## Index

1. [Executive Summary](#section-1-executive-summary)
2. [Business Description](#section-2-business-description)
3. [Market Analysis](#section-3-market-analysis)
4. [Product or Service](#section-4-product-or-service)
5. [Implementation](#section-5-implementation)
6. [Test Cases](#section-6-test-cases)
7. [Software Quality](#section-7-software-quality)
8. [MVP V1 Development](#section-8-mvp-v1-development)
9. [Meetings](#section-9-meetings)
10. [Retrospective](#section-10-retrospective)

---

## Section 1. Executive Summary

### Business Description

Shifu is a web platform designed as an “internal LinkedIn” for the EAFIT community that centralizes and displays verified academic profiles of all professors (full-time and adjunct). Its purpose is for students to explore, compare, and select professors and courses with complete information (courses taught, historical schedules, education, experience, and professional links). The platform incorporates natural language search powered by Artificial Intelligence and student-oriented features, such as marking professors as favorites to receive notifications about their classes and professional updates, while the university maintains governance and control over data quality.

### Founders / Management Team

Team formed by EAFIT Systems Engineering students with distributed roles: Product Owner (coordination with the university), frontend and backend developers, data/AI engineer (summaries and embeddings), DevOps responsible (deployment and CI/CD), and institutional administrative liaison (professor verification). The team combines practical experience in web development, API integration, and agile methodologies (sprints), with direct access to real users for continuous validation.

### Products / Services

* Verified teacher profiles: photo, positions, education, experience, courses taught (with semesters), course type (NFI/elective/mandatory), time at EAFIT, and professional links.
* Student profiles: registration with name, EPIK ID, major, and semester.
* Advanced exploration and filters: search by name, course/code, major, course type, semester, and time at EAFIT.
* Semantic search with AI: natural language queries and results ordered by similarity.
* Automatic profile summary: AI-synthesized texts for quick reading.
* Favorites notifications: automatic notifications about the classes and achievements of your favorite professors.
* Administrative dashboard: usage metrics (most searched professors, unassigned courses, frequent search terms).
* Privacy policy: the university may have full access to user accounts, both students and professors, to ensure control and accuracy of information.

### Target Market

* Undergraduate and graduate students at EAFIT who need reliable information to choose courses and find mentors.
* Full-time and adjunct professors (visibility and management of their profile).
* Administrative staff (curriculum planning, gap detection).

### Competition

* **Official EAFIT Directory**: reliable institutional source but limited; shows static profiles of full-time professors with basic data and does not include adjunct professors or practical details (historical courses, schedules), nor special functions for students.

* **Universidad de los Andes / Harvard / MIT**: comprehensive academic directories highlighting publications and research trajectory. Very rigorous but focused on academic profiles; they do not meet students’ need for practical and contextual teaching information.

* **RateMyProfessor (and similar platforms)**: high volume of useful student opinions for perception but no institutional accuracy and reputational risk due to subjective content; such content is controversial and not aligned with protecting the professor’s reputation.

**Shifu’s differentiator:** combines institutional accuracy (verification) + complete coverage (full-time + adjunct) + practical student focus (courses, schedules, personalized notifications per student, natural language search, and AI summaries).

**Clarity and realism of objectives:** the MVP goals (registration and verification, profiles with minimum fields, basic filters, and privacy policies) are realistic with the current team; long-term goals (semantic search, dashboard, institutional integrations) are coherent and depend on data and pilot validation.

### Short- and Long-Term Objectives:

**Short term: fulfilling (MVP / Sprint 1):**

* FR01 Register as professor.
* FR02 View all teacher profiles.
* FR06 Register as student.
* FR07 Manage profile changes.

**Long term: fulfilling all MVP goals, including:**

* FR04 Verify teacher identity.
* FR05 Modern and accessible UI.
* FR12 Detect information gaps.
* FR15 Web notifications for favorites.

---

## Section 2. Business Description

### History and Background:

Shifu arises as a response to a recurring need among EAFIT students: the lack of centralized, complete, and accessible information about professors, both full-time and adjunct.
Currently, the institutional directory only includes full-time professors and presents limited information, which makes it difficult for students to make informed decisions about which courses and professors to choose.
The project was born in the context of a university course, with the goal of developing a functional MVP that serves as a starting point for a scalable institutional solution.

### Mission and Vision:

**Mission:** Deliver to Universidad EAFIT, in November, a reliable and accessible digital platform that centralizes information about professors. Our purpose is to provide students, professors, and administrators with a tool that improves transparency, strengthens academic decision-making, and lays the foundation for innovation in university management.

**Vision:** Consolidate the platform, in the medium term, as the official and main tool for professor consultation at Universidad EAFIT. After its initial launch in November, a process of testing, feedback, and continuous improvement is projected, allowing it to become an innovative, adaptable, and sustainable institutional reference over time.

### Values:

* Transparency: Information comes from verified institutional sources.
* Respect: Protects and enhances the professors’ reputation through the platform.
* Innovation: Use of AI tools to facilitate search and discovery of new professors.
* Accessibility: Clear, simple, and useful interface for the entire student community.
* Collaboration: Joint work with professors, administrators, and students to ensure quality and updated information.

---

## Section 3. Market Analysis

**Market Research**

Currently, Universidad EAFIT has a professors section on its website. However, this section only includes full-time professors, excluding adjunct professors, who represent a significant part of the academic staff. In addition, the information shown is limited to academic education (undergraduate, master’s, doctorate) and the institution where they studied, without offering additional details such as teaching experience, areas of interest, research projects, or schedule availability.

When analyzing external references, it is observed that prestigious universities such as Los Andes, Harvard, and MIT have more complete directories, including academic publications, research lines, and even some personal interests of professors. However, this information remains mainly institutional and academic.

Internationally, platforms like RateMyProfessor have been well received in countries like the United States, allowing students to share experiences about professors. However, these types of applications have important limitations: they lack official academic information and, in many cases, depend on subjective opinions.

In this context, a clear opportunity is identified: there is no centralized platform at EAFIT that provides reliable and complete information about all professors (full-time and adjunct), with an academic and institutional focus, but without opening space for comments or ratings that could affect professors’ perception. In this way, the project seeks to fill that gap, offering a closer and more comprehensive profile of professors so that students have clear information when choosing their classes.

**Market Segmentation**

The market is segmented mainly into:

*Current undergraduate and graduate students*

* Need clear and organized information about professors to make informed decisions when registering for courses and choosing schedules.
* Interested in knowing academic background, schedule availability, areas of interest, and teaching style.

*New students*

* Are entering the university and seek initial guidance about the professors who will teach the courses.
* This information allows them to become familiar with the academic environment more quickly and better plan their trajectory.

*Professors (full-time and adjunct)*

* Gain a digital space to project their academic profile and interests more broadly and accessibly.
* Especially valuable for adjunct professors, who currently do not appear on EAFIT’s official page.

*University administrative areas*

* The platform represents the collection and consolidation of the work carried out by administrative areas over the years, which have sought to execute a similar system but, due to time limitations and the need to attend to other higher-priority processes, this work has not been implemented completely or optimally.
* The platform can serve as a complementary resource to showcase the quality of the teaching staff, strengthening transparency and attracting new students.

**Target Clients**

The main target client is Universidad EAFIT, and within this context, various actors intervene, among them: the administrative area, which is responsible for contracting and supporting the project’s development. For this department, the platform represents an institutional tool that improves the organization and visibility of information about professors, strengthening academic transparency and optimizing communication processes with the university community.

Within this framework, undergraduate and graduate students are also recognized as key users, as they require more complete and accessible information about professors to make better-informed academic decisions. Currently, many of them depend on informal channels such as WhatsApp groups or peer recommendations, which shows the need for an official and reliable source.

In addition, new students constitute a particularly benefited group, as having clear profiles of professors facilitates their adaptation to the academic environment and helps them select courses more securely.

Finally, full-time and adjunct professors are also included as part of the platform’s audience, since they find in it a space to showcase their academic and professional career. This is particularly valuable for adjunct professors, who currently do not have an institutional channel to disseminate their profile.

**Competition Analysis**

The main institutional reference at EAFIT is the full-time professors directory available on the official website. Its strength lies in the reliability of information, as it comes directly from the university; however, its scope is limited, since it excludes adjunct professors and only offers basic academic background data without showing experience, interests, or practical details that facilitate course selection.

In contrast, universities such as Los Andes, Harvard, and MIT have more complete directories, including publications and research projects. These profiles reinforce the institutions’ academic rigor and are one of their greatest strengths, although they maintain a strictly formal and academic approach, which does not meet students’ need for practical and close information about their professors.

Finally, external applications such as RateMyProfessor represent another form of competition. Their appeal lies in student participation and the ability to learn about other students’ experiences, but they present major weaknesses: they lack official information, depend on subjective opinions, and can sometimes unfairly affect professors’ reputation.

In this scenario, the proposal differentiates itself by combining the best of each alternative: it maintains the reliability of institutional information, broadens the scope by including both full-time and adjunct professors, and avoids subjectivity by not allowing ratings or comments. In this way, the platform positions itself as a respectful, complete, and accessible solution that responds to an unmet need in the local context.

---

## Section 4. Product or Service

**Product / Service Description**
The platform is a digital system that centralizes information about EAFIT professors, including verified profiles with academic data, experience, courses taught, and time at the institution. It incorporates advanced and semantic search functions with AI, automatic profile summaries, and an administrative dashboard with usage metrics. Students have basic registrations that allow them to personalize their experience, and the university maintains control of the information through privacy policies.

**Value Proposition**
The solution offers the university a reliable and transparent institutional tool that integrates both full-time and adjunct professors. For students, it represents quick and organized access to key information that strengthens their academic decision-making. For professors, it is a space for professional visibility, and for the administration, an innovative management and projection platform.

**Product Lifecycle**
At launch, the strategy will focus on adoption and training. During growth, it will consolidate as the main source of academic consultation. In maturity, it will be fully integrated into university life, and in its renewal, it will be updated with technological improvements and new functionalities to maintain its long-term relevance.

---

## Section 5. Implementation

### Timeline

The project is organized under the agile methodology with iterative deliveries in two-week sprints.
For **Sprint 1**, critical functionalities were prioritized to enable the system’s core: professor and student registration, profile visualization, and initial information management.

* **Week 1,2:** Environment configuration, technical architecture definition, and progress on FR01 (Professor Registration) and FR02 (Profile Visualization).
* **Week 3,4:** Development of FR06 (Student Registration) and FR07 (Profile Change Management), unit and integration tests, and demo preparation for review.

This timeline ensures that by the end of the sprint, there will be a functional MVP that supports basic interaction between professors and students within the platform.

### Key Milestones

The milestones defined for Release 1 are:

1. **FR01 – Register as professor:** enabling verified accounts for professors.
2. **FR02 – View professor profiles:** initial interface for information consultation.
3. **FR06 – Register as student:** learner user access with basic profiles.
4. **FR07 – Manage profile changes:** ability to modify and maintain updated information.

These milestones are **measurable, achievable, and consistent** with the project’s vision, ensuring the product evolves iteratively and in a controlled manner.

### Required Resources

* **Technical:**

  * GitHub repository for version control and issues.
  * Management tool for backlog and sprint tracking.
  * Local environments and initial deployment on a test server.

* **Management:**

  * Meetings
  * Centralized documentation in Wiki

---

## Section 6. Test Cases

### Functional Test Cases

**TC-ENV-001: Environment variables**
- **Design:** Verify required envs load in correct contexts.  
- **Acceptance:**  
  - `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` → available client/server.  
  - `SUPABASE_SERVICE_ROLE` → server-only.  
- **Execution:** Start app, check logs, rename var to confirm fail-fast error.

**TC-ENV-002: Node runtime**
- **Design:** Ensure baseline runtime.  
- **Acceptance:** App runs without warnings on Node 20+.  
- **Execution:** `node -v`, start app, confirm no deprecation logs.

**TC-MW-001: Session middleware (authenticated path)**
- **Design:** `updateSession` returns user, sets cookies.  
- **Acceptance:** Authenticated users reach `/dashboard` without loop. Cookies refresh.  
- **Execution:** Log in, visit `/dashboard`, confirm 200 + updated cookies.

**TC-MW-002: Redirect unauthenticated**
- **Design:** Protect student routes.  
- **Acceptance:** `/dashboard` redirects to `/login?redirect=/dashboard`.  
- **Execution:** Private window, visit `/dashboard`, confirm redirect.

**TC-MW-003: Role-based redirects**
- **Design:** Enforce `studentProtected` vs `professorProtected`.  
- **Acceptance:** Professor → `/profesores/dashboard`, Student → `/dashboard`.  
- **Execution:** Log in with test roles, check navigation.

**TC-AUTH-001: Client auth context**
- **Design:** `AuthProvider` initializes user/profile.  
- **Acceptance:**  
  - On load → `loading = false`.  
  - On sign-in → profile populated.  
  - On sign-out → profile null + redirect `/`.  
- **Execution:** Observe state via UI or console.

**TC-AUTH-002: Missing profile handling**
- **Design:** Graceful fallback if no profile row.  
- **Acceptance:** UI usable, profile = null.  
- **Execution:** Remove row, reload, confirm no crash.

**TC-ADM-001: Admin client**
- **Design:** `supabaseAdmin` only server-side.  
- **Acceptance:** Not bundled client-side; descriptive error if env missing.  
- **Execution:** Import server vs client, confirm behavior.

---

### Non-Functional Test Cases

**TC-PERF-001: Performance baseline**
- **Design:** Check first-load time & bundle size.  
- **Acceptance:** TTFB < 800ms (dev), no major Supabase spikes.  
- **Execution:** Lighthouse + Next.js route logs.

**TC-SEC-001: Secrets exposure**
- **Design:** Ensure `SUPABASE_SERVICE_ROLE` never leaks client-side.  
- **Acceptance:** Only `NEXT_PUBLIC_*` visible in client bundle.  
- **Execution:** Inspect `window.__NEXT_DATA__` & devtools Sources.

---

> **Evidence placeholders:**  
> - Screenshots of console/logs.  
> - Network traces for redirects.  
> - Lighthouse JSON export.  
> - Link Issues for bugs (label `bug`, `Sprint 1`).  

---

## Section 7. Software Quality

### 7.1 Naming Standards

**Directories**
- `lowercase-kebab-case`  
  Examples: `app/`, `lib/`, `public/`, `migrations/`

**Files**
- React components: `PascalCase.tsx`  
  Examples: `Navbar.tsx`, `TeacherCard.tsx`
- Non-component modules/utilities: `camelCase.ts` or `lowercase-kebab-case` (to match folder style)  
  Examples: `adminClient.ts`, `admin-client.ts`
- API routes & config files: `lowercase-kebab-case`  
  Examples: `middleware.ts`, `next.config.ts`
- Migrations: `YYYYMMDDHHmm_description.sql/ts`  
  Example: `202509151030_create_users_table.sql`

**Identifiers**
- Variables, functions: `camelCase`
- React components & classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- TypeScript types/interfaces: `PascalCase` with suffixes like `Props`, `Response`, `Schema`  
  Examples: `TeacherProps`, `LoginResponse`, `UserSchema`

**Environment Variables**
- Client-exposed: must start with `NEXT_PUBLIC_`  
  Example: `NEXT_PUBLIC_SUPABASE_URL`
- Server-only secrets: no prefix  
  Example: `SUPABASE_SERVICE_ROLE`
- Local dev file: `.env.local`

**Imports**
- Prefer alias `@/*` (configured in `tsconfig.json`) for intra-repo imports  
- Avoid side-effect imports unless strictly required

---

### 7.2 Branching Model

**Model**  
- Trunk-based with short-lived feature branches

**Default branch**  
- `main` → stable and protected

**Branch Names**
- Features → `feature/<scope>-<short-desc>`  
  Example: `feature/auth-signin`
- Fixes → `fix/<scope>-<short-desc>`  
  Example: `fix/navbar-overflow`
- Chores/Refactors/Docs → `chore/...`, `refactor/...`, `docs/...`
- Hotfixes → `hotfix/<issue>`  
  Example: `hotfix/critical-login-bug`

---


---

## Section 8. MVP Development V1

This section includes functional compliance and technical development management.

<p align="center">
  <img src="https://github.com/user-attachments/assets/210a7b53-3232-4569-beb6-402e8d550a6f" alt="MVP Screenshot 1" width="80%"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/337c411c-9fdd-4152-a017-222e2f9c00da" alt="MVP Screenshot 2" width="80%"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/672d31ed-1509-4507-b6c4-2080f7a9f274" alt="MVP Screenshot 3" width="80%"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9fbb2db6-d605-4809-b75c-8a14f7f7beec" alt="MVP Screenshot 4" width="80%"/>
</p>

---


## Section 9. Meetings

This section documents the sprint ceremonies with their respective evidence.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9193cf46-0df8-4042-a627-b763e0137a46" alt="Sprint 1 Meetings Evidence" width="80%"/>
</p>


## Section 10. Retrospective

Compared to the previous delivery, and following the feedback given by professors Liliana and Paola, the team implemented improvements in:

* **Backlog organization:** greater clarity in priorities and more realistic estimations.
* **Internal communication:** we greatly improved communication among ourselves, task assignment, and the relationship between us is now closer, more dynamic, friendly, and team-oriented.
* **Time management:** more accurate effort allocation, avoiding overload in individual tasks.

<img width="1087" height="1370" alt="image" src="https://github.com/user-attachments/assets/e5e9b4d4-309e-44c5-8d78-9302bf2828f6" />

