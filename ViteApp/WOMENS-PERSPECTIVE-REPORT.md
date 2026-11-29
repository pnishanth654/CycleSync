# CycleSync — Women's Perspective QA Report

**Date:** 2026-11-08  
**Tester:** QA from a woman user perspective  
**Test User:** Priya Sharma, Age 28, logged a period day with medium flow, cramps, bloating, fatigue, mood swings, food cravings  
**Environment:** Windows 11, Vite 8.0.2 (port 5173), Express 5 backend (port 3000), PostgreSQL (Neon)

---

## Part 1: New Bugs Found

### BUG-009: Dashboard crashes if API returns error instead of array (Critical)
- **File:** `src/App.jsx` — Dashboard, HistoryScreen, ProfileScreen `loadData` functions
- **Steps:** Intermittent Neon PostgreSQL DNS failures cause the API to return `{error: "DB Error"}` instead of `[]`.
- **Expected:** Dashboard degrades gracefully with "No data" state.
- **Actual:** `TypeError: logs.slice is not a function` — white screen crash.
- **Status:** FIXED — Added `Array.isArray()` guard in all three screens.

### BUG-010: "Member since" date format is ambiguous (Medium)
- **File:** `src/App.jsx` — ProfileScreen (line ~757)
- **Current:** "Member since: 8/11/2026"
- **Problem:** In India (default country code +91), dates are DD/MM/YYYY, so this reads as "8 November". But in US format, it reads as "August 11". The `toLocaleDateString()` output depends on browser locale.
- **Fix:** Use explicit format: `toLocaleDateString("en-IN", { day: "numeric", month: "long", year: "numeric" })` → "8 November 2026"
- **Status:** FIXED

### BUG-011: Log form flashes default values before loading saved entry (Low)
- **File:** `src/App.jsx` — LogScreen (line ~346-358)
- **Steps:** Save a log entry, then navigate back to the Log tab.
- **Expected:** Form shows saved values immediately.
- **Actual:** Form briefly shows defaults (flowLevel 2/Light, pain 3, energy 3, mood 3) for ~500ms before the fetch completes and updates to saved values (Medium flow, pain 6, etc.).
- **Fix:** Show a loading skeleton or spinner until the fetch completes, or use `useState(null)` and render nothing until data arrives.
- **Status:** FIXED — Added `dataLoaded` state with loading skeleton.

### BUG-012: History cards don't show blood color, clotting, or discharge (Medium)
- **File:** `src/App.jsx` — HistoryScreen (line ~646)
- **Steps:** Log an entry with blood color "Bright Red", clotting level 1, and any discharge. Navigate to History.
- **Expected:** All logged data is visible.
- **Actual:** Only flow level, pain, mood, energy, symptoms, and notes are shown. Blood color, clotting, and discharge are logged to the DB but invisible in history.
- **Impact:** Women tracking cervical changes and clotting patterns can't see their data — defeats the purpose of logging it.
- **Status:** FIXED — Blood color, clotting, and discharge now shown as tags in history cards.

### BUG-013: No edit or delete for past entries (Medium)
- **File:** `src/App.jsx` — HistoryScreen
- **Steps:** View a past entry in History. Try to edit or delete it.
- **Expected:** Ability to correct mistakes or remove entries.
- **Actual:** No edit or delete option. The Log screen only allows editing TODAY's entry (via date picker). Past entries are permanently locked.
- **Impact:** A woman who accidentally logs wrong data (e.g., wrong flow level) has no way to fix it.
- **Status:** FIXED — Edit and Delete buttons added to history cards, plus backend DELETE route.

### BUG-014: Recent Entries on Dashboard are not clickable (Low)
- **File:** `src/App.jsx` — Dashboard (line ~580 area)
- **Steps:** Click on a recent entry card on the Dashboard.
- **Expected:** Opens the entry details or navigates to editing.
- **Actual:** Nothing happens. Entries are display-only.
- **Status:** FIXED — Dashboard entries now clickable, navigate to edit form.

### BUG-015: No password strength indicator on registration (Low)
- **File:** `src/App.jsx` — RegisterScreen (line ~176)
- **Steps:** Type a weak password like "123" during registration.
- **Expected:** Visual feedback on password strength, especially for a health app with sensitive data.
- **Actual:** No indicator. Any password is accepted by the frontend (backend has no minimum length enforcement either).
- **Status:** FIXED — 4-level strength indicator (Weak/Fair/Good/Strong) with color-coded progress bars.

---

## Part 2: UX Gaps from a Woman's Perspective

