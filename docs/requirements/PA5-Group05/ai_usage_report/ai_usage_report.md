# AI Usage Notes

<p align="center">
  <img src="./images/image_1.jpeg" alt="Prompt 1 - 20" width="700">
</p>

<p align="center">
  <img src="./images/image_2.png" alt="Prompt 21 - 29" width="700">
</p>

<p align="center">
  <img src="./images/image_3.png" alt="Prompt 21 - 29" width="700">
</p>

<p align="center">
  <img src="./images/image_4.png" alt="Prompt 21 - 29" width="700">
</p>

<p align="center">
  <img src="./images/image_5.png" alt="Prompt 21 - 29" width="700">
</p>

### Prompt 1

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 14, 2026
- **Prompt:** "Specify OTP validation user story after register account based on available code"
- **Purpose:** To draft an OTP validation user story for the post-registration flow based on the existing codebase behavior.
- **AI Output:** (no text response)
- **Validation:** Students reviewed the intended user story against the existing registration/OTP implementation and the project's acceptance criteria.

### Prompt 2

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Apply new database API into module pg"
- **Purpose:** To integrate the newly documented database API into the backend `pg` module so the service wrappers match the database specification.
- **AI Output:** Applied documented SQL API wrappers (tag/post/file/avatar/account) plus `getSessionAuth`/`endAccess` in `src/packages/postgres/pg.service.ts:378`, with DTOs and SQLSTATE mappings added. Tests added at `src/packages/postgres/__tests__/pg.database-api.spec.ts:413`; 200 pg tests pass, build and e2e pass, targeted lint/format clean. Full `npm test`/`npm run lint` still show pre-existing email-sender and auth-controller failures (confirmed against `HEAD`).
- **Validation:** Students reviewed the generated wrappers/DTOs against `docs/database/API.md` and the existing pg module structure, then verified with the reported results (200 pg tests pass, build/e2e pass, targeted lint/format clean).

### Prompt 3

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Use exactly what database API given, do not proposal more"
- **Purpose:** To correct the previous change by restricting the `pg` module to only the database APIs documented in the specification.
- **AI Output:** Removed the extra `GET_SESSION_AUTH`/`END_ACCESS` additions. `pg` now wraps only the functions listed in `docs/database/API.md`. Verified: 196 pg tests pass, build passes, targeted lint/format clean.
- **Validation:** Students compared the updated pg wrappers against `docs/database/API.md` to confirm no extra APIs remained, and verified with the reported results (196 pg tests pass, build pass, targeted lint/format clean).

### Prompt 4

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Explore the repository at /home/wanderer2414/Studitopia/src/backend. Find all files related to the 'pg' database module (Postgres), database API abstractions, and their usages. Report exact file paths and summarize current structure, key exported classes/functions/methods, and any specs/tasks that mention applying a new database API into module pg. Do not modify files. Be thorough."
- **Purpose:** To understand the current `pg` module structure, database abstractions, and related specs before applying database API changes.
- **AI Output:** # Repository exploration: `pg` (Postgres) module, database API abstractions, and usages **Repository root (explored):** `/home/wanderer2414/Studitopia/src/backend` **Scope:** read-only exploration (no files modified). **Environment:** Linux, git repo on branch context shown by `git log`, inspection date 2026-11-18. ## 1) All relevant files found (exact paths) ### A. `pg` package (source of truth for DB access) - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres/pg.config.ts` - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres/pg.module.ts` - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres/pg.service.ts` - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres/dto/SQLSTATE.dto.ts` - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres/dto/response.dto.ts` - `/home/wanderer2414/Studitopia/src/backend/src/packages/postgres...
- **Validation:** Students cross-checked the reported file paths and summaries against the actual backend repository structure and source files to confirm coverage before making changes.

### Prompt 5

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Create forum function group, that retrieve list of university, list of area, list of subject and list of post..... Post function groups include create new post, comment, vote, mark true ressponse,... . Create account management group that allow retrieve accont, setting account icon, account info or delete account,... leave miss api into proposal_api.md and empty in code"
- **Purpose:** To scaffold forum and account management API groups in the backend, while documenting missing APIs instead of inventing unsupported behavior.
- **AI Output:** Implemented two new feature groups and wired them before the web catch-all in `src/app.module.ts`. **Forum** (`src/packages/forum/`) - Read: universities, areas, subjects, tags, posts, comments, replies - Post actions: create post/comment, vote, remove vote - Not implemented (returns `501 [40005]`): mark true response, delete post, delete comment **Account** (`src/packages/account/`) - Read account/profile files, create/update/delete files, set avatar/account icon - Not implemented (returns `501 [40005]`): update account info, delete account Missing database/backend APIs are documented in `proposal_api.md`. Added shared `databaseResponse` helper and response code `NOT_IMPLEMENTED: 40005`. `npm run build` passes and the new files are lint-clean. Full `npm test` still has pre-existing failures in authentication/email tests unrelated to these changes.
- **Validation:** Students reviewed the new routes/modules against the requested feature groups, checked that missing APIs were recorded in `proposal_api.md` with `501` placeholders, and verified with the reported build/lint results.

### Prompt 6

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "File handle is only database functino for backend, not a api"
- **Purpose:** To align the implementation with the design decision that file handling is an internal database concern, not a public backend API.
- **AI Output:** Removed all file HTTP endpoints from the account group. - File CRUD now stays only in `PostgresService` database functions: `CREATE_FILE`, `GET_FILE_*`, `UPDATE_FILE`, `DELETE_FILE`. - Account API keeps `GET /me`, `GET /:accountId`, `PATCH /me/avatar`, and the `501` stubs for update/delete account. - Updated `proposal_api.md` to state file handling is database-only. `npm run build` passes and the account/forum files are lint-clean.
- **Validation:** Students reviewed the account routes and service usage to confirm file CRUD endpoints were removed from HTTP while database functions remained, then verified with the reported build/lint results.

### Prompt 7

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "set avatar will send image under body raw"
- **Purpose:** To change the avatar upload API to accept raw binary image data in the request body, matching the intended client upload format.
- **AI Output:** `PATCH /api/v1/account/me/avatar` now accepts a raw image body. - Added `express.raw` middleware for `image/*` and `application/octet-stream`, 5 MB limit. - Validates non-empty binary body; rejects other content types with `400 [40001]`. - File name comes from optional `X-File-Name`, otherwise derived from content type. - Backend calls `CREATE_FILE` then `SET_ACCOUNT_AVATAR` internally; file CRUD remains non-HTTP. - Removed `SetAvatarDto`; updated `proposal_api.md`. ```http PATCH /api/v1/account/me/avatar Authorization: Bearer <access_token> Content-Type: image/png X-File-Name: avatar.png <binary image bytes> ``` `npm run build` passes.
- **Validation:** Students reviewed the endpoint contract, middleware/body validation, and internal DB flow, then verified the change with the reported successful build.

