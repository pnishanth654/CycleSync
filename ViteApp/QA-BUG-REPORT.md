# CycleSync QA Bug Report

**Date:** 2026-11-08
**Tester:** QA Analyst (automated end-to-end testing)
**Environment:** Windows 11, Vite 8.0.2 dev server (port 5173), Express 5 backend (port 3000), PostgreSQL (Neon)
**Status:** All bugs fixed except BUG-002 (requires new API key from Google)

---

## Critical Bugs

### BUG-001: Registration bypasses OTP/email verification (Security)
- **File:** `server/index.js:78`
- **Steps:** Send a POST to `/api/auth/register` without an `otp` field in the body.
- **Expected:** Registration should fail without email verification.
- **Actual:** Account is created successfully. The OTP check is inside `if (email && otp)`, making it conditional — omitting `otp` skips verification entirely.
- **Impact:** Anyone can create accounts with arbitrary email addresses without proving ownership.
- **Status:** FIXED — OTP is now mandatory; requests without `otp` return 400.

### BUG-002: Gemini API key flagged as leaked (Security/Config)
- **File:** `server/.env` (GEMINI_API_KEY)
- **Steps:** Click "Refresh" on AI Wellness Suggestions or "Generate" on AI-Suggested Reminders.
- **Expected:** AI-generated content appears.
- **Actual:** 500 Internal Server Error. Backend logs: `[403 Forbidden] Your API key was reported as leaked. Please use another API key.`
- **Impact:** All AI features (Dashboard suggestions, Profile insights, Reminder suggestions) are completely non-functional.
- **Status:** NOT FIXED — Requires generating a new API key from Google AI Studio and updating `.env`.

---

## High Bugs

### BUG-003: "Member since: Invalid Date" on Profile screen
- **File:** `src/App.jsx:757`
- **Steps:** Log in and navigate to the Profile tab.
- **Expected:** "Member since: 8/11/2026" (or localized equivalent).
- **Actual:** Displays "Member since: Invalid Date".
- **Root cause:** Login API returns `created_at` (snake_case from PostgreSQL row) but frontend references `user.createdAt` (camelCase). Registration returns `createdAt` correctly, so the bug only appears after login.
- **Status:** FIXED — Login route now maps `created_at` to `createdAt`.

### BUG-004: Mobile layout completely broken (375px viewport)
- **File:** `src/App.jsx` (multiple components)
- **Steps:** View any screen at mobile width (375px).
- **Observed issues:**
  1. Bottom navigation bar shows only 3 of 5 tabs — Reminders and Profile tabs are hidden/clipped off-screen.
  2. Dashboard stats grid (Total Logs / Avg Pain / Avg Mood) only shows 2 of 3 columns.
  3. AI Wellness Suggestions text is truncated; "Refresh" button is partially clipped behind right edge.
  4. Recent Entries card text overflows and gets cut off.
- **Impact:** The app is effectively unusable on mobile devices — users cannot access Reminders or Profile screens.
- **Status:** FIXED — Nav uses `flex: 1` with `minWidth: 0`; stats grid gap reduced; AI section wraps.

---

## Medium Bugs

### BUG-005: Grammar error — "1 entries tracked"
- **File:** `src/App.jsx:635`
- **Steps:** Navigate to History with exactly 1 log entry.
- **Expected:** "1 entry tracked"
- **Actual:** "1 entries tracked" — no singular/plural handling.
- **Fix:** `{logs.length} ${logs.length === 1 ? 'entry' : 'entries'} tracked`
- **Status:** FIXED

---

## Low Bugs

### BUG-006: Reminder toggle switches have no accessibility
- **File:** `src/App.jsx:832`
- **Steps:** Navigate to Reminders screen with a screen reader or keyboard-only navigation.
- **Expected:** Toggle switches are focusable, have ARIA labels, and announce state.
- **Actual:** Toggles are plain `<div>` elements with `onClick`. They are not keyboard-focusable, not announced by screen readers, and have no ARIA role/label.
- **Fix:** Use `<button role="switch" aria-checked={r.active}>` or a proper checkbox input.
- **Status:** FIXED — Changed `<div>` to `<button role="switch" aria-checked={...} aria-label={...}>`.

### BUG-007: Unused imports and constants
- **File:** `src/App.jsx`
- **Details:**
  - Line 1: `useRef` imported from React but never used anywhere.
  - Line 342: `MOODS` constant defined but never referenced.
- **Impact:** Dead code, minor bundle bloat.
- **Status:** FIXED — Removed both.

### BUG-008: useEffect missing dependency arrays
- **File:** `src/App.jsx` (lines 492, 620, 698, 794)
- **Details:** Multiple useEffect hooks have empty `[]` dependencies but reference `user.id` and `token` from component props inside their callbacks. Violates React's exhaustive-deps rule.
- **Impact:** Low in practice (user/token are stable during a session), but would cause stale data if the component architecture ever changed.
- **Status:** FIXED — Added `[user.id, token]` to all affected useEffects.

---

## Passed Tests

| Feature | Status | Notes |
|---------|--------|-------|
| Splash screen | PASS | Renders correctly, auto-advances |
| Registration form validation | PASS | "Please fill all fields" on empty submit |
| Login form validation | PASS | "Email and password required" on empty submit |
| Login wrong credentials | PASS | "Invalid password" error displayed |
| Forgot Password validation | PASS | "Enter your email address first" for empty; "No account found" for unknown email |
| Forgot Password navigation | PASS | "Back to Login" works correctly |
| Dashboard empty state | PASS | Shows "No logs yet", "Start logging", zeroed stats |
| Dashboard with data | PASS | Cycle ring, phase, next period, stats all update correctly after logging |
| Journal Log entry creation | PASS | All fields (flow, blood color, clotting, pain, energy, mood, discharge, symptoms, notes) work; save button shows "Saving..." then redirects to Dashboard |
| History screen | PASS | Shows entries with correct data, date, symptoms, notes |
| History filters | PASS | All Entries, Period Days, High Pain, Low Mood filters work correctly |
| Reminders toggles | PASS | Toggle switches change state and persist via API |
| Profile display | PARTIAL | Name, email, age, stats correct; "Member since" broken (BUG-003) |
| Session persistence | PASS | Page refresh retains login state and navigates to Dashboard |
| Nav bar (desktop) | PASS | All 5 tabs navigate correctly |
| Password not leaked | PASS | Login response excludes `password_hash` |

---

## Summary

- **Critical:** 2 (OTP bypass, leaked API key)
- **High:** 2 (Invalid Date on Profile, mobile layout broken)
- **Medium:** 1 (grammar)
- **Low:** 3 (accessibility, dead code, React patterns)
- **Total bugs found:** 8