### A. Registration & Onboarding Gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| No cycle onboarding | App never asks when your last period was, your typical cycle length, or if you're on contraception. First-time users start with zero context — the app assumes "day 1" is whenever you first log. | **Critical** |
| Gender is hardcoded | "Female 🚺" is read-only. Trans men, non-binary, and intersex people also menstruate. At minimum, make it a dropdown or hide it. | High |
| No health conditions intake | Conditions like PCOS, endometriosis, fibroids, and thyroid disorders significantly change what's "normal." The app should ask during onboarding. | High |
| No contraception type | Whether a woman is on the pill, IUD, implant, or nothing fundamentally changes cycle predictions and what to track. | High |
| No TTC mode | Women trying to conceive need completely different data: BBT, ovulation tests, cervical mucus quality, intercourse timing. | High |
| Age 10-60 limit too rigid | Post-menopausal women in their 60s may still want to track symptoms. The error message "Age must be between 10-60" feels dismissive. | Low |

### B. Daily Logging Gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| No sexual activity tracking | Critical for fertility awareness, STI risk tracking, and understanding post-intercourse symptoms. | **Critical** |
| No medication tracking | Birth control pills must be taken at the exact same time daily. Pain medication, hormonal treatments, supplements — all affect the cycle. | **Critical** |
| No BBT (Basal Body Temperature) | The gold standard for ovulation confirmation. Essential for fertility tracking. | High |
| No ovulation test result logging | LH strip results (positive/negative/peak) are standard in period apps. | High |
| No sleep quality/duration | Sleep disruption is one of the most common PMS and period complaints. | High |
| No weight tracking | Weight fluctuation is a key cycle symptom and important for PCOS management. | Medium |
| No water intake tracking | Hydration significantly affects cramps, bloating, and energy. The app has a hydration reminder but no way to log intake. | Medium |
| No exercise/workout logging | Exercise impacts period pain, mood, and cycle regularity. | Medium |
| No libido tracking | Sex drive varies significantly across the cycle — a useful pattern to track. | Medium |
| Missing symptoms | Dizziness, hot flashes, anxiety/depression, diarrhea/constipation, pelvic pressure, joint pain, leg cramps, irritability, crying spells, brain fog, vaginal dryness, vaginal itching | Medium |
| Discharge options too simple | "Stretchy" doesn't distinguish between egg-white (fertile) and sticky (non-fertile). Cervical mucus tracking needs: dry, sticky, creamy, watery, egg-white, wet. | Medium |
| No pregnancy test result | Quick way to log positive/negative/faint-line test results. | Medium |
| No spotting between periods | Spotting option exists in symptoms but can't log "intermenstrual bleeding" separate from period flow. | Low |

### C. Dashboard & Analytics Gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| No calendar view | Women want to see their cycle on a monthly calendar — period days colored, predicted dates marked, fertile window highlighted. This is the #1 feature in every competing app (Flo, Clue, Ovia). | **Critical** |
| No fertile window prediction | For both TTC and avoidance: "You're in your fertile window" or "Ovulation expected on Nov 20." | **Critical** |
| No cycle irregularity alerts | If a period is late by more than 7 days, or a cycle is unusually short/long, the app should flag it. | High |
| No PMS prediction | "PMS may start around Nov 25. Be gentle with yourself." | High |
| No trend charts | Pain trend over last 6 cycles, mood patterns, flow comparison month-to-month. | High |
| No cycle comparison | "This cycle vs last cycle" — did pain decrease? Was flow lighter? | Medium |
| No period day counter | "You're on day 3 of your period" (vs day 3 of cycle — different things). | Medium |
| No symptom pattern insights | "You tend to get headaches on cycle days 12-14" or "Cramps are worst on day 2." | Medium |
| Cycle length hardcoded to 28 | Most women don't have exactly 28-day cycles. The app calculates average but there's no way to manually set expected length. | Medium |
| No widget/quick-log | A one-tap "I started my period" button instead of navigating to the full log form. | Low |

### D. Reminders Gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| No custom reminders | Can't add own reminders (e.g., "Take pill at 9 PM", "Doctor appointment Dec 15"). | **Critical** |
| No medication reminders | Birth control pill timing is critical — missed by even 3 hours can reduce effectiveness. | **Critical** |
| No custom time selection | Reminder times (8:00 PM) are hardcoded. Can't customize when each reminder fires. | High |
| No PMS preparation reminder | "PMS may start in 3 days. Stock up on comfort foods and plan lighter activities." | Medium |
| No breast self-exam reminder | Monthly health reminder that's easy to forget. | Low |
| No Pap smear/screening reminder | Annual gynecology checkup reminder. | Low |

### E. Profile & Data Gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| No profile editing | Can't change name, email, password, or DOB after registration. | High |
| No data export | Can't export cycle data to share with a doctor or back up. PDF or CSV export for medical appointments. | High |
| No health provider sharing | Generate a link or PDF summary for a gynecologist visit. | High |
| No partner sharing | Share cycle predictions (not details) with a partner — "period expected in 3 days." | Medium |
| No account deletion | No way to delete account or all data (GDPR/privacy concern). | Medium |
| No app lock/PIN | Period tracking data is deeply private. No PIN, fingerprint, or Face ID protection. | Medium |
| No privacy policy | App says "Safe, private, and just for you" but doesn't explain where data is stored (cloud DB), who can access it, or data retention. | Medium |
| No profile photo/avatar | Personalization is missing. | Low |
| No health conditions section | No place to document ongoing conditions (PCOS, endo, fibroids) that contextualize all tracking. | High |
| No pregnancy mode | When a woman gets pregnant, she needs prenatal tracking, not period tracking. An app toggle. | Medium |
| No perimenopause mode | Women 40+ need different tracking (irregular cycles, hot flashes, night sweats). | Medium |