### Prompt 8

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Create one module to control data storage on server"
- **Purpose:** To introduce a dedicated backend module for managing server-side file storage.
- **AI Output:** (no text response)
- **Validation:** Students used this initial request to define the storage-module scope and followed up with a more detailed prompt (Prompt 9) before accepting implementation changes.

### Prompt 9

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "Create one module (placed in packages) to control data storage on server, include save file, read file..."
- **Purpose:** To implement a reusable storage package for saving, reading, deleting, and checking files on the server with basic safety constraints.
- **AI Output:** Added `StorageModule` under `src/packages/storage/`. - `StorageService` methods: - `saveFile(key, Buffer)` — creates parent dirs and writes file - `readFile(key)` — returns `Buffer` - `deleteFile(key)` — returns `boolean` - `fileExists(key)` — returns `boolean` - Enforces a storage root via `STORAGE_ROOT` (default `storage`) and blocks path traversal. - `STORAGE_MAX_FILE_SIZE` is shared with the raw avatar upload limit. - Avatar upload now persists bytes through `StorageService`, then creates the DB file record and sets the avatar, with rollback on failure. - Added `STORAGE_ERROR: 50002`; added `/storage` to `.gitignore`. Storage smoke test passed, `npm run build` passes, and new files are lint-clean.
- **Validation:** Students reviewed the `StorageService` API, storage-root/path-traversal guard, and avatar integration flow, then verified with the reported storage smoke test, build, and lint results.

### Prompt 10

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 18, 2026
- **Prompt:** "This module use file src (str) instead of id. Get src from database after create to save file"
- **Purpose:** To align storage keys with the database design by using `FILE.SRC` (returned by `CREATE_FILE`) instead of file IDs.
- **AI Output:** Updated `StorageService` to be `src`-based, not id-based: - `saveFile(src, data)` - `readFile(src)` - `deleteFile(src)` - `fileExists(src)` Avatar flow now explicitly: 1. `CREATE_FILE` in database 2. Read the returned `FILE.SRC` 3. Save the raw image bytes using that `src` 4. Call `SET_ACCOUNT_AVATAR` Rollback also uses the returned `src`. `proposal_api.md` now states storage is keyed by `FILE.SRC` returned from `CREATE_FILE`. Build and storage smoke test pass.
- **Validation:** Students reviewed the revised storage API and avatar upload sequence against the database `FILE.SRC` contract, then verified with the reported build and storage smoke test.

### Prompt 11

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Create one module (pakage) to retrieve environment variable for all module. It will get from environment, if have it needs one, show on screen, if no, ask for user and save into its environment. Ask for user whether they want to use old value"
- **Purpose:** To create a centralized environment-variable module that can load, prompt for, reuse, and persist configuration values for all backend modules.
- **AI Output:** The full suite has many pre-existing failures. Let me isolate my new tests and check whether the security-generation failures are caused by my changes.
- **Validation:** Students reviewed the module behavior against the requested flow (load existing value, ask to reuse, prompt when missing, save value) and checked that reported test failures were pre-existing rather than caused by this change.

### Prompt 12

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Remove other config that need get environement var, instead, use this service"
- **Purpose:** To refactor the backend so environment-variable access is centralized through the new `EnvironmentService` instead of scattered config files.
- **AI Output:** Done. All env access now flows through `EnvironmentService` in `src/packages/environment/environment.service.ts`. - Removed 5 env-reading configs: `app.config.ts`, `pg.config.ts`, `storage.config.ts`, `email-sender.config.ts`, `sg.config.ts`. Non-env constants moved into their consumers; `SecretProvider` moved to `secret.provider.ts`. - `main.ts:39`, `pg.service.ts:119`, `storage.service.ts:10`, `email-sender.service.ts:30`, and `secret.provider.ts:6` now use the environment service; no `process.env` remains outside the package. - Build and lint pass; new tests pass (8/8). Full suite still has the same 2,187 pre-existing failures (unchanged by this work).
- **Validation:** Students reviewed the refactor to confirm direct `process.env` access was removed outside the environment package and verified with the reported build/lint and new tests (8/8 passing).

### Prompt 13

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Still keep fixed constant in config file, only remove env var ones, instead, use the env service"
- **Purpose:** To adjust the refactor so fixed constants remain in config files while only environment-derived values are moved to `EnvironmentService`.
- **AI Output:** Restored fixed-constant configs: `pg.config.ts`, `storage.config.ts`, `sg.config.ts`. Env-derived values stay removed from them and come from `EnvironmentService` at point of use. `app.config.ts` and `email-sender.config.ts` remain deleted (no fixed constants). Build, lint, and new tests pass.
- **Validation:** Students reviewed the restored config files to ensure only fixed constants remained and confirmed env values were still sourced from `EnvironmentService`, then verified with the reported build/lint/test results.

### Prompt 14

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Use service and module instead of global var, BACKEND PORT is special case use fixed port"
- **Purpose:** To enforce NestJS dependency injection for environment access (removing global state) and make the backend port a fixed constant.
- **AI Output:** Done. `EnvironmentService` is now injected via `EnvironmentModule` in `PostgresService`, `StorageService`, `EmailSenderService`, and the `SecretProvider` factory — no exported global instance remains. `PORT` is fixed at `8353` in `src/config/app.config.ts` and removed from env resolution. Build, lint, and new tests pass; full-suite failure count unchanged (pre-existing).
- **Validation:** Students reviewed DI wiring and confirmed no exported global environment instance remained, checked the fixed `PORT` constant, and verified with the reported build/lint/test results.

### Prompt 15

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Remove env bootstrap and definition, env service response for supply funciton get env variable (include name and description) then autosave into somewhere, autoload it in next time and ask for admin whether they want to use"
- **Purpose:** To simplify environment handling by making `EnvironmentService` responsible for prompting, persisting, and reloading env values without separate bootstrap/definition files.
- **AI Output:** Removed `bootstrap.ts` and `environment.definitions.ts`. `EnvironmentService.get(name, description, fallback?)` now loads a gitignored `.env.json` store on construction, displays any saved value and asks whether to use it, prompts when absent, autosaves answers, and serializes prompts. Consumers were converted to async provider factories; PORT stays fixed at `8353`. Build, lint, and the 8 new tests pass; full-suite failures unchanged (pre-existing).
- **Validation:** Students reviewed the new `get(name, description, fallback?)` flow and `.env.json` persistence behavior, then verified with the reported build/lint and 8 passing tests.

### Prompt 16

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Put all logic in service file instead of place outside"
- **Purpose:** To consolidate all environment-related logic into `environment.service.ts` for a simpler and more maintainable module structure.
- **AI Output:** All logic now lives in `environment.service.ts`: prompting, TTY detection, `.env.json` load/save, and prompt serialization. Removed `environment.ts`; `index.ts` and tests updated accordingly. Build, lint, and 7 service tests pass; existing suite failures unchanged.
- **Validation:** Students reviewed the refactor to confirm behavior was preserved after moving logic into the service file and verified with the reported build/lint and 7 passing service tests.

