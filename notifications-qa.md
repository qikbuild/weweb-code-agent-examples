# Notifications Page - Requirements & QA Checklist

**Route:** `/notifications`  
**Access:** Private (requires authentication)

## Purpose

The Notifications page serves as a centralized hub for users to view and manage their system notifications. Users can see new (unread) and closed (read) notifications, interact with notification-specific actions, and mark notifications as read or closed. This page helps users stay informed about important events such as enrollment changes, transfers, new messages, waitlist updates, and new spot openings.

---

## Data Requirements

The page displays notification data from two API endpoints:

| Data | Source | Parameters |
|------|--------|------------|
| New (unread) notifications | `GET /notifications` | `closed_notifications=false`, `page`, `per_page` |
| Closed (read) notifications | `GET /notifications` | `closed_notifications=true`, `page`, `per_page` |

### Notification Data Structure

Each notification contains:
- **type**: Notification category (cancel_enrollment, transfer, new_spot, new_message, enrollment, waitlist)
- **uuid**: Unique identifier
- **title**: Display title
- **description**: Notification content/message
- **confirmed**: Boolean indicating if notification has been acknowledged
- **action**: Array of available actions (e.g., ["Accept", "Reject"], ["Confirm transfer"])

---

## Functional Requirements

### Notification Display

| # | Requirement | API |
|---|-------------|-----|
| 1 | User can view list of new (unread) notifications | `GET /notifications?closed_notifications=false` |
| 2 | User can view list of closed (read) notifications | `GET /notifications?closed_notifications=true` |
| 3 | Notifications are paginated with page navigation controls | Same endpoint with `page` and `per_page` parameters |
| 4 | User can switch between "New" and "Closed" notification views | Client-side toggle |
| 5 | Each notification displays: type indicator, title, description, timestamp | - |
| 6 | Notifications show visual distinction between confirmed and unconfirmed states | - |

### Notification Types

| # | Type | Description |
|---|------|-------------|
| 1 | cancel_enrollment | Student canceled enrollment - shows "Accept"/"Reject" actions |
| 2 | transfer | Transfer request between classes - shows "Confirm transfer" action |
| 3 | new_spot | New spot opening in class - shows waitlist count |
| 4 | new_message | New message in family conversation - links to conversation |
| 5 | enrollment | Confirmation of new enrollment |
| 6 | waitlist | New person added to waitlist |

### Notification Actions

| # | Requirement | API |
|---|-------------|-----|
| 1 | User can mark individual notification as read/closed | `PUT/PATCH /notifications/{id}` (assumed) |
| 2 | User can perform notification-specific actions (Accept, Reject, Confirm, etc.) | Action-specific endpoints |
| 3 | Notification actions are context-sensitive based on notification type | - |
| 4 | After marking as read, notification moves from "New" to "Closed" section | Same GET endpoints with different filter |

### Navigation

| # | Requirement | API |
|---|-------------|-----|
| 1 | User can navigate to referenced entities (student, class, conversation) from notification | Context-dependent navigation |
| 2 | Clicking on notification may navigate to relevant detail page | - |

---

## State Requirements

| State | Requirement |
|-------|-------------|
| Loading | Display loading indicator while fetching notifications |
| Empty - No New Notifications | Show message "No new notifications" with appropriate empty state |
| Empty - No Closed Notifications | Show message "No closed notifications" when viewing history |
| Error | Display error message if notification fetch fails, provide retry option |
| Success | Show success feedback after performing actions on notifications |
| Pagination | Show current page number, total pages, and navigation controls |

---

## Conditional Display

| Condition | Requirement |
|-----------|-------------|
| Notification has actions | Display action buttons (Accept, Reject, Confirm, etc.) |
| Notification is confirmed | Show visual indicator (e.g., checkmark, different styling) |
| Notification has no actions | Show as informational only |
| User has unread notifications | Display count badge/indicator |
| Notification is actionable | Enable interaction; otherwise display as read-only |
| Viewing new notifications | Show "Mark as read" option |
| Viewing closed notifications | Display as read-only historical record |

---

## Access Control

| Requirement |
|-------------|
| Page accessible only to authenticated users |
| Unauthenticated users redirected to login page |
| Role-based redirect functionality exists but is currently disabled (Workflow: "Redirect if family member") |

---

## Pagination Requirements

| # | Requirement |
|---|-------------|
| 1 | Notifications are paginated with configurable page size |
| 2 | Page navigation controls (Previous, Next, Page numbers) |
| 3 | Current page indicator |
| 4 | Pagination state persists when switching between New/Closed views |

---

