# D6. Milestone Review

## D6.1 Project Status

### Summary and Decisions

During this milestone, the project evolved into an integrated multi-platform system with a Django REST backend, a React web client, and an Android mobile client connected through a shared API. The milestone mainly focused on turning the previously planned core flows into working, testable deliverables. In particular, the team completed and integrated:
- authentication across backend, web, and mobile,
- forum functionality with hub/global scoping,
- help requests and help offers,
- profile and preference management,
- offline-oriented emergency information features on mobile,
- CI-based automated testing and deployment support.


Key architectural and implementation decisions made during this milestone:

- **JWT over DRF tokens:** Authentication was migrated from Django REST Framework token-based auth to JWT to support stateless, cross-platform session management more cleanly.
- **Single backend API serving both clients:** Web and mobile share the same API contract, keeping data models and business logic consistent across platforms.
- **Hub-based content scoping:** Neighborhood-specific content is hub-scoped, while global forum posting is also supported.
- **FCM for push notifications:** Firebase Cloud Messaging was chosen to deliver real time push notifications (new help requests, urgent forum posts) to mobile clients.
- **OSMDroid caching for offline maps:** Instead of a full map download, the offline map is built by caching the relevant area around the user's last known location, keeping storage impact low.
- **PostgreSQL over SQLite:** The database was migrated to PostgreSQL on AWS to support concurrent production use.
- **Automated APK builds via GitHub Actions:** A CI workflow was set up to build and release the Android APK on-demand, removing manual build steps before each demo.
- **Test-gated deployment:** Deployment to the live server is blocked unless backend, frontend, and Android test jobs all pass in CI.

Overall, the project status at this point is **functionally substantial and demo-ready for the implemented milestone scope**, while some requirements remain partially addressed or deferred to the next milestone.

### Summary of Feedback and Reflections

The milestone showed that the team was able to translate broad emergency-preparedness requirements into concrete platform features. The strongest result was the transition from planning-heavy work into integrated end-to-end user flows.
A major positive outcome was the consistency achieved across layers:
- the same backend supports both web and mobile,
- the same authentication model is used across clients,
- the same core data domains are reflected in all three layers.

Another positive outcome was improved engineering maturity:
- automated test pipelines exist for backend, frontend, and mobile,
- test reports are published as artifacts,
- deployment is connected to the main branch workflow.

At the same time, some requirements should be described carefully:
- some are fully implemented,
- some are only partially implemented,
- some are currently represented more as infrastructure or groundwork than as fully completed user-facing functionality.

In particular, we should avoid overstating:
- forum search,
- direct messaging/contact between requester and helper,
- full offline-first synchronization,
- quantified non-functional guarantees such as performance, scalability, and resource limits.

Our reflection is that this milestone significantly improved system completeness, but future work is still needed to close the gap between implemented core flows and the full requirement set.

---

## D6.2 Deliverables

### List and Status of Deliverables

| Deliverable | Status | Notes |
|---|---|---|
| Django REST backend | ✅ Completed | Authentication, profile/preferences, forum, help requests, help offers, image upload, and hub APIs. |
| React web application | ✅ Completed | Forum, help request/offer flows, profile management, and emergency information pages. |
| Android mobile application | ✅ Completed | Forum, help requests/offers, profile, notifications, and offline emergency information features. |
| Shared JWT-based authentication | ✅ Completed | Consistent across web and mobile with protected routes and token handling. |
| Forum module | ✅ Completed | Post creation, listing, detail, comments, voting, reporting, and hub/global organization. |
| Help request module | ✅ Completed | Create/list/detail/delete/resolve flows, comments, image attachments, and status-transition logic. |
| Help offer module | ✅ Completed | Create/list/filter/delete flows. |
| Profile and preference management | ✅ Completed | Availability, phone, blood type, emergency contact, language, disability, special needs, resources, and expertise fields. |
| Push notification infrastructure (FCM) | ⚠️ Partially Completed | Token registration and targeted notifications exist for help requests and urgent forum events. |
| Offline emergency information on mobile | ✅ Completed | First-aid content, gathering-point map support, and emergency contacts with local persistence. |
| CI pipeline for backend, frontend, and mobile | ✅ Completed | Separate test jobs and report publishing configured in GitHub Actions. |
| CI/CD deployment pipeline | ✅ Completed | Deployment tied to CI success and main-branch workflow. |
| Android APK build workflow | ✅ Completed | On-demand APK generation via GitHub Actions. |
| Direct requester-helper messaging | ❌ Not Completed | Deferred to next milestone. |
| Full offline synchronization / conflict resolution | ❌ Not Completed | Not in scope for this milestone. |