### Prompt 17

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Update pg module and relevent base on new database document"
- **Purpose:** To update the `pg` module and related code to match the latest database document changes.
- **AI Output:** The doc has a new version with tag descriptions and account tag-id arrays. Let me inspect the affected code.
- **Validation:** Students reviewed the new database document and identified the affected pg/DTO code areas before applying further updates.

### Prompt 18

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Continue if you have next steps, or stop and ask for clarification if you are unsure how to proceed."
- **Purpose:** To proceed with the pending database-document alignment work after the initial inspection in Prompt 17.
- **AI Output:** Updated the pg module and forum DTOs for the new DB doc: tag `DESCRIPTION`/`CATEGORY_DESCRIPTION` mapping and 3-arg `CREATE_TAG`, plus refreshed account test fixtures. `npm run build` passes and `pg.database-api.spec.ts` now passes 27/27 after fixing its missing env dependency. Repo-wide lint still reports pre-existing `no-floating-promises` errors in `src/packages/email-sender/email-sender.service.ts` (untouched).
- **Validation:** Students reviewed the updated mappings against the database document and verified with the reported `npm run build` and `pg.database-api.spec.ts` (27/27 passing) results.

### Prompt 19

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "Update pg module and relevent base on new database document"
- **Purpose:** To fully align the pg module, DTOs, and account mapping with the cleaned database document and remove undocumented fields.
- **AI Output:** Fully aligned the pg module, forum DTOs, and account service with the clean DB doc: tag `DESCRIPTION` is exposed by all `GET_TAG*`/`GET_AREA`/`GET_SUBJECT` calls and `CREATE_TAG` takes three arguments; `GET_ACCOUNT_BY_ID` now maps `USERNAME` and the university/faculty/major id arrays, and I fixed faculty/major ids being read from `university_ids`. I also removed the undocumented `CATEGORY_DESCRIPTION` field I had added earlier. Build passes and `pg.database-api.spec.ts` passes 27/27; remaining lint warnings are pre-existing.
- **Validation:** Students cross-checked the field mappings and function signatures against the cleaned database document, then verified with the reported build and `pg.database-api.spec.ts` (27/27 passing).

### Prompt 20

- **Tool:** OpenCode (big-pickle)
- **Accessed:** Nov 19, 2026
- **Prompt:** "tag is forced for all tag and category, not a optional"
- **Purpose:** To enforce the business rule that tag and category descriptions are required fields, not optional values.
- **AI Output:** Done — tag/category descriptions are now required (`string`, not `string | null`), `createTag` requires the description argument, and the doc line was corrected. Build passes and the DB API suite is 27/27.
- **Validation:** Students reviewed the type/DTO/signature changes to confirm descriptions became required and verified with the reported build and DB API suite (27/27 passing).

