# Engagement Design Playbook

Project-agnostic guidance for improving retention, perceived quality and monetization in an existing codebase (checked December 2026).

Use it as constraints and decision rules, not as a feature list to build all at once.

Default starting point: if the app has no measured activation event or its first session has not been reviewed against section 4.10, start there before adding any retention mechanic.

## Contents

- [0. How to use this document](#0-how-to-use-this-document)
- [1. Project profiles](#1-project-profiles)
- [2. Principles (every profile)](#2-principles-every-profile)
- [3. Six-lever audit](#3-six-lever-audit)
- [4. Mechanic specs (use only when the profile allows)](#4-mechanic-specs-use-only-when-the-profile-allows)
  - [4.1 Forgiving streak (profile B only)](#41-forgiving-streak-profile-b-only)
  - [4.2 Skill rating (profile B; profile A as private progress only)](#42-skill-rating-profile-b-profile-a-as-private-progress-only)
  - [4.3 Relative leagues (profile B, adults only)](#43-relative-leagues-profile-b-adults-only)
  - [4.4 Daily fixed content (profiles B, C)](#44-daily-fixed-content-profiles-b-c)
  - [4.5 Share card and designed ending (profiles B, C)](#45-share-card-and-designed-ending-profiles-b-c)
  - [4.6 Insight reveal with data-quality guardrails (profile C)](#46-insight-reveal-with-data-quality-guardrails-profile-c)
  - [4.7 Mastery, retrieval and spacing (profile A; also profile B practice modes)](#47-mastery-retrieval-and-spacing-profile-a-also-profile-b-practice-modes)
  - [4.8 Onboarding checklist (profiles B, C, D)](#48-onboarding-checklist-profiles-b-c-d)
  - [4.9 Re-engagement (profiles B, C, D; parents only in A)](#49-re-engagement-profiles-b-c-d-parents-only-in-a)
  - [4.10 Onboarding and first session (all profiles)](#410-onboarding-and-first-session-all-profiles)
- [5. Habit expectations and the habit moment](#5-habit-expectations-and-the-habit-moment)
- [6. Monetization rules](#6-monetization-rules)
- [7. Measurement and architecture](#7-measurement-and-architecture)
- [8. Compliance map (not legal advice; verify for each launch)](#8-compliance-map-not-legal-advice-verify-for-each-launch)
- [9. Proposal template (required before coding)](#9-proposal-template-required-before-coding)
- [10. Anti-patterns (reject)](#10-anti-patterns-reject)
- [11. Evidence notes (what is verified, for copy and docs)](#11-evidence-notes-what-is-verified-for-copy-and-docs)
- [Sources](#sources)

## 0. How to use this document

Follow in order. Do not skip to implementation.

1. **Inspect the codebase.** Report:
   - Product purpose, end user, and payer (if different).
   - The core action (the one action that delivers value) and how it is implemented.
   - The path from app open to core action (screens, taps, inputs).
   - Session end states: after finishing, on empty states, on errors.
   - Existing progress, rewards, streaks, points, rankings, feeds, autoplay, notifications.
   - What user data accumulates and whether it can be exported.
   - Existing analytics/events, feature flags, time zone handling.
   - Stack conventions (modules, naming, validation, state management, tests).
2. **Classify the project** (section 1). The strictest matching profile wins.
3. **Run the six-lever audit** (section 3), scoring each lever with evidence from the code.
4. **Propose ONE change** for the lowest-scoring allowed lever or the highest-impact allowed mechanic, using the template in section 9.
5. **Wait for approval** before implementing.
6. Ship it behind a flag, with measurement, so it can be kept or removed based on data.

Hard rules:

- Extend existing patterns. Never build a parallel system next to an existing one.
- One mechanic or lever per change.
- Never use the words "addictive", "hooked" or similar in code, copy or docs.
- Never invent statistics or studies in UI copy, comments or docs. Section 11 lists what is verified.
- No fake progress, fake delays, fake scarcity, fake social proof, fake notifications.
- Mechanics forbidden by the project profile are not proposed, even as options.

## 1. Project profiles

| Profile | Signs | Allowed | Forbidden |
|---|---|---|---|
| **A. Minors (under 18)** | Kids or teen users, education for children, parent accounts | Mastery progress, specific praise, informational feedback, story framing, calm endings, parent dashboards and parent-set goals, retrieval and spaced practice | Streaks and any rewards or penalties for engaging more often, random rewards, leaderboards between children, push notifications to the child, points exchangeable for prizes, paid virtual currency, infinite feeds, autoplay, behavioral ads |
| **B. Daily-habit consumer (adults)** | Games, puzzles, adult learning, daily content | Forgiving streaks **with an off switch**, skill ratings, personal bests, small relative leagues, daily fixed content, share cards, content variety | Loss or guilt copy, paid random rewards, global-only rankings, notifications not tied to the user's own activity or chosen reminders |
| **C. Data or contribution** | Users answer, submit, rate; the data has value | Insight reveal, peer comparison, profile completion with real progress, consistency recognition | Points or ranks for volume or speed, rewards that encourage careless answers |
| **D. B2B / professional** | Teams, studios, invoicing, ERP | Smart defaults, one primary action per screen, honest processing progress, onboarding checklists, clear pricing tiers, accumulated value with full export | Streaks, leagues, random rewards, hostage data, playful copy in serious flows |
| **E. Transactional / high-stakes** | Legal, visa, finance, health | Clear steps, checklists, honest status, defaults, saved progress, friction on irreversible actions | Any gamification, urgency or scarcity tricks |

Minor = **under 18** (EU DSA definition). If any users may be under 18, apply profile A rules to them through a server-side `minorMode` policy, whatever the main profile. Do not rely on terms of service alone: EU guidance treats a platform as accessible to minors if minors in fact use it.

## 2. Principles (every profile)

1. **Fix the core value first.** Streaks and mechanics amplify a product people already want; they do not replace one.
2. **Defaults over decisions.** Pre-fill, preselect the common option, remember choices. Defaults must serve the user, never the business against the user.
3. **One primary action per screen.**
4. **Honest, visible progress.** A head start only for steps the user really completed.
5. **Show real work.** Real processing status; never artificial delays.
6. **Design the ending.** Summary, what improved, what comes next, a clear "done".
7. **Competence over collection.** Ratings, personal bests, mastery over badge walls.
8. **Trim hard comparisons, not useful options.** Reduce choices where comparing is hard (pricing, complex options). Three tiers with one recommended is a good default.
9. **One mechanic at a time.** Add, measure, keep or remove.
10. **Forgiveness by default.** Anything that can be lost has a repair path and neutral wording.
11. **User control.** Every engagement mechanic for adults can be switched off by the user (aligned with the EU Digital Fairness Act proposal).
12. **Ethics as configuration.** Notification caps, quiet hours, minor mode and enabled mechanics live in server-side policy.

## 3. Six-lever audit

Score 0 to 3 with evidence (file paths, screens, flows). Levers 4 to 6 are the healthy versions of "Slot Machine", "Bottomless Pit" and "Piggy Bank".

| # | Lever | Audit question | 0 | 3 |
|---|---|---|---|---|
| 1 | Itch | What real recurring need makes users open the app with no notification? | No clear need; retention relies on notifications | One real need in one sentence, answered on the home screen |
| 2 | Lazy Thumb | Can the core action start in one tap, one-handed, at low motivation? | Several screens, forms or decisions before value | Opens on or one tap from the core action; return visit reaches value in under 10 seconds |
| 3 | Paved Path | What happens if the user decides nothing? | Blank states, required choices | Sensible defaults, remembered choices, one explained suggestion with a visible alternative |
| 4 | Useful Variety | Does it stay fresh, and does the user know they succeeded? | Same content every time, unclear success | Real content variety, dependable success feedback, naturally interesting results |
| 5 | Honest End | Do errors and empty states lead forward, and does a finished session end clearly? | Dead ends, OR endless feed/autoplay | Errors and empty states offer next steps; sessions end with a summary; continuation is opt-in |
| 6 | User-Owned Value | What does the user gain by staying, and can they take it with them? | Nothing accumulates, OR value is locked in | History, progress and preferences accumulate, are visible, and are exportable |

Profile limits on levers 4 to 6:

- A: lever 4 only as content variety (no random rewards); lever 5 honest end mandatory; lever 6 progress history visible to the parent.
- C: lever 4 only as natural result variety (insight reveal); no rewards for volume or speed.
- D, E: lever 4 not used beyond clear success feedback; lever 6 with full export, no barriers to leaving.

## 4. Mechanic specs (use only when the profile allows)

### 4.1 Forgiving streak (profile B only)

- A day counts on the **minimum** core action (one puzzle, one lesson), separate from any daily goal. Duolingo reports that separating the streak from the daily goal raised learners on a 7+ day streak by over 40%.
- Day boundaries use the user's IANA time zone, computed server-side (section 7.2).
- Freezes: earned (for example 1 per 7 active days, max 2 stored), auto-applied, stored as ledger entries.
- **Repair is essential, not optional.** Research on broken streaks shows that a broken streak lowers the chance people continue the behavior, and that the drop is smaller when people can repair it. Offer a free repair window (for example two sessions the next day).
- After a break that cannot be repaired, **do not highlight the broken streak**. Show progress that is never lost (total sessions, rating, personal bests) and use a fresh-start frame ("New week, new start").
- **Off switch:** users can hide or disable the streak in settings.
- Completion endpoint is idempotent (same user, same local day, counts once).
- Neutral copy: "Streak paused", never "You lost everything".
- Edge cases: time zone changes, offline completion synced later, double submission, account merges, clock skew on device.

### 4.2 Skill rating (profile B; profile A as private progress only)

- Elo or Glicko style rating per category or skill, with history for improvement charts.
- For minors: never compared with other children.

### 4.3 Relative leagues (profile B, adults only)

- Show the user's **neighborhood** (the few people just above and below), not only the global top. Studies comparing leaderboard designs found relative leaderboards produced more engagement and performance than absolute ones, and low ranks on absolute boards tend to demotivate.
- Groups of roughly 20 to 30 users of similar level, friends, or a city cohort. Weekly reset.
- Implementation hint: keep one ranking per league per week and archive it weekly.
- Off switch in settings.

### 4.4 Daily fixed content (profiles B, C)

- Same content for everyone on a given date and locale, so results are comparable and shareable.
- Deterministic generation from a seed (date + locale), cached, and available offline where the app supports it.

### 4.5 Share card and designed ending (profiles B, C)

- End screen: result, time or accuracy, personal best, compact spoiler-free share text or image. "Done" is the primary action.

### 4.6 Insight reveal with data-quality guardrails (profile C)

- After contributing, show how others answered (distribution; segments only above a minimum sample size, for privacy and accuracy).
- No rewards for answer count or speed.
- Quality checks: do not rely on attention checks and speeding flags alone. Pew Research found that these two common checks miss most bogus respondents. Combine them with consistency checks (repeated or logically linked questions), answer-pattern analysis (straight-lining, implausible combinations), device or account signals, and per-user quality scores that weight or exclude data downstream.
- Keep raw answers and quality flags separate, so cleaning rules can change and be re-run.

### 4.7 Mastery, retrieval and spacing (profile A; also profile B practice modes)

- Skills unlock by demonstrated competence, not time spent.
- Build practice on the best-supported learning techniques:
  - **Retrieval practice:** quiz the learner instead of re-showing content.
  - **Spaced practice:** bring skills back after increasing gaps. A 2025 meta-analysis found a small to medium benefit of spaced over massed practice in mathematics (g = 0.28), smaller than in some other domains.
  - **Interleaving:** mix problem types in review sessions. A meta-analysis found interleaved practice improved final test performance (g = 0.42).
- Specific praise and informational feedback ("You solved 3 fractions without hints").
- Parent dashboard: weekly progress, parent-set goals, reminders sent to the parent only.

### 4.8 Onboarding checklist (profiles B, C, D)

- 3 to 5 real steps toward first value. Start partly complete only with steps already done. Disappears when complete.

### 4.9 Re-engagement (profiles B, C, D; parents only in A)

- Prefer the user's own cues: a user-chosen reminder time, a resume card, a home-screen shortcut.
- Use **temporal landmarks** for comeback messages (new week, new month, start of term): research on the fresh-start effect shows goal pursuit increases after such landmarks.
- Notifications only when tied to the user's own activity or a reminder they chose. A field experiment with 17,500 retail app users found that more frequent non-personalized push notifications increased uninstalls and lowered open rates.
- Server-side caps (for example `maxPushPerDay: 1`), quiet hours, and easy per-category opt-out.

### 4.10 Onboarding and first session (all profiles)

Details: [references/onboarding-research.md](onboarding-research.md).

Most new users are lost on day 1, so this is usually the highest-impact place to start.

- **Value before account.** Open straight into the core action (profiles B, C) or a first real result with sample data or a template (profile D). Keep progress locally; offer an account to "save your progress" after the first success; soft prompts before any hard wall.
- **No intro carousels.** Teach by doing: a first task that explains itself, plus contextual hints at the moment of need. Use a walkthrough only for genuinely novel interactions.
- **Only essential questions before value**: those that change the first experience (level, goal, language). Ask the rest after the first success, and show how each answer was used. Track both completion and downstream conversion for any change in onboarding length.
- **Minimum fields.** Every field must be needed for the first session; the rest is collected later.
- **Honest endowed progress.** Present onboarding as underway using steps the user really completed ("2 of 5 done").
- **Plan, then remind.** After the first success, ask when the user will come back (an if-then cue), store it, and offer a reminder at that time.
- **Permissions after value.** Never on first launch. Own explanation screen first; call the system prompt only from the user's tap. Web apps only: on iOS, web push works only after install to the Home Screen, so pair push with install.
- **Install prompt** (web apps only; skip for native apps) after the 2nd or 3rd session; capture `beforeinstallprompt` on Chromium; show short Add to Home Screen instructions on iOS.
- **Profile A:** onboard the parent first (account, consent, minimal child profile, parent goals); neutral age screen if a child could self-register (no default age, no hint to lie); the child's first experience is a short lesson with no forms and no notifications.
- **Profile E:** first value is a personalized check or checklist before any account.
- **Activation event:** define one per app (for example "first daily set completed"); measure time to first value and activation rate; treat any threshold as a hypothesis to test.

## 5. Habit expectations and the habit moment

- **Habits take longer than a month.** In Lally and colleagues' study, reaching peak automaticity took 66 days on average, ranging from 18 to 254 days. D30 retention shows early stickiness, not a formed habit. Track D60 and D90 too.
- **Habit moment:** the number of core actions within a time window after which users tend to stay (for example "3 completed sessions in the first 7 days").
  - With data: compare D30/D60 retention by number of first-week core actions; look for the jump.
  - Treat it as a **correlation**. Users who would stay anyway also do more actions early. Validate by testing whether helping users reach it (better onboarding, reminders they choose) actually lifts retention.
  - Without data: state a hypothesis and log the events to test it.

## 6. Monetization rules

- Paywall after the habit moment, never before the first success.
- Free tier keeps the core loop working. Paid tier adds depth (more content, history, advanced stats, team features).
- Profile A: payer is the parent. Sell progress visibility and curriculum depth. No paid virtual currency for children.
- Profile B: no pay-to-progress for minors; if any paid virtual currency exists, show real monetary values.
- Profile C: be transparent about which insights are free and which data is sold or shared.
- Profile D: three tiers, one recommended; trial leads to a real first result.
- Never: urgency timers, fake discounts, confirm-shaming, defaults the user must reject, hard-to-find cancellation.

## 7. Measurement and architecture

### 7.1 Event log (prerequisite)

- If no analytics exists, add an append-only event store: `userId`, `type`, `payload`, `occurredAt` (UTC), `tz`, `appVersion`. If one exists, extend it.
- Derive streaks, habit moments and cohorts from events, not only mutable counters, so rule changes can be replayed.
- Suggested events (adapt names): `app_opened` (with `source`: direct, notification, share, shortcut), `core_action_started`, `core_action_completed`, `session_end_shown`, `session_continued_optin`, `suggestion_shown`, `suggestion_accepted`, `default_overridden`, `streak_extended`, `streak_frozen`, `streak_repaired`, `streak_broken`, `mechanic_disabled_by_user`, `export_requested`, `paywall_shown` (with prior core action count), `notification_sent`, `notification_opened`, `onboarding_step_viewed`, `onboarding_step_completed`, `first_core_action_completed`, `first_success_shown`, `signup_prompt_shown` (soft or hard), `signup_completed`, `plan_set`, `permission_soft_ask_shown`, `permission_system_prompt_result`, `install_prompt_shown`, `install_completed`.

### 7.2 Time zones

- Store the user's IANA zone. Never hardcode offsets and never assume an offset stays fixed.
- Keep the runtime's time zone data current. Governments change UTC offsets and daylight saving rules, sometimes at short notice. Systems with outdated tzdata will compute wrong local days.
- Compute "local day" server-side from `occurredAt` plus the stored zone.

### 7.3 Metrics

- D1, D7, D30, D60, D90 retention by signup cohort.
- Onboarding funnel drop-off per step; time to first value (median seconds from first open to first success); activation rate; signup rate after first success.
- Share of opens that are direct (no notification): health of the Itch.
- Time and taps from open to core action.
- Default override rate (high means the default is wrong).
- Session end reached rate; opt-in continuation rate.
- Streak: share broken, share repaired, retention after a break versus after a repair.
- Mechanic opt-out rate (high means the mechanic annoys people).
- Profile C: quality-flag rate and its trend.

### 7.4 Flags and experiments

- Every new mechanic behind a flag; deterministic bucketing (hash of userId + experiment key).
- At low traffic, A/B tests will not reach significance quickly. Prefer before/after cohort comparison plus qualitative feedback.

### 7.5 Policy configuration

- One server-side policy object per app: `maxPushPerDay`, `quietHours`, `minorMode`, `enabledMechanics`, `userCanDisable` (always true for engagement mechanics).
- `minorMode` disables streaks, leaderboards, push to the minor, random rewards, paid virtual currency, autoplay and infinite feeds.
- The notification service enforces policy; UI code never decides alone.

## 8. Compliance map (not legal advice; verify for each launch)

| Rule | Status (Dec 2026) | What it means for design |
|---|---|---|
| EU DSA Art. 28 guidelines on minors | In use as the Commission's compliance benchmark since July 2025 | For under-18s: features that drive excessive use (streaks, autoplay, push, read receipts) off by default; no persuasive design aimed mainly at engagement |
| EU DSA enforcement on addictive design | TikTok preliminary findings, February 2026 (contested) | Infinite scroll, autoplay, push and engagement-maximizing recommenders are enforcement targets |
| EU Digital Fairness Act | **Proposal**, published 11 November 2026; 12 months to comply after adoption | Users must be able to switch off features designed for compulsive use (autoplay, endless consumption, unrelated notifications, rewards or penalties for engaging more often); these should not be available to minors at all; ten blacklisted dark patterns; loot boxes disclosed and barred for children; fines up to 6% of turnover |
| EU KIDS Act | **Proposal**, September 2026 | Safety by design for services used by minors (social, video, games, AI chat); age assurance; parent-managed accounts; burden of proof on providers |
| US COPPA (children under 13) | Amended rule; compliance date April 22, 2026 | Verifiable parental consent before collecting children's data; separate consent for non-integral third-party disclosure; neutral age screens (no default age, no hint to lie) |
| Local data-protection law (each market) | Varies by country; check current status | Check whether processing must be registered or authorized beforehand; consent rules for direct marketing; security duties; penalties |
| GDPR (EU users) | In force | Data minimization, consent rules for children, right to data portability (supports lever 6 export) |

## 9. Proposal template (required before coding)

```text
Project profile: <A/B/C/D/E> (reason)  | minorMode needed: <yes/no>
Itch sentence: "Users open this when they feel ___."
Core action: <...>
Habit moment hypothesis: <...>

Lever audit (0-3 with evidence):
1 Itch: _   2 Lazy Thumb: _   3 Paved Path: _
4 Useful Variety: _   5 Honest End: _   6 User-Owned Value: _

Proposed change: <one lever or mechanic>
Why first: <lowest allowed score / highest expected impact vs effort>

Rules and edge cases:
- ...
User off switch: <how> (or N/A with reason)

Data model changes (extending existing patterns):
- ...
API / service changes:
- ...
UI states (loading, empty, error, success, end):
- ...

Measurement:
- Events:
- Metric and threshold to keep it:
- Feature flag:

Compliance check (section 8): <relevant rows and how they are met>

Explicitly not doing (and why):
- ...
```

## 10. Anti-patterns (reject)

- Gamification on a product whose Itch scores 0 or 1.
- Account walls, intro carousels or long questionnaires before the first success.
- Notification or install prompts on first launch.
- Badge walls or points not linked to real progress.
- Streaks with no freeze, no repair, no off switch, or loss-framed copy.
- Highlighting a broken streak instead of lasting progress.
- Absolute leaderboards where most users can never win.
- Rewards for volume or speed in data or learning products.
- Random or paid rewards; any random reward or paid currency for minors.
- Infinite feeds, autoplay, or "done" screens that start another session automatically.
- Notifications not tied to the user's activity or chosen reminders; notifications as the main retention strategy.
- Defaults that benefit the business against the user.
- Hostage data and hard cancellation.
- Claims like "makes you smarter" or "scientifically proven" without a verifiable source.

## 11. Evidence notes (what is verified, for copy and docs)

Safe to rely on as design reasoning (do not paste numbers into UI copy):

- Defaults strongly change behavior (Johnson and Goldstein, Science, 2003).
- Broken streaks reduce continuation; repair options soften the effect (Silverman and Barasch, Journal of Consumer Research, 2023).
- Fresh-start effect after temporal landmarks (Dai, Milkman and Riis, Management Science, 2014).
- Habit formation takes 66 days on average, range 18 to 254 (Lally et al., European Journal of Social Psychology, 2010).
- Expected tangible rewards undermine intrinsic motivation, more so for children (Deci, Koestner and Ryan, 1999).
- Gamification has small to medium positive learning effects that depend on design (Sailer and Homner, 2020).
- Choice overload is context-dependent, not universal (Scheibehenne et al., 2010; Chernev et al., 2015).
- Relative leaderboards can outperform absolute ones; low absolute ranks can demotivate (multiple studies, mixed but consistent direction).
- Retrieval practice, spacing and interleaving improve learning (multiple meta-analyses; effect sizes vary by domain).
- More frequent non-personalized push notifications increase uninstalls (17,500-user field experiment, 2021).
- Common survey quality checks miss most bogus respondents (Pew Research, 2020).
- Tutorials help only complex games; simple ones gain nothing (Andersen et al., CHI 2012, 45,000+ players). Swipe-through tutorials did not improve task performance (Nielsen Norman Group).
- If-then plans improve goal attainment, d = 0.65 across 94 tests (Gollwitzer and Sheeran, 2006).
- A real head start increases completion (Nunes and Drèze, 2006).
- Delaying sign-up until after first value increased Duolingo's daily active users (company-reported).
- Shorter onboarding raised completion but lowered trial starts per paywall viewer in a 24,000-user test (Everlove, 2026): question timing matters more than count.
- Brain-training transfer to general ability is weak (Simons et al., 2016): do not market "makes you smarter".

Not verified, do not reuse: specific statistics attributed to the source YouTube videos (Strava kudos counts, Apple activity study figures, Habitica percentages).

## Sources

- Onboarding evidence and sources in full: [references/onboarding-research.md](onboarding-research.md)
- [Andersen et al., tutorials study](https://grail.cs.washington.edu/projects/game-abtesting/chi2012/chi2012.pdf)
- [Nielsen Norman Group, mobile tutorials](https://www.nngroup.com/articles/mobile-tutorials/)
- [Gollwitzer and Sheeran, implementation intentions](https://kops.uni-konstanz.de/entities/publication/2e749bfb-8533-437c-8203-7e788c910c5f)
- [Nunes and Drèze, endowed progress](https://ideas.repec.org/a/oup/jconrs/v32y2006i4p504-512.html)
- [Duolingo delayed sign-up](https://review.firstround.com/the-tenets-of-a-b-testing-from-duolingos-master-growth-hacker)
- [Everlove onboarding experiment](https://www.revenuecat.com/blog/growth/everlove-onboarding-experiment)
- [WebKit, web push for Home Screen web apps](https://webkit.org/?p=13878)
- [COPPA rule text](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-312)
- [Duolingo, streak changes](https://blog.duolingo.com/improving-the-streak)
- [Silverman and Barasch, broken streaks](https://www.colorado.edu/business/faculty-research/2023/04/19/or-track-how-broken-streaks-affect-consumer-decisions)
- [Dai, Milkman and Riis, fresh start effect](https://faculty.wharton.upenn.edu/wp-content/uploads/2014/06/Dai_Fresh_Start_2014_Mgmt_Sci.pdf)
- [Lally et al., habit formation](https://www.ucl.ac.uk/epidemiology-health-care/research/behavioural-science-health/research/healthy-habits/science-of-habits)
- [Relative vs absolute leaderboards](https://hub.hku.hk/bitstream/10722/368255/1/content.pdf)
- [Leaderboard position effects](https://www.emerald.com/insight/content/doi/10.1108/intr-12-2021-0897/full/html)
- [Spaced and retrieval practice in mathematics (meta-analysis)](https://eric.ed.gov/?id=EJ1478558)
- [Interleaving and spacing overview](https://pmc.ncbi.nlm.nih.gov/articles/PMC10950551)
- [Practice testing meta-analysis (Adesope et al.)](https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/)
- [Push notification frequency experiment](https://doaj.org/article/32f944560a3f4051b62e902b2300f23b)
- [Pew Research, survey quality checks](https://www.pewresearch.org/methods/2020/02/18/two-common-checks-fail-to-catch-most-bogus-cases/)
- [EU guidelines on protection of minors (DSA)](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-protection-minors)
- [EU TikTok preliminary findings](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-tiktoks-addictive-design-breach-digital-services-act)
- [Digital Fairness Act proposal (Parliament tracker)](https://www.europarl.europa.eu/legislative-train/package-consumer-package/file-digital-fairness-act)
- [Digital Fairness Act analysis](https://www.osborneclarke.com/insights/proposed-eu-digital-fairness-act-targets-addictive-design-dark-patterns-and-unfair)
- [EU KIDS Act](https://commission.europa.eu/news-and-media/news/eu-kids-act-helping-children-navigate-safer-online-world-2026-09-17_en)