## API Endpoints

| Method | Endpoint | Purpose | Parameters |
|--------|----------|---------|------------|
| GET | `/notifications` | Fetch notifications list | `page`, `per_page`, `closed_notifications` (boolean) |
| PUT/PATCH | `/notifications/{id}` | Mark notification as read (assumed) | Notification ID |
| POST | Action-specific endpoints | Handle notification actions (Accept, Reject, Confirm) | Context-dependent |

---

## QA Checklist

### Data Display
- [ ] New notifications load correctly from `GET /notifications?closed_notifications=false`
- [ ] Closed notifications load correctly from `GET /notifications?closed_notifications=true`
- [ ] Each notification displays type, title, and description
- [ ] Notification timestamps display correctly
- [ ] Confirmed/unconfirmed status is visually distinguished

### Notification Types
- [ ] Cancel enrollment notifications display correctly with Accept/Reject actions
- [ ] Transfer request notifications display with Confirm action
- [ ] New spot notifications show waitlist information
- [ ] New message notifications link to conversation
- [ ] Simple enrollment confirmations display as informational
- [ ] Waitlist notifications display correctly

### User Actions
- [ ] User can mark notification as read
- [ ] Notification moves from New to Closed section after marking as read
- [ ] Action buttons (Accept, Reject, Confirm) are clickable
- [ ] Actions trigger correct API calls
- [ ] Success feedback shown after action completion
- [ ] Failed actions show appropriate error messages

### Navigation
- [ ] User can switch between New and Closed notification tabs/sections
- [ ] Pagination controls work correctly
- [ ] Previous/Next page buttons function properly
- [ ] Page number indicators are accurate
- [ ] Navigation to related entities (students, classes) works
- [ ] Clicking notification navigates to appropriate detail page (if applicable)

### States
- [ ] Loading state displays spinner/skeleton during fetch
- [ ] Empty state for new notifications shows appropriate message
- [ ] Empty state for closed notifications shows appropriate message
- [ ] Error state displays error message with retry option
- [ ] Retry functionality works after error
- [ ] Success messages appear after actions

### Pagination
- [ ] Notifications are properly paginated
- [ ] Page size (per_page) parameter works correctly
- [ ] Can navigate to different pages
- [ ] Current page indicator updates correctly
- [ ] Total page count is accurate
- [ ] Pagination persists when switching between New/Closed views

### Conditional Display
- [ ] Action buttons only appear for actionable notifications
- [ ] Confirmed notifications show visual confirmation indicator
- [ ] Informational notifications display without action buttons
- [ ] Unread notification count badge displays (if present)
- [ ] Read-only state for closed notifications

### Access Control
- [ ] Authenticated users can access the page
- [ ] Unauthenticated users are redirected to login
- [ ] Disabled role-based redirect doesn't interfere with normal access

### Responsive Behavior
- [ ] Page layout adapts to mobile screens
- [ ] Notifications are readable on small screens
- [ ] Action buttons are accessible on touch devices
- [ ] Pagination controls work on mobile
- [ ] Tab/section switching works on mobile

### Performance
- [ ] Page loads within acceptable time
- [ ] Pagination reduces initial load time
- [ ] No unnecessary API calls on page load
- [ ] Smooth transitions between New/Closed views

---

**Total Core Requirements:** 26

**Total QA Test Cases:** 50+

---

## Notes for Migration

1. **Disabled Workflow**: The page has a disabled workflow "Redirect if family member" that would execute another workflow. Confirm whether this should remain disabled or be implemented in the new application.

2. **API Endpoint Assumptions**: The exact endpoint for marking notifications as read is assumed to be a PUT/PATCH to `/notifications/{id}`. Verify the actual endpoint from API documentation.

3. **Notification Actions**: Each notification type may trigger different workflows/endpoints. Document all action-specific API calls during migration.

4. **Pagination Defaults**: Verify default values for `page` and `per_page` parameters.

5. **Real-time Updates**: Consider whether notifications should auto-refresh or if real-time updates (websockets) are needed.

6. **Notification Count Badge**: If a notification count badge appears in the navigation/header, ensure it updates when notifications are read.

---

## Additional Considerations

### Potential Enhancements
- Bulk mark as read functionality
- Notification filtering by type
- Search functionality for notifications
- Date range filtering
- Notification preferences/settings
- Push notifications or email notifications integration

### Edge Cases to Test
- Very long notification descriptions
- Notifications with missing data fields
- Simultaneous actions on same notification from different devices
- Pagination at boundaries (first/last page)
- Rapid switching between New/Closed views
- Network interruption during action execution
