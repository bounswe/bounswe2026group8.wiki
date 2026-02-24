# Requirements

## 1. Functional Requirements

- 1.1 User Types
  - There should be 2 types of users: standard users, experts.

  - 1.1.1 Standard Users

    - 1.1.1.1 User shall comment on help requests.
    - 1.1.1.2 User shall see the comments on help requests.
  - 1.1.2 Experts
    - 1.1.2.1 Guests shall be able to view the nodes and their references.

- 1.2 Sign up & Login
  - 1.1.1 The system shall allow users to create an account.

* The system shall allow users to log in and log out.

* The system shall allow users to submit requests.

* The system shall store user data securely.

* The system shall allow a user to list skills they can offer.

* The system shall allow a user to list resources they can offer.

* The system shall allow a user to set availability status.

* The system shall allow a user to create a help request, specifying category(medical, food, shelter, transport), urgency level, description.

* The system shall allow a user to create an offer of help specifying category, skill or resource, description, and availability.

* The system shall provide a messaging or contact mechanism between matched users (the requester and the helper).

* The system shall allow users to report inappropriate or harmful content/users.

* User shall receive notifications based on role and proximity.

* User shall view help request details including description and urgency.

* User shall view request location on a map.


* Users shall be able to post in forum and read what has been posted.

* Users shall be able to search what they want to learn about in a search bar in forum.

* Users shall be to filter posts from experts and general users in the forum.

* Users shall be able to upvote or downvote posts in the forum.

* Users shall be able to comment on forum posts.
---

# Non-Functional Requirements

## Performance & Responsiveness

-   The system shall render the first interactive screen within **3
    seconds** on mid-range mobile devices over a 3G connection.
-   The system shall keep background synchronization CPU usage below
    **20% average** on typical mobile devices during sync operations.
-   The system shall remain responsive during background operations
    without blocking core user interactions.

## Availability & Resilience

-   The system shall operate in a **degraded mode** when connectivity is
    unavailable, preserving access to cached critical data.
-   The system shall tolerate intermittent connectivity without data
    loss, retrying synchronization using **exponential backoff**.
-   The system shall recover gracefully from crashes, restoring the last
    consistent state upon next launch.
-   The system shall prevent permanent data loss caused by temporary
    network failures.

## Offline-First & Data Integrity

-   The system shall support offline access to **critical hub data**.
-   The system shall store offline changes locally and synchronize them
    automatically when connectivity returns.
-   The system shall implement deterministic conflict resolution (e.g.,
    versioning, timestamps, or merge strategies).
-   The system shall maintain data consistency between device storage
    and backend systems.

## Scalability & Capacity

-   The system shall scale to at least **1,000 registered users per
    neighborhood hub** (final value TBD).
-   The system shall support at least:
    -   **500? concurrent users per hub**
    -   **5,000? concurrent users across all hubs**
-   The system shall support burst traffic (e.g., disaster events)
    reaching **5× normal load** without outage.
-   The system shall degrade gracefully under extreme load while
    preserving critical functionality.

## Security & Privacy

-   The system shall use **TLS encryption** for all network
    communications.
-   The system shall encrypt sensitive data at rest on supported devices
    and in backend storage.
-   The system shall enforce **role-based access control (RBAC)** (e.g.,
    coordinator vs. resident).
-   The system shall minimize personal data collection and support
    pseudonymous participation where feasible.
-   The system shall provide a **Privacy in Crisis mode** that limits
    publicly visible data.

## Battery & Device Resource Efficiency

-   The system shall minimize background network usage and avoid
    unnecessary polling.
-   The system shall provide a **Low Power Mode** that reduces GPS
    usage, background processing, animations, and sync frequency.
-   The system shall not exceed **100MB?? of local storage** and shall
    provide controls to purge non-critical cached data.

## Usability & Accessibility

-   The system shall support multi-language UI and localized content for
    target regions.
-   The system shall provide clear offline indicators and visible
    synchronization status.

## Reliability of Critical Features

-   The system shall ensure that emergency-critical flows remain usable
    even under degraded conditions.
-   The system shall timestamp all emergency events using a consistent
    time source and handle clock drift when offline.

## Compatibility & Portability

-   The system shall support low-end devices (e.g., 2GB RAM) without
    functional loss for core features.
-   The system shall operate under constrained network conditions (high
    latency, packet loss) without breaking core flows.


## Notes
* This overall page and fine details are subject to change as the project progresses and more information is gathered.
