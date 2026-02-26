<img width="1376" height="768" alt="Generated_image" src="https://github.com/user-attachments/assets/497cf204-c949-4733-a66b-e75fb06124e3" />

<br>

## Use Case Diagram – Offline Mode and Gathering Point Access

### Actor
- **Standard User (Muhsin):** A non-expert user registered to the mobile application, located in Fatih.

### Use Cases

#### User-Initiated Use Cases (Direct Associations)

| Use Case | Description |
|---|---|
| **Open Application** | The user launches the mobile application. |
| **Access Offline Menu** | The user navigates to the offline information access menu. |
| **Select Gathering Point Info** | The user taps the gathering point information icon. |
| **View Gathering Points on Map** | The user views gathering points near their last known location on a map. |

#### Internal System Use Cases (Reached via «include»)

| Use Case | Triggered By | Description |
|---|---|---|
| **Detect Connectivity Status** | Open Application | System checks whether an internet connection is available. |
| **Switch to Offline Mode** | Detect Connectivity Status | System transitions the app to offline mode when no connection is found. |
| **Show Offline Indicator** | Switch to Offline Mode | System displays a visual indicator to differentiate offline from online mode. |
| **Load Cached Map Data** | View Gathering Points on Map | System loads locally stored map and gathering point data. |
| **Cache Critical Data Periodically** | Open Application | System periodically downloads and stores map and gathering point data while online. |
| **Save Last Location Periodically** | Cache Critical Data Periodically | System periodically saves the user's GPS coordinates to local storage. |

### Relationships

#### Associations (User → Use Case)
- Standard User (Muhsin) → Open Application
- Standard User (Muhsin) → Access Offline Menu
- Standard User (Muhsin) → Select Gathering Point Info
- Standard User (Muhsin) → View Gathering Points on Map

#### «include» Chains
1. **Open Application** →«include»→ **Detect Connectivity Status** →«include»→ **Switch to Offline Mode** →«include»→ **Show Offline Indicator**
2. **Open Application** →«include»→ **Cache Critical Data Periodically** →«include»→ **Save Last Location Periodically**
3. **View Gathering Points on Map** →«include»→ **Load Cached Map Data**

### Summary

The user opens the app, and the system internally handles connectivity detection, offline switching, and background data caching. The user can then browse the offline menu, select gathering point information, and view nearby gathering points on a locally cached map centered around their last known location.