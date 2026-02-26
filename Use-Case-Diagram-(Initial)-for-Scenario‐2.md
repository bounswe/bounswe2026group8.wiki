<div align="center">
  <img src="https://github.com/user-attachments/assets/d4f18be5-f319-4683-a558-7e456cc31747" width="800" />
</div>

***

The expert user had not been mentioned in the scenario. However, we want it to be included in the use case diagram.

### Actors
- **Standard User:** The base actor representing any community member seeking information and engaging with content.
- **Professional / Expert:** Inherits all use cases from the Standard User and additionally has access to publishing verified instructional content.
- **System:** The automated actor responsible for background tasks like account verification.

### Use Cases

#### Standard User Use Cases (Direct Associations)

| Use Case | Description |
|---|---|
| **Sign Up** | The user creates a new account to access the forum. |
| **Browse Forum Posts** | The user views the general feed of discussions and advice. |
| **Upvote / Downvote** | The user provides feedback on the quality of a post via a rating system. |
| **Read Comments** | The user views additional discussions and questions under a specific post. |

#### Professional / Expert Use Cases (Direct Associations)

| Use Case | Description |
|---|---|
| **Publish Expert Advice** | The expert creates high-quality, verified instructional content for the community. |

#### Use Cases Reached via Relationships

| Use Case | Triggered By | Description |
|---|---|---|
| **Verify Account** | Sign Up (via «include») | The system validates the user's credentials or email before the account is activated. |
| **Search / Filter** | Browse Forum Posts (via «extend») | The user can optionally refine the feed by keywords or poster types (e.g., "Experts"). |
| **Post Comment** | Read Comments (via «extend») | While reading, a user can optionally choose to add their own comment to the thread. |

### Relationships

#### Inheritance
- Professional / Expert inherits from Standard User — all use cases available to the Standard User are also available to the Expert.

#### Associations (Standard User → Use Case)
- Standard User → Sign Up
- Standard User → Browse Forum Posts
- Standard User → Upvote / Downvote
- Standard User → Read Comments

#### Associations (Professional / Expert → Use Case)
- Professional / Expert → Publish Expert Advice

#### «include»
- **Sign Up** →«include»→ **Verify Account** — verifying the account is a mandatory part of the sign-up flow.

#### «extend»
- **Search / Filter** →«extend»→ **Browse Forum Posts** — searching and filtering are optional actions that enhance the browsing experience.
- **Post Comment** →«extend»→ **Read Comments** — posting a comment extends the reading process and only occurs if the user chooses to interact.

### Summary

Any user can sign up, browse posts, vote, and read comments. During sign-up, account verification is mandatory and always included. Users can optionally extend their browsing by using search and filter tools. If the user is a Professional / Expert, they have additional access to publishing verified advice, a feature not available to Standard Users.