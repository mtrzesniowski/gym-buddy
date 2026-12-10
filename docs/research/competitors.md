# Competitor research: Gym Buddy

Researched 2026-12-10. Sources are the vendors' own sites, help centres and US App Store listings, read on that date. App Store rating counts are for the US storefront and count ratings, not users. A source marked *(search index)* blocked direct fetching, so the claim comes from the search engine's excerpt of that vendor page. Sources marked **third-party** are used only for sentiment, launch dates or user counts. **UNVERIFIED** means I could not confirm the claim on a primary source.

## 1. Summary

- **The market is crowded at the core.** Adaptive strength programming (Fitbod, Alpha Progression, Gravl, MacroFactor Workouts, RP, JuggernautAI, Planfit) and logging with a lock-screen rest timer (Hevy, Strong) are mature. Leaders have 100K+ US ratings [1][23][28] and claim millions of users or downloads [6][9][20][23].
- **Most of the Training side is table stakes.** That covers automatic Progression, RIR logging, a Live Activity rest timer, Apple Watch, offline logging and supersets (section 6).
- **LLM coaching is arriving from every direction.** There are in-app chat coaches (Zing, Liftcue, Google Health Coach) and loggers that expose MCP servers to ChatGPT and Claude (Hevy, Gravl, Caliber, LiftTrack). Hevy plus Claude or ChatGPT already gives a free "LLM writes the Plan, the app runs it" loop, with previews the user must save [27][56]. That is close to the option ADR-0001 rejected.
- **Posture from photos exists, but on its own.** Professional tools (PostureScreen, APECS) and small consumer apps (Postureletics, FlexiTrace, Postima) turn 2–4 photos into reports or corrective routines, not gym Plans [31][32][33][34][35]. Digital physio (Sword with Kaia, Hinge) uses live camera tracking and is sold through employers [38][41].
- **One direct overlap: Liftcue.** It is the only product found that joins a posture check (3 photos) to a strength Plan with corrective work "you approve" [21]. Its traction is **UNVERIFIED**: I found no App Store listing or user numbers.
- **The white space is narrow but real.** The open ground is the full loop: posture Observations the Athlete confirms, pain kept as a Restriction, a Health Screening, a Rotation with a Weekly Target, and periodic Plan Revisions shown as an accept/reject diff, with side-by-side photo comparison. No product reviewed documents that combination.
- **Polish is not a differentiator on its own.** Hevy, Alpha Progression, Gravl, Gymfile and Google Health Coach already offer Polish [5][8][23][29][49]. None of the posture apps reviewed lists Polish.
- **EU positioning helps against the general LLMs.** ChatGPT Health is US-only [55]. Google Health Coach does cover Poland and Polish, but needs a Fitbit or Pixel Watch and Premium [48][50].

## 2. Segment findings

### 2.1 AI-generated / adaptive strength programming

- **Fitbod** generates each workout on demand from goal, equipment, split and per-muscle recovery, with no fixed weekly schedule. Outside sports count only if the user adjusts recovery by hand [3]. It has a Live Activity with the rest timer [2] (search index), Apple Watch, Mac and Vision apps, and English, Portuguese and Spanish [1]. It also has an app inside ChatGPT [4] (search index). The listing does not mention RIR or offline use. 292K ratings, 4.8 [1].
- **Alpha Progression** generates Plans from goal, equipment, frequency and duration. It gives set-by-set load and rep targets, optional RIR targets with periodization and deloads, a free Live Activity rest timer, and "works fully offline". It supports 13 languages including Polish [5][6]. It has no dedicated Watch app [5][7]. It claims 5M+ downloads [6]; 2.4K US ratings [5].
- **Gravl** is an "AI personal trainer". It estimates 1RM, raises reps and then weight when the rep range is complete, and uses Easy/Hard set ratings rather than RIR [8]. The plan is "recalculated after every session" automatically, and human coaches in chat do form checks [10]. It has a lock-screen and Dynamic Island Live Activity where you can log sets [11], a standalone Watch app, and Polish [8]. Exercise videos can be downloaded for offline use, but offline logging is **UNVERIFIED** [11]. It runs an MCP server for Claude and ChatGPT [12] and claims "over a million people" [9]; 6.9K ratings [8].
- **MacroFactor Workouts** (Stronger By Science, launched January 2026 [15]) has rule-based progression ("not generative AI"), RIR logging, supersets, and a program that "auto-adjusts" [14]. It has a Live Activity [13][15]. The Watch app is described as both "in beta" and "recently launched" in the same report [15], and the App Store does not list it [13]. English, German and Japanese [13].
- **RP Hypertrophy** sets weekly load and reps from pump, soreness and workload feedback [16][17] (search index). It is iPhone-only and English-only [16]. One user asks for a rest timer [59c].
- **JuggernautAI** (powerlifting and powerbuilding) uses a questionnaire and readiness ratings. It has a Lock Screen Live Activity rest timer and is English-only [18].
- **Planfit** has AI plans, Watch support and 5 languages (no Polish) [19], and claims 4M+ users [20].
- **Newer LLM coaches.** Liftcue's form takes goal, days, session length, equipment and injuries, and it adds chat, deloads and a 3-photo posture check [21]. LiftTrack connects Claude or ChatGPT and shows proposed changes on approval cards [22]. A long tail of similar chat-coach apps has few ratings each.

