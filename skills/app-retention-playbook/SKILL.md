---
name: "app-retention-playbook"
description: Evidence-based, regulation-aware design of onboarding, retention, habit loops, gamification, notifications and paywall timing for any web or mobile app, including kids and education products. Use whenever the user wants better retention, activation, onboarding, daily return, streaks, reminders or a stickier app, whether auditing a codebase, designing a feature or asking what the research says, even if they never say engagement.
---

# App Retention Playbook

Helps improve how apps get users to first value and bring them back, without manipulative or non-compliant patterns. The knowledge lives in four reference files; this file says how to work and which one to read.

## Reference files (read only what the task needs)

| File | Read when |
|---|---|
| [references/engagement-playbook.md](references/engagement-playbook.md) | Any implementation work in a codebase, any audit, any proposal. This is the rulebook: project profiles, six-lever audit, mechanic specs, onboarding rules, measurement, compliance map, proposal template, anti-patterns, verified evidence. |
| [references/onboarding-research.md](references/onboarding-research.md) | Onboarding, sign-up flow, first session, activation, permission or install prompts, parent/child onboarding, or when the user asks for the evidence behind onboarding advice. |
| [references/engagement-research.md](references/engagement-research.md) | Strategy questions, per-app recommendations, the research and regulation behind streaks, rewards, leaderboards, notifications, learning design. |
| [references/six-levers-report.md](references/six-levers-report.md) | The user mentions the six levers (Itch, Lazy Thumb, Paved Path, Slot Machine, Bottomless Pit, Piggy Bank), habit loops, or "addictive" design frameworks. |

## Workflow for work in a codebase

Follow section 0 of the playbook. In short:

1. **Inspect first.** Report the core action, the path from open to first value, session end states, existing mechanics (streaks, points, notifications, feeds), analytics, time zone handling and stack conventions. Proposals that ignore the existing code tend to create parallel systems, so ground everything in what is already there.
2. **Classify the project** (playbook section 1: minors, daily-habit consumer, data/contribution, B2B, high-stakes). The profile decides which mechanics are even allowed; the strictest matching profile wins. Ask if any users could be under 18.
3. **Start with onboarding** (playbook 4.10) if there is no measured activation event, because most users are lost in the first session and later mechanics depend on it.
4. **Audit the six levers** (playbook section 3) with evidence from the code.
5. **Propose one change** using the template in playbook section 9, then wait for approval before coding. One mechanic at a time keeps effects measurable.
6. **Implement behind a feature flag** with the events from playbook section 7, so the change can be kept or removed based on data.

## Workflow for questions and strategy

Answer from the reference files, cite the evidence grade (strong, moderate, weak) and say when something is a proposal rather than law. If the question depends on facts that may have changed (regulation status, platform capabilities, benchmarks), check current sources before answering, since these files were checked in December 2026.

## Non-negotiables (and why)

- **Minors (under 18):** no streaks, rewards for engaging more, random rewards, child leaderboards, push to children, paid currency, autoplay or infinite feeds. EU guidance and pending EU law target exactly these, and the research shows expected rewards hurt children's intrinsic motivation.
- **Adults:** every engagement mechanic gets a user off switch, and notifications are tied to the user's own activity or chosen reminders. This matches the EU Digital Fairness Act proposal and avoids the uninstalls that frequent generic pushes cause.
- **Honesty:** no fake progress, delays, scarcity, social proof or notifications, and no invented statistics in UI copy, comments or docs. Use only the verified evidence in playbook section 11.
- **Data products:** never reward answer volume or speed; it corrupts the data.
- **Time zones:** store IANA zones and keep time zone data current; never hardcode offsets.
- Avoid the words "addictive" or "hooked" in code, copy and docs.

## Output style

Lead with the recommendation, then the reasoning and its evidence strength. Keep proposals to one change with clear rules, edge cases, data model changes, UI states, measurement and a compliance check. Flag unverified numbers instead of repeating them.
