# Product Definition

## Table of Contents

1. [Project Overview](#project-overview)  
    1.1 [Description of the problem and its software solution](#description-of-the-problem-and-its-software-solution)  
    1.2 [People and project roles](#people-and-project-roles)  
    1.3 [Target audience and context](#target-audience-and-context)  
    1.4 [Description of the interaction process](#description-of-the-interaction-process)  
    1.5 [Glossary of terms](#glossary-of-terms)

2. [Determining Needs](#determining-needs)  
    2.1 [Functional requirements](#functional-requirements)  
    2.2 [Background exploration](#background-exploration)  

3. [User Story Mapping and Product Backlog](#user-story-mapping-and-product-backlog) 

---

## Project Overview

### Description of the problem and its software solution

Problem

EAFIT University lacks a digital platform that centralizes and provides complete access to the academic and professional information of all professors.

This creates a significant information gap that affects students’ academic decision-making, such as:

* Making informed choices about courses and instructors.
* Finding mentors in specific research areas or fields of interest.
* Establishing professional connections starting from the undergraduate level.

Solution

We propose the development of a web application called “Shifu EAFIT – Academic Faculty Platform”, designed to provide an accessible, dynamic, and constantly updated database of all university professors. The platform aims to give students a deeper understanding of their professors by presenting information such as their academic background, degrees, research interests, courses taught, class schedules, and evaluations or feedback from other students.

By centralizing this information in one place, the platform will support students in making informed academic decisions, choosing courses and instructors that align with their goals, and fostering meaningful academic and professional connections from the undergraduate stage onwards.

### People and project roles

 <img width="1016" height="117" alt="RolesP2" src="https://github.com/user-attachments/assets/e9278bfa-cdc7-4714-9edb-657c5521138d" />


### Target audience and context

Student:

-View, filter, and search professor profiles using natural language.

-Receive information: profiles and automatically generated summaries.

Professor:

-Create and edit their academic profile with subjects, experience, links, type of subject, etc.

-Information stored in the database.

Administrator:

-Access the dashboard with statistics: most viewed profiles, frequent searches, information gaps, etc.

<img width="962" height="726" alt="DiagramContext" src="https://github.com/user-attachments/assets/12fc29ae-26ad-4566-b6ae-da9bbff883ba" />


### Description of the interaction process

Students

- Sign in to the platform with their university credentials.
- Search for professors by name, subject area, academic program, or keywords.
- View each professor’s profile, including academic background, degrees, experience, courses taught, schedules, and reviews from other students.
- Save favorite profiles for future reference.
- Share feedback about courses they have taken, following university guidelines.

Professors

- Sign in with their university credentials.
- Update their professional and academic details (education, degrees, experience, publications, research areas).
- Publish the list of courses they teach, with schedules and delivery methods (on-campus, online, or hybrid).
- Receive contact requests for mentoring or academic collaboration.

Administrative Staff
- Sign in with special management access.
- Review and approve professor information to ensure it is correct.
- Manage the professor database by adding or removing profiles as faculty changes occur.
- Generate reports on platform usage, popular courses, and interaction statistics.
- Oversee usage policies, comment moderation, and information updates.

### Glossary

- User: A person who interacts with the platform to consult, register, or manage information, according to the permissions and functions assigned to them.

- Student: A member of the academic community enrolled in a degree or training program at the university.

- Professor: A professional who teaches courses and engages in academic and research activities within the university.

- Administrative Staff: A person responsible for managing internal processes, validating information, and overseeing the university’s data and resources.

- Student User: A platform role assigned to students, allowing them to search for and access information about professors, courses, schedules, and evaluations, as well as provide feedback.

- Professor User: A platform role assigned to professors, enabling them to register and update their professional information, publish courses, and receive academic contact requests.

- Academic Platform: A digital system that centralizes and organizes information related to the academic environment, allowing different types of users to access, search, and manage data.

- Professor Profile: A set of data describing a professor’s academic, professional, and teaching background, including degrees, experience, publications, research areas, courses taught, and available schedules.

- Professor Evaluation: Feedback provided by students regarding a professor’s performance in delivering courses, based on criteria such as clarity, teaching methodology, punctuality, subject knowledge, and willingness to answer questions.

- Institutional Credentials: Username and password assigned by the university to members of the academic community (students, professors, and administrative staff) for accessing internal services and platforms.

- Academic Database: A structured digital collection of information that stores and organizes data related to professors, their courses, schedules, and evaluations, enabling efficient search and retrieval.

- Administrative User: A person responsible for managing, validating, and updating information on the platform, as well as overseeing compliance with usage policies and moderating user interactions.

- Advanced Search: A tool within the platform that allows users to filter professors based on specific criteria such as name, field of expertise, academic program, or keywords.

- Academic Mentorship: A relationship in which a professor guides and advises a student in research, professional development, or specialized academic training.

### Functional Requirements



### Background exploration

- RateMyProfessors (RMP): is a website where students can rate and comment on their university professors. It allows anyone — not just students — to post        anonymous opinions about the quality, difficulty, and teaching style of instructors. It is very popular in the United States, Canada, and the United Kingdom, with more than 1.7 million professors evaluated and 19 million ratings.

How we differ:
Unlike RateMyProfessors, our platform focuses exclusively on one university (EAFIT), ensuring that the information is centralized and highly relevant. The parent organization controls the platform, allowing sensitive information in each review to be monitored and approved. Reviews remain 100% anonymous, but with oversight to maintain accuracy and respect. In addition, our platform serves both academic and professional networking purposes, and is accessible globally, not limited to one country.

Link: https://www.ratemyprofessors.com/


<img width="1345" height="592" alt="Captura de pantalla 2025-08-09 223930" src="https://github.com/user-attachments/assets/b24e6362-a826-4bd8-9ea0-cde98d08de62" />

- RegCourse: A digital platform (website and mobile app) developed mainly in Hong Kong that allows university students to share their learning reflections and build a mutual support community. It includes features such as course discussions, experience sharing, buying and selling personal items, and forming student interest groups.

How we differ:
While RegCourse is a broad student community platform, our system is specialized in providing detailed, verified academic and professional profiles of professors from a single institution (EAFIT). The platform is fully managed by the university, ensuring sensitive information in reviews is moderated, and maintaining 100% anonymous feedback. Unlike RegCourse, our tool is also designed for academic and business purposes, and is open to a global audience beyond Colombia.

Link: https://regcourse.com/

<img width="1342" height="626" alt="Captura de pantalla 2025-08-09 224807" src="https://github.com/user-attachments/assets/30d080af-4c8f-4a21-b8c8-c92ab3538b04" />

- Profesores universidad de los andes:
The Law School's mission is to consolidate a diverse academic community and recruit faculty members to contribute to the quality training of competent and ethical lawyers.

Link: https://derecho.uniandes.edu.co/profesores/?_sft_tipo_de_profesor=profesores-de-planta

How we differ: We are different in that the Andes professor platform does not have access to the profiles of full-time professors, only to full-time professors.

Full-time professors:

<img width="1899" height="917" alt="Captura de pantalla 2025-08-09 230542" src="https://github.com/user-attachments/assets/ccf0d747-4d00-445f-b9b0-af005e7e7de5" />

Professors:

<img width="1912" height="963" alt="Captura de pantalla 2025-08-09 230709" src="https://github.com/user-attachments/assets/021f5170-f710-4cad-949b-5fd28d9b2675" />


## User Story Mapping and Product Backlog

### Story Mapping
Available at: [Miro Board Link](https://miro.com/welcomeonboard/U3JSbkxCQXZYY1o1SDRYWnpFbU1keFltMXAvOUR2TjRBNFFVbEpHRlFPK3lvTmYxUlNWaVpMdDhqQzhBajJ0MWJiOFJzeXpUTm9sSnQ4RzNXaWFCbzVWMGk4eGZIeGsxY05Wc0F2TjdCVEdpZkcvR2lIb2tmQ0doWDdHSEM5ZlZBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=512668005349)  

![User Story Map](https://github.com/user-attachments/assets/005f9e02-c886-4838-a8c5-fb6167809f7c)

---

### Backlog
Available in **Projects** section and at: [Miro Board Link](https://miro.com/welcomeonboard/U3JSbkxCQXZYY1o1SDRYWnpFbU1keFltMXAvOUR2TjRBNFFVbEpHRlFPK3lvTmYxUlNWaVpMdDhqQzhBajJ0MWJiOFJzeXpUTm9sSnQ4RzNXaWFCbzVWMGk4eGZIeGsxY05Wc0F2TjdCVEdpZkcvR2lIb2tmQ0doWDdHSEM5ZlZBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=512668005349)  

---

### Sprint 1 Planning
Available in the **Planning** window inside the **Projects** section.
 