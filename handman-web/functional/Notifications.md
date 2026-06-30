# Notifications Module — Test Cases

Module: Notifications
Application: Handman (Service Marketplace Web App)
Scope: Manual functional and UI test cases for in-app notifications covering booking confirmations, reminders, read/unread states, and empty states.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-NOTIF-001 | Notifications | High | User is logged in and has just completed a booking | 1. Create a booking. 2. Open the notifications panel. | Active booking | A booking-confirmation notification appears with correct service, date, and time. | Pass |
| HM-NOTIF-002 | Notifications | Medium | User has an upcoming booking | 1. Wait for the reminder window. 2. Open notifications. | Upcoming booking | A reminder notification is shown ahead of the appointment per design. | Pass |
| HM-NOTIF-003 | Notifications | Medium | Unread notifications exist | 1. Observe the notification bell/icon. | 3 unread notifications | An unread badge/count is displayed accurately. | Pass |
| HM-NOTIF-004 | Notifications | Medium | Unread notification exists | 1. Open the panel. 2. Click a single notification. | One unread item | The item is marked read; the unread count decreases by one. | Pass |
| HM-NOTIF-005 | Notifications | Medium | Multiple unread notifications exist | 1. Click "Mark all as read". | 5 unread items | All notifications marked read; unread badge cleared to zero. | Pass |
| HM-NOTIF-006 | Notifications | Low | At least one notification exists | 1. Click a notification linked to a booking. | Booking notification | User is navigated to the related booking detail page. | Pass |
| HM-NOTIF-007 | Notifications | Low | User has no notifications | 1. Open the notifications panel. | New/empty account | A clear empty-state message is shown (e.g., "You have no notifications yet"). | Pass |
| HM-NOTIF-008 | Notifications | Medium | A booking is cancelled | 1. Cancel a booking. 2. Open notifications. | Cancelled booking | A cancellation notification is generated with correct details. | Pass |
| HM-NOTIF-009 | Notifications | Low | Read and unread notifications coexist | 1. Open the panel and review styling. | Mixed read/unread | Unread items are visually distinct (bold/highlight) from read items. | Pass |
| HM-NOTIF-010 | Notifications | Low | Notifications exist | 1. Mark a notification read. 2. Refresh the page. 3. Reopen the panel. | Any notification | Read/unread state persists correctly after reload. | Pass |