### 2.2 Workout loggers

- **Hevy** is free, with Pro at $2.99/month [23]. It has automatic rest timers, a lock-screen Live Activity [25], a standalone Watch app, offline workouts, RPE and supersets, and 16 languages including Polish [23][24]. Hevy Trainer (Pro) is algorithmic and uses double progression: weight rises only when every set reaches the top of the rep range [26]. It claims 15M+ lifters on the App Store [23] and 18M+ on its site [24]; 108K ratings [23].
- **Strong** has a full Watch app and added a Live Activity and Dynamic Island rest timer in 6.5.1. It has RPE but no progression suggestions or AI, and no Polish [28]. 109K ratings [28].
- **Gymfile** (German developer) is localised into Polish. It has AI-built workouts, post-workout tips, a Live Activity and a Watch app, but too few ratings to show [29].

### 2.3 Posture / body assessment and MSK

- **PostureScreen** is for professionals: $59.99 plus subscriptions. It does 2- and 4-view photo posture digitisation and side-by-side comparison reports. It "gives no clinical recommendations" [31]. 1.1K ratings [31].
- **APECS** analyses front, back and both side photos with markerless landmarks and gives corrective exercise suggestions. Photos stay on device [32]. 7 ratings, 1.7 [32].
- **Consumer photo-posture apps.** Postureletics: 4 photos, a 15-minute corrective programme that recalculates when photos are retaken, 22,000+ users [33]. FlexiTrace: 4 photos, front, back and both sides [34]. Postima: a posture score and Loosen/Strengthen/Habit routines [35]. All are corrective-only, and none says the user confirms findings.
- **Zing AI** has an LLM-style chat coach and a $19.99 camera body scan, which measures body composition, not posture. It also offers real-time camera form tracking [30]. 31K ratings, "over a million users" [30].
- **MSK.** Sword (60K ratings) acquired Kaia on 2026-01-28 [38][39][40]. Both are reached through employers and health plans, with motion tracking and physiotherapist-adjusted plans. Hinge's TrueMotion uses the phone camera for live 3D movement analysis, not static photos [42], and claims 2M members [41]. Kemtai (clinical) and Sency (SDK) are B2B infrastructure [36][37].

### 2.4 Human coach in an app

- **Future** offers a dedicated coach, DEXA scans and bloodwork [43]. Its price is "from $99/month on an annual plan" on the App Store [43] but "$179/month" on its site [44]. It is English-only, has Watch support, claims 100,000+ members [44] and has 11K ratings [43].
- **Caliber** has a free logger, Plus at $9–12/month, and 1:1 Premium Coaching, plus an MCP server for ChatGPT and Claude and offline mode [45]. The coaching price is **UNVERIFIED** (the site asks you to book a consultation).

### 2.5 Platform AI coaches and general LLMs

- **Apple Workout Buddy** gives spoken motivation and summaries on Apple Watch, including strength training. It needs an Apple Intelligence iPhone and headphones, and works in English or Spanish. It does not write Plans [46][47].
- **Google Health Coach** (Gemini) became generally available in May 2026 with Google Health Premium at $9.99/month. It writes weekly plans, takes injuries and equipment at onboarding, and changes plans on request [50]. It needs a Fitbit or Pixel Watch [48]. Poland and Polish are included [48][49].
- **WHOOP Coach** answers questions from biometric data with generative AI and needs a WHOOP wearable [51]. It can generate AI Strength Trainer sessions [52] (search index).
- **ChatGPT Health** (announced 2026-01-07) is US-only and connects Apple Health [54][55]. OpenAI says 230M people ask health questions weekly [54]. Combined with the Hevy, Gravl or Caliber connectors, a general LLM can read logs and write routines [12][27][45].

