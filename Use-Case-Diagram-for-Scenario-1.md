## Use Case Diagram Scenario 1 – Account Management

![](//www.plantuml.com/plantuml/png/PP1XIyCm48Q_twyuzhsYWqqcfKn4GL04vtv0ICyQbYObTu4DzR-RjXcqxakJzttUk-jbowA2nDO27uphL50jifmifMymUY1WwLDGF0RJV0dM9f0Muns0qk83BlPCOO6AiR-SpSTZHq46Uxm2GC-n_2cAR250tqkvnX8kxhNsqGc-AgSQQicbwcy0nCYa5QV4pZGEzzquw-5cXiYcJZXC-3Xrb3FBMVsBR_3PPRJwJzwYPBIULnaMV2VsCMZY7Bc5o-bvAvES9qEspj7DHRFTmLZBvpMk0NxpsnH5rJjJiPgAzLIaNnW7PhsPoDmNqe5NlLhY7PQbSTh6cgeAKdmAw2ZaQavWcyxOsZy0)
### Actors
- **User:** The base actor representing any registered user of the system.
- **Expert:** Inherits all use cases from User and additionally has access to expert-specific actions such as selecting expertise fields and listing skills.

### Use Cases

#### User Use Cases (Direct Associations)

| Use Case | Description |
|---|---|
| **Sign Up** | The user creates a new account in the system. |
| **Log In** | The user logs into their existing account. |
| **Log Out** | The user logs out of their account. |
| **List Resources** | The user lists resources they can offer to the community. |

#### Expert Use Cases (Direct Associations)

| Use Case | Description |
|---|---|
| **Select Expertise Field** | The expert selects their field of expertise during or after sign up. |
| **List Skills** | The expert lists skills they possess and can offer. |

#### Use Cases Reached via Relationships

| Use Case | Triggered By | Description |
|---|---|---|
| **Select User Type** | Sign Up (via «include»), Select Expertise Field (via «extends») | The user selects whether they are a Standard User or Expert during sign up. Selecting expertise field extends this use case for Experts. |

### Relationships

#### Inheritance
- Expert inherits from User — all use cases available to User are also available to Expert.

#### Associations (User → Use Case)
- User → Sign Up
- User → Log In
- User → Log Out
- User → List Resources

#### Associations (Expert → Use Case)
- Expert → Select Expertise Field
- Expert → List Skills

#### «include»
- **Sign Up** →«include»→ **Select User Type** — selecting a user type is always part of the sign up flow.

#### «extends»
- **Select Expertise Field** →«extends»→ **Select User Type** — when an Expert selects their expertise field, it extends the Select User Type use case, as it only applies when Expert is chosen during sign up.

### Summary

Any user can sign up, log in, log out, and list resources. During sign up, selecting a user type is mandatory and always included. If the user registers as an Expert, selecting their expertise field extends the user type selection step. Experts additionally have access to listing their skills, which Standard Users do not.