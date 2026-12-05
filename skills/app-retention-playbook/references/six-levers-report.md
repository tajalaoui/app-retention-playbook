# Report: "How to design an app SO addictive people cant stop using it" (App Breakdown)

- Video: [youtube.com/watch?v=NHIq3HnokOI](https://www.youtube.com/watch?v=NHIq3HnokOI)
- Checked December 2026 (section 7 adds later regulation and research)
- Companion document for coding agents: [references/engagement-playbook.md](engagement-playbook.md)

## Contents

- [1. Summary](#1-summary)
- [2. Sourcing and limits](#2-sourcing-and-limits)
- [3. The six levers, one by one](#3-the-six-levers-one-by-one)
- [4. The "habit moment" and monetization](#4-the-habit-moment-and-monetization)
- [5. Critique of the framework as a whole](#5-critique-of-the-framework-as-a-whole)
- [6. How to apply it (any project)](#6-how-to-apply-it-any-project)
- [7. Additional regulation and research (December 2026)](#7-additional-regulation-and-research-december-2026)
- [Sources](#sources)

## 1. Summary

The video presents a six-step retention framework in two phases: **get them in** (The Itch, The Lazy Thumb, The Paved Path) and **bring them back** (The Slot Machine, The Bottomless Pit, The Piggy Bank). It is a branded restatement of two well-known models: BJ Fogg's Behavior Model (motivation, ability, prompt) for the first phase and Nir Eyal's Hook Model (trigger, action, variable reward, investment) for the second.

Verdict in one line: **the first three levers are solid, low-risk product design; the last three work but are exactly the mechanics regulators now target, so they need to be redesigned into healthy versions before you use them.**

| Lever | Evidence | Risk | Verdict |
|---|---|---|---|
| 1. The Itch | Moderate (internal triggers, habit research) | Low if the itch is a real need | Keep, define it honestly |
| 2. The Lazy Thumb | Strong (ability/friction, Fogg) | Low | Keep |
| 3. The Paved Path | Strong (defaults research) | Low to medium (defaults can be abused) | Keep, defaults must serve the user |
| 4. The Slot Machine | Strong that it drives behavior | High (compulsion, regulation, minors) | Reframe into useful variety |
| 5. The Bottomless Pit | Strong that it extends sessions | High (regret, EU enforcement) | Reverse: design an honest end |
| 6. The Piggy Bank | Moderate (investment, IKEA effect) | Medium (lock-in, trust) | Keep only as user-owned value |

## 2. Sourcing and limits

- **Confirmed from the video page:** title, channel (App Breakdown), publish date (November 13, 2026), chapter list and timestamps, and a description with three links (a design-learning app on the App Store, a hire/get-hired design page, and the creator's X account). No sponsor is labeled; the links appear to be the creator's own offers.
- **Not accessible:** the transcript and comments (YouTube returned a bot-protection page).
- **Lever meanings** below are reconstructed from several independent developer projects that cite this video or its framework, plus the chapter structure. Where they agree, I treat it as the video's meaning. Specific examples, numbers and wording inside the video are **unverified**.

### Chapter structure

| Time | Chapter | Approx. length |
|---|---|---|
| 00:00 | Intro | 0:36 |
| 00:36 | The six-step framework | 0:17 |
| 00:53 | 1. The Itch | 2:43 (longest) |
| 03:36 | 2. The Lazy Thumb | 2:16 |
| 05:52 | 3. The Paved Path | 2:05 |
| 07:57 | Getting you in vs. keeping you | 0:21 |
| 08:18 | 4. The Slot Machine | 2:08 |
| 10:26 | 5. The Bottomless Pit | 2:22 |
| 12:48 | 6. The Piggy Bank | 2:07 |
| 14:55 | Watch next | |

Time is split almost evenly across the six levers, with the most on The Itch. That matches the framework's implicit claim: the motivation behind opening the app matters most, and mechanics come after.

## 3. The six levers, one by one

### 3.1 The Itch (get them in)

**What it means:** the internal feeling that makes someone open the app without any notification. A useful guiding question from one implementation: "What feeling makes the user open the app with no notification at all?"

**Underlying research:** Eyal's "internal triggers" (boredom, uncertainty, curiosity, the need to check progress); habit research showing that behaviors become automatic when tied to a stable cue.

**What holds up:** starting product design from a real recurring need is correct and is the strongest idea in the framework. An app with no itch must rely on notifications, which is fragile and increasingly regulated.

**Where it goes wrong:** "manufacturing" an itch (FOMO, anxiety, social comparison) instead of serving one. The healthy version is a real recurring need: "What did the world answer today?", "I want my 5-minute brain warm-up", "Did my child progress this week?"

**Apply it as:** write one sentence per app: "Users open this when they feel ___." If you cannot fill it with a real need, fix the product before adding mechanics. Ethical variant: user-chosen cues and a visible "resume" entry point, optional reminders.

### 3.2 The Lazy Thumb (get them in)

**What it means:** the core action can be done in one tap, one-handed, by someone with low motivation.

**Underlying research:** Fogg's Behavior Model: behavior happens when motivation, ability and a prompt meet. Raising ability (making the action easier) is usually more reliable than raising motivation.

**What holds up:** fully. Fewer steps, fewer fields, the app opening straight into the core action. This is plain good UX and carries almost no ethical risk.

**Where it goes wrong:** only when "easy" is applied to actions the user may regret (one-tap purchases, one-tap sharing of personal data). Keep friction on irreversible or costly actions.

**Apply it as:** measure taps and seconds from app open to core action completed. Target: one tap to start, under 10 seconds to first value on return visits.

### 3.3 The Paved Path (get them in)

**What it means:** smart defaults so the user never has to decide; the guiding question is "What happens if the user decides nothing?"

**Underlying research:** defaults are among the strongest effects in behavioral science. In Johnson and Goldstein's 2003 study, effective organ-donation consent rates in opt-out countries were separated from opt-in countries by nearly 60 percentage points, and in their online experiment opt-out and neutral framings reached 82% and 79% consent versus 42% for opt-in.

**Caveats the video likely skips:** agreement is not the same as actual outcomes (observed donation rates differ much less than consent rates), and a 2025 study found opt-out defaults can crowd out related behaviors not targeted by the default. Defaults move behavior strongly, which is precisely why they must serve the user's interest.

**Apply it as:** pre-select the common option, remember the last choice, start with today's content, and show one explained suggestion with a visible alternative. Never default users into paid upgrades, data sharing or marketing consent.

### 3.4 The Slot Machine (bring them back)

**What it means:** variable rewards, so the app still surprises on day 30.

**Underlying research:** Skinner's variable-ratio reinforcement and Eyal's variable reward. Unpredictable rewards sustain behavior more strongly than predictable ones.

**What holds up:** sameness kills retention; some variety keeps a product alive.

**Where it goes wrong:** this lever is the most dangerous one. Random rewards are the core mechanic of gambling, EU guidance on protecting minors (under 18) under the DSA tells platforms to avoid intermittent or random rewards, and paid random rewards (loot boxes) are restricted or under scrutiny in several countries. The EU Digital Fairness Act proposal (November 2026) would require loot boxes to disclose rewards and probabilities, give users a way to disable them, and bar them for children. It also lists "rewards or penalties for engaging more often" (which covers streaks) among features users must be able to switch off.

**Healthy version:** variety in **content**, not randomness in **rewards**:

- Genuinely different content each day (new puzzle types, new questions, new insights).
- Results that are naturally unknown (how others answered, your new personal best).
- Dependable feedback that the action succeeded, plus occasional bonus content.
- Never paid, never with monetary value, never for minors as random prizes.

### 3.5 The Bottomless Pit (bring them back)

**What it means:** every screen, including "done", "empty" and "error", leads somewhere next, so the session never ends.

**Underlying research:** removing stopping cues extends sessions. Infinite scroll is the archetype; its inventor Aza Raskin has publicly said he regrets it, and HCI research associates it with mindless scrolling and post-usage regret.

**The regulatory reality:** on February 6, 2026 the European Commission preliminarily found TikTok in breach of the Digital Services Act for addictive design, citing infinite scroll, autoplay, push notifications and its highly personalised recommender system, and said TikTok needs to change the basic design of its service, for example disabling infinite scroll over time and adding effective screen-time breaks. TikTok disputes the findings and the investigation is ongoing, but the direction is clear.

The EU Digital Fairness Act proposal goes further and covers all consumer-facing businesses, not only large platforms: users would need easy tools to switch off autoplay, endless consumption without regular chances to reconsider, and notifications not tied to their own activity, and these features should not be available to minors at all.

**Healthy version (reverse it):**

- Dead ends are bad: errors and empty states must offer a way forward. Keep that part.
- But a finished session needs an **honest end**: "Done for today", a summary, what comes next tomorrow.
- Continuation is voluntary and explicit ("Want one more?"), never automatic.
- No autoplay, no infinite feeds in learning or kids products.

### 3.6 The Piggy Bank (bring them back)

**What it means:** stored value the user would lose by leaving; guiding question: "What would the user lose by deleting the app today?"

**Underlying research:** Eyal's "investment" step and the IKEA effect (Norton, Mochon and Ariely, 2012): people value what they helped build.

**What holds up:** history, progress, preferences, saved work and personal data make an app more useful over time and naturally raise switching costs.

**Where it goes wrong:** when value is held hostage (no export, punitive loss on leaving, sunk-cost pressure). That destroys trust, especially in B2B, and conflicts with data-portability rights such as GDPR Article 20.

**Healthy version:** value accumulates for the user, and the user owns it: progress history, skill ratings, saved drafts, personalized settings, with export available. The question becomes "What does the user gain by staying?", not "What do they lose by leaving?"

## 4. The "habit moment" and monetization

Implementations that build on this framework define a **habit moment**: the countable threshold of core actions after which users tend to stay, and place the paid offer **after** it. It is not confirmed that the video states this explicitly, but it follows from the framework and is good practice:

- Find it from data: compare retention of users who completed 1, 2, 3, 5 core actions in their first week.
- Without data, set a hypothesis (for example "3 sessions in 7 days") and measure.
- Treat it as a correlation: users who would stay anyway also act more early. Check that helping users reach it actually lifts retention.
- Do not show a paywall before the first success.
- Keep expectations realistic: in Lally and colleagues' habit study, automaticity took 66 days on average (range 18 to 254). Early retention is stickiness, not yet a habit; track D60 and D90 too.

## 5. Critique of the framework as a whole

### Strengths

- Simple, memorable, and ordered correctly (need, then ease, then defaults, then retention).
- The first phase is close to universally good UX.
- Gives teams a shared vocabulary for auditing an app.

### Weaknesses

- **No outcome check.** Nothing asks whether the user is better off. Engagement becomes the goal instead of a signal.
- **The "addictive" framing is now a liability**, legally in the EU and reputationally everywhere, particularly for children's products.
- **No context sensitivity.** The same six levers are presented for every app; they fit a daily game, not a visa assistant or an invoicing tool.
- **Thin evidence presentation** (one viewer criticism noted elsewhere is that it explains but does not show).
- **No measurement guidance** beyond the implied habit moment.

**Net:** use it as an audit checklist, not as a recipe. Phase 1 as is. Phase 2 only in its healthy versions, and only where the product profile allows it.

## 6. How to apply it (any project)

1. Write the Itch sentence. If it is weak, stop and improve the core value.
2. Measure and cut taps to the core action (Lazy Thumb).
3. Audit every screen for "what if the user decides nothing" (Paved Path).
4. Replace random rewards with real content variety and dependable feedback.
5. Give every session an honest end; keep forward paths only from errors and empty states.
6. Turn lock-in into user-owned accumulated value with export.
7. Define and measure the habit moment; put monetization after it.
8. Apply stricter rules for minors (under 18), high-stakes and B2B products (see [references/engagement-playbook.md](engagement-playbook.md)).
9. Give adults an off switch for every engagement mechanic (streaks, leagues, reminders).

## 7. Additional regulation and research (December 2026)

### Regulation

- **EU Digital Fairness Act**, proposed 11 November 2026 (not yet law; 12 months to comply after adoption). Targets addictive design across all consumer-facing businesses: user switch-off tools for compulsive-use features, these features unavailable to minors, ten blacklisted dark patterns, loot-box disclosure and a ban for children, fines up to 6% of worldwide turnover. Directly relevant to levers 4 and 5.
- **EU KIDS Act**, proposed September 2026: safety by design for services used by minors, age assurance, parent-managed accounts, and the burden of proof on providers.
- **Local data-protection law:** check each market; some require declaring processing before it starts and prior consent for direct marketing.

### Research that sharpens the levers

- **Broken streaks** (Silverman and Barasch, 2023): highlighted intact streaks raise continued engagement, broken ones lower it, and the drop is smaller when people can repair the streak. Applies to lever 6: show progress that is never lost.
- **Fresh-start effect** (Dai, Milkman and Riis, 2014): goal pursuit rises after temporal landmarks such as a new week or month. A healthy alternative to manufactured itches for comeback messages (lever 1).
- **Notification frequency**: a field experiment with 17,500 app users found more frequent non-personalized push notifications increased uninstalls and lowered open rates. Supports building the Itch over relying on notifications.
- **Relative leaderboards**: comparing users with neighbors in the ranking produced more engagement and performance than absolute rankings in an online-class study. A better form of social reward than global ranks.

## Sources

- [Video page](https://www.youtube.com/watch?v=NHIq3HnokOI)
- [Lever guiding questions (developer implementation)](https://github.com/ratul0/habit-forming-apps)
- [Phase structure and responsible-design framing](https://github.com/VEMUC002/sticky)
- [Video attribution and per-lever ethics verdict](https://github.com/mrasoahaingo/appforge)
- [Ethical reinterpretation of the six patterns](https://github.com/nomandhoni-cs/app-retention)
- [Johnson and Goldstein, Do Defaults Save Lives? (Science, 2003)](https://www.scribd.com/doc/184023636/Do-Defaults-Save-Lives)
- [Johnson and Goldstein experiment summary](https://journalofethics.ama-assn.org/article/does-how-we-ask-organs-determine-whether-people-decide-donate/2005-09)
- [Opt-out defaults crowding out related behavior (PNAS Nexus)](https://academic.oup.com/pnasnexus/article/4/10/pgaf311/8303887)
- [European Commission, TikTok addictive design preliminary findings](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-tiktoks-addictive-design-breach-digital-services-act)
- [Law Society Gazette on required design changes](https://www.lawsociety.ie/gazette/top-stories/2026/feb/eu-urges-tiktok-to-change-addictive-design/)
- [Infinite scroll and regret research](https://arxiv.org/html/2407.18803v3)
- [Aza Raskin on infinite scroll](https://www.npr.org/2026/04/07/nx-s1-5775917/why-infinite-scrolls-inventor-wants-to-kill-his-creation)
- [Digital Fairness Act analysis](https://www.osborneclarke.com/insights/proposed-eu-digital-fairness-act-targets-addictive-design-dark-patterns-and-unfair)
- [EU KIDS Act](https://commission.europa.eu/news-and-media/news/eu-kids-act-helping-children-navigate-safer-online-world-2026-09-17_en)
- [Broken streaks research](https://www.colorado.edu/business/faculty-research/2023/04/19/or-track-how-broken-streaks-affect-consumer-decisions)
- [Fresh start effect](https://faculty.wharton.upenn.edu/wp-content/uploads/2014/06/Dai_Fresh_Start_2014_Mgmt_Sci.pdf)
- [Habit formation (Lally et al.)](https://www.ucl.ac.uk/epidemiology-health-care/research/behavioural-science-health/research/healthy-habits/science-of-habits)
- [Push notification frequency experiment](https://doaj.org/article/32f944560a3f4051b62e902b2300f23b)
- [Relative vs absolute leaderboards](https://hub.hku.hk/bitstream/10722/368255/1/content.pdf)