## 3. Feature matrix

Legend: ✓ offered · partial · ✗ not offered · ? not confirmed on a primary source.

| Product | Interview (form + chat) | Photo posture assessment | Posture-aware programming | RIR-based progression | Plan revisions the user approves | Rotation, not weekdays | Lock-screen rest timer | Apple Watch | Offline | Polish |
|---|---|---|---|---|---|---|---|---|---|---|
| **Gym Buddy (planned)** | ✓ | ✓ (4 photos) | ✓ | ✓ | ✓ | ✓ | ✓ | later | ✓ | ✓ |
| Fitbod | partial (settings) | ✗ | ✗ | ? | ✗ (auto-refresh) | ✓ (on demand) | ✓ | ✓ | ? | ✗ |
| Alpha Progression | partial (form) | ✗ | ✗ | ✓ | ✗ | ? | ✓ | ✗ | ✓ | ✓ |
| Gravl | partial (+ human chat) | ✗ | ✗ | partial (Easy/Hard) | ✗ (auto) | ? | ✓ | ✓ | partial | ✓ |
| MacroFactor Workouts | partial (form) | ✗ | ✗ | ✓ | ✗ (auto) | ? | ✓ | partial (beta) | ? | ✗ |
| RP Hypertrophy | partial | ✗ | ✗ | ✓ | ✗ (auto) | partial (fixed order) | ? | ✗ | ? | ✗ |
| JuggernautAI | partial (form) | ✗ | ✗ | partial (readiness) | ✗ | ? | ✓ | ✗ | ? | ✗ |
| Planfit | partial | ✗ | ✗ | ? | ? | ? | ? | ✓ | ? | ✗ |
| Liftcue | ✓ | ✓ (3 photos) | ✓ | ? | partial | ? | ? | ? | ? | ✗ |
| Hevy (+ Trainer) | partial (form) | ✗ | ✗ | partial (double progression, RPE) | partial (via LLM connector) | ? | ✓ | ✓ | ✓ | ✓ |
| Strong | ✗ | ✗ | ✗ | ✗ | ✗ | ? | ✓ | ✓ | ? | ✗ |
| Zing AI | partial (chat) | partial (body-composition scan) | ✗ | ? | ? | ? | ? | ✓ | ? | ✗ |
| PostureScreen | ✗ | ✓ (2/4 views) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ? | ✗ |
| APECS | ✗ | ✓ (4 views) | partial (corrective tips) | ✗ | ✗ | ✗ | ✗ | ✗ | ? | ✗ |
| Postureletics / FlexiTrace | ✗ | ✓ (4 photos) | partial (corrective only) | ✗ | ✗ | ✗ | ✗ | ? | ? | ✗ |
| Sword (incl. Kaia) | partial (PT) | partial (live tracking) | partial (pain care) | ✗ | ✗ (PT adjusts) | ? | ? | ✓ | ? | ✗ |
| Future | ✓ (human) | ✗ | ✗ | ? | partial (coach adjusts) | ✗ (weekly) | ? | ✓ | ? | ✗ |
| Caliber | partial | ✗ | ✗ | ? | ? | ? | ? | ? | ✓ | ✗ |
| Apple Workout Buddy | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ? | ✗ |
| Google Health Coach | ✓ | ✗ | ✗ | ? | partial (on request) | partial (weekly targets) | ? | ✗ (Fitbit/Pixel) | ✗ | ✓ |
| WHOOP Coach | partial (chat) | ✗ | ✗ | ? | ? | ? | ? | ✗ (band) | ? | ✗ |
| ChatGPT/Claude + Hevy | ✓ (unstructured) | ? | ? | ? | ✓ (preview, then save) | ? | via Hevy | via Hevy | via Hevy | ? |

## 4. Pricing (US, 2026-12-10)