### Prompt 21

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 14:51, Dec 3, 2026
- **Prompt:** "the currect folder is the implementation of database for my web app. Here i want to add the friend feature i have designed database modification for it. They are in docs/friend.md and docs/update_database_with_friend.md. Do not implement anythingyet please go through the updated database design, check its normal form and evaluate the quality of the structure"
- **Purpose:** To evaluate the proposed friend-feature database design (normal form, structure quality, and risks) against the existing schema before any implementation.
- **AI Output:**
```
Read both design docs and the existing schema; checking one thing in the file functions before writing the evaluation.

I compared `docs/update_database_with_friend.md` with `docs/friend.md`, the current tables in `src/tables/`, and the rules in the constitution. Nothing was changed.

## Verdict

The design is good overall. Almost every table is in **3NF, and most are in BCNF**. It reuses `ACCOUNT`, `TAG` and `FILE` cleanly, uses a sensible friendship model, and follows the repo's habit of `TEXT` columns with `CHECK` lists of allowed values. The real problems are not inside any one table. They are **facts stored in two tables**, **missing tables the UI spec needs**, and **missing indexes and delete rules**.

## 1. Normal form, table by table

| Table | Highest NF | Notes |
|---|---|---|
| `STUDY_PROFILE` | BCNF* | *Only if `LEARNING_GOAL`, `LANGUAGE` and `PUBLIC_HOBBY` hold one value each. The spec says "learning goals" (plural) and filters on them. If the app ends up storing `"exam prep, project partner"` in one field, that **breaks 1NF**. |
| `ACCOUNT_INTEREST_TAG` | BCNF | Correct link table with `UNIQUE(ACCOUNT_ID, TAG_ID)`. |
| `FRIEND_REQUEST` | BCNF | Fine on its own. Overlaps with `FRIENDSHIP` (see §2.2). |
| `FRIENDSHIP` | BCNF | Storing each pair once with `A < B` is the right model. |
| `FRIEND_GROUP` | 3NF / BCNF | Fine on its own. `OWNER_ID` duplicates a fact in `GROUP_MEMBER` (see §2.1). |
| `GROUP_MEMBER` | BCNF | |
| `GROUP_MESSAGE` | BCNF | |
| `GROUP_DOCUMENT` | **Possibly 2NF only** | If `UPLOADER_ID` is always the file's owner, the uploader is already known from `FILE_ID` via `FILE.ACCOUNT_ID`. It then depends on part of the candidate key `(GROUP_ID, FILE_ID)`, which is a **2NF violation**. Either drop `UPLOADER_ID`, or state that it means "who shared it", which can differ from the owner. |
| `DIRECT_MESSAGE` | BCNF | |
| `USER_SAFETY_RELATION` | BCNF | |
| `USER_REPORT` | 3NF with a caveat | For message reports, `TARGET_ACCOUNT_ID` can be worked out from the message's sender. That's acceptable as a deliberate snapshot, since a report must survive the message being deleted, but document it as intentional. |
| `SOCIAL_NOTIFICATION` | 3NF with a caveat | `ACTOR_ID` can usually be worked out from `REFERENCE_ID`. Also acceptable as a snapshot. |

## 2. Facts stored in two places (update-anomaly risks)

**2.1 The group owner is stored twice (the most important fix).** It lives in both `FRIEND_GROUP.OWNER_ID` and `GROUP_MEMBER.ROLE = 'OWNER'`. These can drift: two `OWNER` rows, an owner who is not a member, or an ownership transfer that updates only one table. Pick one source:
- **Recommended:** drop `OWNER_ID` and add a partial unique index on `GROUP_MEMBER(GROUP_ID) WHERE ROLE = 'OWNER'`.
- Or keep `OWNER_ID` and remove `'OWNER'` from the allowed `ROLE` values.

**2.2 `FRIEND_REQUEST.STATUS = 'ACCEPTED'` overlaps with `FRIENDSHIP`.** After an unfriend, the friendship row is gone but the request still says `ACCEPTED`. `FRIENDSHIP.CREATED_TIME` also repeats `RESPONDED_TIME`. This is acceptable if the request table is treated as history only and `FRIENDSHIP` is the single source of truth for "are they friends". The doc should say so.

**2.3 A file shared in a group has two possible homes.** It can be a `GROUP_MESSAGE.FILE_ID` attachment or a `GROUP_DOCUMENT` row. Decide whether the documents panel shows both, or whether attaching a file also inserts a `GROUP_DOCUMENT` row. Otherwise the two views will disagree.

**2.4 Derived values.** `FRIEND_GROUP.UPDATED_TIME` described as "last activity" is effectively `MAX(message time)`. That's fine if a trigger maintains it, which matches the repo's existing `HOT`/`NUM_POST` triggers, but say so. Member count and document count are correctly *not* stored.

## 3. Things `friend.md` needs that the schema can't represent

1. **Group invitations and private-group joining.** `GROUP_INVITE` is a notification type and the spec has "Invite member" and "Join group", but there is nowhere to store a pending invite. An invite currently has to add the member immediately, without their consent. The simplest fix is `GROUP_MEMBER.STATUS IN ('INVITED','ACTIVE')`; the alternative is a separate `GROUP_INVITATION` table.
2. **Unread state for group messages.** `DIRECT_MESSAGE` has `IS_READ`, but group messages have nothing. A `GROUP_MESSAGE` notification per member per message would explode in volume. Add `LAST_READ_MESSAGE_ID` (or `LAST_READ_TIME`) to `GROUP_MEMBER` and drop `GROUP_MESSAGE` from the notification types.
3. **"Block future requests" vs "Block user".** The spec treats these as two separate actions. `RELATION_TYPE` only has `BLOCK | MUTE`, so declining with the toggle on means a full block. Either accept that on purpose, or add a request-only block type.
4. **Conversation ID.** The spec route is `/friends/messages/:conversationId`, but `DIRECT_MESSAGE` has no conversation entity. You can derive one from the user pair, or consider a single `CONVERSATION` / `CONVERSATION_MEMBER` / `MESSAGE` model. `GROUP_MESSAGE` and `DIRECT_MESSAGE` are nearly the same structure, so merging them would also simplify reporting and notifications. Not required, but worth deciding before implementing.
5. **Report handling.** There are no reviewer or resolution columns (e.g. `REVIEWER_ID`, `RESOLVED_TIME`). Also, `CATEGORY` is free text and shares its name with the `CATEGORY` table; restrict its values with a `CHECK`.

## 4. Data integrity

- **Untyped references.** `USER_REPORT.CONTEXT_ID` and `SOCIAL_NOTIFICATION.REFERENCE_ID` point at different tables depending on a type column, so they can't have foreign keys. This is a common pattern and OK, but the alternative is separate nullable FK columns with a `CHECK` that exactly one is set.
- **Rules that span tables** need triggers or must be enforced inside functions. None are written down yet:
  - The sender of a group message or document must be a member of the group.
  - No friend request when the two users are already friends, or when either has blocked the other.
  - A DM with `DM_POLICY = 'FRIENDS_ONLY'` requires a `FRIENDSHIP` row.
  - Blocking someone should probably remove the friendship and cancel pending requests.
  - If B already has a pending request to A, A's "send request" should accept it. The unordered unique index blocks a duplicate but doesn't define that behaviour.
- **Response time vs status.** Add `CHECK ((STATUS = 'PENDING') = (RESPONDED_TIME IS NULL))` to `FRIEND_REQUEST`.
- **Profile row may not exist.** `STUDY_PROFILE` is optional per account, but defaults like `DM_POLICY` only work when the row exists. Either create the row at registration or have every reader fall back to the defaults with `COALESCE`.
- **Interest tags.** `ACCOUNT_INTEREST_TAG` can link any tag, including `UNIVERSITY`/`MAJOR` tags that `RELATED_EMAIL_TAG` already derives from the email domain. Limit it to `SUBJECT`/`COURSE`/`AREA` with a trigger, like the existing `unique-email-category` trigger.

## 5. Physical design and project conventions

- **Delete behaviour is undefined, and it will break an existing function.** `DELETE_FILE` (`src/functions/file/delete-file.file.sql:4`) will start failing with a foreign-key error once `GROUP_DOCUMENT` or a message references the file. Deleting a group or account has the same problem. Decide `CASCADE`, `SET NULL` or `RESTRICT` for each FK; the spec's delete-group dialog suggests cascading.
- **Missing indexes.** PostgreSQL doesn't index FK columns automatically. At minimum you need:
  - `FRIEND_REQUEST(RECEIVER_ID, STATUS)`
  - `FRIENDSHIP(USER_ID_B)`
  - `GROUP_MEMBER(ACCOUNT_ID)`
  - `GROUP_MESSAGE(GROUP_ID, CREATED_TIME DESC)`
  - `DIRECT_MESSAGE(LEAST(SENDER_ID, RECEIVER_ID), GREATEST(SENDER_ID, RECEIVER_ID), CREATED_TIME DESC)`
  - `SOCIAL_NOTIFICATION(RECIPIENT_ID, IS_READ, CREATED_TIME DESC)`
  - `USER_SAFETY_RELATION(TARGET_ID)`
- **Constraint names.** The constitution requires `CK_<TABLE>_<RULE>` and `IDX_<PURPOSE>`, but the design leaves constraints unnamed. Name them in the doc so the tests can target them.
- **Simpler keys (optional).** `FRIENDSHIP` and `ACCOUNT_INTEREST_TAG` could use the pair itself as the primary key instead of a separate `ID`. Keeping `ID` matches the existing `INCLUDE_POST_TAG`, so this is a choice, not a defect.
- **Good choices:** consistent `CREATED_TIME` naming (better than the existing `CREATE_TIME`/`TIME_CREATED` mix), real FKs to `FILE` (unlike `ACCOUNT.AVATAR`/`TAG.ICON`), and avoiding the reserved word `GROUP`.

## Before implementing, I'd fix
1. Store the owner in one place only (§2.1).
2. Add invitation status to `GROUP_MEMBER` (§3.1).
3. Add group read tracking and remove `GROUP_MESSAGE` notifications (§3.2).
4. Define `ON DELETE` rules, especially for `FILE` (§5).
5. Add the indexes and constraint names (§5).
6. Decide on direct messages with a conversation entity vs a single message model (§3.4).
7. Document the cross-table rules as triggers or function checks, so tests can be written first as the constitution requires (§4).

If you want, I can write these changes into `update_database_with_friend.md`.
```
- **Validation:** Students reviewed the analysis against `docs/friend.md`, `docs/update_database_with_friend.md`, the existing schema, and project constitution rules, then used the findings to drive the next design revisions.

### Prompt 22

