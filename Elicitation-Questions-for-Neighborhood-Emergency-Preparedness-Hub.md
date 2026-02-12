Blank for now...Elicitation Questions – Neighborhood Emergency Preparedness Hub

1- Stakeholder Identification
Who are the primary user groups? (individual residents, families, elderly, volunteers, local authorities?)

Are emergency services or municipal authorities stakeholders in this system?

How is a “neighborhood” defined (geographical radius, administrative boundary, user-defined area)?

Who will maintain or moderate neighborhood data?

Are there vulnerable groups (elderly, disabled individuals) that require special consideration?

2- Problem & Context Understanding

How do communities currently coordinate during emergencies?

What gaps exist in current disaster preparedness tools?

Should the application be used continuously, or only activated during emergencies?

Which disaster types are within scope? (earthquakes, floods, fires, storms, etc.)

What is the expected level of internet availability during disasters?

What minimum functionality must remain available when there is no connectivity?

3- Functional Requirements Elicitation Questions
- User Profiles & Skills

What personal information should users provide?

What types of skills or resources can users declare? (first aid training, generators, water supply, transportation, etc.)

Should user information be visible to everyone or limited to the neighborhood?

Can users update their availability status during emergencies?

- Emergency Requests & Matching

How can a user create a help request?

How should requests be categorized (medical, shelter, food, technical support)?

How should the system prioritize multiple simultaneous requests?

Can multiple responders accept the same request?

How is a request marked as resolved?

- Offline-First Behavior

Which data must be accessible offline?

Can users create or respond to requests while offline?

How should data synchronization conflicts be handled once connectivity is restored?

Should the app cache neighborhood maps and user data locally?

- Notifications & Alerts

Should the system send push notifications?

How will users receive alerts if internet connectivity is unavailable?

Should there be a distinct “Emergency Mode” interface?

- Location & Mapping

Should the application provide offline map functionality?

Is real-time location sharing required?

What level of location accuracy is necessary?

Should users be able to hide their exact address for privacy reasons?

4- Non-Functional Requirements Elicitation Questions
- Performance

What is the maximum number of concurrent users per neighborhood?

What is the acceptable startup time in offline mode?

What is the acceptable synchronization delay once connectivity is restored?

- Reliability

What availability target should the system meet (e.g., 99% uptime)?

Is any data loss acceptable during synchronization?

How long should critical data remain stored locally?

- Security & Privacy

How should sensitive user data (location, contact information) be protected?

Is user authentication required?

Should data be encrypted both in transit and at rest?

How can misuse or false emergency reports be prevented?

How will the system comply with data protection regulations (e.g., GDPR)?

- Usability

Should the interface be optimized for elderly users?

Is accessibility support required (large fonts, high contrast mode)?

Should the system support multiple languages?

Should the UI be simplified in Emergency Mode?

- Battery & Device Constraints

What battery consumption limits should be targeted?

Should the app support low-end devices?

How frequently can background processes run without draining battery?

5- Edge Cases & Risk Considerations

What happens if hundreds of requests are created simultaneously?

How should the system handle conflicting offline updates?

What happens if users provide inaccurate or outdated information?

How should malicious or false requests be handled?

What happens if connectivity is intermittent for extended periods?

6- Regulatory & Ethical Considerations

What legal constraints apply to collecting location and personal data?

How should user consent be obtained and recorded?

What are the ethical implications of sharing sensitive emergency data?

Who is responsible if incorrect information leads to harm?

7- Success Criteria & Evaluation

How will the success of the system be measured?

What is the expected adoption rate within a neighborhood?

What is the target average response time for help requests?

How will community resilience improvement be evaluated?

