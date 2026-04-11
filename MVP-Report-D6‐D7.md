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

- **Backend API:** [Link to HTML Report] | [Link to XML]  
- **Web App:** [Link to HTML Report] | [Link to XML]  
- **Mobile App:** [Link to HTML Report] | [Link to XML]  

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

## Barış Öksüz - Full Stack ([@barisoksuz](https://github.com/barisoksuz) and [@baris-oksuz](https://github.com/baris-oksuz) as contributor)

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