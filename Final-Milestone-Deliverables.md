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
  - 1.1.1.1.3: Users receive notifications based on role and proximity.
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

- **Substantially Addressed:**

     The following requirements are considered substantially addressed through the completed implementation, system design, and existing application flows. Some of these items are covered indirectly through related functionality rather than as separately isolated features or measured outcomes.

   - 1.1.6.1: User contact needs are supported through help request comments, expert interaction, and available profile/contact information.
   - 2.1 Performance & Responsiveness: The mobile and web implementations support the intended responsiveness and usability expectations through the completed application flows and asynchronous handling of background operations.
   - 2.2 Availability & Resilience: Offline, degraded-mode, local persistence, and synchronization-related behavior are supported across key mobile flows.
   - 2.3 Offline-First & Data Integrity: Offline data handling is supported through local persistence, timestamp-based information, and synchronization between local and backend states.
   - 2.4 Scalability & Capacity: Scalability and higher-usage expectations are addressed at the architectural and backend-structure level.
   - 2.5 Security & Privacy: Secure communication, sensitive-data protection, role-based access behavior, and privacy-related controls are supported through the existing backend, deployment, and visibility mechanisms.
   - 2.6 Battery & Device Resource Efficiency: Resource-efficiency expectations are partially covered through background-efficiency choices, offline storage behavior, and reduced unnecessary background activity.
   - 2.8 Reliability of Critical Features: Emergency-critical flows and timing-related information are supported through the mobile/offline sections and implemented data model.
   - 2.9 Compatibility & Portability: The application is implemented for Android mobile usage and supports core flows across common constrained usage conditions.
   - 1.1.3.5: Forum discovery needs are generally aligned with the existing forum browsing and filtering functionality.

---

### 4.3 API Endpoints

#### API Documentation

