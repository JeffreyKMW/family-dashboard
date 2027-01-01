# Manual Apple Calendar ↔ Family Dashboard sync (Shortcuts-first)

## Scope for phase 1
Build a user-initiated, two-way sync for the existing shared iCloud calendar named「家庭」. No iCloud password, CalDAV credential, third-party calendar provider, or background cloud credential is used.

## Important iOS boundary
Shortcuts can use the built-in Calendar actions (Find Calendar Events, Get Details of Calendar Events, Add New Event, Edit Calendar Event, Remove Events). A web page cannot invoke those actions directly or read the iPhone Calendar database. The user must explicitly run a Shortcut and grant Calendar access. Apple documents Find actions as retrieving device content and Calendar event creation/editing as local Calendar operations.

## Phase 1 interaction
Use a manual transfer bundle rather than placing a long-lived privileged credential in a Shortcut:
1. In the signed-in Dashboard, export the shared-family event set as a JSON transfer file.
2. Open/run the Shortcut and select that file from Files. The Shortcut reads the file and reconciles only the explicitly selected「家庭」calendar.
3. The Shortcut exports the selected「家庭」calendar events as a JSON file to a dedicated Files folder.
4. Return to Dashboard and import that JSON file. The signed-in Dashboard applies changes using the current Supabase Auth session and existing RLS.
5. Display counts for added, updated, skipped, and deleted events; require confirmation before any deletion.

This is a deliberate two-stage manual handoff. A pure Shortcut cannot silently access the Safari page's Supabase Auth session or its in-memory token. Do not embed a Supabase secret/service-role key, Apple password, or permanent privileged sync token in the Shortcut.

## Data contract
Transfer bundle version: 1
- `version`: integer, currently 1
- `calendar_name`: must equal「家庭」
- `generated_at`: ISO-8601 timestamp
- `events`: array of events with `external_id`, `title`, `description`, `location`, `starts_at`, `ends_at`, `all_day`, `updated_at`
- `deleted_external_ids`: array of explicit tombstones; never infer deletion merely because an event is absent from an export window.

## Matching and safety rules
- Select the target calendar manually on each iPhone; verify the selected calendar name is exactly「家庭」 before proceeding. Never search or export all calendars.
- Query only a bounded window (default: 90 days in the past through 365 days in the future) to avoid huge exports; show the window in the confirmation.
- Keep a durable mapping between Apple external event identifier and Dashboard UUID in the transfer data. Do not use title/time alone as a permanent key.
- Prefix or store a stable Dashboard event UUID in a dedicated metadata field in the event notes only if the user approves that visible marker. Otherwise use a local mapping file in Files.
- Never delete an Apple or Dashboard event during initial import. First phase uses create/update only. Add deletion propagation only after mapping and tombstone behavior are tested.
- On simultaneous edits, do not silently overwrite. Report the conflict and let the user choose which copy to keep.
- The Dashboard import must use the current signed-in user's Supabase client, existing RLS, and shared household membership. No service-role key in browser or Shortcut.
- Personal Apple calendars are out of scope and must not be queried, exported, displayed, or uploaded.

## Test checklist
- [ ] Shortcut lists only the「家庭」calendar.
- [ ] Apple → Dashboard: one test event imports with correct title, time, location, notes, and all-day status.
- [ ] Dashboard → Apple: one test event creates in「家庭」, not the default/personal calendar.
- [ ] Re-run does not duplicate either event.
- [ ] Editing either side updates the mapped counterpart.
- [ ] Private calendar test event is absent from transfer file and Dashboard.
- [ ] Deletion is disabled until tombstone mapping is verified.
- [ ] Both spouses test separately on their own iPhones.

## Later phases (not part of phase 1)
- Phase 2: offer a manual Shortcut launch from the Dashboard using a documented Shortcuts URL/deep link, where supported.
- Phase 3: add an iOS App automation trigger for opening the Dashboard. This is still user-device automation, not server push.
- Phase 4: add time-of-day automations. iOS does not provide minute-interval scheduling in personal automations.
