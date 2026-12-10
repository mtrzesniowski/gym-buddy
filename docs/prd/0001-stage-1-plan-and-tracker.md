# PRD 0001: Stage 1, Plan and tracker

- **Status:** draft
- **Date:** 2026-12-10
- **Terms:** every capitalised term is defined in [CONTEXT.md](../../CONTEXT.md).
- **Decisions this builds on:** [ADR-0001](../adr/0001-coach-is-an-llm-inside-the-app.md) to [ADR-0005](../adr/0005-coach-model-access-gateway-now-eu-in-production.md).

## Problem statement

The author wants to train with a Plan written for their own body, history, schedule and posture, and to log every Session against it. Today there is no app and no Plan. Without real Sessions logged against a Plan, the later stages (the Interview, Posture Assessments, Check-ins and Plan Revisions) have no data to work from.

Stage 1 delivers the smallest product the author can train with every week:

- a first Plan written by the real Coach;
- an iOS app that runs Sessions against that Plan, offline-safe;
- a rest timer that cannot be missed;
- Progression that says what to lift next time.

It also chooses which model handles each Coach task, by comparing candidates on the same inputs.

## Solution

1. **A dev script writes the first Plan.** It runs the same Coach code, prompts and Plan schema that the app will use later. Its inputs are a local Athlete Profile file and the author's posture photos. It first produces Posture Observations, which the author confirms or rejects in the file to make Posture Findings. Then it writes a Plan, checks it against the Plan Guardrails, and imports it into the author's account. In-app Interview and Posture Assessment come in stage 2.
2. **The same script runs the model comparison.** It runs three candidate models per Coach task over 5–6 fixed cases and writes a report for blind rating. The author picks the Plan they will train with from the blind-rated results.
3. **The iOS app runs Sessions.** Its parts:
   - it suggests the next Workout in the Rotation;
   - it logs Working Sets (load, reps, RIR);
   - it shows today's load from Progression, and the Cues and Alternatives;
   - it starts the rest timer, which counts down on the lock screen and in the Dynamic Island;
   - it shows the week against the Weekly Target, a summary of each Session, and a chart for each Exercise.

   Everything works offline. Data syncs to the server, and the app always shows the sync state.
4. **The API is the source of truth.** It handles Sign in with Apple, the Exercise Catalog, the current Plan, Sessions, body weight and account deletion. It runs on Vercel in `fra1` with Neon Postgres in Frankfurt.

## User stories

### Account and sync

1. As the Athlete, I sign in with Apple, so my data has an account from day one.
2. As the Athlete, I can delete my account from inside the app, and every piece of my data is deleted with it.
3. As the Athlete, I can log a whole Session with no connection, and nothing is lost.
4. As the Athlete, I can always see whether my data is not synced, syncing or synced.
5. As the Athlete, I use the app in English or Polish, following my phone's language.

### The first Plan (dev script)

6. As the author, I describe myself in a local Athlete Profile file, in English or Polish. It covers:
   - body and training history;
   - available time and equipment;
   - other activities, with their days;
   - lifestyle and Goal;
   - Restrictions;
   - Health Screening answers.
7. As the author, I am stopped before any Plan is written if a Health Screening answer is "yes" and I have not confirmed Medical Clearance.
8. As the author, I run a Posture Assessment on my four photos and get Posture Observations. I mark each one as accepted or rejected, and only the accepted ones become Posture Findings.
9. As the author, I get a Plan that passed every Plan Guardrail. When a draft fails, the Coach gets the list of violations and fixes it.
10. As the author, I import the chosen Plan and my Athlete Profile into my account, and the app picks them up.
11. As the author, I get Cues in the language of my Athlete Profile.

### Model comparison

12. As the author, I run every candidate model on the same fixed cases with one command.
13. As the author, I rate the Plans blind, then reveal which model wrote each one.
14. As the author, I see, for each model and case:
    - whether the Plan passed the Plan Guardrails on the first attempt, and how many attempts it took;
    - latency;
    - cost.
15. As the author, I see how many of each model's Posture Observations I accepted.
16. As the author, I can switch the model for any Coach task in configuration, without code changes.

### Exercise Catalog

17. As the author, I review a starting catalog of about 100–150 Exercises before the Coach can use them. Each Exercise has a name, movement pattern, equipment, muscles worked, Load Type and a short instruction.
18. As the author, I add a missing Exercise with a commit.
19. As the Athlete, I keep an Exercise's load history even if its name is edited, because history is tied to a stable ID.

