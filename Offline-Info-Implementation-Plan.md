# Implementation Plan — Offline Information Subgroup

## 1. Scope Definition

This implementation plan outlines the responsibilities and deliverables of the Offline Information Subgroup.

The scope includes:

- Offline emergency information entry point
- Offline-accessible map and gathering point support
- Offline first-aid information pages
- Offline emergency contact storage and quick dialing
- Local caching of essential emergency information
- Cross-platform emergency information access with stronger support on mobile

The scope excludes:

- Full offline synchronization of forum or help-request content
- Peer-to-peer messaging
- Conflict resolution for offline user-generated content
- Full downloadable disaster knowledge packs for every region
- Advanced preparedness checklist synchronization

---

## 2. System Overview

The offline information subsystem is designed to provide users with access to critical emergency guidance even when internet connectivity is weak or unavailable.

The system currently relies on a mobile-first implementation, supported by:

- Android application screens for offline features
- Local persistence for emergency contacts
- Cached location-based gathering point data
- Bundled first-aid content and media assets

A lighter emergency-information experience is also available on the web interface through browser-side caching and client-side location handling.

---

## 3. Offline Information Entry Flow

### Objective
To provide users with a single access point for emergency information features.

### Description
Users access the offline information subsystem through a dedicated entry screen from the authenticated application flow.

### Functional Behavior

- The system provides a dedicated Offline Features screen
- The screen acts as a navigation hub for:
  - Offline map access
  - First-aid guidance
  - Emergency contacts
- The system allows users to return safely to the main dashboard

### Components

- `OfflineFeaturesActivity`
- Dashboard navigation entry points
- Mobile offline feature layout resources

---

## 4. Offline Map and Gathering Point Support

### Objective
To help users locate nearby emergency-relevant places such as assembly points, shelters, hospitals, fire stations, and police stations.

### Description
The system retrieves nearby points based on the user’s location, caches the results locally, and reuses cached data when network access is limited.

### Functional Behavior

- The system attempts to determine the user’s location through GPS
- If GPS is unavailable, the system may fall back to hub-based location context
- The system retrieves nearby emergency-related map points
- The system categorizes points such as:
  - Assembly points
  - Shelters
  - Hospitals / clinics
  - Fire stations
  - Police stations
- The system caches retrieved point data locally
- The system reuses cached data when it is still valid and geographically relevant
- The system avoids showing unrelated stale location data
- The system displays map markers and point details to the user

### Components

- `MapActivity`
- `MapRepository`
- `GatheringPointCache`
- `MapTileCacheHelper`
- `PreferencesManager`
- Web `EmergencyInfoPage`

---

## 5. First-Aid Information Module

### Objective
To provide users with immediate access to critical first-aid instructions without requiring a live internet connection.

### Description
The system ships first-aid guidance as bundled application content so it remains accessible offline.

### Functional Behavior

- The system provides a first-aid entry page
- The system presents structured first-aid topics
- The system opens detailed guidance pages for selected topics
- The system includes bundled text and visual materials
- The first-aid content remains accessible without backend communication

### Components

- `FirstAidActivity`
- `FirstAidDetailActivity`
- Bundled drawable/image assets
- Offline-first layout resources

---

## 6. Emergency Contacts Module

### Objective
To allow users to store and quickly access important emergency phone numbers when network connectivity is unavailable.

### Description
The system supports both a default emergency number and user-defined contacts stored locally on the device.

### Functional Behavior

- The system provides a direct call option for the general emergency line
- The system allows users to add custom emergency contacts
- The system stores custom contacts in a local database
- The system lists saved contacts on the device
- The system allows users to delete saved contacts
- The system allows quick dialing through the device dialer

### Components

- `EmergencyContactsActivity`
- `AppDatabase`
- `EmergencyContact`
- `ContactDao`

---

## 7. Local Data Management

### Objective
To ensure critical offline information remains available on the device.

### Description
Different offline information types are stored using the most appropriate local mechanism.

### Functional Behavior

- Emergency contacts are stored in a local Room database
- Cached map / gathering-point data is stored locally for reuse
- First-aid guidance is bundled with the mobile application
- Temporary preference-style data is stored using local preference storage where appropriate
- The system separates persistent user data from temporary cache data

### Storage Responsibilities

- Room database for emergency contacts
- Local preferences / cache for map-related emergency point data
- Bundled assets and resources for first-aid information

---

## 8. Web Emergency Information Support

### Objective
To provide emergency information access on the web platform.

### Description
The web application provides an emergency-information page with location lookup, map display, category filtering, and short-term local caching.

### Functional Behavior

- The system can obtain browser geolocation when available
- The system can fall back to hub-based location resolution
- The system displays nearby emergency-related locations on a map
- The system locally caches retrieved point data in the browser
- The web experience improves resilience but is not yet a full offline-first implementation

### Components

- `EmergencyInfoPage`
- Browser local storage
- Client-side map rendering and filtering

---

## 9. Error Handling and Resilience

### Objective
To degrade gracefully under poor connectivity.

### Description
The subsystem is designed so that critical emergency guidance remains accessible even when live network-dependent features fail.

### Functional Behavior

- The system falls back to cached emergency-point data when possible
- The system avoids crashing when location detection fails
- The system provides fallback status information when live lookup is unavailable
- First-aid content and stored emergency contacts remain usable regardless of backend state

---

## 10. Cross-Platform Consistency

### Objective
To maintain a consistent emergency-information concept across platforms.

### Principles

- Shared emergency-information purpose across web and mobile
- Mobile as the primary offline-capable platform
- Similar concepts for maps, nearby points, and emergency guidance
- Local caching to reduce dependency on uninterrupted connectivity

---

## 11. Deliverables

The Offline Information Subgroup delivers:

- Offline Features entry screen
- Offline-accessible first-aid information pages
- Local emergency contact management
- Cached location-based emergency point support
- Mobile emergency map flow
- Web emergency information page with local caching support

---

## 12. Current Limitations

The following limitations remain in the current implementation:

- Full offline-first support is stronger on mobile than on web
- Live map-point retrieval still depends on external map/location services during initial fetch
- Forum and help-request data are not yet synchronized for offline creation/editing
- There is no unified downloadable regional emergency-content package yet
- Advanced checklist and preparedness-data persistence is not yet fully implemented

---

## 13. Future Extensions

The following features are planned but not included in the current implementation:

- Full PWA/service-worker based offline emergency information on web
- Downloadable regional emergency-data bundles
- Offline preparedness checklist persistence and synchronization
- Background refresh of cached emergency data
- Offline creation queue and later sync for selected user-generated content