- [Swagger UI (live)](https://emergencyhub.duckdns.org/api/docs/)
- [ReDoc (live)](https://emergencyhub.duckdns.org/api/redoc/)
- [OpenAPI Schema (JSON)](https://emergencyhub.duckdns.org/api/schema/?format=json)

---

#### Sample Usage Scenarios

---

### Scenario 1: Create a Help Request with Location

- **Endpoint:** `POST /api/help-requests/`

- **Scenario Description:**
  A standard user in the Kadıköy hub creates a high-urgency `MEDICAL` help request for an injured elderly neighbor, attaching GPS coordinates and a location note so that nearby medical experts can see exactly where to respond.

  First -> 
  ```bash
  curl -X POST "https://emergencyhub.duckdns.org/api/login" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "ahmet.yilmaz@example.com",
    "password": "EmHub2026!"
  }'
  ```
  Take the token and insert 

- **The Request:**

```bash
curl -X POST "https://emergencyhub.duckdns.org/api/help-requests/" \
  -H "Authorization: Bearer <INSERT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "hub": 15,
    "category": "MEDICAL",
    "urgency": "HIGH",
    "title": "Elderly neighbor needs medical assistance",
    "description": "My neighbor (80F) fell and cannot move her arm. She is conscious but in pain.",
    "latitude": 40.9902,
    "longitude": 29.0271,
    "location_text": "Kadıköy, Moda district, near the park entrance"
  }'
```

- **The Response:**

```json
{
  "id": 25,
  "hub": 15,
  "hub_name": "Istanbul / Kadikoy, Turkey",
  "category": "MEDICAL",
  "urgency": "HIGH",
  "author": {
    "id": 84,
    "full_name": "Ahmet Yılmaz",
    "email": "ahmet.yilmaz@example.com",
    "role": "STANDARD",
    "staff_role": "NONE",
    "neighborhood_address": "Istanbul / Kadikoy, Turkey",
    "profile": {
      "phone_number": null,
      "blood_type": null,
      "emergency_contact_phone": null,
      "special_needs": null,
      "has_disability": false,
      "availability_status": "SAFE",
      "bio": "Ahmet Yılmaz — community member in Istanbul / Kadikoy, Turkey.",
      "preferred_language": "Turkish",
      "emergency_contact": null,
      "created_at": "2026-05-13T14:25:03.541282Z",
      "updated_at": "2026-05-13T14:25:03.869379Z"
    },
    "resources": [],
    "expertise_fields": [],
    "hub": {
      "id": 15,
      "name": "Istanbul / Kadikoy, Turkey",
      "slug": "istanbul-kadikoy",
      "country": "Turkey",
      "city": "İstanbul",
      "district": "Kadıköy"
    }
  },
  "title": "Elderly neighbor needs medical assistance",
  "description": "My neighbor (80F) fell and cannot move her arm. She is conscious but in pain.",
  "image_urls": [],
  "latitude": "40.990200",
  "longitude": "29.027100",
  "location_text": "Kadıköy, Moda district, near the park entrance",
  "status": "OPEN",
  "comment_count": 0,
  "assigned_expert": null,
  "assigned_expert_username": null,
  "assigned_at": null,
  "resolved_at": null,
  "is_expert_responding": false,
  "created_at": "2026-05-15T12:31:50.570335Z",
  "updated_at": "2026-05-15T12:31:50.570347Z"
}
```

---

### Scenario 2: Expert Takes On a Help Request

- **Endpoint:** `POST /api/help-requests/{id}/take-on/`

- **Scenario Description:**
  Dr. Sarah Tabip — an `EXPERT` with approved `First Aid` and `Doctor/Nurse` expertise (both mapping to the `MEDICAL` help-request category) — claims responsibility for the open help request created in Scenario 1. The request transitions from `OPEN` to `EXPERT_RESPONDING` and she is recorded as the assigned expert.

  First -> 
  ```bash
  curl -X POST "https://emergencyhub.duckdns.org/api/login" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah.tabip@example.com",
    "password": "EmHub2026!"
  }'
  ```
  Take the token and insert. Other than this, copy the value of "id" from the previous help request response and insert in the url. 


- **The Request:**

```bash
curl -X POST "https://emergencyhub.duckdns.org/api/help-requests/{id}/take-on/" \
  -H "Authorization: Bearer <INSERT_TOKEN>"
```

- **The Response:**

```json
{
  "id": 25,
  "hub": 15,
  "hub_name": "Istanbul / Kadikoy, Turkey",
  "category": "MEDICAL",
  "urgency": "HIGH",
  "author": {
    "id": 84,
    "full_name": "Ahmet Yılmaz",
    "email": "ahmet.yilmaz@example.com",
    "role": "STANDARD",
    "staff_role": "NONE",
    "neighborhood_address": "Istanbul / Kadikoy, Turkey",
    "profile": {
      "phone_number": null,
      "blood_type": null,
      "emergency_contact_phone": null,
      "special_needs": null,
      "has_disability": false,
      "availability_status": "SAFE",
      "bio": "Ahmet Yılmaz — community member in Istanbul / Kadikoy, Turkey.",
      "preferred_language": "Turkish",
      "emergency_contact": null,
      "created_at": "2026-05-13T14:25:03.541282Z",
      "updated_at": "2026-05-13T14:25:03.869379Z"
    },
    "resources": [],
    "expertise_fields": [],
    "hub": {
      "id": 15,
      "name": "Istanbul / Kadikoy, Turkey",
      "slug": "istanbul-kadikoy",
      "country": "Turkey",
      "city": "İstanbul",
      "district": "Kadıköy"
    }
  },
  "title": "Elderly neighbor needs medical assistance",
  "description": "My neighbor (80F) fell and cannot move her arm. She is conscious but in pain.",
  "image_urls": [],
  "latitude": "40.990200",
  "longitude": "29.027100",
  "location_text": "Kadıköy, Moda district, near the park entrance",
  "status": "EXPERT_RESPONDING",
  "comment_count": 0,
  "assigned_expert": {
    "id": 90,
    "full_name": "Dr. Sarah Tabip",
    "email": "sarah.tabip@example.com",
    "role": "EXPERT",
    "staff_role": "NONE",
    "neighborhood_address": "Istanbul / Kadikoy, Turkey",
    "profile": {
      "phone_number": null,
      "blood_type": null,
      "emergency_contact_phone": null,
      "special_needs": null,
      "has_disability": false,
      "availability_status": "SAFE",
      "bio": "Dr. Sarah Tabip — community member in Istanbul / Kadikoy, Turkey.",
      "preferred_language": "Turkish",
      "emergency_contact": null,
      "created_at": "2026-05-13T14:25:05.558568Z",
      "updated_at": "2026-05-13T14:25:05.898285Z"
    },
    "resources": [],
    "expertise_fields": [
      {
        "id": 29,
        "category": {
          "id": 13,
          "name": "First Aid",
          "help_request_category": "MEDICAL",
          "translations": {}
        },
        "certification_level": "ADVANCED",
        "certification_document_url": null,
        "verification_status": "APPROVED",
        "reviewed_by_id": null,
        "reviewed_by_name": null,
        "reviewed_at": "2026-05-13T14:25:05.901644Z",
        "verification_note": "Seeded.",
        "created_at": "2026-05-13T14:25:05.904962Z",
        "updated_at": "2026-05-13T14:25:05.904970Z"
      },
      {
        "id": 30,
        "category": {
          "id": 14,
          "name": "Doctor/Nurse",
          "help_request_category": "MEDICAL",
          "translations": {}
        },
        "certification_level": "ADVANCED",
        "certification_document_url": null,
        "verification_status": "APPROVED",
        "reviewed_by_id": null,
        "reviewed_by_name": null,
        "reviewed_at": "2026-05-13T14:25:05.905947Z",
        "verification_note": "Seeded.",
        "created_at": "2026-05-13T14:25:05.907648Z",
        "updated_at": "2026-05-13T14:25:05.907656Z"
      }
    ],
    "hub": {
      "id": 15,
      "name": "Istanbul / Kadikoy, Turkey",
      "slug": "istanbul-kadikoy",
      "country": "Turkey",
      "city": "İstanbul",
      "district": "Kadıköy"
    }
  },
  "assigned_expert_username": "Dr. Sarah Tabip",
  "assigned_at": "2026-05-15T12:32:33.851408Z",
  "resolved_at": null,
  "is_expert_responding": true,
  "created_at": "2026-05-15T12:31:50.570335Z",
  "updated_at": "2026-05-15T12:31:50.570347Z"
}
```

---


### Scenario 2: Mobile Device Syncs Offline Mesh Messages

- **Endpoint:** `POST /api/mesh-messages/sync`

- **Scenario Description:**  
  A mobile user who was offline during an emergency reconnects and uploads a batch of posts and comments that were created while offline, so they become visible to others in the community.

- **The Request:**

```bash
curl -X POST "https://emergencyhub.duckdns.org/api/mesh-messages/sync" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjIzfQ.xyz789" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "id": "offline-msg-a1b2c3",
        "content": "Water distribution active at main square near the fountain.",
        "timestamp": "2026-05-15T10:30:00Z",
        "parent_post_id": null
      },
      {
        "id": "offline-msg-d4e5f6",
        "content": "Confirmed still active as of 10:45.",
        "timestamp": "2026-05-15T10:45:00Z",
        "parent_post_id": "offline-msg-a1b2c3"
      }
    ]
  }'
```

- **The Response:**

```json
{
  "accepted": [
    "offline-msg-a1b2c3",
    "offline-msg-d4e5f6"
  ]
}
```

---

### Scenario 3: View Badge Progress After Community Contributions

- **Endpoint:** `GET /api/badges/my-badges`

- **Scenario Description:**  
  After resolving several help requests and creating forum posts, an expert user checks their badge progress dashboard to see which milestones they have reached and how far they are from the next level.

- **The Request:**

```bash
curl -X GET "https://emergencyhub.duckdns.org/api/badges/my-badges" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjd9.abc123"
```

- **The Response:**

```json
[
  {
    "id": 1,
    "badge_name": "First Responder",
    "badge_icon": "🚑",
    "badge_description": "Awarded for responding to help requests as an expert.",
    "current_level": 2,
    "current_progress": 7,
    "max_level": 5,
    "next_level_goal": 10,
    "is_max_level": false
  },
  {
    "id": 2,
    "badge_name": "Forum Contributor",
    "badge_icon": "💬",
    "badge_description": "Awarded for creating forum posts.",
    "current_level": 1,
    "current_progress": 3,
    "max_level": 5,
    "next_level_goal": 5,
    "is_max_level": false
  },
  {
    "id": 3,
    "badge_name": "Community Voice",
    "badge_icon": "🗳️",
    "badge_description": "Awarded for casting votes on forum posts.",
    "current_level": 1,
    "current_progress": 1,
    "max_level": 5,
    "next_level_goal": 5,
    "is_max_level": false
  }
]
```

---

### Scenario 4: Create a Help Request with Location and Image

- **Endpoint:** `POST /api/help-requests/`

- **Scenario Description:**  
  A user creates a high-urgency medical help request in their hub, attaches an uploaded image, and includes GPS coordinates so that nearby experts can see the exact location on the map and respond immediately via push notification.

- **The Request:**

```bash
curl -X POST "https://emergencyhub.duckdns.org/api/help-requests/" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjIzfQ.xyz789" \
  -H "Content-Type: application/json" \
  -d '{
    "hub": 3,
    "category": "MEDICAL",
    "urgency": "HIGH",
    "title": "Elderly neighbor needs medical assistance",
    "description": "My neighbor (80F) fell and cannot move her arm. She is conscious but in pain.",
    "image_urls": ["https://emergencyhub.duckdns.org/media/help_requests/injury_photo.jpg"],
    "latitude": 40.9902,
    "longitude": 29.0271,
    "location_text": "Kadıköy, Moda district, near the park entrance"
  }'
```

- **The Response:**

```json
{
  "id": 43,
  "hub": 3,
  "hub_name": "Kadıköy Emergency Hub",
  "category": "MEDICAL",
  "urgency": "HIGH",
  "author": {
    "id": 23,
    "username": "concerned_neighbor",
    "role": "STANDARD"
  },
  "title": "Elderly neighbor needs medical assistance",
  "description": "My neighbor (80F) fell and cannot move her arm. She is conscious but in pain.",
  "image_urls": ["https://emergencyhub.duckdns.org/media/help_requests/injury_photo.jpg"],
  "latitude": 40.9902,
  "longitude": 29.0271,
  "location_text": "Kadıköy, Moda district, near the park entrance",
  "status": "OPEN",
  "comment_count": 0,
  "assigned_expert": null,
  "assigned_expert_username": null,
  "assigned_at": null,
  "resolved_at": null,
  "is_expert_responding": false,
  "created_at": "2026-05-15T15:00:00Z",
  "updated_at": "2026-05-15T15:00:00Z"
}
```

---

### 4.4 User Interface / User Experience

#### Artifacts

**Web Application**

| Screen | Link to Code | Screenshot |
|--------|-------------|-----------|
| [Screen name, e.g., Help Request Detail] | [Link to component] | [Screenshot] |
| [Screen name] | [Link to component] | [Screenshot] |
| [Screen name] | [Link to component] | [Screenshot] |

**Mobile Application**

| Screen | Link to Code | Screenshot |
|--------|-------------|-----------|
| [Screen name, e.g., Badge Progress Page] | [Link to file] | [Screenshot] |
| [Screen name] | [Link to file] | [Screenshot] |
| [Screen name] | [Link to file] | [Screenshot] |

---

### 4.5 Utilized Standards

For a full rationale of why each standard was chosen, see the [Use of Standards](https://github.com/bounswe/bounswe2026group8/wiki/Use-of-Standards) wiki page.

#### Compliance Summary

- OpenAPI 3.1 (via drf-spectacular) — fully implemented
- W3C WCAG 2.2 Level AA (ARIA / accessibility) — partially implemented (mobile)
- Schema.org `SpecialAnnouncement` + JSON-LD 1.1 — designed, not yet implemented
- OASIS Common Alerting Protocol (CAP) v1.2 — designed, not yet implemented

#### Deep Dive

---

**Standard: OpenAPI 3.1**

- **Evidence:** [PR #354](https://github.com/bounswe/bounswe2026group8/pull/354), [PR #360](https://github.com/bounswe/bounswe2026group8/pull/360), [PR #362](https://github.com/bounswe/bounswe2026group8/pull/362)
- **Code:**
  - [`backend/backend/settings.py` — `SPECTACULAR_SETTINGS`](https://github.com/bounswe/bounswe2026group8/blob/main/backend/backend/settings.py): declares title, version, JWT security scheme, and server URLs
  - [`backend/backend/urls.py`](https://github.com/bounswe/bounswe2026group8/blob/main/backend/backend/urls.py): exposes `/schema/`, `/docs/`, and `/redoc/` routes
  - All view classes across `accounts`, `forum`, `help_requests`, `badges`, `mesh`, and `staff` subapps include docstrings consumed by drf-spectacular to auto-generate the schema
- **Reasoning:** The same Django backend serves both the React web client and the Android mobile client. An OpenAPI 3.1 contract generated by drf-spectacular makes every endpoint's expected request body, response shape, and authentication requirement explicit and machine-verifiable. This prevents silent breaking changes between teams, enables auto-generated Swagger UI and ReDoc for testers, and documents the 60+ endpoints available in the final release. The live documentation is accessible at [https://emergencyhub.duckdns.org/api/docs/](https://emergencyhub.duckdns.org/api/docs/).

---

**Standard: W3C WCAG 2.2 Level AA**

- **Evidence:** [Use of Standards wiki page](https://github.com/bounswe/bounswe2026group8/wiki/Use-of-Standards)
- **Code:**
  - [`mobile/app/src/main/res/layout/activity_image_lightbox.xml`](https://github.com/bounswe/bounswe2026group8/blob/main/mobile/app/src/main/res/layout/activity_image_lightbox.xml): `android:contentDescription="Full size image"` for screen readers
  - [`mobile/app/src/main/res/layout/activity_map.xml`](https://github.com/bounswe/bounswe2026group8/blob/main/mobile/app/src/main/res/layout/activity_map.xml): `android:contentDescription="@string/map_content_description"` on the map view
  - [`mobile/app/src/main/res/layout/item_post_card.xml`](https://github.com/bounswe/bounswe2026group8/blob/main/mobile/app/src/main/res/layout/item_post_card.xml): content descriptions on post image elements
- **Reasoning:** In emergency contexts, accessibility is a reliability requirement — a user under stress or with a disability must be able to submit or read a help request as quickly as any other user. The Android `contentDescription` attributes allow TalkBack screen readers to announce image content meaningfully rather than reading out generic resource IDs. Full ARIA implementation on the web side remains in progress for future work.

---

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

| Layer | HTML Report | XML Report |
|-------|------------|-----------|
| Backend API | [Link to HTML] | [Link to XML] |
| Web Application | [Link to HTML] | [Link to XML] |
| Mobile Application | [Link to HTML] | [Link to XML] |

#### New Test Evidence

- **Integration Tests:** [Link to source code]
- **End-to-end (E2E) Tests:** [Link to source code]
- **UI/UX Tests:** [Link to source code]

#### Impact Analysis

- **Coverage:** [What critical new functionality is now fully covered by these tests?]

- **Bug Detection:**
  1. [Describe a specific bug or edge case caught by the new tests before final release]
  2. [Describe a second specific bug or edge case caught by the new tests before final release]

- **Readiness:** [How does this test suite confirm the system is stable enough for an official release?]

---

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo

- [[Link to wiki page containing notes](https://github.com/bounswe/bounswe2026group8/wiki/Final-Demo-Presentation-Notes)]

#### Reflections

- [Link to wiki page containing reflections]

---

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
- **Release Link:** [[Link to GitHub Release](https://github.com/bounswe/bounswe2026group8/releases/tag/final-milestone)]
- **Live Deployment:** [[Link to deployed web application](https://emergencyhub.duckdns.org)]
- **Mobile APK:** [[Link to APK file / GitHub Release asset](https://github.com/bounswe/bounswe2026group8/releases/download/final-milestone/emergency-hub.apk)]

---