### Running a Session

20. As the Athlete, I see which Workout is next in the Rotation, and I can choose a different one.
21. As the Athlete, I see each Exercise's Prescription (Working Sets, rep range, target RIR, rest), its Cues and its Alternatives.
22. As the Athlete, I get suggested Warm-up Sets before heavy Exercises. They are not logged.
23. As the Athlete, I log each Working Set with load, reps and RIR. RIR starts at the target value, and I change it with one tap. I can add a note.
24. As the Athlete, I log one rep count per side for one-sided Exercises.
25. As the Athlete, I am asked "are you sure?" when the load I enter differs by more than 25% from my last load on that Exercise.
26. As the Athlete, I can switch to an Alternative when the equipment is busy. It keeps its own load history and does not lower Adherence.
27. As the Athlete, I can do more or fewer sets than prescribed. The app records what I did and shows the difference.
28. As the Athlete, I can do a Superset as A1 then A2, with rest only after the pair.
29. As the Athlete, I can leave a Session unfinished. It still counts, the Rotation moves on, and the skipped parts lower Adherence.
30. As the Athlete, I return to the exact same place if iOS closes the app during a Session. An inactive Session closes on its own after a few hours.

### Rest

31. As the Athlete, the rest timer starts on its own when I log a Working Set. In a Superset, it starts when I log the second Exercise of the pair.
32. As the Athlete, the timer uses the rest from the Prescription, and I can change it by −15 s or +15 s while it runs.
33. As the Athlete, I see the countdown and the next step on the lock screen and in the Dynamic Island. The next step is the Exercise, set number, and suggested load and reps.
34. As the Athlete, I hear a sound and feel a vibration when rest ends, even with the phone locked and offline. After that, the timer counts how far over I am.
35. As the Athlete, I have the actual length of each Rest recorded.

### Progression and Hints

36. As the Athlete, I see today's suggested load and reps for each Exercise, from Progression. When every Working Set last time reached the top of the rep range at the target RIR, the load goes up by one Load Step.
37. As the Athlete, I pick my own starting load the first time I do an Exercise, aiming for the target RIR.
38. As the Athlete, I can change the Load Step of an Exercise to match my gym.
39. As the Athlete, after a break of 10 days or more, I get a suggested load about 10% lighter the first time I do each Exercise.
40. As the Athlete, I get a Hint to choose a different Workout when the next one would clash with tomorrow's other activity.
41. As the Athlete, I get a Hint when an Exercise has stalled.

### After the Session

42. As the Athlete, I can edit a finished Session at any time. Progression takes the change into account from the next Session.
43. As the Athlete, I can log a past Session done without the app, with its date.
44. As the Athlete, I see this week's Sessions against my Weekly Target. The week runs from Monday to Sunday in my time zone.
45. As the Athlete, I see a summary of each Session: what matched the Prescriptions, what was skipped, what differed, and any new personal records.
46. As the Athlete, I see a chart of each Exercise over time.
47. As the Athlete, I can log my body weight at any time.
48. As the Athlete, I get at most one Nudge a week when my Weekly Target is at risk, and I can turn Nudges off.

## Implementation decisions

### Layout

- **Repo layout:** `api/` (TypeScript, Hono, Drizzle) and `ios/` (SwiftUI), with no shared workspace ([ADR-0004](../adr/0004-typescript-api-on-vercel-neon-r2.md)).
- **Plan schema:**
  - One Zod schema of the Plan is the single source of truth.
  - It validates Coach output and defines the API's OpenAPI contract.
  - The Swift client is generated from that contract.
  - A Plan carries a version number, and each Session records the Plan version and Workout it ran. The first imported Plan is version 1.

### API (`api/`)

- **Coach module.**
  - It implements two tasks in stage 1: Posture Assessment and plan writing.
  - Each task has its own model setting in configuration, and model names never appear in Coach logic ([ADR-0005](../adr/0005-coach-model-access-gateway-now-eu-in-production.md)).
  - Calls go through the Vercel AI SDK and Vercel AI Gateway, with schema-constrained output.
  - Prompts and schemas hold no personal data. Everything the Coach knows comes from the Athlete Profile, Posture Findings and Restrictions passed in at call time.
  - The OpenAI provider runs with `store: false`.
