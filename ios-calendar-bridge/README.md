# iOS Calendar Bridge — implementation plan

## Goal
Provide true two-way synchronization between the existing shared iCloud calendar named “家庭” and the Family Dashboard shared calendar. Do not synchronize either spouse's private calendars.

## Important platform boundary
The Safari dashboard cannot call EventKit. A signed iOS companion app is required to access EventKit. A web-only change cannot provide reliable two-way iCloud Calendar synchronization.

## Proposed architecture
- iOS companion app (SwiftUI + EventKit) runs on each spouse's iPhone.
- The user explicitly selects the existing shared iCloud calendar named “家庭” during setup. Never infer the target from the display name alone; persist the selected calendar identifier and show the selected account/calendar in settings.
- The app signs in to the same Supabase project using Supabase Auth (separate native-app session; Safari cookies/session are not shared).
- The app synchronizes only events in the selected shared calendar with rows in public.calendar_events where scope='shared' and household_id is the signed-in user's household.
- Use a durable mapping between Supabase event UUID and EventKit calendar item external identifier. Do not rely only on EventKit eventIdentifier, which may change.
- Store sync origin/version metadata to prevent echo loops and duplicate inserts.
- Deletions require tombstones or explicit mapping state so a deletion on either side propagates once and does not recreate the event.
- Detect concurrent edits and surface a conflict rather than silently overwriting.

## Privacy and authorization
- Request EventKit write-only/full-access permission only when the selected sync mode requires it; current two-way design requires reading the selected calendar, so request the least access level supported by the target iOS version and explain why.
- Never upload or display events from calendars other than the explicitly selected “家庭” calendar.
- Never send private event titles, dates, locations, attendees, or notes to Supabase.
- Validate household membership through existing RLS. Never ship a Supabase service-role key in the app.
- The user can pause sync, disconnect the calendar, and clear local mapping state without deleting Apple or Dashboard events.
- Because EventKit permission is granted at device level, the implementation must still strictly filter all EventKit queries and mutations to the selected calendar identifier.

## Sync behavior
1. Initial connect: user selects the existing shared iCloud calendar. Preview a count/date range of events before first import.
2. Apple → Dashboard: detect changes to the selected calendar, upsert matching shared events, and propagate deletions using mappings.
3. Dashboard → Apple: subscribe to calendar_events changes while active and reconcile creates/updates/deletes in the selected Apple calendar.
4. Reconcile on app launch/resume and after connectivity returns. iOS background execution is opportunistic, not guaranteed; do not promise instant background sync while the app is closed.
5. Use a stable source identifier per device/calendar connection and idempotent operations.

## Database work needed (not applied by this planning document)
- Add external calendar identity fields to calendar_sources (selected calendar identifier should be stored locally on device; do not treat it as a server credential).
- Add a private mapping table keyed by (owner_id, calendar_event_id) with external event identifier, selected calendar fingerprint, last synchronized hashes/timestamps, and deletion state.
- Add RLS so a user can only manage their own mapping rows and only map shared events in their household.
- Consider a database trigger or RPC to update updated_at and a conflict/version field.
- Keep all new mapping data separate from calendar_events to avoid exposing Apple identifiers in ordinary dashboard queries.

## Delivery and validation
- Keep 2.6.0 and the already-tested 2.7.0 preview unchanged.
- Build the companion app in Xcode, sign it for both iPhones, and test with the existing shared iCloud calendar.
- Test create/update/delete in both directions, duplicate prevention, simultaneous edits, offline recovery, and private-calendar isolation.
- Do not merge or label the feature complete until both devices pass the tests.
