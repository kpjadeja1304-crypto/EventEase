- [x] Verify Windows installation page and sharing controls (browser states simulated; actual Windows installation remains device-dependent).
- [x] Reduce navigation network waits and unnecessary page work; verify performance regressions.
- [x] Installable app (phone/Windows)
- [x] Audit and correct inner-page theme colors, including glass surfaces, navigation and overlays; verify theme switching without changing the landing page.
- [x] Add and verify role-aware Smart Search for events and pages, preserving the landing design.
- [x] Event photos: organizer photo + event cover, shown to students
- [x] Redesign all inner student, organizer and admin pages with the selected premium direction; leave the front page and its shared visual appearance unchanged.
- [x] Add Dark, Light and System choices across inner pages and accounts; refine the premium design with Premium Midnight Slate v2, preserving the approved front page.
- [x] Full bug audit: fix Event Console crash, login-only registration in database, India-time dates everywhere, correct pass-code hints, verify all role pages.
## Launch blueprint
- [x] A: parallel data loading, E2E flows, 360px check, demo data cleanup
- [x] B: forgot/reset password, privacy + terms, delete account, offline screen
- [x] C: scan vibration/flash, gate mode, add-to-calendar, attendance report
- [ ] D: Play Store package — store assets + guide done; assetlinks.json waits on signing fingerprint from PWABuilder (user)
- [x] E: final proof + README

- [x] Team registration: one student registers a 2-6 member team; every member gets their own QR pass (register_team SQL function + team mode on the register page).
- [x] Rule change: students may register for many events; only same-time (within 4 hours) clashes are blocked, in register, team register and switch.
- [x] Events now have start + end time set by the organizer; student clash rule blocks only overlapping time windows (register, team, switch).
