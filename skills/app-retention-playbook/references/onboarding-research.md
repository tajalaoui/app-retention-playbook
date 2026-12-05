# Onboarding and Time to First Value: What the Evidence Actually Supports

Prepared December 5, 2026. Companion to [references/engagement-research.md](engagement-research.md) and [references/engagement-playbook.md](engagement-playbook.md) (section 4.10 turns this report into rules).

## Contents

- [TL;DR](#tldr)
- [Evidence grades used](#evidence-grades-used)
- [1. Findings](#1-findings)
- [2. What is weak or overstated](#2-what-is-weak-or-overstated)
- [3. Onboarding blueprint (any consumer app)](#3-onboarding-blueprint-any-consumer-app)
- [4. Applying it by app type](#4-applying-it-by-app-type)
- [5. Measurement](#5-measurement)
- [Sources](#sources)

## TL;DR

- **Most users are lost in the first session.** Across app categories, only about a quarter of new users come back the next day. Onboarding is the highest-leverage place to work.
- **Value before account.** Letting people use the product before signing up is one of the best-documented onboarding wins (Duolingo, large-scale checkout research). Ask for an account at the moment the user has something to save.
- **Teach by doing, not by tutorials.** A 45,000-player study found tutorials only helped the most complex game; usability testing found swipe-through tutorials did not improve task performance. Fix the interface instead.
- **Questions cost completions and buy commitment.** A 2026 experiment cut onboarding questions and got more people to the paywall but fewer trials per paywall viewer; net conversion was flat. Move questions after the first win rather than deleting or front-loading them.
- **Plans beat intentions.** If-then planning has a medium-to-large effect on goal attainment across 94 tests. "When will you practice?" after the first success is better grounded than a generic reminder prompt.
- **Permissions are one-shot.** Ask for notifications and installation after a value moment, through your own screen first. For web apps on iOS, web push only works once installed and needs a user tap.
- **Kids:** onboarding is a parent flow. Neutral age screens, verifiable parental consent where COPPA applies, and no child-facing persuasion.

## Evidence grades used

- **Strong:** peer-reviewed meta-analysis or large controlled study.
- **Moderate:** large field experiment or company A/B test reported by a primary source.
- **Weak:** vendor data, anecdotes, single case studies with obvious selection effects. Useful for ideas, not for predicting effect sizes.

## 1. Findings

### 1.1 The first day is where users are lost (Moderate)

- Benchmarks from attribution and messaging vendors agree on the shape: OneSignal's 2024 average across 12 categories was about 28% day-1, 18% day-7 and 8% day-30 retention; education apps sat at 27.5% day-1. Other 2025 and 2026 compilations put cross-industry day-1 near 25%.
- Implication: improving the first session moves every later number. Measure day-1 per acquisition channel, since paid users often retain worse.
- Caveat: vendor benchmarks differ in method and are mostly native apps. Use them for orientation, not as targets for a small app.

### 1.2 Value before account (Moderate, consistent across sources)

- **Duolingo:** users could take a lesson before signing up. Their growth lead reported that moving the sign-up screen a few steps back gave roughly a 20% increase in daily active users. They then layered soft sign-up prompts (skippable) before a hard wall after several lessons, and found the hard walls performed significantly worse without the soft prompts before them.
- **Checkout research (Baymard):** in surveys of shoppers, forced account creation is a leading avoidable reason to abandon (around one in five abandoners), and guest options get missed when they are visually weak.
- **Trade-off:** fewer emails captured early, so fewer ways to bring people back. Duolingo accepted this because experienced users convert better later.
- Implication: open straight into the core action; keep progress locally; ask to "save your progress" after the first success; then soft prompts; hard wall only where value truly requires an account.

### 1.3 Teach by doing, not tutorials (Strong for games, Moderate for apps)

- Andersen and colleagues (CHI 2012) tested eight tutorial designs across three games with over 45,000 players. Tutorials raised play time by up to 29% in the most complex game but did not significantly improve engagement in the two simpler games. Their conclusion: tutorials may not be worth the investment where mechanics can be discovered by experimenting.
- Nielsen Norman Group's quantitative test (70 users, 4 apps) found deck-of-cards tutorials did not improve task performance; they recommend avoiding onboarding screens where possible and spending the effort on usability. They make an exception for genuinely novel interaction patterns.
- Implication: replace intro carousels with a first task that teaches itself (first puzzle with a hint on the first move, first question with one sentence of context). Use contextual tips at the moment of need.

### 1.4 Fewer fields, fewer decisions (Moderate)

- Expedia's analytics lead reported that deleting one optional, confusing "Company" field from a booking form was worth about $12 million a year in profit, because users entered their bank name there and their billing details then failed. A single company case, but a clean mechanism: every field is a chance to confuse.
- Baymard's checkout benchmarks find the average checkout uses about twice as many fields as needed.
- Implication: in onboarding, collect only what the first session needs. Every other field moves to later (progressive profiling).

### 1.5 Onboarding questions: commitment versus friction (Moderate, and genuinely mixed)

- **Experiment:** Everlove, a couples app, tested its 28-step onboarding against a 19-step version with about 24,000 users (June 2026). The short version raised onboarding completion from 78.1% to 86.7% and paywall reach from 74.3% to 83.9%, but trial starts per paywall viewer fell from 3.83% to 3.13%. Net initial conversion was flat; a lifetime-value gain for the short version was not statistically significant. The team concluded the problem was question **timing**, not the questions, and planned to move them after first value.
- **Academic:** a randomized online experiment (150 participants) found commitment and personalization cues each raised intention to use an app, with personalization amplifying commitment. Intention is not behavior, so treat this as supportive, not proof.
- **IKEA effect** (Norton, Mochon and Ariely, 2012): people value what they helped create, but the effect depends on successfully completing the task. Effort that ends in failure or confusion does not create attachment.
- **Long quiz funnels** (Noom-style, dozens of screens) are often cited as proof that more questions convert better. They work in a specific context (paid web acquisition into a high-commitment health program) and their figures are mostly practitioner estimates.
- Implication: ask only questions that visibly change the first experience (level, goal, language) before value. Ask everything else after the first success, and show immediately how each answer was used.

### 1.6 Endowed progress (Strong)

- Nunes and Drèze (Journal of Consumer Research, 2006): in a car-wash field experiment, 34% of customers given a 10-stamp card with 2 stamps already filled completed it, versus 19% with an empty 8-stamp card, although both needed 8 purchases.
- The effect depends on the reason given for the head start; it works best when progress is framed as earned or explained.
- Implication: show onboarding as already underway, using steps the user really completed ("Account created, first puzzle solved: 2 of 5 done"). This keeps the playbook's honesty rule and matches the research's moderator about giving a reason.

### 1.7 Plans beat intentions (Strong)

- Gollwitzer and Sheeran's meta-analysis of 94 independent tests found if-then plans ("If situation Y, then I will do X") had a medium-to-large effect on goal attainment (d = 0.65).
- They work best when the underlying goal is already strong, so the plan should come after the user has felt value.
- Duolingo's retention lead reports that changing a button from "continue" to "commit to my goal" significantly improved retention, consistent with this research.
- Implication: after the first success, ask "When do you want to do this? After breakfast / on the commute / before bed", store the cue, and offer a reminder at that time. This is better grounded than a generic notification prompt.

### 1.8 Permission timing (Moderate on principle, Weak on numbers)

- Apple and Google both advise explaining notification value before the system prompt; on iOS a declined prompt cannot be shown again.
- Vendors report large gains from a "soft ask" screen before the system prompt (for example, the NHL reported a 36% increase in opt-ins). These are vendor case studies; the direction is consistent, the sizes are not reliable.
- **Web apps only (Strong, platform documentation):** on iOS and iPadOS 16.4+, web push only works for web apps added to the Home Screen, and the permission request must happen in direct response to a user tap.
- Implication: never ask on first launch. Ask after the first success, tied to the plan from 1.7, through your own screen, and call the system prompt only from that tap.

### 1.9 Installing web apps, web only (Moderate on mechanics, Weak on effect size)

- Chromium browsers fire `beforeinstallprompt` when a PWA is installable, letting you show your own install button at a good moment; the deferred prompt can be used once. iOS has no programmatic prompt: users must use Share, then Add to Home Screen, so apps show short custom instructions.
- Rakuten 24 reported a 450% increase in visitor retention after making its web app installable. Installed users are self-selected, so this overstates the causal effect.
- Implication: offer install after the habit starts forming (for example after the 2nd or 3rd session), with clear iOS instructions. On iOS this is also the gate for push.

### 1.10 Finding the activation moment (Moderate on method)

- Facebook's "7 friends in 10 days" became the reference activation metric. Analysts who have walked through it stress the method, not the number: find the early behavior that separates retained from churned users, then test whether pushing users toward it actually changes retention.
- Implication: define one activation event per app (for example "first daily set completed"), measure time to first value (TTFV) and activation rate, and treat any threshold as a hypothesis until an experiment supports it.

### 1.11 Children and parents (Strong as legal requirements)

- **US COPPA** (if US children under 13 use the service): verifiable parental consent before collecting children's personal information; the amended rule's compliance date was April 22, 2026, and it requires separate parental consent for non-integral third-party disclosures.
- **Age screens** must be neutral: the COPPA rule says age collection must not default to a set age or encourage visitors to falsify their age.
- **EU:** DSA guidance treats minors as under 18 and expects safer defaults; the KIDS Act proposal adds age assurance and parent-managed accounts.
- **Local law:** check each market. Local rules may add consent or registration duties for children's data (verify the exact age and mechanism with counsel).
- Implication: a kids app onboards the **parent** first (account, consent, child profile with minimal data), then hands the device to the child for a first lesson with no forms.

## 2. What is weak or overstated

- "Users who experience value first convert 2 to 3 times better", "pre-permission screens triple opt-ins" and similar round numbers usually come from vendors or anecdotes.
- Long quiz funnels are not a universal best practice; the 2026 experiment above shows both effects at once.
- Retention benchmark tables disagree with each other and are mostly native apps.
- Company case studies (Expedia, Rakuten 24, Duolingo) are real but single-company and partly self-selected. Use them for direction, not for forecasts.

## 3. Onboarding blueprint (any consumer app)

1. **Open** directly into the core action. No carousel, no account wall.
2. **First task** that teaches itself, with one contextual hint. Aim for first success within about 60 seconds.
3. **Only essential questions** before value: those that change the first experience (level, goal, language).
4. **Designed first success:** result, what it means, honest progress ("2 of 5").
5. **Save progress:** offer account creation at this moment (social sign-in plus email), skippable.
6. **Make a plan:** "When will you come back?" If the user picks a time, offer a reminder via your own screen, then the system prompt from that tap.
7. **Remaining questions later** (progressive profiling), each tied to a visible benefit.
8. **Install prompt** (web apps only) after the 2nd or 3rd session; iOS instructions as needed.
9. **Soft account prompts** over the next sessions; hard wall only where value requires an account.

B2B variant: replace steps 1 to 4 with "first real result with sample data or a template" (a sample invoice, a demo project), then import the user's own data.

## 4. Applying it by app type

### Daily puzzle or practice app

- Open straight into today's set; first puzzle has a one-line hint.
- Ask only difficulty level (or infer it from the first puzzle).
- After the first set: result screen, "save your streak" account prompt, "When do you want your daily set?" plan, reminder offer.
- Install prompt (web apps only) after the 2nd or 3rd daily set.
- Activation event: first daily set completed. Track TTFV and day-1.

### Kids learning app

- Parent-first: parent account, consent, child profile (first name or nickname and level only), parent goal.
- Neutral age screen if any child may self-register; prefer parent-created profiles.
- Child's first experience: one short lesson with immediate success, no forms, no notifications.
- Parent receives the first progress summary and chooses reminder times for themselves.
- Activation: first lesson completed and parent views the first summary.

### Survey or insight app

- First question answerable without an account; reveal "how others answered" immediately.
- Then ask for city or age band ("see how people like you answered"): a question with visible value.
- Account to save answers and get the weekly digest; consent and data-use explanation in plain language at this step.
- Activation: first answer plus first reveal viewed; retained users likely need several days of answers, so measure 7-day answer count.

### B2B tool (projects, invoicing, listings)

- First real result fast: a sample project or invoice already filled, editable.
- Short form; company details later.
- Onboarding checklist that starts with real completed steps.
- Activation: first real object created (project, invoice, listing).

### High-stakes service (visa, legal, finance)

- Eligibility or requirements check before any account; show the personalized checklist as the first value.
- Account to save the checklist and get deadline reminders, with the plan question ("When is your appointment?").
- No gamification; trust and clarity first.

## 5. Measurement

- Events: `onboarding_step_viewed` (step id), `onboarding_step_completed`, `first_core_action_started`, `first_core_action_completed`, `first_success_shown`, `signup_prompt_shown` (soft or hard), `signup_completed`, `plan_set` (cue), `permission_soft_ask_shown`, `permission_system_prompt_result`, `install_prompt_shown`, `install_completed`.
- Metrics: step-by-step funnel drop-off, time to first value (median seconds from first open to first success), activation rate, day-1 retention, signup rate after first success, plan-setting rate and its link to day-7 retention.
- Track both completion and downstream conversion for any onboarding length change, as the 2026 experiment shows they can move in opposite directions.
- At low traffic, compare cohorts before and after a change and watch 5 to 10 real users go through onboarding; qualitative sessions will find most first-session problems.

## Sources

- [Retention benchmarks (OneSignal and AppsFlyer figures)](https://getstream.io/blog/user-retention/)
- [Retention benchmarks compilation](https://phiture.com/mobilegrowthstack/managing-retention-rate-benchmarks-and-expectations/)
- [Duolingo delayed sign-up (First Round Review)](https://review.firstround.com/the-tenets-of-a-b-testing-from-duolingos-master-growth-hacker)
- [Baymard, forced account creation and form fields](https://baymard.com/blog/reduce-cart-abandonment)
- [Baymard, checkout UX benchmark](https://baymard.com/checkout-usability/benchmark)
- [Andersen et al., tutorials study (CHI 2012)](https://grail.cs.washington.edu/projects/game-abtesting/chi2012/chi2012.pdf)
- [Nielsen Norman Group, mobile tutorials study](https://www.nngroup.com/articles/mobile-tutorials/)
- [Nielsen Norman Group, mobile app onboarding](https://www.nngroup.com/articles/mobile-app-onboarding/)
- [Expedia form field (ZDNet via reader)](https://hn.jakechampion.name/reader/http://www.zdnet.com/expedia-on-how-one-extra-data-field-can-cost-12m-3040153863/)
- [Everlove onboarding experiment (RevenueCat)](https://www.revenuecat.com/blog/growth/everlove-onboarding-experiment)
- [Commitment and personalization nudges (ECIS 2019)](https://aisel.aisnet.org/ecis2019_rp/125)
- [Norton, Mochon and Ariely, IKEA effect](https://dash.harvard.edu/handle/1/12136084)
- [Nunes and Drèze, endowed progress](https://ideas.repec.org/a/oup/jconrs/v32y2006i4p504-512.html)
- [Gollwitzer and Sheeran, implementation intentions meta-analysis](https://kops.uni-konstanz.de/entities/publication/2e749bfb-8533-437c-8203-7e788c910c5f)
- [Duolingo retention lead interview (Lenny's Newsletter)](https://www.lennysnewsletter.com/p/behind-the-product-duolingo-streaks)
- [OneSignal, push permission strategy](https://documentation.onesignal.com/docs/en/prompt-for-push-permissions)
- [Airship, soft ask (NHL case)](https://www.airship.com/blog/mobile-app-marketing-how-to-series-getting-the-opt-in)
- [WebKit, web push for Home Screen web apps](https://webkit.org/?p=13878)
- [Apple, sending web push in web apps](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers)
- [web.dev, installation prompt](https://web.dev/learn/pwa/installation-prompt)
- [web.dev, Rakuten 24 case study](https://web.dev/case-studies/rakuten-24)
- [Facebook activation metric method](https://echai.ventures/startingup/r/facebook-s-aha-moment-was-simpler-than-you-think--f-r009)
- [COPPA amended rule](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule)
- [COPPA rule text (neutral age collection)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-312)
