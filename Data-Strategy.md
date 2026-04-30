## Data Strategy

Our data strategy is to create a controlled but realistic dataset that represents the main usage scenarios of the Neighborhood Emergency Preparedness Hub. Since the application is designed for disaster preparedness, mutual aid, help requests, expert support, forum communication, profile information, and offline access, the test data should cover both normal daily usage and emergency-oriented edge cases.

We will mainly use **synthetic data**, because it allows us to test the system safely without exposing real personal information. The generated data will include users, hubs, expert profiles, help requests, forum posts, comments, help offers, offline emergency contacts, and profile preferences. This approach is also more suitable for testing privacy-sensitive fields such as phone numbers, emergency contacts, location descriptions, blood types, and disability/special needs information.

### Data Population Approach

The test dataset will include the following entities:

- **Users**
  - Standard users
  - Expert users
  - Users from different hubs such as Istanbul, Izmir, and Van
  - Users with complete and incomplete profile information

- **Expert Profiles**
  - Experts with medical, shelter, transport, food, and other expertise categories
  - Experts with approved expertise fields
  - Experts without matching expertise for fallback notification scenarios

- **Help Requests**
  - Requests in different categories: medical, food, shelter, transport, and other
  - Different urgency levels: low, medium, high, and critical
  - Requests with and without images
  - Requests with GPS location and/or textual location descriptions
  - Requests in different statuses: open, expert responding, resolved

- **Help Offers**
  - Offers for different resource or skill categories
  - Offers with different availability descriptions

- **Forum Data**
  - Standard posts
  - Urgent posts
  - Global posts and hub-specific posts
  - Posts with comments, upvotes, downvotes, shares, and reposts

- **Profile Data**
  - Availability statuses such as safe, needs help, and available to help
  - Emergency contact information
  - Blood type, phone number, special needs, disability option, and language preference

- **Offline Data**
  - Emergency numbers
  - First-aid information
  - Emergency checklist items
  - Offline gathering point/map data where applicable

### Synthetic Data vs Existing Data

We will use mostly **synthetic data** rather than real datasets. The main reasons are:

1. The project contains sensitive user-related information such as phone numbers, emergency contacts, health-related fields, and location data.
2. Synthetic data allows us to create repeatable test scenarios.
3. We can intentionally create edge cases, such as missing optional fields, invalid inputs, high urgency requests, or experts with no matching category.
4. The application domain is emergency preparedness, so we need scenario-based data rather than generic public datasets.

If necessary, we may use publicly known emergency information, such as general emergency numbers and general first-aid checklist content, but user profiles and interaction data will be fictional.

### Methodologies

We will use a combination of the following data generation and validation methods:

1. **Manual Seed Data**
   - A small set of manually created users, hubs, help requests, forum posts, and offline information will be added for predictable acceptance testing.
   - This is useful for tests where exact expected outputs are required.

2. **Scenario-Based Test Data**
   - We will create realistic disaster-related scenarios, such as:
     - A user requesting urgent medical help in Istanbul.
     - An expert with first-aid expertise responding to a medical request.
     - A standard user accessing offline emergency contacts without internet.
     - Users browsing urgent forum posts during a disaster event.

3. **Boundary and Edge Case Data**
   - We will include invalid or unusual inputs to check validation and robustness:
     - Empty required fields
     - Very long descriptions
     - Missing optional location
     - Requests without images
     - Users without complete profile information
     - Experts whose expertise does not match a help request category

4. **Cross-Platform Data Consistency**
   - Since the system has web and mobile clients, the same backend data should be visible consistently across both platforms.
   - For example, a help request created on the web should appear correctly on mobile, and profile or language settings should behave consistently.

5. **Regression-Oriented Data**
   - We will preserve a stable test dataset for repeated testing before final delivery.
   - This supports regression testing by helping us verify that new changes do not break previously working features.

### Validation of Test Data Realism

To make sure the test data reflects realistic usage scenarios, we will validate it using the following criteria:

- Each test user must represent a meaningful role, such as a standard user, expert user, requester, or helper.
- Help requests must include realistic emergency categories, urgency levels, and descriptions.
- Expert users must have expertise fields that logically match help request categories.
- Offline information must include content that would be useful during real degraded-connectivity conditions.
- Forum posts should represent realistic community communication, such as warnings, questions, updates, and urgent announcements.
- Optional fields should sometimes be left empty to reflect real user behavior.
- The dataset should include both successful and failure-oriented scenarios.

### Data Quality Checks

Before using the dataset in acceptance testing, we will check that:

- Required fields are present where necessary.
- Authentication data works for test users.
- Help request categories and expert categories are consistent.
- Test data does not contain real personal information.
- The same data can be used repeatedly without unexpected side effects.
- Web and mobile clients display the same core data correctly.
- Offline-related data remains accessible when network connectivity is unavailable.

### Summary

Overall, our strategy is to use mostly synthetic but realistic test data. The data will be designed around actual user stories and requirements, rather than random records. This will allow us to test whether the system supports meaningful disaster-preparedness scenarios from the perspective of standard users, experts, and users operating under offline or degraded network conditions.