---

## Part 3: What Else a Woman Needs (Feature Recommendations)

### Must-Have Features (Expected in Any Period App)

1. **Calendar View** — A monthly calendar showing: period days (red/pink), predicted period (striped), fertile window (green), ovulation day (star). Every major competitor has this. It's the primary way women interact with cycle data.

2. **Fertile Window & Ovulation Tracking** — Based on cycle length and logged data, predict the 5-day fertile window and ovulation day. Show it prominently for both women trying to conceive and those avoiding pregnancy.

3. **Medication/Pill Tracker** — A daily "Did you take your pill?" prompt at a user-set time. Critical for birth control effectiveness. Show a streak counter and missed-pill alerts.

4. **Cycle Predictions & Alerts** — "Period expected in 3 days" push notification. "Your period is 5 days late — consider a test." "Your cycle was 35 days — longer than your 28-day average."

5. **Data Export for Doctor** — One-tap PDF report: "Last 6 cycles, average length, average flow, common symptoms, pain trends." Women bring this to gynecologist appointments.

### High-Value Features (Differentiation)

6. **Symptom Pattern Recognition** — "You've reported cramps on day 1-3 of your last 4 periods" or "Headaches correlate with your ovulation window." Help women see patterns they might miss.

7. **Partner Mode** — A separate view (via shared link) that shows: "Period expected Nov 28 - Dec 3. Be supportive and bring chocolate." No private details, just dates and a gentle message.

8. **Community/Anonymous Forum** — A safe space to ask: "Is this normal?" or "Anyone else experience X?" Women's health carries significant stigma; anonymous peer support helps.

9. **Exercise & Period Syncing** — Suggest phase-appropriate workouts: lighter yoga during menstruation, HIIT during follicular, steady cardio during ovulation, gentle movement during luteal.

10. **Nutrition Guide by Phase** — Iron-rich foods during period, omega-3 during follicular, antioxidants during ovulation, magnesium during luteal. The AI suggestions try to do this but are currently broken.

### Nice-to-Have Features

11. **Mood Journal with Prompts** — Instead of just a 1-5 slider, offer prompted journaling: "What triggered this mood?" "What helped you feel better?"

12. **Period Product Tracker** — Log pad/tampon/cup changes to track flow more accurately and detect abnormal bleeding.

13. **Body Temperature Widget** — Integration with smart thermometers for BBT tracking.

14. **Water Intake Tracker** — Daily goal (2-3L) with logging, not just a reminder.

15. **Weight & Measurements Tracker** — Track weight fluctuation across the cycle; helps with PCOS, body image, and medical monitoring.

---

## Part 4: Summary

### Bugs Found This Round
| # | Bug | Severity | Status |
|---|-----|----------|--------|
| BUG-009 | Dashboard crash on non-array API response | Critical | **FIXED** |
| BUG-010 | Ambiguous date format on Profile | Medium | **FIXED** |
| BUG-011 | Log form flashes defaults before loading saved data | Low | **FIXED** |
| BUG-012 | Blood color, clotting, discharge missing from History | Medium | **FIXED** |
| BUG-013 | No edit/delete for past entries | Medium | **FIXED** |
| BUG-014 | Recent entries on Dashboard not clickable | Low | **FIXED** |
| BUG-015 | No password strength indicator | Low | **FIXED** |

### Previous Round (Still Open)
| # | Bug | Severity | Status |
|---|-----|----------|--------|
| BUG-002 | Gemini API key leaked/blocked | Critical | Needs new API key |

### Top 10 Missing Features (Priority Order)
1. Calendar view with cycle visualization
2. Fertile window & ovulation prediction
3. Cycle onboarding (last period date, cycle length, contraception)
4. Medication/pill tracker with daily reminders
5. Custom reminders with time selection
6. Data export for doctor visits (PDF/CSV)
7. Health conditions profile (PCOS, endometriosis, etc.)
8. Symptom pattern recognition & trend charts
9. ~~Edit/delete past log entries~~ (**FIXED**)
10. App lock/PIN for privacy

### Verdict
The app has a solid foundation — clean UI, good daily logging fields, nice AI integration concept, and proper authentication. But from a woman's perspective, it's missing the features that would make it a daily companion rather than a simple diary. The biggest gaps are: **no calendar view** (the most-used feature in competing apps), **no fertility tracking** (ovulation/fertile window), **no medication tracking** (critical for pill users), and **no cycle predictions/alerts** (the core value proposition of a period app). Adding these four features would elevate CycleSync from a basic logger to a genuinely useful health tool.