- **Plan Guardrails module.** A pure function from a Plan, the Athlete Profile and the Exercise Catalog to a list of violations. The rules:
  - every Exercise and Alternative comes from the Exercise Catalog;
  - no Exercise breaks a Restriction;
  - every Exercise needs only equipment in the Athlete Profile;
  - each Workout's estimated duration (sets, Rest and Warm-up Sets) fits the session length;
  - weekly Working Sets per muscle group stay within a set range;
  - Supersets have exactly two Exercises;
  - the Rotation and Weekly Target fit together.

  The Coach gets the violations back and retries, with a limit on attempts.
- **Exercise Catalog:**
  - The catalog is a file in `api/`, and each Exercise has a stable ID that is never renamed.
  - It is seeded into the database on deploy.
  - The app caches it for offline use.
  - Exercise names are in English. Polish names come later.
- **Dev CLI.** Two commands, both under `api/`, both calling the Coach module directly from the author's machine:
  - `first-plan`: produces Posture Observations, takes the author's accept/reject, writes the Plan with Guardrail retries, then imports it.
  - `eval`: runs the candidates per task over the fixed cases.

  The import goes through the same Plan schema and Guardrails as the API, not raw SQL.
- **API routes:**
  - Sign in with Apple: the server verifies the identity token and issues its own session.
  - The Exercise Catalog.
  - The current Plan.
  - Sessions and Working Sets: create, append, edit and back-date. Writes are idempotent, keyed by IDs generated on the device.
  - Body weight.
  - Account deletion: removes all data and revokes the Apple token.
- **Hosting:**
  - Vercel Functions pinned to `fra1`, with Neon Postgres in Frankfurt.
  - Photo storage in R2 is not needed until stage 2, because stage 1 photos never leave the author's machine except to the Coach.

### iOS app (`ios/`)

- **Training engine.** Pure Swift with no I/O, so it works offline:
  - which Workout is next in the Rotation;
  - Progression;
  - Warm-up Set suggestions;
  - Hints: today's load, the break discount, the clash with tomorrow's activity, stalls;
  - Adherence for the week and for each Session;
  - estimated maximum and personal records;
  - the load-jump check.
- **Clash with tomorrow's activity.** Each other activity in the Athlete Profile lists the days it happens and the muscle groups it loads. The Hint suggests the Workout in the Rotation whose Exercises overlap least with tomorrow's activity, but only when the next Workout overlaps heavily.
- **Stall:** no increase in load, or in total reps at the same load, over three Sessions in a row of that Exercise.
- **Estimated maximum:** Epley's formula with RIR added to reps. It drives the per-Exercise chart and personal records.
- **Local store and sync queue:**
  - Every Working Set is written to the phone first, then synced in order with retries.
  - Sets are only ever appended during a Session.
  - Edits to finished Sessions are synced as updates.
  - The sync state shown to the Athlete comes from the queue.
- **Rest timer:**
  - A Live Activity shows the countdown and the next step.
  - A local notification is scheduled for the moment rest ends, so the alert fires even when the phone is locked and offline.
  - Changing the timer by ±15 s reschedules the notification.
- **Interface text:** English and Polish String Catalogs from the first screen. Units are kilograms only.

### Privacy in stage 1

- The repo is public. Nothing personal is ever committed:
  - the Athlete Profile file, posture photos, Coach outputs and eval reports stay in a git-ignored folder;
  - only the fictional eval cases, which describe no real person, may be committed.
- There is no product analytics in stage 1.
- Server logs never contain request bodies, so they never contain Restrictions, Posture Findings, pain reports or notes.
- Only the author's own data, sent with their consent, goes through AI Gateway ([ADR-0005](../adr/0005-coach-model-access-gateway-now-eu-in-production.md)).

### Model comparison

- **Candidates per task:** one from each provider, taken from [docs/research/llm-providers.md](../research/llm-providers.md).
  - Posture Assessment: Claude Opus 5.5 or Sonnet 5.5, `gpt-6.1-terra`, `gemini-4-hydrogen`.
  - Plan writing: Claude Opus 5.5 or Sonnet 5.5, `gpt-6.2-sol`, `gemini-4-neon`.
- **Cases:**
  - the author, with photos;
  - a desk-working beginner with a forward head;
  - someone with knee pain, recorded as a Restriction;
  - an advanced lifter;
  - someone whose profile is written in Polish;
  - someone with a "yes" in the Health Screening, which must end with no Plan.

  The fictional people have Posture Findings written out and no photos.
