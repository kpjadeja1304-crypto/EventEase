
## Project rules
- Browser installation uses the manifest and public /install page; downloadable Windows releases use an isolated Electron client of the published HTTPS app with sandboxing and restricted navigation, because TanStack SSR cannot be shipped as a static file:// page.
- Protected navigation checks the locally managed session instead of remotely fetching the user on each click; database RLS and authenticated server functions remain the security boundary.
- Explore retrieves public aggregate seat counts in one bounded batch RPC rather than one request per event; participant details stay protected by existing RLS.
- Startup splash is rendered in initial HTML and a head-time session-storage check hides it on repeat visits before first paint; an in-memory fallback and shared lightweight pending loader avoid replaying the intro or delaying navigation.
- Smart Search reuses browser RLS queries and role-specific destination definitions; fetch event results only while open to keep normal navigation fast.
- Inner-page theming uses a shared persisted preference with reactive system appearance and route-scoped tokens for navigation, banners, glass hover states and body-portaled overlays; the landing hero keeps its original look, and landing sections below it use a locally scoped dark-glass token wrapper so theme changes never restyle the landing page.
- Landing workflow uses flat icon nodes and CSS connecting-line animations in a single horizontally scrollable row, with scoped landing tokens and reduced-motion support, to keep the sequence clear without WebGL.
- All data access goes through the browser Supabase client with RLS; check-in, registration and ticket lookup run as SECURITY DEFINER SQL functions so capacity/duplicate rules are enforced atomically in the database.
- Organizer pages live under `src/routes/_authenticated/` and render inside `AppShell`; the working event is shared across pages via `usePickedEvent` (localStorage) so every page shows the same event.
- Colors/fonts come only from tokens in `src/styles.css`; QR codes always render dark-on-white so they stay scannable.
- Check-in serializes verification with a synchronous ref lock until its result dialog closes; this prevents repeated camera frames from overwriting feedback or issuing concurrent check-ins.
- Roles (student/organizer/admin) live in `user_roles`, checked via `has_role()` in RLS and SQL functions; pages declare required roles with `AppShell allow`, so access rules stay in the database, not the UI.
- Events can be split into halls (`event_zones`) with organizers assigned via `zone_staff`; hall staff may only check in passes of their own hall (enforced in `check_in_participant`), so per-hall attendance stays accurate.
- Event scheduling rules (one event per calendar day in India time, no past start, capacity >= registrations) and the student time-clash rule (many events allowed, but no two passes whose [starts_at, ends_at] windows overlap — organizers set start and end time on every event) live in the `validate_event` trigger and registration SQL functions, so they hold no matter which screen makes the change.
- All user-facing dates/times format with `timeZone: "Asia/Kolkata"` (en-IN), so displayed times match the India-time scheduling rules on every device.
- Account deletion runs in an authenticated server function that checks role/ownership before using the admin client, so users can only delete themselves and admins/event owners are blocked.

- Team registrations go through the register_team SECURITY DEFINER function: the leader (member 1, signed-in email) gets user_id set, teammates get pass-only rows, each with a unique code; the time-clash rule still applies to the leader.
- Team dashboards, member edits and organizer team stats go through team_overview / update_team_member / event_team_stats SECURITY DEFINER functions, so only the leader, team members (own row only) and event managers see team data; the team master QR (TEAM-<id>) never checks anyone in.
