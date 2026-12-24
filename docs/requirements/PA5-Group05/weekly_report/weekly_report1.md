# 5/12, Sprint 5 - Meeting Report

## 1. Team members present

- Nguyen Thanh An
- Nguyen Chi Bao
- Tran Nguyen Khanh Binh
- Nguyen Le Quoc Huy
- Tran Canh Anh Tuan

No member is absent.

## 2. Status reports

| Member | Completed Tasks | Issues | To-do Tasks |
|:---|:---|:---|:---|
| **Nguyen Thanh An** | - Reviewed the meeting-room, friend, library, and settings progress to prepare the common frontend integration scope. | | - Integrate the meeting, friend, library, and settings branches into the frontend.<br>- Re-check the merged frontend flows after integration. |
| **Nguyen Chi Bao** | - Designed the friend database and updated the friend/group search and recommendation design.<br>- Added the Speckit plan/tasks and resolved design conflicts before implementation.<br>- Implemented the friend database and backend friend feature.<br>- Fixed blocked-profile visibility, mute behavior, recommendation delay, unchangeable major, Vietnamese file/download/API address issues, and chat/conversation loading. |- Friend search/recommendation behavior still needs confirmation after integration. | - Stabilize the friend flow after frontend/backend integration.<br>- Add and verify test cases for friend, search, and chat file flows. |
| **Tran Nguyen Khanh Binh** | - Added meeting-room lobby specifications, plans, and tasks for database, backend, and frontend.<br>- Implemented meeting-room database tables/functions, lobby/create/join/leave/detail APIs, and frontend lobby/create/join/pre-join/in-room screens.<br>- Implemented private join requests, owner controls, auto-match, shared notes, whiteboard, voice/camera/screen share, chat/hand raise, hall tables, waves/1-on-1 chat/calls, and scheduled rooms.<br>- Fixed live-test issues for room refresh, board layout/rejoin, speaking border, and notes recovery. | - Meeting features span many realtime slices (Socket.IO/LiveKit), which creates integration and regression risk.<br> | - Stabilize meeting flows end-to-end after merge into the common branch.<br> |
| **Nguyen Le Quoc Huy** | - Reviewed the backend integration points needed for forum and post interaction APIs. | -- Forum/comment API contract details were not finalized in this period. | - Implement backend APIs for forum comments and post interactions.<br>- Align API request/response contracts with frontend requirements. |
| **Tran Canh Anh Tuan** | - Implemented the Settings page UI (Figma-aligned tabs/layout), connected it to `/account/me/settings`, and added the backend settings GET/PATCH endpoints.<br>- Improved the Library page UI (responsive layout, collapsible filters, tag management) and added backend search/filter integration proposals.<br>- Added raw library rendering, comment card UI updates, and a semi-complete create-post flow with Google sign-in/forum adjustments. | - The create-post flow is still semi-complete.<br>- Library search/filter still needs a real backend API connection.<br>- Settings behavior still needs verification against real backend data. | - Complete the create-post and post interaction flow.<br>- Connect library search/filter to backend APIs when available.<br>- Verify settings and forum UI behavior after integration. |

## 3. Summary of the meeting

### 3.1 Evaluate completed tasks

- **Meeting room (DB/Backend/Frontend)**: Binh completed the meeting-room lobby foundation and extended it across realtime slices, including private rooms, owner controls, auto-match, shared notes, whiteboard, voice/camera/screen share, chat/hand raise, hall tables, waves/calls, and scheduled rooms, with follow-up live-test fixes.
- **Friend feature (DB/Backend)**: Bao completed the friend database design/implementation and backend feature, and fixed key issues in blocked-profile visibility, mute behavior, recommendation delay, major selection, Vietnamese file download/API address, and chat/conversation loading.
- **Settings/Library/Forum UI**: Tuan implemented the Settings page and backend settings endpoints, improved the Library page and wrote integration proposals, and started forum-facing work with comment card updates, raw library rendering, and a semi-complete create-post flow.
- **Integration readiness**: An and Huy had limited recorded implementation in this period; the team identified frontend integration and API contract alignment as the next dependencies.
- **Outstanding issues**: meeting realtime slices need end-to-end smoke testing, friend/chat edge cases need regression checks, and create-post/library search are not fully connected end-to-end.

### 3.2 To-do task

- **Meeting integration/stabilization**: stabilize merged meeting flows end-to-end and smoke test lobby, join/private/scheduled rooms, and media slices (Binh, An).
- **Friend stabilization**: confirm friend/search/chat behavior after integration and cover edge cases with tests (Bao).
- **Frontend integration**: merge and integrate meeting, friend, library, and settings branches into the common frontend and re-check shared flows (An, Tuan).
- **Backend/API work**: implement forum comment/post interaction APIs and align request/response contracts with the frontend (Huy, Tuan).
- **Forum/Library completion**: complete create-post/post interaction flow and connect library search/filter to real backend APIs (Tuan, An).

### 3.3 The tasks assigned after the meeting

![Jira task screenshot](./images/jira_task_screen1.png)
