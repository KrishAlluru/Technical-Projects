# UBC Course & Deadline Calendar ([`ubcdeadlines.ca`](https://ubcdeadlines.ca))

> Built as a 5-person software engineering team project (CPEN 221).

---

## Tech Stack
* **Frontend:** Vue.js, JavaScript, HTML/CSS
* **Backend & Database:** Java REST API, SQLite (concurrency-safe transactions), Gradle
* **Quality & Workflow:** Automated backend JUnit test suite, CI/CD pipeline, cross-team QA testing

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

## Background
[ubcdeadlines.ca](https://ubcdeadlines.ca) is effectively a school-wide community-sourced calendar. Events, study sessions, and deadlines are all added by your fellow peers and classmates. With that in mind, we ask that everyone contributes kindly.

We hope that the calendar can help you keep on top of assignments, classes, and exams. Instead of having to search across a syllabus, Piazza, Canvas, or an external website for dates, you can check [ubcdeadlines.ca](https://ubcdeadlines.ca). More likely than not, another student has already posted the info you're looking for.

## Usage
Visit [ubcdeadlines.ca](https://ubcdeadlines.ca). The app functions as a simple web calendar. You can add specific deadlines or exams for now with the plus icon at the top right. The calendar is automatically populated with events added by other users.

## Voting
If you know that an event's information is correct, endorse it! If you believe something is wrong, make a new event or modify the existing one with the updated info, and vote against wrong information. Events that many people disagree with will be automatically removed.

## Data Collection
A simple browser cookie is used to ensure votes and event submissions aren't duplicated. All event submissions are permanently retained, even if the event is removed from the calendar. Please be mindful with what data you submit.

---

## Contributions
* **Krish**: As the frontend developer, I implemented `AddView`, `DayView`, and `FilterView`, including client-side validation and the prop/emit contracts that the other views and `MainView` depend on. I also helped write the timeline, requirements, and acceptance testing plan for Milestones 2 and 3, and helped decide the behaviour of frontend communication with the API.
* **Keene**: As the project manager, he configured and wrote API controllers on both the Java backend and Vue frontend. He led API specification and requirement drafting, and implemented the first version of the API against that. Additionally, he set up the project's CI/CD pipeline, hosting, domain registration, git setup, issues/requirements tracking and project guidelines/idioms. He prepared the documents and submissions for each milestone.
* **Ryan**: As backend designer, completed full specifications, implementation and testing for: `ContributeController`, `FilteredController`, `VoteController`, `Event`, and helper classes for each of those. Assisted with `SharedCalendarModel` and `ApiController`. Reviewed backend pull requests and work by developer Adam, and helped ideate general structure. Wrote problem statements for Milestone 1, and contributed to architecture, requirements, and created all stubs for backend for Milestone 2.
* **Adam**: As the backend lead developer, I set up the SQLite database and completed the specifications, implementation, and testing for `SharedCalendarModel`, `GetController`, and `UpdateController`, along with their exception classes. I designed the database transactions with concurrency in mind, so simultaneous requests can't corrupt or lose data. I reviewed backend pull requests, including `ContributeController`, `FilteredController`, and the API routes. I wrote the solution statement for Milestone 1, and helped write the requirements, verification plan, and timeline for the project.
* **Leo**: As the frontend designer, I led the user experience design decisions by creating mockups and mapping out the ways that the app interacts with the user via different views (`SPECIFICATION.md`, Milestone 1). I also created stubs for the app's Views and worked on the User Interaction requirements for Milestones 2 and 3. I implemented `MonthView` and `EventView`, and worked on setting up data paths between the API and different views via props/emits.

## Source Code Availability
Source code is not publicly available due to university academic integrity policies.