### Reflection

This milestone produced a strong set of deliverables for the core use cases of the project. The most important reflection is that the team delivered real user-facing functionality rather than only mockups or backend stubs.

The backend, web, and mobile layers are now clearly connected and aligned around shared entities and workflows. This is especially visible in authentication, forum, help requests, and profile features.

Therefore, the milestone should be presented as a successful implementation of the core platform backbone with several advanced requirements still open for later milestones.

---

## D6.3 Requirements

### Addressed Requirements

The following requirements from the [Requirements](https://github.com/bounswe/bounswe2026group8/wiki/Requirements) page were addressed in this milestone.

#### Fully / substantially addressed

**User Types (1.1.1)**
- 1.1.1: Standard and expert roles exist and are enforced.
- 1.1.1.1.1: Standard users can list resources they can offer.
- 1.1.1.1.3: Users receive notifications based on role and proximity.
- 1.1.1.2.1: Experts can list expertise fields.

**Sign up & Login (1.1.2)**
- 1.1.2.1 – 1.1.2.6: Account creation, login, JWT-based sessions, logout, cross-platform auth, and validation feedback are all implemented.

**Forum (1.1.3)**
- 1.1.3.1: Users can create and read forum posts.
- 1.1.3.2: Users can upvote and downvote posts.
- 1.1.3.3: Users can comment on posts.
- 1.1.3.6 / 1.1.3.7: Users can view and post in the global forum.
- 1.1.3.8: Users can create hub-scoped posts categorized as standard or urgent.

**Help Requests (1.1.4)**
- 1.1.4.1: Users can create help requests with category, urgency, and description.
- 1.1.4.2: Users can attach images and optional location when creating a help request.
- 1.1.4.3: Users can browse help requests by category.
- 1.1.4.4: Users can view full request details.
- 1.1.4.5: Map/location display exists when coordinates are provided.
- 1.1.4.6: Three statuses are implemented — open, expert responding, resolved.
- 1.1.4.7: Status automatically updates to `expert_responding` when an expert comments.
- 1.1.4.8: Authors can mark their own request as resolved.
- 1.1.4.9: Authors can delete their own help request.
- 1.1.4.10 / 1.1.4.11: Users can comment on help requests; comments are shown chronologically.
- 1.1.4.12: Authors can delete their own comments.
- 1.1.4.13 / 1.1.4.14: Users can create and browse help offers by category.
- 1.1.4.15: Authors can delete their own help offers.
- 1.1.4.16: Push notifications are sent to experts in the same hub when a new help request is created.

**Profile Preferences (1.1.5)**
- 1.1.5.1 – 1.1.5.7: Availability, phone number, blood type, emergency contact, language, disability option, and special needs are all configurable.

**Offline Ready Information (1.1.7)**
- 1.1.7.1: Offline map shows gathering points near the user's last saved location.
- 1.1.7.2: First aid information is accessible without internet.
- 1.1.7.3 / 1.1.7.4: Emergency numbers list with add/remove functionality and direct dialing.

**System Requirements**
- 1.2.1: Secure user data handling through JWT, password hashing, and HTTPS deployment.
- 1.2.2: Offline access to critical hub data via mobile local caching (partially addressed).

#### Partially addressed

- **1.1.1.1.2**: Forum post reporting exists, but a generalized platform-wide content/user reporting system is not fully implemented.
- **1.1.3.4**: Expert/general user filter in the forum is not clearly evidenced as a dedicated implemented filter.
- **1.1.3.5**: Forum search-bar capability is not confirmed as implemented.
- **1.1.6.1**: Direct messaging/contact mechanism between matched requester and helper is not implemented end-to-end.
- **2.x Non-functional requirements**: Supported by design choices and infrastructure, but most are not yet demonstrated with measurement-based evidence.

#### Not claimed as completed in this milestone

- Full direct messaging/contact between matched users.
- Complete offline-first synchronization with automatic conflict resolution.
- Measured performance/scalability/resource guarantees.
- Comprehensive multilingual support.

---

## D6.4 Testing

### D6.4.1 Test Plan & Strategy

The full test plan is documented in the [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group8/wiki/Test-Plan-&-Coverage) wiki page. The strategy is multi-layer and risk-focused, prioritizing flows central to the milestone:

- **Backend unit & integration tests** — Django `TestCase` + DRF `APIClient`, covering authentication, forum behaviors, help request/offer flows, status transitions, permissions, and notification-related logic.
- **Android unit tests** — JUnit 4, covering domain/model logic and helper utilities (vote switching, input validation, status transitions).
- **React unit & integration tests** — Jest + React Testing Library, covering API wrappers, authentication state, and key page/component behavior.
- **Manual / exploratory testing** — Navigation, UI responsiveness, error states, and edge cases on both Android and web, performed by all team members until 07.04.2026, MVP Milestone.

All automated test suites run on every push via the shared GitHub Actions CI pipeline, with separate jobs for backend, web, and Android. Test outputs are published as HTML/XML artifacts and deployment is gated on CI success.

---

### D6.4.2 Test Execution Reports

- **Backend API:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908363184) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385824475)  
- **Web App:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908318932) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385820069)  
- **Mobile App:** [[Link to HTML Report]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/job/70908388553) | [[Link to XML]](https://github.com/bounswe/bounswe2026group8/actions/runs/24283234257/artifacts/6385827047)  

---

### D6.4.3 Impact Analysis

**Coverage:**  
Automated tests provide meaningful coverage of the milestone's critical paths. The backend test suite covers authentication, forum behaviors, help-request/help-offer flows, permissions, and notification-related logic. The frontend tests cover API wrappers, authentication context, and important page-level behavior. The Android test suite covers model and helper logic used by the mobile application. Manual testing covered all core user flows before the demo. While this does not guarantee full end-to-end coverage of every user flow, it gives strong confidence in the core milestone functionality.

**Bug Detection:**  
1. Help requests created on mobile were not appearing in the hub feed — a missing `hub_id` field in the creation payload was identified during manual integration testing and fixed before the demo ([#164](https://github.com/bounswe/bounswe2026group8/issues/164)).
2. The `expert_responding` status was incorrectly triggered when an expert commented on their own help request, and was not reverted when the last expert comment was deleted — both cases caught during manual testing of the help request flow and fixed ([#188](https://github.com/bounswe/bounswe2026group8/issues/188), [#192](https://github.com/bounswe/bounswe2026group8/issues/192)).
3. Deleting comments and posts on mobile produced network errors — identified during mobile manual testing and fixed ([#205](https://github.com/bounswe/bounswe2026group8/issues/205)).
4. Creating a hub-specific post failed on mobile — caught during forum flow testing and fixed ([#213](https://github.com/bounswe/bounswe2026group8/issues/213)).
5. Blood type selection on the mobile profile page was broken — caught during profile feature testing and fixed ([#219](https://github.com/bounswe/bounswe2026group8/issues/219)).

**Readiness:**  
The system is ready for milestone demonstration and review for the implemented scope. All critical user flows passed before the MVP demo: registration and login, forum browsing and posting, help request creation and response, push notification delivery, and offline info access. No high-severity bugs were open at demo time. Readiness should be understood as readiness for the implemented milestone scope. Currently known gaps (limited offline write support, partial mobile test coverage, and some partially addressed requirements) are documented targets for the next milestone.

---

## D6.5 Planning and Team Process

### Description

The team operated with dedicated subgroups, each owning a vertical slice of the product:

- **Authentication subgroup** (Mete Damar, Asya Betül Keskin): login, registration, JWT migration, and profile management across backend, web, and mobile.
- **Forum & Help Requests subgroup** (Barış Öksüz, Ahmet Erdem Bulut): forum feature (web + mobile), help requests feature (backend + web + mobile), and push notifications.
- **Profile & Web Info subgroup** (İrem Önen, Ekin Menken): profile page, web emergency information page, and related frontend work.
- **Offline Features subgroup** (Ahmet Cem Çalık, Ahmet Hamza Çakmak): offline map, gathering points caching, and offline emergency info screens.
- **DevOps** (Barış Öksüz, Ahmet Erdem Bulut): AWS deployment, CI/CD pipeline, Docker, and APK build workflow.

The team followed a branch-based development process supported by GitHub pull requests, automated CI checks, and milestone-driven planning. The process visible from the repository includes:
- feature development on branches,
- integration through pull requests,
- automated checks on pushes and pull requests,
- main-branch deployment after tests pass,
- shared documentation and templates for issue/reporting workflows.

The team’s engineering process during this milestone can be summarized as follows:

1. Requirements were transformed into concrete modules:
   - authentication,
   - forum,
   - help requests/offers,
   - profile/preferences,
   - offline emergency information.

2. The project was developed as a coordinated full-stack system:
   - backend API endpoints were implemented first or in parallel,
   - frontend and mobile clients consumed the same API contract,
   - platform-specific features such as offline mobile emergency support were added where appropriate.

3. Quality assurance was embedded into the workflow:
   - backend, frontend, and Android tests were run in CI,
   - test reports were stored as artifacts,
   - deployment depended on test success.

4. Operational readiness was also improved:
   - Docker and Nginx-based deployment infrastructure exists,
   - the project includes deployment automation to a live server,
   - mobile build automation is present through APK workflow support.


Weekly meetings were held consistently, with async coordination via WhatsApp between sessions. Action items were tracked as GitHub Issues and assigned to individuals. A full integration and bug-fix session was conducted on 07.04.2026 before the demo.

### Evaluation

The subteam structure worked well for parallel development. Workstreams advanced independently without blocking each other for most of the milestone. The strongest aspects of the process were: 
- good separation of concerns between backend, frontend, and mobile,
- visible use of CI for quality control,
- deployment discipline through test gating, 
- evidence of iterative fixes and refinement.

The process also shows a realistic development pattern:
- core features were prioritized first,
- some advanced requirements remained partial,
- infrastructure and testing were improved alongside feature development.

The main coordination overhead was around integration points (API contract between backend and both clients), which was resolved through direct communication and keeping the develop branch stable. The weekly meetings were sufficient and the WhatsApp channel handled time-sensitive decisions.

From an evaluation perspective, the process was successful for delivering a coherent milestone. The main area for improvement is traceability from requirement to implementation completeness. Some requirements in the specification are broader than what is currently implemented, so future milestone reviews would benefit from explicitly tagging each requirement as completed, partial, or deferred earlier in the development cycle.

### Supporting Materials
- [Repository Root](https://github.com/bounswe/bounswe2026group8)
- [Requirements](https://github.com/bounswe/bounswe2026group8/wiki/Requirements)
- [MVP Demo Plan](https://github.com/bounswe/bounswe2026group8/wiki/MVP-Demo-Plan)
- [Live Deployment](https://emergencyhub.duckdns.org/)
- [Postman Collection](https://github.com/bounswe/bounswe2026group8/tree/main/docs/postman)
- [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group8/wiki/Test-Plan-&-Coverage)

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
- [#141](https://github.com/bounswe/bounswe2026group8/pull/141); Forum feature — backend and web frontend implementation.
- [#146](https://github.com/bounswe/bounswe2026group8/pull/146); Forum section added to mobile.
- [#148](https://github.com/bounswe/bounswe2026group8/pull/148); Fix: uploaded web images now shown in mobile.
- [#151](https://github.com/bounswe/bounswe2026group8/pull/151); Push notification for urgent forum posts.
- [#153](https://github.com/bounswe/bounswe2026group8/pull/153); Forum post reporting and deletion.
- [#160](https://github.com/bounswe/bounswe2026group8/pull/160); Fix: hub field normalized per user and hub filtering applied.
- [#163](https://github.com/bounswe/bounswe2026group8/pull/163); My Posts page added to profile; user labels added to posts.
- [#169](https://github.com/bounswe/bounswe2026group8/pull/169); Feature: users can view other users' profiles.
- [#173](https://github.com/bounswe/bounswe2026group8/pull/173); Fix: back navigation after tapping a notification no longer lands on the phone screen.
- [#184](https://github.com/bounswe/bounswe2026group8/pull/184); Deployment setup.
- [#185](https://github.com/bounswe/bounswe2026group8/pull/185); Merge develop into main.
- [#187](https://github.com/bounswe/bounswe2026group8/pull/187); CI: trigger deployment on main branch.
- [#189](https://github.com/bounswe/bounswe2026group8/pull/189); Fix: use BuildConfig for mobile API base URL and fix endpoint paths.
- [#191](https://github.com/bounswe/bounswe2026group8/pull/191); Fix: hub selector behavior and auth error handling.
- [#198](https://github.com/bounswe/bounswe2026group8/pull/198); Offline map optimized with location-based fetching and caching.
- [#226](https://github.com/bounswe/bounswe2026group8/pull/226); Fix: offline deletion revert.
- [#227](https://github.com/bounswe/bounswe2026group8/pull/227); Merge develop into main.

### Tests
- Contributed to shaping and running the milestone test plan coverage effort ([#204](https://github.com/bounswe/bounswe2026group8/issues/204)).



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
- [#137](https://github.com/bounswe/bounswe2026group8/pull/137); Help Requests feature — backend and frontend implementation (umbrella PR).
- [#150](https://github.com/bounswe/bounswe2026group8/pull/150); Help requests section added to mobile (list, detail, creation screens, and help offers).
- [#158](https://github.com/bounswe/bounswe2026group8/pull/158); Image upload for help request creation on web.
- [#165](https://github.com/bounswe/bounswe2026group8/pull/165); Image upload for help request creation on mobile.
- [#166](https://github.com/bounswe/bounswe2026group8/pull/166); Fix: help requests created on mobile now appear in the hub feed.
- [#170](https://github.com/bounswe/bounswe2026group8/pull/170); Help request push notifications (backend + mobile FCM integration).
- [#175](https://github.com/bounswe/bounswe2026group8/pull/175); Allow users to delete their own help requests and comments (all three platforms).
- [#193](https://github.com/bounswe/bounswe2026group8/pull/193); Fix: skip expert_responding transition when expert comments on own request.
- [#194](https://github.com/bounswe/bounswe2026group8/pull/194); Fix: revert status from expert_responding when last expert comment is deleted.
- [#195](https://github.com/bounswe/bounswe2026group8/pull/195); CI: APK build workflow.
- [#209](https://github.com/bounswe/bounswe2026group8/pull/209); Test: test plan coverage.
- [#217](https://github.com/bounswe/bounswe2026group8/pull/217); Fix: update the APK build workflow.
- [#222](https://github.com/bounswe/bounswe2026group8/pull/222); Fix: update deploy files.
- [#224](https://github.com/bounswe/bounswe2026group8/pull/224); Fix: update workflow port address.
- [#229](https://github.com/bounswe/bounswe2026group8/pull/229); Test: update CI pipeline to get test reports and add mobile tests back.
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
- [#16](https://github.com/bounswe/bounswe2026group8/issues/16); The scenario that covers the usage of offline features is written to see the requirements explicitly. (with [@AhmetCemCalik](https://github.com/AhmetCemCalik))

### Pull Requests
- [#183](https://github.com/bounswe/bounswe2026group8/pull/183); offline map feature added to mobile.
- [#210](https://github.com/bounswe/bounswe2026group8/pull/210); offline information features reviewed and merged to develop brach.

### Tests
--

### Additional Information
- When a new assignment is given, the group is informed and discussions regarding decisions that need to be made collectively are initiated via WhatsApp. This is done to ensure timely decision-making, avoid time pressure, maintain clear communication within the group, and support a more organized workflow. Also meeting notes of weeks 2, 6 and 8 were taken.

---

## Ahmet Cem Çalık - Offline Features ([@AhmetCemCalik](https://github.com/AhmetCemCalik) as contributor)

## Responsibilities
- Responsible for all offline information system features on mobile, gathering the information to be used on mobile and online information pages. 

## Main Contributions
- Contributed to offline emergency contact numbers page and emergency checklist page. 
- Implemented a local database for the mobile app to store emergency contact numbers. 
- Made research on emergency information to be submitted on mobile and online information pages.

### Significant Issues (Top 3 per category)

#### Code-Related
- [#87](https://github.com/bounswe/bounswe2026group8/issues/87); Implementing offline map feature and reviewing all offline features with [@Ahmet-Hamza-Cakmak](https://github.com/Ahmet-Hamza-Cakmak) as a subteam.
- [#92](https://github.com/bounswe/bounswe2026group8/issues/92); Implemented functional information pages on mobile. Also implemented the mobile database for storing emergency numbers.

#### Non-Code-Related
- [#14](https://github.com/bounswe/bounswe2026group8/issues/14); Created the requirements page together with [@asyabetulkeskin](https://github.com/asyabetulkeskin).
- [#31](https://github.com/bounswe/bounswe2026group8/issues/31); Created and implemented the skeleton of the Glossary page on project wiki.
- [#16](https://github.com/bounswe/bounswe2026group8/issues/16); The scenario that covers the usage of offline features is written to see the requirements explicitly. (with [@Ahmet-Hamza-Cakmak](https://github.com/Ahmet-Hamza-Cakmak))

### Pull Requests
- [#197](https://github.com/bounswe/bounswe2026group8/pull/197); Implemented the skeleton structure of offline features.
- [#210](https://github.com/bounswe/bounswe2026group8/pull/210); Solidified the offline features, reimplemented some of the core functionalities to be consistent with the rest of the system.

### Tests
- Conducted manual testing on offline features on mobile, tested coherency with other mobile features and possible bugs.

### Additional Information:
- In addition to coding, helped with requirements and scenarios.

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

- [#140](https://github.com/bounswe/bounswe2026group8/pull/140); Added mobile landing offline entry point and web password visibility toggle.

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
- [#202](https://github.com/bounswe/bounswe2026group8/pull/202); Implement back button for offline information page on mobile.
- [#206](https://github.com/bounswe/bounswe2026group8/pull/206); Fixed the bug encountered in mobile which gives network errors for deleting comments 
- [#215](https://github.com/bounswe/bounswe2026group8/pull/215); Fixed the bug encountered in mobile while creating a post for a specific hub.
- [#220](https://github.com/bounswe/bounswe2026group8/pull/220); Merge develop branch into main.
### Tests
- Performed manual testing for mobile, frontend, and backend for all features. 

### Additional Information
- Contributed as the leader of the group in the meetings. Moderated most of the meetings.
- Contributed in most of the design decisions.
- Contributed in all of the pre-implementation tasks.

---

## İrem Önen (Profile Page Subgroup with ([@ekinmenken](https://github.com/ekinmenken)))

### Responsibilities

- Define and implement database models:
  - Profile (linked to user, includes user type)
  - Expertise (for expert users only)
  - Resource (for all users)
- Implement backend logic for:
  - Viewing user profiles
  - Adding and listing resources
  - Adding and listing expertises (restricted to expert users)
- Enforce role-based constraints (expert vs standard user)
- Integrate with existing authentication system
- Design web page and mobile section of the profile page 

### Main Contributions

- Implemented backend logic for viewing and editing user profiles
- Created the database tables that are related to the user, their resources, and expertises
- Decided on the design of the profile section on the web and on the mobile application
- Implemented an "Emergency Information" page on the web frontend that displays nearby emergency facilities (hospitals, assembly points, shelters, fire stations, police stations) within a configurable radius of the user's location

### Significant Issues (Top 3 per category)

#### Code-Related
- [#96](https://github.com/bounswe/bounswe2026group8/issues/96); Implement the backend logic for the user profile page
- [#100](https://github.com/bounswe/bounswe2026group8/issues/100); Profile page frontend implementation
- [#107](https://github.com/bounswe/bounswe2026group8/issues/107); Profile page mobile implementation
- [#211](https://github.com/bounswe/bounswe2026group8/issues/211); Emergency info web page frontend implementation 

#### Non-Code-Related
- [#88](https://github.com/bounswe/bounswe2026group8/issues/88); Discussed the needs and the content of the profile page

### Pull Request

- [#157](https://github.com/bounswe/bounswe2026group8/pull/157) ; Profile page backend logic, web page implementation 
- [#174](https://github.com/bounswe/bounswe2026group8/pull/174); Profile page mobile implementation 
- [#221](https://github.com/bounswe/bounswe2026group8/pull/221); Emergency checklist web page implementation
- [#214](https://github.com/bounswe/bounswe2026group8/pull/214); Emergency map web page implementation

## Ekin Menken - Profile Page Subgroup with [@iremonen](https://github.com/iremonen) ([@ekinmenken](https://github.com/ekinmenken))

### Responsibilities
- Co-designed and implemented relational database models, including Profile (linked to user), Expertise (for expert roles), and Resource entities.
- Developed backend logic to handle user profile viewing, resource management, and expertise listing.
- Implemented role-based access control (RBAC) to enforce constraints between expert and standard user accounts.
- Collaborated on the architectural design and UI flow for the profile section across both web and mobile platforms.
- Integrated the profile management services with the existing authentication and security framework.

### Main Contributions
- Engineered the backend services necessary for retrieving and updating user profile data.
- Established the database schema and tables governing the relationships between users, their resources, and specialized expertises.
- Contributed to the final design and layout decisions for the profile section on the web and the Kotlin-based mobile application.
- Developed the "Emergency Information" web interface, implementing a feature to locate nearby hospitals, shelters, and fire stations within a user-defined radius.

### Significant Issues (Top 3 per category)

#### Code-Related
- [#96](https://github.com/bounswe/bounswe2026group8/issues/96); Implementation of backend logic for user profile management.
- [#100](https://github.com/bounswe/bounswe2026group8/issues/100); Frontend development of the profile page for the web application.
- [#107](https://github.com/bounswe/bounswe2026group8/issues/107); Mobile implementation of the profile page in Kotlin.

#### Non-Code-Related
- [#88](https://github.com/bounswe/bounswe2026group8/issues/88); Requirement gathering and content discussion for the profile subgroup.

### Pull Requests
- [#157](https://github.com/bounswe/bounswe2026group8/pull/157)
- [#174](https://github.com/bounswe/bounswe2026group8/pull/174)
- [#221](https://github.com/bounswe/bounswe2026group8/pull/221)
- [#214](https://github.com/bounswe/bounswe2026group8/pull/214)

