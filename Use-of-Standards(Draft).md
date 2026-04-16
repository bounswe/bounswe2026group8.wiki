For the Neighborhood Emergency Hub, standards are necessary to ensure emergency information is accessible, interoperable, and reliable across web, mobile, and external systems.  
Because the platform handles urgent requests, warnings, and expert coordination, we selected four standards that directly improve safety-critical workflows.

Below are the four standards we will use.

---

## 1. W3C Web Content Accessibility Guidelines (WCAG)

**Which standard we selected?**  
W3C WCAG 2.2, Level AA.

**Why we chose it?**  
In emergencies, users may rely on screen readers, keyboard navigation, or high-contrast displays. If critical flows are not accessible, users may fail to report or receive help on time.

**How we plan to integrate it into our system?**  
- Make all critical forms (Sign In, Help Request, Comment, Resolve Status) fully keyboard operable.
- Add ARIA live regions for urgent alerts.
- Enforce contrast ratios and visible focus for warning/critical badges.
- Add automated accessibility checks in CI.

**Real-world example:**  
When a new flood warning is posted, screen-reader users hear the alert immediately via an assertive live region, then can navigate to the relevant help page using keyboard only.

---

## 2. Schema.org + JSON-LD (SpecialAnnouncement)

**Which standard we selected?**  
Schema.org SpecialAnnouncement, serialized with JSON-LD 1.1.

**Why we chose it?**  
Public emergency notices need to be machine-readable by search engines and external information channels. Structured emergency metadata improves discoverability and reach.

**How we plan to integrate it into our system?**  
- For approved public urgent posts, inject a JSON-LD block in page metadata.
- Map internal fields to SpecialAnnouncement properties:
  - name <- post title
  - text <- hazard details
  - datePosted <- creation timestamp
  - spatialCoverage <- hub/neighborhood
- Exclude private or user-sensitive content from structured output.

**Real-world example:**  
A district-wide water outage alert can be indexed as a structured emergency announcement with clear area and posting time.

---

## 3. OASIS Common Alerting Protocol (CAP) v1.2

**Which standard we selected?**  
OASIS CAP 1.2 (ITU-T X.1303).

**Why we chose it?**  
CAP is the de facto international emergency alert exchange format. It enables future integration with municipal or national alerting systems.

**How we plan to integrate it into our system?**  
- Add an alerts export endpoint that converts urgent internal records to CAP.
- Map platform fields to CAP:
  - urgency/severity/certainty <- internal urgency + moderation labels
  - area <- hub and coordinates
  - description <- request/alert text
- Start with export capability, then support importing official CAP feeds.

**Real-world example:**  
A severe weather alert from a municipality can be ingested into the app and displayed as a verified urgent notification.

---

## 4. OpenAPI 3.1

**Which standard we selected?**  
OpenAPI Specification 3.1 for backend REST API contracts.

**Why we chose it?**  
The project has multiple clients (React web and Android). A strict API contract prevents payload mismatches that can break emergency features.

**How we plan to integrate it into our system?**  
- Publish a versioned OpenAPI schema for auth, forum, help requests, offers, and profile endpoints.
- Validate request/response formats in CI.
- Use generated client models for web/mobile to reduce integration errors.

**Real-world example:**  
If backend status values for Help Requests change, CI contract tests fail immediately, preventing broken status handling in production apps.