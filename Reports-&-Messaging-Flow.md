# System Design: Reports & Messaging Flow

This document describes the reports and messaging flow between users and admins in VaultAU, including deletion behavior, data retention, and automatic cleanup policies.

---

## 🏗️ Architecture Overview

The system facilitates a two-way communication channel where users submit reports and admins provide direct feedback. 

### Core Objectives
* **Direct Interaction:** Admins can respond directly to user-initiated reports.
* **Independent Visibility:** Soft-delete functionality allows admins and users to manage their views independently.
* **Automated Maintenance:** A scheduled purge policy prevents Firestore bloat and ensures data privacy compliance.

---

## 📩 Key Features

### 1. User Inbox & Notifications
* **Visual Cues:** A mail icon in the top navigation bar displays a red badge for unread replies.
* **Unread Logic:** A report is marked "Unread" if an `adminResponseAt` exists and is newer than the `userLastReadAt` timestamp.
* **Read Receipt:** Opening the inbox view updates `userLastReadAt` to the current server time.

### 2. Admin Responses
* Admins can write and update a response for each report.
* Responses are stored directly on the report document to maintain a single source of truth.

### 3. Dual-Delete Model
* **Admin Delete:** Soft-delete (removes from admin dashboard only).
* **User Delete:** Soft-delete (removes from user inbox only).
* **Final Deletion:** Once both parties mark the item for deletion, `bothDeletedAt` is stamped, making it eligible for the purge cycle.

---

## 🗂️ Data Model (`Reports` Collection)

| Field | Type | Description |
| :--- | :--- | :--- |
| `userId` | `String` | UID of the reporting user. |
| `status` | `Enum` | `open` or `closed`. |
| `adminResponseText` | `String` | The body of the admin's reply. |
| `userLastReadAt` | `Timestamp` | Tracks when the user last viewed the thread. |
| `adminDeletedAt` | `Timestamp` | Set when an admin removes the report from their view. |
| `userDeletedAt` | `Timestamp` | Set when a user removes the report from their inbox. |
| `bothDeletedAt` | `Timestamp` | Auto-set when both delete flags are present. |

---

## ♻️ Deletion & Retention Lifecycle

| Stage | Visibility | Condition |
| :--- | :--- | :--- |
| **A: Active** | Both | Visible to admin; visible to user if response exists. |
| **B: Partial Delete** | One-sided | Hidden from the party that deleted it; visible to the other. |
| **C: Dual Delete** | Internal | `bothDeletedAt` is stamped. Hidden from all UIs. |
| **D: Purge** | Deleted | Permanent removal from Firestore by background job. |

### 🧹 Auto-Purge Policy
The `reports-cleanup` function runs **daily** and removes:
1. **Dual-Deleted:** `bothDeletedAt` > 30 days ago.
2. **Stale Closed:** `status == 'closed'` and `closedAt` > 180 days ago.
3. **Abandoned Open:** `status == 'open'`, no admin response, and `createdAt` > 180 days ago.

---

## 🔐 Security Rules (Firestore)

* **Create:** Only authenticated users; `userId` must match `auth.uid`.
* **Read:** Admins can read all; Users can only read documents where `userId == auth.uid`.
* **Update:** Users can only update lifecycle fields (`userLastReadAt`, `userDeletedAt`, `bothDeletedAt`).
* **Delete:** Client-side hard deletes are disabled. 

---

## ✅ Testing Checklist

- [ ] **User Flow:** Submit report -> Check admin visibility.
- [ ] **Notification:** Admin responds -> User sees unread badge.
- [ ] **Read Receipt:** User opens inbox -> Badge resets.
- [ ] **Soft Delete:** Admin deletes -> Verify it still exists in User Inbox.
- [ ] **Dual Delete:** Both delete -> Verify `bothDeletedAt` is timestamped.
- [ ] **Retention:** Verify purge ignores reports deleted < 30 days ago.

---

## ❓ FAQ

**Does a user delete remove the document immediately?** No. It is a soft delete to allow admins to maintain records for support or auditing.

**Why use a scheduled cleanup?** To manage Firestore costs and ensure that stale, unanswered, or fully deleted data is eventually wiped for privacy.