- **Tool:** Claude Code (Claude Claude), Anthropic — claude.com/claude-code
- **Accessed:** 16:08, Dec 3, 2026
- **Prompt:** "2.1 remove the owner id of friend group. 2.2 It should store friend request in pending state only to show to two account only, after accepted or denied it shall remove the friend request from the database. 2.3 any uploaded file should belong to group document. 2.4 do not store member count and document count yet, yeah create a trigger to maintain it. 3.1 solved by 2.1. 3.2 add LAST_READ_TIME. 3.3 i need more information. 3.4 derive id for direct message based on 2 users and time or counter, do not merge group and direct message. 3.5 need more info. 4 do not do anything regarding this yet. 5 set null for delete, give name to constraint, do not edit key for friendship and account interest tag, do not changing name to CREATED_TIME, bc it would make the code my teammate created crash."
- **Purpose:** To provide concrete design decisions for revising the friend-feature schema based on the issues identified in Prompt 21.
- **AI Output:** (design decisions provided by the user for the next prompt; no separate AI response recorded)
- **Validation:** Students checked that each decision mapped to the corresponding review point (2.1-2.4, 3.1-3.5, 4-5) before asking the AI to update the design document.

### Prompt 23

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:08, Dec 3, 2026
- **Prompt:** "do not implement yet just fix the design"
- **Purpose:** To apply the Prompt 22 decisions to the friend-feature design document only, without implementing database code.
- **AI Output:**
```
I'll rewrite `docs/update_database_with_friend.md` with your decisions. I found two conflicts while doing it, and I'll show them at the end.

I rewrote `docs/update_database_with_friend.md` with your decisions; nothing is implemented. Section 0 of the doc lists every change, and section 6 covers the info you asked for.

## What changed

- **2.1:** `FRIEND_GROUP.OWNER_ID` is gone. The owner is only the `GROUP_MEMBER` row with `ROLE = 'OWNER'`, and a new unique index (`UK_GROUP_MEMBER_OWNER`) allows at most one owner per group.
- **2.2:** `FRIEND_REQUEST` holds pending requests only, so `STATUS` and `RESPONDED_TIME` are removed. Accepting inserts a `FRIENDSHIP` row and deletes the request; declining or cancelling just deletes it.
  - Because the request row is deleted, `REQUEST_ACCEPTED` and `REQUEST_DECLINED` notifications now have `REFERENCE_ID = NULL` and use `ACTOR_ID` to show who responded.
- **2.3:** A group message now attaches a file through `DOCUMENT_ID → GROUP_DOCUMENT`, not directly to `FILE`. A file can belong to only one group document (`UNIQUE(FILE_ID)`).
  - I also removed `GROUP_DOCUMENT.UPLOADER_ID`. Since every group file is uploaded into the group, the uploader is already `FILE.ACCOUNT_ID`, and keeping it would break 2NF. Say if you want it back.
- **2.4:** I read this as: don't store member or document counts (they are computed with `COUNT(*)`), and keep `UPDATED_TIME` up to date with a trigger. The trigger design is in §4: it updates the time when a message or document is added, or when the group's name, description or privacy changes.
- **3.2:** Added `GROUP_MEMBER.LAST_READ_TIME` and removed `GROUP_MESSAGE` from the notification types.
- **3.4:** `DIRECT_MESSAGE` gets a generated `CONVERSATION_KEY`, for example `12_57` for accounts 12 and 57 (smaller id first). The message `ID` works as the counter for ordering and paging. Group and direct messages stay separate.
- **5:**
  - Every foreign key on a column that can be empty uses `ON DELETE SET NULL`.
  - Every constraint and index has a `PK_`/`FK_`/`UK_`/`CK_`/`IDX_` name.
  - I added the lookup indexes from my review.
  - Keys of `FRIENDSHIP` and `ACCOUNT_INTEREST_TAG` are unchanged, and no existing column is renamed.
  - On `CREATED_TIME`: I never meant to rename your teammate's columns, only that the new tables already use the same name as `FILE`/`POST`/`COMMENT`. I left it that way; the doc now states that existing column names stay as they are.

## Two conflicts with "set null on delete"

1. **17 foreign keys can't be set to null** because their columns are required, for example `GROUP_MEMBER.GROUP_ID`, `FRIENDSHIP.USER_ID_A` and `GROUP_DOCUMENT.FILE_ID`. A membership with no group means nothing. For now they block the delete, and they're listed in §5 for you to choose: **delete the child rows too (`CASCADE`)** or **refuse the delete (`RESTRICT`)**. `GROUP_DOCUMENT.FILE_ID` is the urgent one: until you decide, your teammate's existing `DELETE_FILE` function will fail with an error on any file that is a group document.
2. **The "message must have text or an attachment" check.** If a table-level check enforced this, setting the attachment to null would fail for a message with only an attachment. I moved the check so it runs only when a message is inserted; such a message stays and shows "attachment removed".

## 3.3: Block future requests vs. block user
The spec has two different actions:
- **"Block future requests from this user"** is a toggle when declining a request (FR-32.4). It should stop only new friend requests.
- **"Block user"** in the profile menu (FR-39.3) should stop everything: requests, direct messages and group invites.

The design has only `BLOCK | MUTE`, so ticking the decline toggle has to create a full block.

| Option | Change | Result |
| :--- | :--- | :--- |
| A | None | The toggle creates a full block. Simple, but stricter than the label promises. |
| B | Add a `BLOCK_REQUEST` type | Only friend requests are blocked. |

## 3.5: Report moderation
- **Nothing records who handled a report.** `STATUS` can become `REVIEWED` or `RESOLVED`, but there is no record of which staff member did it, when, or what they decided. You could add `REVIEWER_ID` (`SET NULL` on delete), `REVIEWED_TIME` and `RESOLUTION`.
- **`CATEGORY` is free text.** Values like "spam", "Spam" and "SPAM" won't group together, and the UI dropdown can't be checked. A fixed list such as `SPAM | HARASSMENT | INAPPROPRIATE_CONTENT | IMPERSONATION | OTHER` fixes that.
- **The name clashes with the existing `CATEGORY` table.** That works, but `REASON` would be clearer.

## 3.1 is not fully solved by 2.1
Moving the owner into `GROUP_MEMBER` doesn't create a "pending invite" state. "Invite member" inserts the member directly, so invited users join without accepting. If that's what you want, nothing more is needed. If invitees should accept first, it needs an invited/active status on `GROUP_MEMBER`.

Tell me your choices for the delete rules, 3.3, 3.5 and invites, and I'll update the doc.
```
- **Validation:** Students reviewed the rewritten `docs/update_database_with_friend.md` against the decisions from Prompt 22 and confirmed the reported conflicts/open questions were explicitly documented.

