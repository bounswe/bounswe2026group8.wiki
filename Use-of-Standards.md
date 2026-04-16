# Use of Standards

For the Neighborhood Emergency Hub, adhering to established web and data standards is critical. Because our application deals with emergency response, resource allocation, and public safety, our data must be highly interoperable, accessible, and easily discoverable by search engines and external crisis-management systems.

Below are the specific standards we have integrated into our system architecture.

---

## 1. W3C Web Content Accessibility Guidelines (WCAG)
**Which standard you selected?** W3C WCAG 2.1 (Level AA compliance) focusing on ARIA (Accessible Rich Internet Applications) attributes.

**Why you chose it?** During a natural disaster, individuals with disabilities are often the most vulnerable. It is a strict requirement that our React frontend is fully navigable via keyboard and screen readers. We must ensure that critical actions—such as creating a "Help Request" or viewing "Urgent Posts"—are accessible to everyone.

**How you plan to integrate it into your system?** * **Semantic HTML & ARIA:** We will use native HTML5 structural tags and enforce the use of `aria-live="assertive"` on our Urgent Post feeds so that screen readers instantly announce new critical alerts (e.g., flash flood warnings).
* **Color Contrast:** The status tags (`🔴 Critical`, `🟠 Warning`) will be audited to ensure they meet the 4.5:1 contrast ratio required by WCAG Level AA, ensuring readability during power outages or low-light situations.

---

## 2. Schema.org & JSON-LD: SpecialAnnouncement
**Which standard you selected?** Schema.org's `SpecialAnnouncement` structured data, formatted using JSON-LD.

**Why you chose it?** We want our public "Urgent Posts" (e.g., Izmir heatwaves, Hisarüstü water outages) to be easily parsed by search engines. `SpecialAnnouncement` is the industry standard for broadcasting time-sensitive, local emergency alerts to platforms like Google Search and Google Maps.

**How you plan to integrate it into your system?** When a user publishes a public Urgent Post, our React frontend will inject a JSON-LD script block into the page `<head>`. It will map our database fields to the Schema.org properties:
* `name`: The post title.
* `text`: The details of the hazard.
* `datePosted`: The timestamp of the alert.
* `category`: Mapped to "Disaster" or "Public Health Emergency".

---

## 3. Schema.org & JSON-LD: Person
**Which standard you selected?** Schema.org's `Person` structured data format.

**Why you chose it?** Our application features a dual-user system (`STANDARD` and `EXPERT`). For our verified Expert users (e.g., doctors, structural engineers), using a standardized schema ensures their professional credentials and locations are formatted in a universally understood way.

**How you plan to integrate it into your system?** We will map our Spring Boot `User` and `Expertise` entity attributes to the `Person` schema using JSON-LD. Specifically, we will utilize:
* `knowsAbout`: Mapped to our user's `expertiseFields` (e.g., "First Aid", "Search & Rescue").
* `address`: Mapped to our `neighborhood` field to indicate where the expert is located.

---

## 4. OASIS Common Alerting Protocol (CAP)
**Which standard you selected?** OASIS CAP v1.2 (ITU-T Recommendation X.1303).

**Why you chose it?** CAP is the international standard format for emergency alerting and public warning. While our internal database uses custom entities for posts, we need the ability to eventually export our neighborhood's "Urgent Posts" to external municipal systems or ingest official government weather warnings into our app.

**How you plan to integrate it into your system?** We will implement an API endpoint in our Spring Boot backend (e.g., `/api/alerts/cap`) that serializes our urgent Help Requests into the standard CAP XML/JSON format. We will map our specific attributes to CAP elements:
* `Status`: Mapped from our `availabilityStatus`.
* `Urgency`, `Severity`, and `Certainty`: Mapped from our `🔴 Critical` and `🟠 Warning` tags.