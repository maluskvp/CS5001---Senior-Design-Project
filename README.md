# Web-Based Interactive Model Visualizer

**Team Web-Based Interactive Model Visualizer** · CS 5001 / 5002 Senior Design · University of Cincinnati

## Table of Contents

- [Web-Based Interactive Model Visualizer](#web-based-interactive-model-visualizer)
  - [Table of Contents](#table-of-contents)
  - [Team](#team)
    - [Project Abstract](#project-abstract)
  - [Project Description](#project-description)
    - [Components Breakdown](#components-breakdown)
    - [Requirements at a glance](#requirements-at-a-glance)
    - [Testing at a glance](#testing-at-a-glance)
    - [Tech Stack](#tech-stack)
  - [User Stories and Design Documents](#user-stories-and-design-documents)
    - [User Stories](#user-stories)
    - [Design Documents](#design-documents)
    - [Planning and Specification Documents](#planning-and-specification-documents)
  - [Project Tasks and Timelines](#project-tasks-and-timelines)
    - [Project Tasks](#project-tasks)
    - [Project Timeline](#project-timeline)
  - [Presentation Slideshow](#presentation-slideshow)
  - [Self-Assessment Essays](#self-assessment-essays)
  - [Professional Biographies](#professional-biographies)
  - [Project Budget](#project-budget)
  - [Appendix](#appendix)
    - [Repository Contents](#repository-contents)
    - [Team Effort](#team-effort)
    - [Meeting Minutes](#meeting-minutes)
    - [Open Questions](#open-questions)
  - [License](#license)

---
## Team

| Member | GitHub | Component Owner |
|---|---|---|
| Abby Kraft | [@abkatchill](https://github.com/abkatchill) | Image Upload |
| Veronica Malusky | [@maluskvp](https://github.com/maluskvp) | Login / Sign-up |
| Jake Martin | [@jakeMartin614](https://github.com/jakeMartin614) | 3D Model Switcher |
| Sophia Munoz | [@munozsophia](https://github.com/munozsophia) | 3D Model Viewer |

**Advisor:** Professor Ming Tang - tangmg@UCMAIL.UC.EDU

Full contact details are in [Project_Description.md](Project_Description.md).

--- 

###  Project Abstract

The Web-Based Interactive Model Visualizer will allow users without specialized 3D-modeling experience to create and interact with 3D assets through a browser. A user who is authenticated and signed up uploads a supported image, then the system validates and submits to an AI image-to-3D service. The model that was generated is stored under the user's account and rendered through a Three.js web viewer. Users can select from different models that they have saved, they can rotate and zoom the active model and switch between them as well as different views. The system combines React, C#, database storage, asynchronous processing, and browser-based rendering while addressing important constraints like licensing, privacy, cost, and performance. 

---

## Project Description



> **Goal:** Create a web-based model visualizer that allows users to quickly change layers of the model as well as create models based on images uploaded via AI.

This project builds an AI-assisted WebGL tool for viewing and exploring volumetric data in the browser. A user can upload an image, have it turned into a 3D model, save it to their account, and then rotate, zoom, and switch between layers of the model. Example uses include brain cross-sections for medical students, rock and sediment layers for geologists, powertrain parts for engineers, and building floors for emergency responders.


---


### Components Breakdown

```mermaid
flowchart LR
    U([User]) -->|email + password| L[Login / Sign-up]
    L -->|session token| S
    U -->|PNG/JPEG ≤ 20 MB| UP[Image Upload]
    UP -->|image| AI[[AI 3D Model API<br/>external]]
    AI -->|GLB| UP
    UP -->|validated GLB| DB[(PostgreSQL +<br/>model file storage)]
    DB -->|model list, 5 per page| S[3D Model Switcher]
    S -->|modelId + glbUrl + visible layers| V[3D Model Viewer]
    DB -.->|GLB file| V
    V -->|interactive model or error| U
```

| Component | Responsibility |
|---|---|
| **Login / Sign-up** | Authenticates the user and issues a session token so models are saved to their own account. |
| **Image Upload** | Validates an uploaded image, sends it to the AI service, and checks the returned 3D model (GLB) before saving it. |
| **3D Model Switcher** | Shows the user's saved models a page at a time and lets them pick one and choose which layers are visible. |
| **3D Model Viewer** | Renders the selected model in the browser so the user can rotate, zoom, and switch layers, and shows a clear error if it can't. |

Architecture: **client-server** for login, storage, and the switcher; a **pipeline** for image → AI → validated GLB; and a **layered**, client-side design for the viewer. The reasoning is in the design documents below.

Every component has a data model, defined behavior, an interface with error codes, and documented edge cases (D2). The team is also exploring **Gaussian splatting** as the viewer's model format; see [Open questions](#open-questions).


---

### Requirements at a glance

The [Requirements Document](Requirements_Document.md) defines **11 functional requirements** (REQ-01 to REQ-11), **7 non-functional requirements** (NFR-01 to NFR-07), and **3 constraints** (CON-01 to CON-03). The [Technical Specification](Technical_Specification.md) traces each one to a D0–D2 design element.

| Must have | Won't have (this release) |
|---|---|
| Accounts with private, saved models | Prompt-based model generation |
| Upload an image and get a 3D model | Immersive avatar walkthrough |
| Switch between saved models | Sharing models between users |
| Rotate, zoom, pan, and show or hide layers | |
| A model of up to 50 MB shown within 15 seconds | |

---

### Testing at a glance

The [Test and Validation Plan](Test_Plan.md) has **99 test cases**, each tied to a requirement, with measurable pass and fail thresholds and at least three cases per must-have requirement.

| Component | Owner | Test cases |
|---|---|---|
| Login / Sign-up | Veronica Malusky | TC-001 – TC-019 |
| Image Upload | Abby Kraft | TC-020 – TC-039 |
| 3D Model Switcher | Jake Martin | TC-040 – TC-059 |
| 3D Model Viewer | Sophia Munoz | TC-060 – TC-088 |
| System and acceptance | Team | TC-090 onward |

---

### Tech Stack

Chosen and justified in D1 and the [Technical Specification](Technical_Specification.md).

| Layer | Choice |
|---|---|
| Front end | React with Ant Design (upload UI) |
| 3D rendering | WebGL in the browser (client-side); library chosen in task T16, with three.js the leading candidate |
| Model format | GLB (binary glTF) |
| Back end | C# / ASP.NET Core REST API (`/api/v1/...`) |
| Database | PostgreSQL (users, models, layers, generation jobs) |
| File storage | GLB files stored separately; the database keeps their URLs |
| Authentication | Hashed passwords and session tokens |
| 3D generation | Hosted AI image-to-3D API, chosen in task T1 |

---

## User Stories and Design Documents

### User Stories

Full user stories information can be found in [User Stories](User_Stories.md)

**Stakeholders:**
| ID | Stakeholder | Author |
|---|---|---|
| [US-01](User_Stories.md) | 🧠 Medical student | Veronica Malusky |
| [US-02](User_Stories.md) | ⚙️ Mechanical engineer | Sophia Munoz |
| [US-03](User_Stories.md) | 🪨 Geologist | Abby Kraft |
| [US-04](User_Stories.md) | 🚒 Emergency response team member | Jake Martin |
| [US-05](User_Stories.md) | 🦯 Low-vision or screen-reader student | Abby Kraft |


**Program Functionality User Stories:**

| **User Story ID** | **As a user I want...** | **So that...** |
| :--- | :--- | :--- |
| [US-N-01](User_Stories.md) | to log in and view my saved models | my work is kept in my own account between visits |
| [US-N-02](User_Stories.md) | to sign up if I don't have an account | I can start saving my own models |
| [US-N-03](User_Stories.md)  | to upload an image and have it turned into a 3D model | I don't need 3D modeling skills to get a model |
| [US-N-04](User_Stories.md) | to interact with my model in the browser | I can inspect it from any angle and see its layers |
| [US-N-05](User_Stories.md) | to pick which of my models to view | I can switch between models without re-uploading them and view many different types of 3D models like buildings, machines, urban environments, or even entire cities |
| [US-N-06](User_Stories.md) | the system to handle many saved models | my model list stays fast as it grows |
| [US-N-07](User_Stories.md) | the system to stay responsive while it works on tasks | I can keep using the app while a model is generated or loaded |

---

### Design Documents

| Document | Week | Status |
|---|---|---|
| [D0 – High-Level Design](Design_Diagrams/D0_High_Level_Design.pdf) | 5 | ✅ Submitted |
| [D1 – Detailed Design, Part 1](Design_Diagrams/D1_Detailed_Design.pdf) | 6 | ✅ Submitted |
| [D2 – Detailed Design, Part 2](Design_Diagrams/D2_Detailed_Design.pdf) | 7 | ✅ Submitted |
| [Peer Design Review Notes](Design_Diagrams/Peer_Review_Notes.md) | 7 | ✅ Submitted; second team's review added Week 9 |

Together with the user stories, D0–D2 make up the Assignment #4 design package. The design phase is now closed, and each component has been turned into tasks in the [project plan](#project-plan).

---

### Planning and Specification Documents

| Document | Week | Status |
|---|---|---|
| [Task List](Tasklist.md) | 8 | ✅ Submitted |
| [Milestones, Timeline, and Effort Matrix](Planning/Milestones_Timeline_and_Effort_Matrix.pdf) | 8 | ✅ Submitted |
| [Requirements Document](Requirements_Document.md) | 9 | ✅ Submitted |
| [Technical Specification](Technical_Specification.md) | 9 | ✅ Submitted |
| [Test and Validation Plan](Test_Plan.md) | 10 | ✅ Submitted |
| [Ethics and Responsible-Use Statement](Ethics_Statement.md) | 11 | ✅ Submitted |

---


## Project Tasks and Timelines

### Project Tasks

Each member owns five tasks for their component, each link withing the able direct the user to our Tasklist.md. 

| Tasks | Owner | Component | Implementation window |
|---|---|---|---|
| [T1–T5](./Planning/Tasklist.md) | Abby Kraft | Image Upload | Jan – Mar 2027 |
| [T6–T10](./Planning/Tasklist.md) | Veronica Malusky | Login / Sign-up | Jan – Feb 2027 |
| [T11–T15](./Planning/Tasklist.md) | Jake Martin | 3D Model Switcher | Jan – Mar 2027 |
| [T16–T20](./Planning/Tasklist.md) | Sophia Munoz | 3D Model Viewer | Nov 2026 – Mar 2027 |

**Key dates**

| Date | Milestone |
|---|---|
| Fall 2026 | Course deliverables through the Design Report (12/2) and advisor assessments (12/8) |
| Jan 2027 | Backends, front-end logic, and model loading in place |
| Feb 2027 | Generation pipeline working; components feature-complete |
| Mar 2027 | Components tested and integrated end to end |
| **Apr 13, 2027** | **CEAS Expo** |

### Project Timeline

The full project timeline, effort matrix, and risk register are in the [planning document](Planning/Milestones_Timeline_and_Effort_Matrix.pdf).

**CS 5001 · Fall 2026 (Define & Design)**

- [x] Professional Biographies
- [x] Team Formation and Project Description
- [x] Advisor Selection and Constraints Essay
- [x] User Stories and Use Cases
- [x] D0 – High-Level Architecture
- [x] D1 – Detailed Design, Part 1
- [x] D2 – Detailed Design, Part 2, and Peer Design Review
- [x] Task List, Milestones, Timeline, and Effort Matrix
- [x] Requirements Document and Technical Specification
- [x] Test and Validation Plan
- [x] Ethics and Responsible-Use Statement
- [x] Presentation Draft and Documented Advisor Feedback
- [x] Oral Presentation, Recorded Video, and Peer Reviews
- [ ] Design Report, Design Notebook, and Assessments (12/2)

**CS 5002 · Spring 2027 (Build & Deliver)**

- [ ] Implementation of All Four Components
- [ ] Integration and Testing
- [ ] CEAS Expo (4/13/2027)

---

## Presentation Slideshow

| Document | Week | Status |
|---|---|---|
| [Presentation Deck](Presentation/WebBasedModelVisualizer_Presentation_Final.pdf) ([PPTX](Presentation/WebBasedModelVisualizer_Presentation_Final.pptx)) | 12–13 | ✅ Draft Reviewed; Final Completed |
| [Advisor Feedback](Presentation/Advisor_Feedback.md) | 12 | ✅ Submitted |
| [Run Sheet](Presentation/Run_Sheet.md) | 13 | ✅ Submitted |
| Recorded Video | 13 | ✅ Submitted |

---

## Self-Assessment Essays

- [Abby Kraft]()
- [Veronica Malusky]()
- [Jake Martin]()
- [Sophia Munoz]()

---

## Professional Biographies

- [Abby Kraft](./bios/kraft-bio.md)
- [Veronica Malusky](./bios/malusky-bio.md)
- [Jake Martin](./bios/martin-bio.md)
- [Sophia Munoz](./bios/munoz-bio.md)

---

## Project Budget

This project has no budget, we have used React, Three.js and existing student hardware.

---
## Appendix

### Repository Contents

```
.
├── README.md                  ← you are here
├── Project_Description.md     Team members and project topic
├── Constraints_Essay.md       Economic, social, and professional constraints
├── User_Stories.md            Stakeholder map, user stories US-01 to US-05, use case UC-01
├── Tasklist.md                20 implementation tasks (T1–T20), each with one owner
├── Requirements_Document.md   Functional and non-functional requirements, MoSCoW, constraints
├── Technical_Specification.md Interfaces, technology stack, traceability matrix
├── Test_Plan.md               Verification and validation strategy, 99 test cases, pass/fail criteria
├── Ethics_Statement.md        Privacy, security, licensing, and responsible AI use
├── LICENSE.txt                MIT License
├── bios/                      Team member professional bios
│   ├── kraft-bio.md   
│   ├── malusky-bio.md  
│   ├── martin-bio.md                                 
│   └── munoz-bio.md                        
├── Planning/
│   ├── Milestones_Timeline_and_Effort_Matrix.pdf   Milestones, timeline, effort matrix, WBS, risk register
│   ├── Tasklist.md                                 Project Tasks
│   └── Meeting_Minutes.xlsx                        Team meeting minutes
├── Design_Diagrams/
│   ├── D0_High_Level_Design.pdf    Components, interfaces, data flow, architecture patterns
│   ├── D1_Detailed_Design.pdf      Data model, core algorithms, build vs. reuse, API, tech choices
│   ├── D2_Detailed_Design.pdf      Remaining components, edge cases, traceability, rationale
│   └── Peer_Review_Notes.md        Feedback from two reviewing teams, with action items
├── Presentation/
│   ├── WebBasedModelVisualizer_Presentation_Final.pptx Fall Design Presentation
│   ├── WebBasedModelVisualizer_Presentation_Final.pdf   Fall Design Presentation deck
│   ├── Advisor_Feedback.md                             Advisor review of the draft deck
│   └── Run_Sheet.md                                    Speakers, timing, anticipated questions, rehearsals, peer reviews
└── notebooks/
    ├── kraft_notebook.md         Abby Kraft's design notebook
    ├── malusky_notebook.md       Veronica Malusky's design notebook
    ├── martin_notebook.md        Jake Martin's design notebook
    └── munoz_notebook.md         Sophia Munoz's design notebook
```

---

### Team Effort

- [Abby Kraft](./notebooks/kraft_notebook.md)
- [Veronica Malusky](./notebooks/malusky_notebook.md)
- [Jake Martin](./notebooks/martin_notebook.md)
- [Sophia Munoz](./notebooks/munoz_notebook.md)

---

### Meeting Minutes

Full meeting minutes can be viewed in [Meeting Minutes](./Planning/Meeting_Minutes.xlsx)

---



### Open Questions

Carried forward from D2, the peer reviews, and the Requirements Document:

- How a single uploaded image produces the separate layers the viewer displays.
- Which AI image-to-3D service to use, and a backup plan if its results are poor (to be decided in task T1, by 1/13/2027).
- Whether the system will handle volumetric files (such as .nrrd or .nii.gz) as well as GLB, and how volumetric models would be generated (Q-02 to Q-04).
- Whether users can import an existing GLB file directly (REQ-07, not yet designed).
- Whether to switch the viewer to **Gaussian splats** (realistic, output directly by some image-to-3D models, and renderable in three.js through Spark) only, or splats with a mesh fallback. Splitting a splat model into layers (for example with SAGA or Gaussian Grouping) is still being tested.

---

## License

Released under the [MIT License](LICENSE.txt). Copyright (c) 2026 Abby Kraft, Veronica Malusky, Sophia Munoz, Jake Martin.