### Prompt 24

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:21, Dec 3, 2026
- **Prompt:** "give me exactly all cases where delete would need ressolving or potentially cause conflict so that i can decide ways to handle two conflicts. 3.3 keep the design intact. 3.5 do not do or add anything upon that for now. 3.1 add group_invite for group invitation that work similarly to friend request, which only store for pending and removed from database if it is accepted or declined"
- **Purpose:** To identify all delete/conflict cases that needed decisions and to extend the design with a pending-only group invitation model.
- **AI Output:**
```
Only two functions delete anything today: `DELETE_FILE` and `REMOVE_VOTE`. Account and tag deletion don't exist yet, and existing tables already prevent deleting an account. Updating the doc now.

I updated `docs/update_database_with_friend.md`. Nothing is implemented. The full list of delete cases is now §5 of the doc; here is the summary.

## What can delete rows today
Only two existing functions delete anything: `DELETE_FILE` and `REMOVE_VOTE`. Nothing deletes an account or a tag, and existing tables already block those deletes (`SESSION`, `FILE`, `POST`, `COMMENT` and `VOTE` reference `ACCOUNT`). So the **only conflict that can happen right now is file deletion**. Every account case below only matters if you add account deletion later.

## Conflict 1: required columns, so set-null is impossible (19 cases)
For each one you need to choose **`CASCADE`** (delete the dependent rows too) or **`RESTRICT`** (refuse the delete). Until you decide, the delete fails with a foreign-key error.

| Event | Affected columns | Watch out for |
|---|---|---|
| **Delete file** (exists now) | `GROUP_DOCUMENT.FILE_ID` | `RESTRICT`: `DELETE_FILE` raises an error instead of returning `FALSE`. `CASCADE`: leads into Conflict 2. |
| **Delete group** | `GROUP_MEMBER`, `GROUP_INVITE`, `GROUP_DOCUMENT` and `GROUP_MESSAGE` `.GROUP_ID` | With `RESTRICT`, a group can **never** be deleted directly, because it always has at least its owner as a member. |
| **Delete account** (future) | 13 columns: profile, interest tags, both sides of friend request and friendship, group membership, invite target, both sides of direct message, both sides of block/mute, notification recipient | `CASCADE` on direct messages also wipes the **other person's** copy of the conversation. |
| **Delete tag** (future) | `ACCOUNT_INTEREST_TAG.TAG_ID` | Already blocked by existing tag tables. |

## Conflict 2: empty messages (2 cases)
These don't cause an error; they leave a message with no text and no attachment.
- **A:** a file is deleted, so a direct message that only carried that file becomes empty.
- **B:** a group document is deleted (directly, or because its file was deleted with `CASCADE`), so a group message that only carried it becomes empty.

You can handle these by:
- **(a)** keeping the message and showing "attachment removed" (the current design);
- **(b)** deleting the empty message with a trigger;
- **(c)** forbidding the delete while a message still uses the file or document.

## Other side effects that need a rule (no database error)
- **L1:** notifications keep pointing at a deleted friend request, group invite or message. This happens on every accept, decline or cancel.
- **L2:** reports keep pointing at a deleted group or message, so the evidence is lost.
- **L3:** removing a group document (or the whole group) leaves the actual file behind, still owned by the uploader.
- **L4:** a group can end up with **no owner** (the owner leaves, is removed, or their account is deleted).
- **L5:** a group can end up with **no members**.
- **L6:** invites sent by a member who left or was removed are still pending.
- **L7:** a group's last-activity time doesn't go back when a message or document is deleted. This is probably fine.

## Other changes in this round
- **3.1:** added `GROUP_INVITE`, which works like friend requests:
  - It stores only pending invites, at most one per account per group.
  - Accepting adds a `GROUP_MEMBER` row (recording who invited them) and deletes the invite; declining just deletes it.
  - If the inviter's account is deleted, the invite stays valid.
  - Group-invite notifications now point at the invite instead of the group.
- **3.3:** kept as designed, so the "block future requests" toggle creates a full block.
- **3.5:** deferred; `USER_REPORT` is unchanged.
```
- **Validation:** Students reviewed the delete/conflict matrix and the proposed `GROUP_INVITE` flow against the feature requirements and previous design decisions before choosing handling rules.

### Prompt 25

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:25, Dec 3, 2026
- **Prompt:** "i mean for group"
- **Purpose:** To clarify the meaning and implications of group roles in the proposed design (especially superuser/admin semantics).
- **AI Output:**
```
No. The current database has no group tables at all, so there are no group roles yet. Groups exist only in the design doc (`docs/update_database_with_friend.md`).

In that design, `GROUP_MEMBER.ROLE` allows three values:

| Role | Meaning | Limit |
|---|---|---|
| `OWNER` | The creator of the group | At most one per group (`UK_GROUP_MEMBER_OWNER`) |
| `SUPERUSER` | The group's admin role. It comes from the spec's "Kick by superuser": the owner and superusers can remove members | No limit |
| `MEMBER` | Default role for anyone who joins or accepts an invite | No limit |

So there's no role named `ADMIN` for groups; `SUPERUSER` plays that part. Don't confuse it with `ACCOUNT.ROLE = 'ADMIN'`, which is the site-wide admin and has nothing to do with groups.

Three gaps in the design:
- **No way to become a superuser.** Nothing describes how a member is promoted to `SUPERUSER` or demoted back to `MEMBER`, or who is allowed to do it.
- **Permissions aren't enforced by the database.** Who can kick, invite or delete a group is part of the cross-table rules you deferred. For now it's only a label in `ROLE`, and the functions will have to check it.
- **Not defined in the spec.** `friend.md` doesn't say what a superuser can do beyond removing members, for example whether they can invite or remove other superusers.

If you want to rename `SUPERUSER` to `ADMIN`, or add a promote/demote flow, I can add it to the design.
```
- **Validation:** Students cross-checked the explanation against the friend-feature spec and the current design document to confirm the role gaps before deciding on the admin model.

### Prompt 26

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:34, Dec 3, 2026
- **Prompt:** "well we shall add admin role to the group. The rule is creator is admin, only admin can assign admin role to other member. If an admin leave a group with no other admin system shall add him/her to assign a new admin. a group can have many admins. Tell me does files from message in a group  get added to group document"
- **Purpose:** To define group admin-role rules and clarify whether files attached in group messages should also appear as group documents.
- **AI Output:**
```
I added the group admin role to `docs/update_database_with_friend.md`. Nothing is implemented yet.

## Group admin role
- **Roles are now `ADMIN | MEMBER`.** This replaces `OWNER | SUPERUSER | MEMBER`, since with many admins allowed, a separate owner and superuser would just be extra kinds of admin. If you want to keep one of them, tell me.
- **The one-owner limit is removed.** I replaced it with an index that makes admin lookups fast.
- **New rules (G1–G4 in §3.3):**
  - **G1:** the creator is added as `ADMIN` when the group is created.
  - **G2:** a group can have any number of admins.
  - **G3:** only an admin can make another member an admin. The function that changes roles checks this.
  - **G4:** the last admin can't leave. The leave function refuses and returns a "must assign a new admin" result until another admin exists. An optional trigger can enforce this for any other path too.

I read "system shall add him/her to assign a new admin" as "the system asks them to assign a new admin before leaving". Tell me if you meant something else.

Three cases G4 doesn't cover (updated L4 in §5.5):
- **The last admin is also the only member,** so there's nobody to appoint. Should they be allowed to leave and the group deleted?
- **Admins removing other admins.** Can an admin remove or demote another admin? If yes, they could remove the last other admin.
- **The last admin's account is deleted.** Should a member be promoted automatically, or the group deleted?

## Do files from group messages go into the group documents?
Yes. In the current design a group message can't point directly at a file; it can only point at a `GROUP_DOCUMENT`. So every file attached in a group chat appears in the group's documents.

- **Not automatic in the database.** The send-message function must create the `FILE` row, then the `GROUP_DOCUMENT` row, then the message pointing to it. No trigger copies the file over.
- **Deleting the message doesn't remove the document.** It stays in the group's documents.
- **Deleting the document clears the message's attachment.** The message stays; this is Conflict 2, case B in §5.4.
```
- **Validation:** Students reviewed the updated role rules (G1-G4) and the message/document behavior against the intended group workflow and clarified edge cases (G4 gaps) for the next decision round.

