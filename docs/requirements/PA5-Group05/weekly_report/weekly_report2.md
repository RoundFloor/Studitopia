# 17/12, Sprint 5 - Meeting Report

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
| **Nguyen Thanh An** | - Merged friend/meeting and library/settings feature branches into the frontend.<br>- Refactored friend entities/features/pages and fixed the initialization delay on friend and lobby pages.<br>- Fixed the library page and rendered additional file types in post preview.<br>- Added the library page API, library schema/fuzzy search, and unified the upload/get file mechanisms across backend and database. | - Large cross-feature merges still need regression checks across forum, library, friend, meeting, and file preview flows.<br>- The unified file mechanism needs verification against existing upload/download/preview behavior. | - Write the weekly report.<br>- Write the AI usage report.<br>- Re-check the merged end-to-end flows after integration fixes. |
| **Nguyen Chi Bao** | - Handed over the friend database/backend fixes from the previous period for integration and verification. | - Friend and chat edge-case fixes still need confirmation after the frontend merges. | - Support regression verification for friend, search, and chat file flows.<br>- Confirm the previous friend/chat fixes on the integrated branch. |
| **Tran Nguyen Khanh Binh** | - Supported the handover of the merged meeting-room slices from the previous period. | - Meeting realtime slices still need smoke testing on the integrated branch.<br> | - Support regression checks for meeting lobby/join/media flows if issues appear.<br>- Help verify scheduled-room and realtime slice behavior after integration. |
| **Nguyen Le Quoc Huy** | - Refactored backend forum/suggestion controllers and updated comment retrieval/creation (hot comment, comment by id, my post).<br>- Merged friend/settings-related backend changes and updated backend configuration files.<br>- Fixed a frontend button import error and refactored FriendPage/test structure. | - The refactored forum/comment/suggestion APIs need contract confirmation with the frontend.<br>- Search/pagination and response formats still need integration validation. | - Make the test plan.<br>- Design test cases.<br>- Record the demo video.<br>- Fix integration bugs found during API/frontend testing. |
| **Tran Canh Anh Tuan** | - Implemented forum features including Google sign-in, login/register notices, trending/hot areas, post suggestions, raw operation page, and my-post retrieval.<br>- Updated comment/post interaction logic (comment UI, seen/retrieve post logic, unvote, hot-post logic) and fixed comment/post issues.<br>- Refactored and distributed API responsibilities and fixed database session-related issues. | - Forum/comment/suggestion flows need regression testing after refactors and merges.<br>- API distribution changes increase the risk of frontend-backend mismatches. | - Fix remaining forum/comment/suggestion/session bugs after integration.<br>- Support test data preparation and demo-flow verification.<br>- Coordinate with frontend/backend integration when API contracts change. |

## 3. Summary of the meeting

### 3.1 Evaluate completed tasks

- **Forum and post interaction**: Tuan and Huy completed major forum work, including Google sign-in/login-register notices, trending/hot areas, post suggestions, my-post retrieval, comment creation/retrieval, seen/unvote/hot-post logic updates, and related refactors/fixes.
- **Frontend integration**: An merged friend/meeting/library/settings branches into the frontend, refactored friend flows, fixed friend/lobby initialization delay, and fixed the library page.
- **Library and file handling**: An added the library page API, library schema/fuzzy search, unified upload/get file mechanisms, and rendered additional file types in post preview.
- **Stabilization and handover**: Bao and Binh had no new implementation commits in this period but remained responsible for verifying and supporting the friend/chat and meeting slices after the large merges.
- **Outstanding issues**: cross-feature regression risk remains after large merges, forum/comment/suggestion contracts need re-validation after refactors, and release/demo preparation tasks are still pending.

### 3.2 To-do task

- **Documentation/reporting**: An writes the weekly report and the AI usage report.
- **Testing/demo preparation**: Huy makes the test plan, designs test cases, records the demo video, and fixes integration bugs found during testing.
- **Forum stabilization**: Tuan fixes remaining forum/comment/suggestion/session bugs and supports demo-flow verification.
- **Regression support**: Bao verifies friend/search/chat file fixes on the integrated branch; Binh supports smoke/regression checks for meeting lobby/join/media flows.

### 3.3 The tasks assigned after the meeting

![Jira task screenshot](./images/jira_task_screen2.png)
