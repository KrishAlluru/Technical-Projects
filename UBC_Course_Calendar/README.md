# UBC Course & Deadline Calendar (`ubcdeadlines.ca`)

A community-sourced web calendar built for UBC students to share, browse, and verify course assignments, exams, and study sessions in one place—eliminating the need to cross-check Canvas, Piazza, and separate syllabi.

> **Note:** Built as a 5-person software engineering team project (CPEN 221). Source code is omitted here per course policy; UI views and architecture summary are showcased below.

---

## Tech Stack
* **Frontend:** Vue.js, JavaScript, HTML/CSS
* **Backend & Database:** Java REST API, SQLite (concurrency-safe transactions), Gradle
* **Quality & Workflow:** Automated backend JUnit test suite, CI/CD pipeline, cross-team QA testing

---

## My Contributions
* **Frontend Views & UI Logic:** Designed and implemented `AddView`, `DayView`, and `FilterView` in Vue.js, including client-side form validation and custom prop/emit contracts consumed by `MainView` and sibling components.
* **API Integration & QA:** Co-designed frontend-to-REST API communication flows, authored milestone requirements and acceptance test plans, and conducted cross-team QA bug testing.

---

## Application Screenshots

### Month & Day Views
| Month View | Day View |
| :---: | :---: |
| ![Month View](./month-view.png) | ![Day View](./day-view.png) |

### Adding & Filtering Deadlines
| Add Event View | Filter View |
| :---: | :---: |
| ![Add View](./add-view.png) | ![Filter View](./filter-view.png) |

---

## Key Features
* **Crowdsourced Deadlines:** Students add course deadlines and exams via the quick-add modal (`AddView`), immediately populating the shared calendar.
* **Community Verification (Endorse / Flag):** Users upvote accurate deadlines or flag incorrect entries; events exceeding the dispute threshold are automatically removed, with browser-cookie deduplication preventing repeat votes.
* **Multi-View Navigation & Filtering:** Switch seamlessly between Month and Day schedules and filter events by course or category.

---

## Team Credits
* **Krish Alluru:** Frontend (`AddView`, `DayView`, `FilterView`), client-side validation, prop/emit contracts, acceptance testing.
* **Keene:** Project management, CI/CD, hosting, API specification & controllers.
* **Ryan:** Backend design & testing (`ContributeController`, `FilteredController`, `VoteController`).
* **Adam:** Backend lead, SQLite schema & concurrency-safe transactions (`GetController`, `UpdateController`).
* **Leo:** UX mockups, frontend architecture, `MonthView` & `EventView`.