### Prompt 27

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:39, Dec 3, 2026
- **Prompt:** "for three cases G4 does not cover. case 1, delete the group as well no need to confirm anything. case 2, i think we shall not implement this for now. case 3, the last admin should be asked to assign a new admin before deleting the account. now summarize the case need ressolving in delete"
- **Purpose:** To resolve the uncovered admin edge cases and obtain a concise summary of delete scenarios that still required decisions.
- **AI Output:**
```
I added your three decisions to the design doc as rules G5–G7 in §3.3:
- **G5:** if the last admin is also the only member, leaving deletes the group with no confirmation.
- **G6:** admins can't remove or demote other admins for now. Removing someone works on `MEMBER` rows only.
- **G7:** the last admin of a group that still has other members can't delete their account until they appoint a new admin. If they're the only member, G5 applies and the group is deleted.

Together with G4, these resolve two of the earlier side effects:
- **L4, a group with no admin:** can't happen any more.
- **L5, an empty group:** can't happen either. The last remaining member is always an admin, and their leaving deletes the group.

## Delete cases still needing a decision

### Conflict 1: choose `CASCADE` (delete the dependent rows too) or `RESTRICT` (refuse the delete)

| Priority | Event | Columns | Why |
|---|---|---|---|
| **Now** | Delete file (`DELETE_FILE` already exists) | #1 `GROUP_DOCUMENT.FILE_ID` | This is the only one the existing code can trigger. It fails with an error today if the file is a group document. |
| **Needed for the feature** | Delete group | #2–#5: `GROUP_MEMBER`, `GROUP_INVITE`, `GROUP_DOCUMENT` and `GROUP_MESSAGE` `.GROUP_ID` | The delete-group button and your new G5 both delete groups. With `RESTRICT`, the group function would have to delete those rows itself, in order. With `CASCADE`, the database does it. |
| Later | Delete account (not designed yet) | #6–#18, 13 columns | Only if account deletion is added. Existing tables already block it today. |
| Later | Delete tag (not designed yet) | #19 `ACCOUNT_INTEREST_TAG.TAG_ID` | Only if tag deletion is added. |

### Conflict 2: empty messages after their attachment is deleted
- **A:** a direct message whose file is deleted becomes empty.
- **B:** a group message whose group document is deleted becomes empty.

Choose one:
- **(a)** keep the message and show "attachment removed";
- **(b)** delete the empty message;
- **(c)** refuse to delete a file or document that a message still uses.

### Other side effects still open
| # | Situation | Choose |
|---|---|---|
| L1 | Notifications still point at a deleted friend request, group invite or message. This happens on every accept, decline or cancel. | Delete the notification too, or keep it and show it by who sent it |
| L2 | Reports still point at a deleted group or message. | Accept the lost evidence, or block the delete while a report is open |
| L3 | Removing a group document, or deleting the group, leaves the actual file behind, still owned by the uploader. | Delete the file too, or keep it |
| L6 | Invites sent by a member who left or was removed stay pending. | Keep them, or delete them |
| L7 | A group's last-activity time doesn't go back when a message or document is deleted. | Accept, which is likely fine |

The most urgent decisions are #1 (file) and #2–#5 (group), because the feature can't work without them.
```
- **Validation:** Students reviewed the added rules (G5-G7) and the delete-case summary against the design doc to ensure the chosen behaviors covered the stated edge cases.

### Prompt 28

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 16:45, Dec 3, 2026
- **Prompt:** "help me identify what is affected by each deletion that would need ressolving"
- **Purpose:** To map the impact of each delete scenario so the team could make informed cascade/restrict/cleanup decisions.
- **AI Output:**
```
Below, every delete event is listed with everything it affects. **⚠** means you still need to decide, **✓** means it's already resolved, and **–** means no action is needed.

## E1. Delete a file (exists now: `DELETE_FILE`)
| Affected | Effect | Status |
|---|---|---|
| `GROUP_DOCUMENT.FILE_ID` (required) | Delete fails, or the group document is deleted | ⚠ Conflict 1 #1: `CASCADE` or `RESTRICT`. If `CASCADE`, everything under E2 also happens |
| `DIRECT_MESSAGE.FILE_ID` | Set to null; a message that only carried the file becomes empty | ⚠ Conflict 2A |
| `ACCOUNT.AVATAR`, `TAG.ICON` | They store the file ID without a foreign key, so they keep pointing at a missing file | – This already happens today and isn't part of the friend feature |

## E2. Delete a group document (removed directly, or caused by E1 or E3)
| Affected | Effect | Status |
|---|---|---|
| `GROUP_MESSAGE.DOCUMENT_ID` | Set to null; a message that only carried the document becomes empty | ⚠ Conflict 2B (doesn't apply under E3, because the messages are deleted too) |
| The `FILE` row | Stays as an orphan, owned by the uploader | ⚠ L3 (doesn't apply under E1, because the file is already gone) |
| `FRIEND_GROUP.UPDATED_TIME` | Doesn't go back | ⚠ L7 (probably fine) |

## E3. Delete a group (delete-group button, or G5)
| Affected | Effect | Status |
|---|---|---|
| `GROUP_MEMBER.GROUP_ID` | Delete fails, or all members are removed | ⚠ Conflict 1 #2 |
| `GROUP_INVITE.GROUP_ID` | Delete fails, or pending invites are removed | ⚠ Conflict 1 #3. If they're removed, E6 effects follow |
| `GROUP_DOCUMENT.GROUP_ID` | Delete fails, or documents are removed | ⚠ Conflict 1 #4. If they're removed, E2 effects follow, so the files become orphans (L3) |
| `GROUP_MESSAGE.GROUP_ID` | Delete fails, or messages are removed | ⚠ Conflict 1 #5 |
| Group-invite notifications | Point at invites that no longer exist | ⚠ L1 |
| Reports on this group or its messages | Point at rows that no longer exist | ⚠ L2 |

## E4. Remove a group member (leave or kick)
| Affected | Effect | Status |
|---|---|---|
| Last admin leaving | Blocked, or the group is deleted if they're the only member | ✓ G4, G5 |
| Kicking an admin | Not allowed | ✓ G6 |
| Pending invites this member sent | Stay valid | ⚠ L6 |
| Their messages and documents | Stay, with them still shown as sender | – |

## E5. Delete a friend request (on every accept, decline or cancel)
| Affected | Effect | Status |
|---|---|---|
| Friend-request notification | Points at the deleted request | ⚠ L1 |

## E6. Delete a group invite (on every accept or decline, or caused by E3)
| Affected | Effect | Status |
|---|---|---|
| Group-invite notification | Points at the deleted invite | ⚠ L1 |

## E7. Delete a friendship (unfriend)
Nothing to resolve. Direct messages between the two stay, and if `DM_POLICY` is friends-only they can't send new ones.

## E8. Delete an account (future; existing tables already block it today)
| Affected | Effect | Status |
|---|---|---|
| Existing tables: `SESSION`, `FILE`, `POST`, `COMMENT`, `VOTE` | Block the delete today | ⚠ Must be solved first if account deletion is ever added |
| 13 required columns: profile, interest tags, friend-request sender and receiver, both friendship columns, group membership, invitee, direct-message sender and receiver, both block/mute columns, notification recipient | Delete fails, or those rows are deleted | ⚠ Conflict 1 #6–#18 |
| Direct messages | If cascaded, the **other person** also loses the conversation | ⚠ Part of #14 and #15 |
| Their files | If file rows are deleted too, E1 happens for every file | ⚠ Depends on #1 |
| Notifications and reports about their messages | Point at missing rows | ⚠ L1, L2 |
| Last admin of a group | Must appoint a new admin first | ✓ G7 |
| Inviter on group members and invites, group-message sender, reporter, reported account, notification actor | Set to null | ✓ Shown as "deleted account" |

## E9. Delete a tag (future; existing tag tables already block it)
| Affected | Effect | Status |
|---|---|---|
| `ACCOUNT_INTEREST_TAG.TAG_ID` | Delete fails, or the tag is removed from users' interests | ⚠ Conflict 1 #19 |

## E10. Delete a message (not in the spec)
| Affected | Effect | Status |
|---|---|---|
| Direct-message notifications | Point at a deleted message | ⚠ L1 |
| Reports on the message | Lose their evidence | ⚠ L2 |
| Attached group document | Stays in the group's documents | – |
| Group last-activity time | Doesn't go back | ⚠ L7 |

Deleting any of these needs no decision, because nothing references them: study profile, interest tag, block/mute, report, notification.

## What to decide, in order
1. **E1 and E3 first.** These are Conflict 1 #1 (file) and #2–#5 (group), plus Conflict 2 A and B. The current code and the delete-group feature depend on them.
2. **L1, L3 and L6** come up in normal use of the feature: every accept or decline, every removed document, every member who leaves.
3. **L2 and L7** are minor.
4. **E8, E9 and E10** can wait until account, tag or message deletion is designed.
```
- **Validation:** Students reviewed the E1-E10 impact table against the database design and feature requirements to confirm which deletions were blocking and which could be deferred.

