# iPhone Shortcut build guide — manual family calendar sync

Dashboard support is committed on `feature/dashboard-2.7.0` in commit `063b82e`. This guide defines the matching iPhone Shortcut workflow. The Shortcut itself must be assembled on each iPhone; this repository cannot install a Shortcut on the device.

## Required safety rule
In every **Find Calendar Events** action, add a Calendar filter and explicitly choose the existing shared calendar「家庭」. Do not leave the calendar filter blank. Never query all calendars. The user must grant Calendar access on the iPhone.

## Shortcut A — Dashboard JSON → Apple「家庭」
1. Add **Get File** (or **Select File**) and choose `family-dashboard-to-apple.json` exported by the Dashboard.
2. Add **Get Contents of File**.
3. Add **Get Dictionary from Input**.
4. Get the `calendar_name` value and use **If** to stop unless it equals「家庭」.
5. Get the `events` array.
6. Use **Repeat with Each** over the events.
7. For each dictionary, read `dashboard_id`, `title`, `starts_at`, `ends_at`, `location`, `all_day`, and `description`.
8. Find the event in calendar「家庭」 whose Notes contain the exact marker `[FD-ID:<dashboard_id>]`.
9. If found, use **Edit Calendar Event** to update title, start/end, location and notes. If not found, use **Add New Event**, explicitly set Calendar to「家庭」, and set Notes to `[FD-ID:<dashboard_id>]\\n<description>`.
10. Show a completion alert with created/updated counts.

Do not remove events in this first version.

## Shortcut B — Apple「家庭」 → Dashboard JSON
1. Add **Find Calendar Events**.
2. Set Calendar filter explicitly to「家庭」.
3. Set Start Date to within the same window used by Dashboard export: 90 days in the past through 365 days in the future. If the action UI cannot express both bounds, use a broad range then filter dates in the Shortcut.
4. Sort by Start Date.
5. Use **Repeat with Each** and extract Title, Start Date, End Date, All Day, Location, and Notes.
6. For each event, build a Dictionary with:
   - `dashboard_id`: UUID parsed from Notes marker `[FD-ID:UUID]`, if present; otherwise an empty string
   - `title`
   - `starts_at`: ISO-8601 timestamp with timezone
   - `ends_at`: ISO-8601 timestamp with timezone
   - `all_day`
   - `location`
   - `notes`
7. Build the top-level Dictionary:
   - `version`: 1
   - `calendar_name`:「家庭」
   - `direction`: `apple_to_dashboard`
   - `generated_at`: current date/time in ISO-8601
   - `events`: the list of event dictionaries
8. Use **Get Text from Input** / **JSON** formatting as available in the current iOS version, then **Save File** as `apple-to-family-dashboard.json`.
9. Open the Dashboard, tap「匯入捷徑行程檔」, and select that file.

## Import behavior in Dashboard
- Requires an active Dashboard login and household membership.
- Accepts only version 1 and calendar name「家庭」.
- Matches by `dashboard_id` when Notes contain the Dashboard marker; otherwise falls back to exact title + start + end match to reduce duplicate imports.
- Adds or updates shared events through the signed-in Supabase client and existing RLS.
- Does not delete any events.
- Skips invalid events and reports counts.
- Private calendars are never queried by the Dashboard. Shortcut A and B must each explicitly filter to「家庭」.

## Important limitation / next hardening step
The exact title/start/end fallback is a duplicate-reduction measure, not a guaranteed permanent identity. The next iteration should persist a stable mapping for Apple-originated events and add conflict handling before enabling automatic deletion. If the Notes marker is edited or removed manually, the Shortcut may no longer identify the corresponding Dashboard event.

## Manual test
1. Create a temporary event in Dashboard; export; run Shortcut A; verify it appears in Apple「家庭」.
2. Export again and rerun Shortcut A; verify no duplicate is created.
3. Create a temporary event directly in Apple「家庭」; run Shortcut B; import in Dashboard; verify it appears.
4. Edit the Dashboard-originated Apple event title/time; run Shortcut B and import; verify the Dashboard event updates via marker.
5. Create a private-calendar test event; verify it does not appear in the exported JSON.
6. Do not test deletion yet.