| Product | Free tier | Monthly | Yearly / other | Source |
|---|---|---|---|---|
| Fitbod | ? | $12.99–15.99 | $79.99–95.99 | [1] |
| Alpha Progression | logging free | $12.99 | $79.99 (14-day trial) | [5][6] |
| Gravl | limited | $14.99 | $59.99–89.99; 3 months $34.99 | [8] |
| MacroFactor Workouts | none (7-day trial) | $11.99 | $71.99; 6 months $47.99 | [13][14] |
| RP Hypertrophy | none | $34.99 | $299.99 | [16][57] |
| JuggernautAI | none | $34.99 | — | [18] |
| Planfit | plan "free forever" (site) | $11.99–14.99 | $79.99–89.99 | [19][20] |
| Liftcue | logging free | €5.99 / €11.99 (Elite) | €42.99 / €85.99 | [21] |
| Hevy | generous | $2.99 | $23.99; lifetime $74.99 | [23][26] |
| Strong | 3 routines | $4.99 | $23.99–29.99; lifetime $79.99–99.99 | [28] |
| Zing AI | ? | Premium $18.99–59.99 (periods not labelled) | 3 months $29.99; body scan report $19.99 | [30] |
| PostureScreen | — | $59.99 upfront + plans | unlimited plan $24.99 / $249 | [31] |
| APECS | limited | $2.49–5.99 | $21.99–35.00 | [32] |
| Future | none | from $99 (annual plan) [43] or $179 [44] | Premium $379/month | [43][44] |
| Caliber | free logger | Plus $9–12 | Plus $36–72; coaching UNVERIFIED | [45] |
| Sword / Hinge | free to eligible members | employer or health plan pays | — | [38][41] |
| Google Health Coach | — | $9.99 (Premium) | $99; included in Google AI Pro/Ultra | [50] |
| WHOOP | — | — | $199 / $239 / $359 (One / Peak / Life) | [53] (search index) |
| ChatGPT Health | Free/Go/Plus/Pro, US only | — | — | [55] |

## 5. Recurring user complaints (third-party: App Store reviews and a review site)

- **Injuries and limitations are handled badly.** Fitbod users say the app did not adapt after an injury and ask it to consider "physical limitations, age, health conditions" [59a]. A Future reviewer says a remote coach could not handle old injuries [59f]. Gravl's own workaround is to exclude muscles by hand [11].
- **The schedule is too rigid.** RP forces days in a fixed order [59c]. Future's weekly plan cannot change mid-week [59f]. Gravl does not count cardio as a training day [59d].
- **Equipment differs between gyms.** Users want loads per gym and per machine: Alpha Progression [59b], RP [59c], Gravl (bar types) [59d], Hevy (dumbbells) [59e].
- **Rest timers are missing or unreliable.** An RP user asks for a rest timer [59c]. Alpha Progression's end-of-rest alert is "easy to miss" [59b]. Fitbod's Watch timer freezes [59a].
- **Loggers give no progression guidance.** A Hevy user asks ChatGPT when to add weight [59e].
- **Price.** "Not worth" $30+/month (RP) [59c]. Fitbod is "a little expensive" [59a]. Future is about $200/month and raised prices [58][59f]. JuggernautAI has "no live coaching option" [58].
- **Opaque automatic changes.** A Fitbod user was discouraged when loads reset lower after a break [59a].

## 6. Gaps and candidate differentiators

