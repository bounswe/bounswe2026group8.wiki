# High-Level Plan: Staff Roles Implementation

This plan outlines the addition of application-level staff roles to the Neighborhood Emergency Preparedness Hub. 

## 1. Overview & Scope
We are introducing three new staff roles: **Moderator**, **Verification Coordinator**, and **Admin**. 
* These staff roles are completely independent of a user's community role (Standard vs. Expert). 
* By default, all new and existing users will have no staff role.
* Every action taken by a staff member will be permanently recorded in an audit log for accountability.

## 2. Staff Roles & Capabilities

### Moderator
**Goal:** Maintain content safety across the platform.
* **Can:** View reported content, hide or permanently remove forum posts, and delete comments, help requests, or help offers.
* **Cannot:** Manage user accounts, assign staff roles, manage hubs, or approve experts.

### Verification Coordinator
**Goal:** Ensure the quality and legitimacy of platform experts.
* **Can:** View the pending verification queue, review certification documents, and approve or reject expertise applications (rejections require a written reason).
* **Cannot:** Moderate forum/help content, manage user accounts, or manage hubs.

### Admin
**Goal:** Govern platform access and high-level data.
* **Can:** Perform all Moderator and Verification Coordinator actions. Additionally, they can assign/revoke staff roles, suspend/reactivate user accounts, create or remove Hubs, and view the system audit logs.
* **Safeguards:** Admins cannot remove their own admin access if they are the only admin left, and they cannot suspend the last active admin account.

## 3. Core System Updates

To support these new roles, the system will be updated in the following key areas:

* **Account Management:** The system will track staff roles and suspension statuses. Only Admins will have the ability to change these.
* **Expertise Tracking:** The system will now track whether an expert is "Pending," "Approved," or "Rejected." If an expert updates their certification details, their status will automatically reset to "Pending" for re-review.
* **Audit Logging:** An invisible "paper trail" will be created. Whenever a staff member takes an action (like hiding a post or approving an expert), the system will record who did it, what they did, and when.
* **User Interface (Web & Mobile):** 
    * Dedicated dashboard screens will be built for staff to manage their respective queues.
    * Staff tools, buttons, and navigation links will be strictly hidden from normal users.
    * The mobile app will be updated to recognize if a user is a staff member so it can adjust their experience accordingly.

## 4. Rollout & Testing Plan

* **Launch Sequence:** We will first update the database to support the new features, manually designate the very first Admin user, and then deploy the staff dashboards and features.
* **Security & Testing:** Testing will focus heavily on security. We must ensure that regular users absolutely cannot access staff dashboards, that users cannot grant themselves staff privileges, and that rejected actions always require an explanatory note.

## 5. Permission Summary

| Capability | Standard / Expert | Moderator | Verification Coordinator | Admin |
| :--- | :---: | :---: | :---: | :---: |
| Create & edit own content | Yes | Yes | Yes | Yes |
| Hide/remove any platform content | No | Yes | No | Yes |
| Approve/reject expert users | No | No | Yes | Yes |
| Assign staff roles & suspend users | No | No | No | Yes |
| Manage Hubs & view Audit Logs | No | No | No | Yes |