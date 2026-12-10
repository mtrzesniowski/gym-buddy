# Gym Buddy

A strength-training companion for the gym. An AI Coach interviews the Athlete and assesses their posture to write a personalised Plan; the app then runs every Session against that Plan and shows how closely training follows it.

## Language

### People and coaching

**Athlete**:
The person training with the app.
_Avoid_: User, trainee, client

**Coach**:
The AI that interviews the Athlete, assesses their posture, and writes and revises the Plan.
_Avoid_: Trainer, AI, assistant, generator

**Interview**:
How the Coach builds the Athlete Profile: a form for hard facts, then a chat for nuance, ending in a summary the Athlete corrects and confirms.
_Avoid_: Onboarding, questionnaire, survey

**Athlete Profile**:
The confirmed facts the Coach writes the Plan from: body, training history, available time and equipment, other activities, lifestyle and Goal. It can change at a Check-in.
_Avoid_: User settings, questionnaire answers

**Goal**:
The single primary outcome the Plan is built for, such as muscle gain, strength, recomposition or general fitness. Posture is never the Goal; it is always worked on alongside, through Posture Findings.
_Avoid_: Objective, target

**Health Screening**:
A short yes/no health questionnaire, modelled on PAR-Q+, at the start of the Interview and at every Check-in. Any "yes" blocks writing a Plan until the Athlete confirms Medical Clearance.
_Avoid_: Medical questionnaire, health check

**Medical Clearance**:
The Athlete's confirmation that a doctor has approved training despite a "yes" in the Health Screening.
_Avoid_: Doctor's note, waiver

**Check-in**:
A review of training with the Coach, held every four weeks or on demand, which may end in a Plan Revision. The app suggests one early when an Exercise stalls or Adherence drops. Every Check-in records the Athlete's body weight, and every second one includes a new Posture Assessment.
_Avoid_: Review, evaluation

### Plan

**Plan**:
The training prescription the Coach writes: a Rotation of Workouts and a Weekly Target. It has no end date. Every change to it is a Plan Revision, and earlier versions are kept.
_Avoid_: Program, routine, schedule

**Plan Revision**:
A change to the structure of the Plan (exercises, volume, Rotation) that the Coach proposes and the Athlete accepts or rejects. The Coach never changes the Plan on its own.
_Avoid_: Update, edit, adjustment

**Plan Guardrail**:
A fixed rule that every Plan and Plan Revision must pass before the Athlete sees it. Examples: use only Exercises from the Exercise Catalog, break no Restriction, fit the Athlete's session length. When a Plan fails one, the Coach must fix it.
_Avoid_: Validation, check, constraint

**Deload**:
A lighter week that the Coach proposes at a Check-in, as part of a Plan Revision, when the data shows fatigue or stalling. It is never scheduled automatically.
_Avoid_: Recovery week, light week

**Workout**:
One prescribed training day in the Plan, such as "Workout A": a list of Exercises, some paired into Supersets, each with its Prescription, Alternatives and Cues.
_Avoid_: Training day, session

**Prescription**:
What a Workout asks for on one Exercise: number of Working Sets, rep range, target RIR and rest.
_Avoid_: Target, scheme

**RIR**:
Reps in reserve: how many more reps the Athlete could have done at the end of a set.

**Alternative**:
An Exercise the Coach lists as a stand-in for one in a Workout, for when the equipment is busy. It keeps its own load history and does not lower Adherence.
_Avoid_: Swap, replacement, substitute

**Progression**:
The rule that sets the next load and reps for an Exercise from its last Session, without the Coach. It is double progression: when every Working Set reaches the top of the rep range at the target RIR, the load goes up by the Exercise's Load Step. With no previous Session, the Athlete picks a starting load that matches the target RIR.
_Avoid_: Auto-adjust, overload

**Rotation**:
The ordered cycle of Workouts in a Plan (A → B → C → A…). The next Workout is the one after the last one performed, whatever the day of the week. The Athlete may pick another Workout, and the Rotation continues from whichever was performed.
_Avoid_: Schedule, calendar

