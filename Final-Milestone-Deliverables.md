# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** Group 8  
**Project Name:** Neighborhood Emergency Preparedness Hub  

---

## 1. Meeting Notes

- [Weekly Meeting 1 (15.02.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-1)
- [Weekly Meeting 2 (23.02.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-2-(23.02.2026))
- [Weekly Meeting 3 (03.03.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-3-(03.03.2026))
- [Weekly Meeting 4 (11.03.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-4-(11.03.2026))
- [Weekly Meeting 5 (16.03.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-5-(16.03.2026))
- [Weekly Meeting 6 (23.03.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-6-(23.03.2026))
- [Weekly Meeting 7 (30.03.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-7-(30.03.2026))
- [Weekly Meeting 8 (06.04.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-8-(06.04.2026))
- [Weekly Meeting 9 (15.04.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-9-(15.04.2026))
- [Weekly Meeting 10 (29.04.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-10-(29.04.2026))
- [Weekly Meeting 11 (06.05.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-11-(06.05.2026))
- [Weekly Meeting 12 (11.05.2026)](https://github.com/bounswe/bounswe2026group8/wiki/Weekly-Meeting-12-(11.05.2026))

---

## 2. Project Documentation

- **Final SRS:** [Link to SRS]
- **Final Design:** [Link to UML Diagrams]
- **Deployed Web App:** [Link to deployed web app]
- **Mobile Release:** [Link to GitHub Release with `.apk`]

---

## 3. Project Review

### Executive Summary

1. **Project Status Summary:**  
   The project reached its final milestone with the main web, backend, and mobile components implemented. The system provides core disaster-preparedness features such as user authentication, forum posts, help requests, help offers, expert/general user distinction, and offline-oriented mobile access.

2. **Deliverable Status:**  
   The final deliverables include the deployed web application, backend API, mobile APK release, final SRS, design diagrams, test reports, and project documentation.

3. **Final Release Notes:**  
   The final release includes authentication flows, forum functionality, help request and help offer workflows, notification-related features, localization improvements, and mobile support for key emergency hub features.

4. **Process Improvements:**  
   Throughout the project, the team improved its Git workflow, issue/PR tracking, subgroup coordination, documentation quality, and testing practices.

5. **Final Milestone Demo Reflections:**  
   The demo showed that the main user flows are functional across the project components. It also helped the team identify areas that could be polished further, especially in UI consistency, mobile feature completeness, and final deployment stability.

6. **What Could Have Been Done Differently:**  
   The team could have started integration and cross-platform testing earlier. More frequent synchronization between backend, frontend, and mobile subgroups would also have reduced last-minute compatibility issues.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|---|---|---|
| Ahmet Erdem Bulut | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Ahmet Hamza Çakmak | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Ahmet Cem Çalık | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Mete Damar | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Asya Betül Keskin | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Ekin Menken | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| Barış Öksüz | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| İrem Önen | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |

---

### 4.2 Status of Requirements

- **Completed:**
  - 1.1.1: The system supports two main user roles, standard users and experts, with role-specific behavior.
  - 1.1.1.1.1: Standard users can list resources they can offer through the resource/profile functionality.
  - 1.1.1.1.2: Users can report inappropriate or harmful forum content through the report mechanism.
  - 1.1.1.2.1: Expert users can list and manage their expertise fields.
  - 1.1.2.1: Users can register with unique email addresses.
  - 1.1.2.2: Users can log in using email and password.
  - 1.1.2.3: Token-based authentication is implemented for user sessions.
  - 1.1.2.4: Users can log out securely.
  - 1.1.2.5: Authentication is integrated across both web and mobile clients.
  - 1.1.2.6: Authentication forms provide validation and error feedback.
  - 1.1.3.1: Users can create and read forum posts.
  - 1.1.3.2: Users can upvote and downvote forum posts.
  - 1.1.3.3: Users can comment on forum posts.
  - 1.1.3.4: Forum posts can be filtered based on user/post type, including expert-related filtering.
  - 1.1.3.5: Forum search functionality is implemented.
  - 1.1.3.6: Users can view global forum posts.
  - 1.1.3.7: Users can create global forum posts.
  - 1.1.3.8: Users can create hub-based standard or urgent forum posts.
  - 1.1.4.1: Users can create help requests with category, urgency level, title, and description.
  - 1.1.4.2: Help requests support image attachments and optional location information.
  - 1.1.4.3: Users can browse help requests filtered by category.
  - 1.1.4.4: Help request detail pages show request information, author information, images, status, and creation time.
  - 1.1.4.5: Help request locations can be displayed on an interactive map when coordinates are available.
  - 1.1.4.6: Help requests support open, expert responding, and resolved statuses.
  - 1.1.4.7: Expert interaction can update a help request toward expert responding status.
  - 1.1.4.8: The author of a help request can mark it as resolved.
  - 1.1.4.9: The author of a help request can delete it.
  - 1.1.4.10: Users can comment on help requests.
  - 1.1.4.11: Help request comments are displayed in chronological order.
  - 1.1.4.12: Comment authors can delete their own help request comments.
  - 1.1.4.13: Users can create help offers with category, skill/resource, description, and availability.
  - 1.1.4.14: Users can browse help offers filtered by category.
  - 1.1.4.15: Help offer authors can delete their own offers.
  - 1.1.4.16: Push notification support for new help requests is implemented using FCM targeting experts in the relevant hub.
  - 1.1.5.1: Users can set their availability status.
  - 1.1.5.2: Users can set their phone number.
  - 1.1.5.3: Users can set their blood type.
  - 1.1.5.4: Users can set emergency contact information and emergency contact phone number.
  - 1.1.5.5: Users can set language preferences.
  - 1.1.5.6: Users can set disability-related information.
  - 1.1.5.7: Users can state special needs.
  - 1.1.7.1: The mobile app supports map-based emergency/gathering point information using the user’s location when available.
  - 1.1.7.2: The mobile app provides offline emergency/first-aid information.
  - 1.1.7.3: The mobile app provides emergency numbers and allows users to add or remove custom emergency contact labels.
  - 1.1.7.4: Emergency number labels can direct the user to the phone call flow.
  - 1.2.1: User data is stored through the backend database and protected through authentication and authorization mechanisms.
  - 1.2.2: Offline access to critical hub/emergency data is partially supported through mobile offline features.
  - 2.3.1: Offline-created mesh messages/posts are stored locally and synchronized when connectivity returns.
  - 2.5.3: Role-based access control is implemented for standard users, experts, moderators, verification coordinators, and admins.
  - 2.7.1: Multi-language UI support is implemented with localized resources for supported languages.
  - 2.7.2: Offline-related mobile screens provide visible entry points and status for offline functionality.

- **In Progress:**
  - 1.1.1.1.3: Role-based notifications are implemented, but proximity-based notification behavior may still need final verification.
  - 1.1.6.1: A direct messaging/contact mechanism is partially covered through help request comments, expert assignment, and public profile/contact information, but a full matched-user messaging flow is not fully finalized.
  - 2.1.1: The project has mobile/web implementations, but the 3-second first interactive screen requirement needs performance testing before being marked complete.
  - 2.1.2: Background synchronization exists for offline/mesh features, but CPU usage below 20% still needs measurement.
  - 2.1.3: Background operations are implemented asynchronously, but responsiveness should be validated through testing.
  - 2.2.1: Degraded/offline mode exists for critical mobile features, but full degraded-mode coverage should still be tested.
  - 2.2.2: Synchronization exists, but exponential backoff behavior should be verified or completed.
  - 2.2.3: Local persistence exists for offline features, but crash recovery should be tested before final completion.
  - 2.2.4: Local storage reduces risk of data loss during temporary network failures, but full failure-case coverage should be validated.
  - 2.3.2: Offline data uses timestamps/local persistence, but deterministic conflict resolution should be explicitly finalized and documented.
  - 2.3.3: Backend synchronization exists, but consistency between local device storage and backend state should be tested more thoroughly.
  - 2.5.1: The deployed system uses HTTPS/TLS, but this should be verified in the final deployment environment.
  - 2.5.2: Sensitive data is protected by backend authentication, but explicit encryption-at-rest coverage should be reviewed.
  - 2.5.4: Privacy settings and public-profile visibility controls exist, but full data-minimization review is still needed.
  - 2.6.1: The app avoids unnecessary polling in several flows, but background network usage should be measured.
  - 2.6.3: Local storage is used for offline data, but the 100MB limit and cache-purge controls should be tested/finalized.
  - 2.8.1: Emergency-critical flows are available in mobile/offline sections, but degraded-condition usability should be acceptance tested.
  - 2.8.2: Emergency-related entities include timestamps, but clock-drift handling while offline needs explicit verification.
  - 2.9.1: The app is designed for Android mobile usage, but low-end 2GB RAM compatibility should be tested.
  - 2.9.2: Core flows are expected to work under constrained network conditions, but high-latency/packet-loss behavior should be tested.

- **Not Started:**
  - 2.4.1: Scalability to at least 1,000 registered users per neighborhood hub has not been proven with load testing.
  - 2.4.2: Support for at least 500 concurrent users per hub has not been proven with load testing.
  - 2.4.3: Support for at least 5,000 concurrent users across all hubs has not been proven with load testing.
  - 2.4.4: 5× burst traffic tolerance has not been verified through stress testing.
  - 2.4.5: Graceful degradation under extreme load has not been verified through stress testing.
  - 2.5.5: A dedicated Privacy in Crisis mode is not clearly implemented as a separate feature.
  - 2.6.2: A dedicated Low Power Mode for reducing GPS usage, background processing, animations, and sync frequency is not clearly implemented as a separate feature.

---

### 4.3 API Endpoints

#### API Documentation

- [Link to live API documentation]

---

#### Sample Usage Scenarios

### Scenario 1: User Registration

- **Endpoint:** `POST /api/auth/register/`

- **Scenario Description:**  
  A new user creates an account by providing the required registration information.

- **The Request:**

```bash
curl -X POST "https://emergencyhub.duckdns.org/api/auth/register/" \
-H "Content-Type: application/json" \
-d '{
  "email": "user@example.com",
  "username": "exampleuser",
  "password": "ExamplePassword123"
}'
```
## 5. Individual Contributions

### 5.1 [Team Member Name]

#### Responsibilities

- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

#### Main Contributions

- [Contribution 1]
- [Contribution 2]
- [Contribution 3]

#### Significant Issues

##### Code-Related Issues

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

##### Non-Code-Related Issues

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

#### Pull Requests

- **PR #[ID]: [PR Title]**  
  [Brief explanation]  
  **Conflict Resolution:** [No conflict occurred / Explain how the conflict was resolved]

- **PR #[ID]: [PR Title]**  
  [Brief explanation]  
  **Conflict Resolution:** [No conflict occurred / Explain how the conflict was resolved]

- **PR #[ID]: [PR Title]**  
  [Brief explanation]  
  **Conflict Resolution:** [No conflict occurred / Explain how the conflict was resolved]

#### AI Transparency & Documentation

##### Tool Summary

1. **[Tool Name]**  
   [How the tool was used]

2. **[Tool Name]**  
   [How the tool was used]

3. **[Tool Name]**  
   [How the tool was used]

##### Prompts

- [Link to prompts stored in the GitHub Wiki]

#### Individual Testing Efforts

1. **[Test Name / Commit #ID]**  
   [Brief explanation]

2. **[Test Name / Commit #ID]**  
   [Brief explanation]

3. **[Test Name / Commit #ID]**  
   [Brief explanation]

#### Additional Information

- [Additional notes, if any]

---

### 5.2 [Team Member Name]

#### Responsibilities

- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

#### Main Contributions

- [Contribution 1]
- [Contribution 2]
- [Contribution 3]

#### Significant Issues

##### Code-Related Issues

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

##### Non-Code-Related Issues

- **Issue #[ID]: [Issue Title]**  
  [Brief explanation]

#### Pull Requests

- **PR #[ID]: [PR Title]**  
  [Brief explanation]  
  **Conflict Resolution:** [No conflict occurred / Explain how the conflict was resolved]

#### AI Transparency & Documentation

##### Tool Summary

1. **[Tool Name]**  
   [How the tool was used]

##### Prompts

- [Link to prompts stored in the GitHub Wiki]

#### Individual Testing Efforts

1. **[Test Name / Commit #ID]**  
   [Brief explanation]

#### Additional Information

- [Additional notes, if any]

---

## 6. Final Software Release & Setup

### Release Information

- **Release Tag:** `final-milestone`
- **Release Link:** [Link to GitHub Release]
- **Live Deployment:** [Link to deployed web application]
- **Mobile APK:** [Link to APK file / GitHub Release asset]

---
