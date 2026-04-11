# D6. Milestone Review

## D6.1 Project Status

### Summary and Decisions
[Summary and decisions]

### Summary of Feedback and Reflections
[Summary of feedback and reflections]

---

## D6.2 Deliverables

### List and Status of Deliverables
[List and status of deliverables]

### Reflection
[Reflection]

---

## D6.3 Requirements

### Addressed Requirements
[List of addressed requirements]

---

## D6.4 Testing

### D6.4.1 Test Plan & Strategy
[Description]

---

### D6.4.2 Test Execution Reports

- **Backend API:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908363184) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385824475)  
- **Web App:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908318932) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385820069)  
- **Mobile App:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908388553) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385827047)  

---

### D6.4.3 Impact Analysis

**Coverage:**  
[Description]

**Bug Detection:**  
1.  
2.  

**Readiness:**  
[Description]

---

## D6.5 Planning and Team Process

### Description
[Description]

### Evaluation
[Evaluation]

### Supporting Materials
[Links to screenshots, documents]

---

# D7. Individual Contributions

## Barış Öksüz - Forum & Help Requests ([@barisoksuz](https://github.com/barisoksuz) and [@baris-oksuz](https://github.com/baris-oksuz) as contributor)

### Responsibilities
- Fully responsible for the forum part and all the features related, both mobile and web.
- Fully responsible for the deployment, and CI/CD.
- Fully responsible for the notification service set-up. (The implementation for help requests done entirely by Erdem Bulut, and urgent post implementation is done entirely by me.)
- Responsible for the map and gathering point caching part in the mobile.

### Main Contributions
- Implemented the forum feature with global, standard, urgent tabs.
- Set up the notification system.
- Enabled the notification system for urgent posts.
- Operated all the devops related stuff, AWS set-up, DB set-up, Dockerizing, deployment, CI/CD pipeline. (Except APK workflow).
- Implemented the backend tests for CI/CD.
- Contributed to the profile pages by adding a My Posts section and enabling viewing of other users profiles.
- Migration from sqlite to postgresql.
- Contributed to offline map feature by fetching and caching the relevant portion of map and gathering points.


### Significant Issues (Top 3 per category)