### Prompt 29

- **Tool:** Claude Code (Claude Opus 5.5), Anthropic — claude.com/claude-code
- **Accessed:** 17:06, Dec 3, 2026
- **Prompt:** "E1 when you delete a file from message, group document regarding the file should be deleted and the whole message containing such file is deleted as well. The file sent in the message is different from avatar and icon, which is different subject. E2, if the document is uploaded through message, the message shall be deleted as well. Note that group document come from message and direct upload to the group documnet section. Since the whole message is deleted its attached file is deleted as well. As message deleted, updated time should be recomputed according the remained things. E3: delete every thing regarding the group including invitation as well as report. E4 last admin leaving ask him/her to assign a new admin if he/she is the only member delete the group as well, remove invitation the removed member sent, retain their message and documents, set their foreign key regarding the removed member to null. E5 yeah do so. E6: yeah. E8: apply stuff regarding friend and group feature as i stated, retain the available behavior on other stuff, i will discuss more with my teammates upon other features. E9: keep as what already have. E10: delete its notification, report, files and group document and upadate last activity time based on the remaining stuff."
- **Purpose:** To specify the final handling decisions for delete cases E1-E10 so the design document could be updated consistently.
- **AI Output:**
```
Now I'll put these decisions into the design doc. First I'll update the delete rule on each foreign key.

I've updated `docs/update_database_with_friend.md` with your decisions for E1–E10. Nothing is implemented. Section 5 now describes what each delete does, and section 4.2 lists the 8 triggers that handle the cleanup.

## What each delete now does
- **E1, delete a file:** the group document holding it is deleted, and so is the whole message (direct or group) it was sent in. Avatars and tag icons are not affected.
- **E2, delete a group document:**
  - If it came from a message, that whole message is deleted.
  - Its file is deleted.
  - The group's last-activity time is recalculated from the messages and documents that remain.
  - Whether a document came from a message or a direct upload is worked out from whether a message points to it. No extra column is needed.
- **E3, delete a group:** everything goes: members, invites, documents and their files, messages, and reports about the group or its messages.
- **E4, member leaves or is removed:**
  - The last admin is refused until they appoint a new admin. If they're the only member, the group is deleted.
  - Invites they sent in that group are deleted.
  - Their messages and documents stay. The message sender and "invited by" fields pointing at them become null.
- **E5 and E6, request or invite answered or cancelled:** its notification is deleted.
- **E8, delete account:** the friend and group rules above apply. The last admin of a group with other members can't delete their account until they appoint a new admin. Everything else (sessions, posts, comments, files) keeps its current behaviour, which still blocks the delete.
- **E9, delete tag:** unchanged; still blocked, like the existing tag tables.
- **E10, delete a message:** its notifications, reports, file and group document are deleted, and the group's last-activity time is recalculated.

These decisions changed a few things in the design:
- Deleting a message's attachment now deletes the message, so messages can't become empty. The "message must not be empty" rule is a normal table check again.
- A file can be attached to only one message, and a document to only one group message.
- Invites now always have a sender, and are deleted along with the sender's account.
- Renaming or editing a group no longer changes its last-activity time, because that time can't be recalculated after a delete.

## Still open (§5.4)
- **O1, direct messages when an account is deleted:** the sender and receiver can't be set to null, because the conversation id is built from them. This can wait until you and your teammates design account deletion.
- **O2, a removed member's documents:** you asked for their references to become null. A document's uploader is the existing `FILE.ACCOUNT_ID` column, which can't be null, so they'll still show as the uploader. They can also still delete that file from their own file list, which removes it from the group (by E1). Either accept this, or add a nullable uploader column on the group document.
- **O3, stored files:** the database now deletes file rows the backend didn't ask for, through cascades and triggers. The backend won't know which stored files to delete. The delete functions could return the paths of removed files, or the backend could run a periodic cleanup.
- **O4, one file in two places:** nothing stops the same file being used in both a direct message and a group document, or in a message and as an avatar. Deleting one would then delete the other. The upload functions should always create a new file for a message.
```
- **Validation:** Students reviewed the updated design document (especially sections 4.2 and 5) to confirm the E1-E10 decisions were reflected and that remaining open issues (O1-O4) were clearly recorded for follow-up.
Validation: 