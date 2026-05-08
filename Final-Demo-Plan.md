# Final Demo Plan

## 1. Demo Structure & User Scenario

Our demo simulates a real-life earthquake disaster where multiple users interact with both the web and mobile platforms under stress conditions, including network loss and language barriers.

### Scenario Overview

- An earthquake has occurred. Multiple users with different roles and language backgrounds are using the system.
- A foreign-language speaker successfully uses the platform thanks to multilanguage support.
- A help request is created, but no local expert is available — the system falls back and notifies all experts.
- Internet connectivity is lost during the disaster. A user connects three phones offline, posts content, and once connectivity is restored the data syncs to the system.
- A medical expert who is close to a badge threshold completes a help request and receives a reward.

---

## 2. Roles

- **Narrator:** Cem
- **Demonstrator:** Mete
- **Injured User:** Asya
- **Foreign Language Scenario:** İrem, Ekin
- **Observers / Note-takers / Time-keepers:** Hamza, Barış, Erdem

---

## 3. Script (Step-by-step Flow)

### 0:00 – 1:00 (Scene Setting)
- Narrator sets the context: an earthquake has struck. People are disoriented, some are injured, and connectivity is unstable.
- Brief system overview: how the platform is designed to handle exactly this kind of scenario.

### 1:00 – 2:30 (Multilanguage Feature)
- A foreign-language speaker opens the app.
- The language switching UI is demonstrated.
- Show that core content (forum posts, help requests, emergency info) is accessible in multiple languages without any loss of functionality.

### 2:30 – 4:00 (Help Request – Expert Class Fallback)
- An user needs help during the earthquake.
- Another user creates a help request with a specific category.
- The system detects that **no expert for that category is available in the hub**.
- Fallback kicks in: all available experts receive a notification regardless of specialty.
- The notification arriving on the expert's device and the broadened request visibility on the web platform are demonstrated.

### 4:00 – 5:30 (Offline Scenario)
- Internet is simulated as lost.
- Narrator: *"The earthquake has disrupted connectivity — but the system doesn't stop working."*
- A user connects three phones via the offline/mesh mode.
- Posts and content are created and distributed across the three devices while fully offline.
- Third device is connected to the internet so the offline post will 
- Internet is restored. The offline-created posts are shown syncing live into the main system.

### 5:30 – 6:30 (Expert Reward / Badge)
- An expert account that has been pre-set just below a badge threshold accepts and resolves the outstanding help request.
- Completing the request pushes them over the threshold.
- A badge/reward notification appears in real time.
- The expert's profile is shown with the newly awarded badge.

### 6:30 – End (Wrap-up)
- Narrator summarizes the system capabilities demonstrated:
  - Language accessibility
  - Intelligent expert routing with graceful fallback
  - Resilient offline operation and sync
  - Gamification and expert recognition

---

## 4. Demo Data Strategy

### User Roles
- Medical expert user (pre-set near badge threshold)
- Standard users
- Foreign language user

### Pre-populated State
- Forum contains posts with comments and vote counts
- Active help requests already in the system
- Expert account configured just below badge/reward threshold

### Edge Case Data
- Hub with no available specialist to trigger the fallback notification
- Three devices pre-configured for offline mesh connectivity

---

### Backup Plan
- Preloaded screenshots for the offline sync sequence if BLE/mesh setup fails
- Static demo data for forum and help request views
- Narrator provides verbal explanation if any technical step cannot be completed live
