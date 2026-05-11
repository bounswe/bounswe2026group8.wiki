# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** Group 8  
**Project Name:** Neighborhood Emergency Preparedness Hub  

---

## 1. Meeting Notes

- **Meeting Notes:** [Link to meeting notes]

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
| [Name] | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| [Name] | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| [Name] | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |
| [Name] | [Summary of contribution] | [PR/Issue link 1], [PR/Issue link 2] |

---

### 4.2 Status of Requirements

- **Completed:**  
  - [Requirement ID]&#58; [Short explanation]
  - [Requirement ID]&#58; [Short explanation]
  - [Requirement ID]&#58; [Short explanation]

- **In Progress:**  
  - [Requirement ID]&#58; [Short explanation]
  - [Requirement ID]&#58; [Short explanation]

- **Not Started:**  
  - [Requirement ID]&#58; [Short explanation]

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