#### Code-Related
- [#199](https://github.com/bounswe/bounswe2026group8/issues/199); The offline map feature with caching.
- [#178](https://github.com/bounswe/bounswe2026group8/issues/178); Deployment process. (This is not the only issue for it but I have to put one)
- [#89](https://github.com/bounswe/bounswe2026group8/issues/89); Implementation of the forum. (There are a lot more issues about it)

#### Non-Code-Related
- [#32](https://github.com/bounswe/bounswe2026group8/issues/32); The research for offline messaging. We have everything we need to implement right now. 


### Pull Requests
- [#141](https://github.com/bounswe/bounswe2026group8/pull/141)
- [#184](https://github.com/bounswe/bounswe2026group8/pull/184) 
- [#198](https://github.com/bounswe/bounswe2026group8/pull/198)

### Tests
- [Description of test] - [Link to test file]  

### Additional Information
[Other technical or non-technical contributions]

---

## Ahmet Erdem Bulut - Forum & Help Requests ([@ahmeterdmbulut](https://github.com/ahmeterdmbulut) as contributor)

### Responsibilities
- Fully responsible for the Help Requests feature end-to-end across all three platforms (backend, web, mobile), including models, API, UI, image upload, and status-transition logic.
- Responsible for the Android APK build CI/CD workflow.
- Responsible for the help-request push notification pipeline on top of the FCM infrastructure set up by [@barisoksuz](https://github.com/barisoksuz).
- Responsible for the early-phase architectural documentation (use case, sequence, and class diagrams) and several wiki deliverables.

### Main Contributions

- Implemented the Help Requests feature end-to-end across backend, web, and mobile. This includes models, CRUD endpoints, comment/offer logic with automatic status transitions, API tests, and the list/detail/creation screens on both clients.
- Added image upload support to the help request creation flow on backend, web, and mobile.
- Built the help request push notification pipeline on top of the FCM infrastructure (backend triggers + mobile integration).
- Enabled users to delete their own help requests and comments across all three platforms, and fixed several status-transition and hub-visibility bugs around the feature.
- Set up and stabilized the Android APK build CI/CD workflow, and added frontend and Android unit test jobs to the shared pipeline.
- Authored the early phase architectural documentation (use case, sequence, and class diagrams), drove the test plan coverage deliverable, and contributed to wiki organization and requirements review

### Significant Issues (Top 3 per category)

#### Code-Related
- [#131](https://github.com/bounswe/bounswe2026group8/issues/131); Help request detail screen on mobile. (There are many issues related to the help requests feature, this is just one of them.)
- [#133](https://github.com/bounswe/bounswe2026group8/issues/133); Mobile push notification pipeline for help requests, built on top of the FCM infrastructure and requiring coordination between Android client, backend triggers, and token registration.
- [#179](https://github.com/bounswe/bounswe2026group8/issues/179); Android APK build CI workflow 

#### Non-Code-Related
- [#47](https://github.com/bounswe/bounswe2026group8/issues/47); Sequence diagram for forum and post interactions, used as the reference for forum implementation.
- [#41](https://github.com/bounswe/bounswe2026group8/issues/41); PreLab 4 class diagrams that formed the basis of the app.
- [#204](https://github.com/bounswe/bounswe2026group8/issues/204); Test plan coverage review across frontend and mobile, coordinating with other subgroups to close documentation gaps before the MVP.

### Pull Requests
- [#137](https://github.com/bounswe/bounswe2026group8/pull/137); Help Requests feature - backend and frontend implementation (umbrella PR).
- [#150](https://github.com/bounswe/bounswe2026group8/pull/150); Help requests section added to mobile (list, detail, and creation screens).
- [#170](https://github.com/bounswe/bounswe2026group8/pull/170); Help request push notifications (backend + mobile FCM integration).
- [#175](https://github.com/bounswe/bounswe2026group8/pull/175); Allow users to delete their own help requests and comments (all three platforms).
- [#195](https://github.com/bounswe/bounswe2026group8/pull/195); CI workflow that automatically builds the Android APK.

### Tests
- Help request API test suite (backend) — implemented as part of [#125](https://github.com/bounswe/bounswe2026group8/issues/125), covering CRUD, comment status transitions, and help offer endpoints.
- Contributed to shaping and running the milestone test plan coverage effort ([#204](https://github.com/bounswe/bounswe2026group8/issues/204)).

### Additional Information
- Served as the primary integrator for the help requests feature, coordinating the backend contract with both the web and mobile clients so that the three platforms shipped in lockstep for the MVP demo.
- Contributed early project scaffolding work: issue template ([#1](https://github.com/bounswe/bounswe2026group8/issues/1)), additional issue labels ([#15](https://github.com/bounswe/bounswe2026group8/issues/15)), and weekly meeting notes for Meeting-5.


---

## Ahmet Hamza Çakmak - Offline Features ([@Ahmet-Hamza-Cakmak](https://github.com/Ahmet-Hamza-Cakmak) as contributor)

### Responsibilities
- Responsible for the offline map feature in mobile.

### Main Contributions
- Contributed to offline map feature. (Implemented by using mapsforge library and static gathering points data which is replaced by osmdruid (instead of full download used caching method) and non-fully functional gathering points API (API that captures whole world does not exist) by [@barisoksuz](https://github.com/barisoksuz))

### Significant Issues (Top 3 per category)

#### Code-Related

- [#87](https://github.com/bounswe/bounswe2026group8/issues/87); Implementing offline map feature and reviewing all offline features with [@AhmetCemCalik](https://github.com/AhmetCemCalik) as a subteam.
- [#90](https://github.com/bounswe/bounswe2026group8/issues/90); Search for offline map feature is done and was decided to use mapsforge library and implemented in that way. Started to find a general gathering points API that at least covers country level.
- [#180](https://github.com/bounswe/bounswe2026group8/issues/180); The offline map feature improvement (first version was good enough for MVP demo) If time permits this improvement was going to be done (and done) -> Downloading .map file automatized by using helper static disctionaries.

#### Non-Code-Related
- [#16](https://github.com/bounswe/bounswe2026group8/issues/16); Refine and restructure the elicitation questions for the first customer meeting of the Neighborhood Emergency Preparedness Hub.
- [#200](https://github.com/bounswe/bounswe2026group8/issues/200); Reviewed the requirements related to offline features and checked whether we forgot to cover any of them and whether we added but didnt stated in requirements. Then updating the requirements page.
- [#16](https://github.com/bounswe/bounswe2026group8/issues/16); The scenario that covers the usage of offline features is written to see the requirements explicity. (with [@AhmetCemCalik](https://github.com/AhmetCemCalik))

### Pull Requests
- [#183](https://github.com/bounswe/bounswe2026group8/pull/183); offline map feature added to mobile.
- [#210](https://github.com/bounswe/bounswe2026group8/pull/210); offline information features reviewed and merged to develop brach.

### Tests
--

### Additional Information
- When a new assignment is given, the group is informed and discussions regarding decisions that need to be made collectively are initiated via WhatsApp. This is done to ensure timely decision-making, avoid time pressure, maintain clear communication within the group, and support a more organized workflow. Also meeting notes of weeks 2, 6 and 8 were taken.

---

## Asya Betül Keskin - Authentication Subgroup (together with [@metedamar](https://github.com/metedamar))

### Responsibilities:
- Contributed to the Login / Registration / Landing Page related work in the subgroup.
- Worked on the authentication workflow across backend, frontend, and mobile components.

### Main Contributions:
- Actively contributed to the login / registration and landing page workstream.
- Took part in building and integrating the authentication flow across backend, frontend, and mobile.
- Contributed to the migration of the authentication mechanism from DRF token-based authentication to JWT-based authentication.
- Contributed to adding the initial Android mobile application structure together with the authentication / entry flow.
- Worked on adding the offline information entry point on the mobile landing page.
- Contributed to restructuring and improving the requirements wiki and to preparing several documentation pages.

### Significant Issues (Top 3 per category):

#### Code-Related:

- [#118](https://github.com/bounswe/bounswe2026group8/issues/118); Contributed to the Android-side authentication and entry flow implementation.

- [#81](https://github.com/bounswe/bounswe2026group8/pull/81); Contributed to the implementation of the React-based frontend for the initial requirements on the web side.

- [#135](https://github.com/bounswe/bounswe2026group8/issues/135); Contributed to improving the authentication infrastructure by supporting the transition from DRF token-based authentication to JWT.

#### Non-Code-Related:

- [#223](https://github.com/bounswe/bounswe2026group8/issues/223); Contributed to the preparation of the MVP Report page and related milestone deliverables for the project wiki.

- [#39](https://github.com/bounswe/bounswe2026group8/issues/39); Contributed to restructuring the Requirements Wiki Page to improve clarity, organization, and consistency of the documented requirements.

- [#203](https://github.com/bounswe/bounswe2026group8/issues/203); Contributed to reviewing and updating related requirements in the wiki to keep the documentation aligned with the implemented project scope.

### Pull Requests:
- [#136](https://github.com/bounswe/bounswe2026group8/pull/136); Integrated the JWT-based authentication migration together with the initial Android mobile app structure.  

- [#84](https://github.com/bounswe/bounswe2026group8/pull/84); Integrated login-related frontend and backend development into the authentication branch.  

- [#99](https://github.com/bounswe/bounswe2026group8/pull/99); Integrated the stabilized login-related frontend and backend changes into the main development flow.

### Testing:
- Performed manual testing of core authentication scenarios, including login, registration, mobile authentication / entry flow, landing page behavior, and related integration checks, also helped identify and report bugs observed during broader system testing.
- Addressed build and integration problems encountered during testing and development, such as the invalid `mipmap ic_launcher` reference that caused a build failure.

### Additional Information:
- In addition to code contributions, I also contributed to requirements, roadmap, meeting notes, and MVP report related documentation and organization tasks.

---
## Mete Damar - Authentication Subgroup (together with [@asyabetulkeskin](https://github.com/asyabetulkeskin))

### Responsibilities
- Responsible for authentication feature for mobile, frontend, and backend.

### Main Contributions
- Contributed to the login feature.
- Contributed to the register feature via implementing password policy.
- Contributed fixing mobile bugs in forum and help request features.
- General reviewing and merging the PRs.
- Acted as a test engineer to find bugs.

### Significant Issues (Top 3 per category)

#### Code-Related
- [#116](https://github.com/bounswe/bounswe2026group8/issues/116); Implemented password policy for register endpoint.
- [#205](https://github.com/bounswe/bounswe2026group8/issues/205); Fixed the bug encountered in mobile which gives network errors for deleting comments and posts.
- [#213](https://github.com/bounswe/bounswe2026group8/issues/213); Fixed the bug encountered in mobile while creating a post for a specific hub.

#### Non-Code-Related
- [#45](https://github.com/bounswe/bounswe2026group8/issues/45); Created sequence diagram for help request and notification system.
- [#34](https://github.com/bounswe/bounswe2026group8/issues/34); Created use case diagram for scenario 4.
- [#143](https://github.com/bounswe/bounswe2026group8/issues/143); Cowrite MVP Demo plan.
### Pull Requests
- [#168](https://github.com/bounswe/bounswe2026group8/pull/168); Implemented password policy for register endpoint.
- [#206](https://github.com/bounswe/bounswe2026group8/pull/206); Fixed the bug encountered in mobile which gives network errors for deleting comments 
- [#215](https://github.com/bounswe/bounswe2026group8/pull/215); Fixed the bug encountered in mobile while creating a post for a specific hub.
### Tests
- Performed manual testing for mobile, frontend, and backend for all features. 

### Additional Information
- Contributed as the leader of the group in the meetings. Moderated most of the meetings.
- Contributed in most of the design decisions.
- Contributed in all of the pre-implementation tasks.

---

## [Member2 Name] ([Subgroup B])

### Responsibilities
[Responsibilities]

### Main Contributions
[Main Contributions]

### Significant Issues (Top 3 per category)

#### Code-Related
- [Issue #ID]&#58; [Brief explanation]  
- [Issue #ID]&#58; [Brief explanation]  

#### Non-Code-Related
- [Issue #ID]&#58; [Brief explanation]  

### Pull Requests
- [PR #ID]&#58; [Description] - [Conflict Resolution if applicable]  

### Tests
- [Description of test] - [Link to test file]  

### Additional Information
[Other technical or non-technical contributions]