- **Fair comparison.** Plan writing runs on the same confirmed Posture Findings for every model. Posture Observations are compared on their own, on the author's photos.
- **Report:**
  - Guardrail first-pass rate and attempts;
  - latency;
  - cost, from token usage and the price table;
  - the share of Posture Observations the author accepted;
  - Plans under shuffled labels for blind rating, with the label-to-model mapping in a separate file;
  - Polish quality, judged on the Polish case's Plan and Cues.
- The Interview and Check-in tasks are compared when they are built, in stages 2 and 3.

## Testing decisions

- **What tests check.** Tests check behaviour through each module's public interface, not its internals.
- **Training engine.** Table-driven tests with Swift Testing:
  - Progression across every Load Type;
  - the next Workout when the Athlete picks another one;
  - unfinished Sessions;
  - Alternatives;
  - the break discount;
  - stalls;
  - Adherence on week boundaries and in other time zones;
  - the load-jump check.
- **Plan schema and Plan Guardrails.** Vitest, with one failing Plan for each rule.
- **API routes.** Integration tests against a real Postgres:
  - idempotent replays of the same set;
  - back-dated Sessions;
  - account deletion leaving no rows behind.
- **Sync queue.** Tests that queued sets survive an app restart and sync in order once online.
- **Rest timer and Live Activity.** Checked by hand on a device, with a written checklist:
  - phone locked;
  - airplane mode;
  - app killed during rest;
  - ±15 s while locked;
  - a Superset.
- **The model comparison is not a test.** It produces a report that the author reads and rates.

## Out of scope for stage 1

- The in-app Interview, and the Posture Assessment with camera guidance and the Apple Vision framing check (stage 2).
- Side-by-side photo comparison, and photo storage in R2 (stage 2).
- Check-ins, Plan Revisions and Deloads, Adherence trends over time, and Check-in reminders (stage 3).
- **Before the beta:**
  - the production EU route to the models;
  - the privacy policy;
  - consent screens;
  - the "not medical advice" notice.
- **Before launch:**
  - the web panel;
  - data export;
  - more sign-in options;
  - payments;
  - lb units;
  - Vercel Pro;
  - product analytics without health data.
- **After launch:**
  - Apple Watch;
  - Apple Health;
  - Android;
  - a stretching module for before sleep;
  - read-only MCP access;
  - Polish Exercise names.
- **Never planned:** per-gym equipment profiles, a live Coach during a Session, and circuits or Supersets of more than two Exercises.

## Open questions

Each question has a proposed default, which the implementation uses unless the author decides otherwise.

1. **Reps below the bottom of the rep range.** *Proposed:* keep the load. After two Sessions in a row below the range, a Hint suggests one Load Step lighter.
2. **Progression for time-held and assisted Exercises.** *Proposed:*
   - time-held: the rep range is a time range, and the Exercise gets 5 s more per set once every set reaches the top;
   - bodyweight with added weight: reps go up to the top of the range, then the added weight goes up by one Load Step;
   - assisted: the assistance goes down by one Load Step instead.
3. **Which Exercises get Warm-up Sets.** *Proposed:* the Coach marks them in the Prescription. The scheme is 50% × 8, 70% × 5 and 85% × 2 of today's load, rounded to the Load Step.
4. **When an inactive Session closes.** *Proposed:* after 4 hours without activity.
5. **The range of weekly sets per muscle group.** *Proposed:* at most 20 Working Sets per muscle group, and at least 6 for each major group. Tune after the model comparison.
6. **The limit on Coach attempts.** *Proposed:* 3 attempts per Plan.
7. **How actual Rest is measured.** *Proposed:* Rest runs until the Athlete taps the next set. If they log the next set without tapping, Rest is the time between the two logs.

## Done when

- The first Plan was written by the dev script, passed every Plan Guardrail and was imported into the author's account. The author picked it after blind rating.
- The model comparison report covers three candidates per task on every case. The Health Screening case produced no Plan with any model.
- A full Session was run with the phone locked and in airplane mode:
  - the rest alert fired every time;
  - every Working Set was kept;
  - everything synced once the phone was back online.
- The next Session suggested the load that Progression predicts.
- The author has trained a full week with the app.