1. **The posture → Plan loop with confirmation.** Posture tools stop at reports or corrective routines [31][32][33]. Strength apps ignore posture [1][5][8]. Only Liftcue joins the two, and only with approval of corrective work [21]. No source describes Observations the Athlete confirms or rejects, or physio-diagnosed Findings. *Differentiator: confirmed Posture Findings plus Cues and corrective Supersets inside the gym Plan.*
2. **Safety model.** Complaints centre on injuries (section 5). Posture apps market pain relief [32][33]. None of the listings reviewed mentions a PAR-Q-style screen (**UNVERIFIED** absence). *Differentiator: Health Screening with Medical Clearance, and pain recorded as a Restriction, never "corrected".*
3. **The Coach proposes, the Athlete accepts.** Fitbod, Gravl, MacroFactor and RP change plans automatically [3][10][14][16]. Approval exists only through LLM connectors or cards [22][27]. *Differentiator: Check-ins every 4 weeks that produce a Plan Revision as a diff, with version history. The approval step alone is not unique.*
4. **Progress photos over time.** Comparison over time exists only in professional tools (PostureScreen's $19.99 comparison reports) and in corrective apps that re-score retaken photos [31][33][34]. *Differentiator: a new Posture Assessment every 8 weeks compared inside a strength app.*
5. **Rotation, Weekly Target and other-activity Hints.** Competitors use weekly or fixed-order plans [10][59c][59f]. Fitbod is on demand but needs manual recovery edits for outside sports [3]. *Differentiator: an A→B→C Rotation plus a Hint for which Workout suits tomorrow's other activity.*
6. **EU and Polish.** ChatGPT Health is US-only [55]. Posture apps lack Polish [31][32][34][35]. *Differentiator: EU-hosted health data and Polish for the posture and coaching parts.* Google Health Coach is the main Polish-language AI rival [49].
7. **Per-gym equipment** is a repeated request (section 5). The Load Step per Exercise could extend to gym profiles. Alpha Progression and MacroFactor already offer multiple gyms [5][14].

**Table stakes (offered by many):**

- plan generation from a form [1][5][8][14][26];
- automatic double or set-by-set Progression [5][8][14][26];
- RIR or RPE logging [5][14][23][28];
- a Live Activity rest timer [2][5][11][13][18][25][28];
- Apple Watch logging [1][8][23][28];
- offline logging [5][23][45];
- supersets [14][24];
- exercise swaps and Alternatives [11][19][21];
- an LLM chat coach [21][30][50];
- ChatGPT/Claude connectors [12][22][27][45].

## 7. Sources

1. Fitbod, App Store — https://apps.apple.com/us/app/fitbod-gym-fitness-planner/id1041517543
2. Fitbod Help, Rest Timer (search index) — https://help.fitbod.me/hc/en-us/articles/360006340194-Rest-Timer
3. Fitbod Help, How Fitbod Creates Your Workout (search index) — https://help.fitbod.me/hc/en-us/articles/360004429814-How-Fitbod-Creates-Your-Workout
4. Fitbod blog, Fitbod vs ChatGPT (search index) — https://fitbod.me/blog/fitbod-vs-chatgpt/
5. Alpha Progression, App Store — https://apps.apple.com/us/app/gym-workout-alpha-progression/id1462277793
6. Alpha Progression website — https://alphaprogression.com/en
7. Alpha Progression blog, vs Strong (search index) — https://alphaprogression.com/en/blog/alpha-progression-vs-strong
8. Gravl, App Store — https://apps.apple.com/us/app/gravl-ai-personal-trainer/id6450921637
9. Gravl website — https://gravl.ai/
10. Gravl blog, Gravl vs Hevy (2026-07-10) — https://gravl.ai/blog/gravl-vs-hevy
11. Gravl blog, 10 Gravl features (2026-07-15) — https://gravl.ai/blog/10-gravl-features
12. Gravl MCP docs — https://gravl.ai/developers/mcp
13. MacroFactor Workouts, App Store — https://apps.apple.com/us/app/macrofactor-workouts-tracker/id6737156524
14. MacroFactor Workouts page — https://macrofactor.com/workouts/
15. MacroFactor Annual Report 2026 — https://macrofactor.com/annual-report-2026/
16. RP Hypertrophy, App Store — https://apps.apple.com/us/app/rp-hypertrophy/id1555614554
17. RP Help, Hypertrophy App Progressions (search index) — https://help.rpstrength.com/hc/en-us/articles/43864744488599-Hypertrophy-App-Progressions
18. JuggernautAI, App Store — https://apps.apple.com/us/app/juggernautai/id1515756471
19. Planfit, App Store — https://apps.apple.com/us/app/planfit-ai-gym-workout-planner/id1511876936
20. Planfit website — https://planfit.ai/
21. Liftcue website — https://liftcue.com/
22. LiftTrack, App Store — https://apps.apple.com/us/app/lifttrack-strength-training/id6736655105
23. Hevy, App Store — https://apps.apple.com/us/app/hevy-workout-tracker-gym-log/id1458862350
24. Hevy feature list — https://www.hevyapp.com/features/
25. Hevy Help, Live Activity (search index) — https://help.hevyapp.com/hc/en-us/articles/35649846517399-How-to-Use-Hevy-s-Live-Activity-on-iOS-and-Android
26. Hevy Trainer page — https://www.hevyapp.com/features/workout-plan-generator/
27. Hevy MCP docs — https://mcp.hevy.com/docs
28. Strong, App Store — https://apps.apple.com/us/app/strong-workout-tracker-gym-log/id464254577
29. Gymfile, App Store (PL) — https://apps.apple.com/pl/app/gymfile-plan-treningowy-ai/id1448100591?l=pl
30. Zing AI, App Store — https://apps.apple.com/us/app/zing-ai-home-gym-workouts/id1552207792
31. PostureScreen Mobile, App Store — https://apps.apple.com/us/app/posturescreen-mobile/id405109185
32. APECS, App Store — https://apps.apple.com/us/app/apecs-ai-posture-evaluation/id1488264106
33. Postureletics website — https://www.postureletics.com/
34. FlexiTrace, App Store (ZA) — https://apps.apple.com/za/app/flexitrace-posture-analysis/id6462847881
35. Postima, App Store — https://apps.apple.com/us/app/postima-ai-posture-coach/id6782313678
36. Kemtai website — https://www.kemtai.com/
37. Sency website — https://www.sency.ai/
38. Sword Health: AI Care, App Store — https://apps.apple.com/us/app/sword-health-ai-care/id1468523447
39. Kaia Health, "Kaia Health Joins Sword Health" (2026-01-28) — https://kaiahealth.com/newsroom/press-releases/kaia-health-joins-sword-health/
40. Kaia Health website — https://kaiahealth.com/
41. Hinge Health website — https://www.hingehealth.com/
42. Hinge Health, TrueMotion article (2025-11-10) — https://www.hingehealth.com/resources/articles/truemotion-turning-a-phone-camera-into-a-3d-motion-lab/
43. Future, App Store — https://apps.apple.com/us/app/future-pro-personal-training/id1288178982
44. Future website — https://www.future.co/
45. Caliber, App Store — https://apps.apple.com/us/app/caliber-strength-training/id1482405410
46. Apple Support, Use Workout Buddy — https://support.apple.com/guide/watch/use-workout-buddy-apd65c7938e6/watchos
47. Apple Newsroom, watchOS 26 (June 2025; search index) — https://www.apple.com/newsroom/2025/06/watchos-26-delivers-more-personalized-ways-to-stay-active-and-connected/
48. Google Health Help, Get started with the Google Health Coach — https://support.google.com/fitbit/answer/16961408?hl=en
49. Google blog, coach expansion (2026-04-09) — https://blog.google/products-and-platforms/devices/fitbit/fitbit-personal-health-coach-expansion/
50. Google blog, Google Health Coach for Premium users (2026-05-07) — https://blog.google/products-and-platforms/products/google-health/google-health-coach/
51. WHOOP, App Store — https://apps.apple.com/us/app/whoop/id933944389
52. WHOOP, 2026 What's New (search index) — https://www.whoop.com/us/en/thelocker/2026-whats-new/
53. WHOOP Support, Membership Pricing (search index) — https://support.whoop.com/s/article/Membership-Pricing
54. OpenAI, Introducing ChatGPT Health (2026-01-07) — https://openai.com/index/introducing-chatgpt-health/
55. OpenAI Help, Health in ChatGPT — https://help.openai.com/en/articles/20001036-health-in-chatgpt
56. Hevy MCP page — https://www.hevyapp.com/hevy-mcp/
57. RP Hypertrophy app page (pricing) — https://rpstrength.com/pages/hypertrophy-app
58. **Third-party:** Garage Gym Reviews, Best Personal Training Apps (updated 2026-11-13) — https://www.garagegymreviews.com/best-personal-training-apps
59. **Third-party (App Store user reviews):**
    - a. Fitbod — https://apps.apple.com/us/app/fitbod-gym-fitness-planner/id1041517543?see-all=reviews
    - b. Alpha Progression — https://apps.apple.com/us/app/gym-workout-alpha-progression/id1462277793?see-all=reviews
    - c. RP Hypertrophy — https://apps.apple.com/us/app/rp-hypertrophy/id1555614554?see-all=reviews
    - d. Gravl — https://apps.apple.com/us/app/gravl-ai-personal-trainer/id6450921637?see-all=reviews
    - e. Hevy — https://apps.apple.com/us/app/hevy-workout-tracker-gym-log/id1458862350?see-all=reviews
    - f. Future — https://apps.apple.com/us/app/future-pro-personal-training/id1288178982?see-all=reviews

## 8. Decisions taken after this research (2026-12-10)

- **Positioning:** strength training that improves posture and shows it in photos. Differentiation effort goes into the posture loop (Posture Assessment, confirmed Posture Findings, corrective Supersets and Cues, side-by-side photo comparison) and the safety model (Health Screening, Restrictions, Plan Guardrails). The Training side aims for parity and reliability, not novelty.
- **Per-gym equipment profiles (gap 7): rejected** by the author as unnecessary. Equipment stays in the Athlete Profile, and Load Steps are set per Exercise.
- **Launch timing:** only after one full cycle on the author (at least 8 weeks: two Check-ins and a repeat Posture Assessment), with a TestFlight beta of 10–20 desk workers in the last weeks. The production EU route to the models, a privacy policy and consent screens must be in place before anyone else joins the beta.
- **LLM connectors (MCP):** after launch. GDPR data export comes first, then read-only MCP access.
