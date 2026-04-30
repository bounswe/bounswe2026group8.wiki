# Requirements Review and Final Delivery Plan

## 1. Current Status vs Requirements

### Fully / Largely Implemented
- Forum section
- User profile page
- User profile viewing (own and others)
- Offline information
- Offline access to the map and close gathering points
- Help request section
- Log in page, authentication 

### Partially Implemented / Modified
- **1.1.3.4 Forum filtering** → Not implemented yet (planned)
- **1.1.3.5 Forum search** → Will not be implemented, 
- **1.1.6.1 Messaging system** → Will not be implemented  
  *(Alternative approach: users will share personal contact information such as phone numbers when needed)*

---

## 2. Planned Features for Final Delivery

The following features are **not fully implemented yet** but are planned for final delivery:

- Forum filtering (1.1.3.4)
- Language support (multi-language UI)
- Settings & profile preferences
- Offline messaging
- Speech recognition for posting (voice input in text fields)
- Onboarding screen (before or after login, TBD)

---

## 3. Requirements That Will NOT Be Covered

- **1.1.3.5 Forum search**
- **1.1.6.1 Direct messaging system**

### Justification
- Forum search is considered non-critical given the presence of categorization and planned filtering.
- Direct messaging introduces significant complexity and is not essential for core functionality. Communication will instead be handled via shared contact details when necessary.

---

## 4. Plan to Address Missing Requirements and planned features

### Forum Filtering (1.1.3.4)
- Implement filtering options (All / Experts / Standard Users)
- Apply role-based filtering on backend
- Integrate into forum UI

### Settings & Preferences 
- Develop settings module from scratch
- Include:
  - Privacy controls (visibility of personal info)
  - Language preferences
  - Basic profile configuration

### Offline Functionality
- Implement offline messaging
- Post all the offline posts a user has in his/her inventory when he/she becomes online

### Speech Recognition
- Integrate voice input into posting interfaces

### Onboarding
- Create onboarding flow to introduce app features
- Decide placement (pre-login or post-login)

---

## 5. Prioritization Strategy

### High Priority
- Settings and preferences system
- Offline messaging 

### Medium Priority
- Settings and preferences system
- Language support
- Onboarding experience
- Speech recognition for posting

### Low Priority
- Forum filtering

---

## 6. Final Reflection

The project currently has a solid foundation with core forum functionality in place. However, several important features—including offline support, and user settings—are still in the development phase.

For the final delivery, the focus will be on:
- Completing the planned but unimplemented features
- Ensuring system stability and usability
- Prioritizing essential functionality over expanding scope

Decisions to exclude certain requirements (such as search and direct messaging) were made to reduce complexity and ensure a more reliable and maintainable system.

Overall, the team aims to deliver a **focused, functional, and stable product** that satisfies the most critical user needs.