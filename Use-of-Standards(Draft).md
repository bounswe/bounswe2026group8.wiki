For the Neighborhood Emergency Hub, adhering to well-defined standards is critical because the system is used in time-sensitive situations where communication failures can have direct human consequences.  
Our platform is not just a social feed; it coordinates urgent neighborhood requests, expert responses, and crisis-related updates. That means the data must be accessible to every user, understandable by machines, and stable across web and mobile clients.

Below are the four standards we selected and how they align with the current codebase.

---

## 1. W3C Web Content Accessibility Guidelines (WCAG)

**Which standard we selected?**  
W3C WCAG 2.2 (Level AA), with ARIA best practices.

**Why we chose it?**  
In emergency contexts, accessibility is a reliability requirement. Users may be in noisy environments, on low-end devices, under stress, or using assistive technologies. If a user cannot quickly submit a help request because a form is not keyboard-accessible, or cannot detect an urgent status change because contrast is poor, the platform fails its core mission.

Long-term, WCAG compliance also reduces support burden and product risk: fewer usability blockers, fewer accessibility regressions, and more predictable UI behavior across browsers and assistive tools.  
Example impact: a keyboard-only user can still complete the full flow from sign-in to posting a help request; a screen-reader user can immediately hear urgent UI updates without manually refreshing.

**How we plan to integrate it into our system?**
- Enforce semantic labels and keyboard navigation in key flows that call:
  - `POST /login`
  - `POST /register`
  - `POST /help-requests/`
  - `POST /forum/posts/`
- Use ARIA live regions for urgent alert UI so newly rendered critical items are announced.
- Ensure status visuals for `OPEN`, `EXPERT_RESPONDING`, `RESOLVED` and urgent forum items are not color-only indicators.
- Add automated accessibility checks for critical pages in CI.

---

## 2. Schema.org + JSON-LD (`SpecialAnnouncement`)

**Which standard we selected?**  
Schema.org `SpecialAnnouncement`, serialized with JSON-LD 1.1.

**Why we chose it?**  
Urgent content should not remain trapped inside app-specific UI. Structured metadata allows external systems (search/indexing, aggregators, civic dashboards) to understand and surface urgent posts faster. This improves the reach of emergency updates beyond logged-in users and makes the platform’s public safety role more effective.

This also future-proofs interoperability: instead of custom parsers for every partner integration, we expose standard semantic fields.  
Example impact: urgent neighborhood announcements become machine-readable and can be discovered/contextualized by tools that do not know our internal database schema.

**How we plan to integrate it into our system?**
- Generate JSON-LD for urgent forum items fetched from:
  - `GET /forum/posts/?forum_type=URGENT`
  - `GET /forum/posts/<id>/`
- Map existing response fields to schema fields:
  - `name` <- `title`
  - `text` <- `content`
  - `datePosted` <- `created_at`
  - `url` <- frontend detail route for `/forum/posts/:id`
- For location context, resolve `hub` (ID in post payload) via `GET /hubs/` and include hub name in structured metadata.
- Keep structured output limited to content intended for broad visibility.

---

## 3. OASIS Common Alerting Protocol (CAP) v1.2

**Which standard we selected?**  
OASIS CAP 1.2 (ITU-T X.1303).

**Why we chose it?**  
CAP is the de facto global format for exchanging emergency alerts between institutions. If we ever need to share urgent neighborhood signals with municipalities, NGOs, or official warning channels, CAP gives us a ready interoperability path.

Choosing CAP now avoids lock-in to an internal-only alert format. It also creates a clean bridge between citizen-reported urgency and formal alerting ecosystems.  
Example impact: urgent records from the app can be transformed into a standard package external crisis systems already understand, instead of requiring one-off adapters.

**How we plan to integrate it into our system?**
- Build CAP export from existing internal sources:
  - Urgent forum posts from `GET /forum/posts/?forum_type=URGENT`
  - High-priority help records from `GET /help-requests/` using existing fields such as `urgency`, `status`, `latitude`, `longitude`, `location_text`
- Map existing properties to CAP concepts:
  - CAP urgency/severity derived from `urgency` (`LOW`, `MEDIUM`, `HIGH`)
  - CAP description <- `description` (help requests) or `content` (forum posts)
  - CAP area <- `latitude`/`longitude` and `location_text` when present
  - CAP headline <- `title`
- Keep this as an explicit export layer so existing API contracts remain unchanged.

---

## 4. OpenAPI 3.1

**Which standard we selected?**  
OpenAPI Specification 3.1 for backend API contracts.

**Why we chose it?**  
The same backend is consumed by both React and Android clients. Without a strict API contract, even small backend changes can silently break critical mobile/web flows. OpenAPI turns implicit assumptions into a versioned, testable contract.

This has direct operational value: faster onboarding, safer refactoring, earlier detection of breaking changes, and clearer communication between teams.  
Example impact: if a request body or enum changes, CI catches it before deployment instead of users discovering it during an emergency workflow.

**How we plan to integrate it into our system?**
- Document current endpoints and payloads exactly as implemented, including:
  - Auth: `POST /register`, `POST /login`, `POST /logout`, `GET /me`, `PATCH /me`
  - Profile/resources/expertise: `GET/PATCH /profile`, `GET/POST /resources`, `PATCH/DELETE /resources/<id>`, `GET/POST /expertise`, `PATCH/DELETE /expertise/<id>`
  - Hubs: `GET /hubs/`
  - Help requests: `GET/POST /help-requests/`, `GET/PUT/DELETE /help-requests/<id>/`, `PATCH /help-requests/<id>/status/`, `GET/POST /help-requests/<id>/comments/`, `DELETE /help-requests/comments/<id>/`
  - Help offers: `GET/POST /help-offers/`, `DELETE /help-offers/<id>/`
  - Forum: `GET/POST /forum/posts/`, `GET/PUT/DELETE /forum/posts/<id>/`, `GET/POST /forum/posts/<id>/comments/`, `POST /forum/posts/<id>/vote/`, `POST /forum/posts/<id>/report/`, `POST /forum/posts/<id>/repost/`, `DELETE /forum/comments/<id>/`
- Include current query parameters in the spec (`hub_id`, `category`, `author`, `forum_type`, `hub`).
- Validate request/response schema in CI and treat breaking changes as versioned updates.