**Weekly Target**:
How many Sessions per calendar week (Monday to Sunday, in the Athlete's time zone) the Plan aims for.
_Avoid_: Frequency goal

### Exercises

**Exercise**:
One movement in the Exercise Catalog, such as "Barbell back squat", with its movement pattern, equipment, muscles worked and Load Type.
_Avoid_: Movement, lift

**Exercise Catalog**:
The fixed list of Exercises the Coach may choose from. The Coach never invents an Exercise; a missing one is added to the catalog first.
_Avoid_: Exercise library, exercise database

**Load Type**:
How an Exercise's load is measured: total barbell weight, the weight of one dumbbell, machine stack weight, bodyweight with added weight or assistance, or time held.
_Avoid_: Weight type, unit

**Load Step**:
The smallest load increase for an Exercise, such as 2.5 kg on a barbell. It defaults by equipment and can be changed per Exercise to match the Athlete's gym.
_Avoid_: Increment, jump

**Superset**:
Two Exercises in a Workout done back to back (A1, A2), with rest only after the pair, often a main Exercise paired with a corrective one. Never more than two.
_Avoid_: Circuit, giant set, pair

**Warm-up Set**:
A lighter set before the first heavy Working Set of an Exercise, suggested by the app. It is not logged and does not count toward Adherence.
_Avoid_: Ramp-up set

**Working Set**:
A set that counts: it is prescribed, logged with load, reps and RIR, and drives Progression and Adherence. For one-sided Exercises, reps are counted per side.
_Avoid_: Work set, real set

**Rest**:
The pause after a Working Set, or after both Exercises of a Superset, before the next set. Its length comes from the Prescription, and the actual length is logged.
_Avoid_: Break, pause

**Cue**:
A short technique instruction the Coach attaches to an Exercise in a Workout, often tied to a Posture Finding, such as "pull the shoulder blades back before rowing".
_Avoid_: Tip, note, hint

### Posture

**Posture Assessment**:
A dated set of four posture photos (front, back, left side, right side), taken the same way every time, together with the Posture Observations the Coach drew from them. Repeated over time so progress can be compared.
_Avoid_: Scan, posture analysis

**Posture Observation**:
Something the Coach saw in a Posture Assessment, such as a forward head or rounded shoulders. It is only a hypothesis and shapes nothing until it is confirmed.
_Avoid_: Diagnosis, defect

**Posture Finding**:
A confirmed posture issue: a Posture Observation the Athlete accepted, or one a physiotherapist diagnosed. Only Posture Findings shape the Plan.
_Avoid_: Defect, diagnosis, issue

**Restriction**:
A movement the Plan must leave out because of reported pain or injury. Pain is never treated as a Posture Finding to be corrected with exercise.
_Avoid_: Contraindication, injury flag

### Training

**Session**:
One visit to the gym in which a Workout is performed and logged. It counts as performed even if left unfinished, and whatever was skipped lowers Adherence. An unfinished Session can be resumed until it closes after a few hours without activity. A finished Session can be edited at any time, and a Session done without the app can be logged later with its date.
_Avoid_: Workout, training

**Adherence**:
How closely training follows the Plan: Sessions per week against the Weekly Target, and what each Session did against its Workout's Prescriptions. Never measured against particular calendar days.
_Avoid_: Compliance, consistency

**Hint**:
A suggestion the app works out from logged data without the Coach. Examples: today's load from Progression, a load about 10% lighter on the first Session after a break of ten days or more, which Workout suits tomorrow's other activity, or a note that an Exercise has stalled.
_Avoid_: Tip, recommendation

**Nudge**:
A reminder about the Weekly Target, sent at most once a week when the target is at risk, that is, when the days left in the week equal the missing Sessions plus one. The Athlete can turn it off.
_Avoid_: Push, notification
