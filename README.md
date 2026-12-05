<p align="center">
  <img src=".claude-plugin/icon.png" alt="App Retention Playbook icon: an open loop around a dot" width="112">
</p>

<h1 align="center">App Retention Playbook</h1>

<p align="center">
  A skill that helps Claude get your users to first value and give them honest reasons to come back.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#whats-inside">What's inside</a>
</p>

---

Most retention advice says to add a streak and send more notifications. This playbook asks first whether you should. It covers onboarding, habit loops, gamification, reminders and paywall timing for web and mobile apps, with evidence notes, a regulation map and firm rules for users under 18.

## Install

### Skills CLI

```bash
npx skills add tajalaoui/app-retention-playbook
```

### Claude Code

```text
/plugin marketplace add tajalaoui/app-retention-playbook
/plugin install app-retention-playbook@app-retention-playbook
```

### Claude app

Download this repository, zip the `skills/app-retention-playbook` folder and upload the zip as a skill.

## Try it

Ask in plain words. Some places to start:

- "Audit the onboarding in this codebase."
- "Should we add a daily streak? Our users are adults."
- "When should we ask for notification permission?"
- "Where should the paywall go?"
- "Our app is for kids. What can we do to bring learners back?"
- "What does the research actually say about leaderboards?"

## How it works

**In a codebase**, the skill directs Claude to:

1. **Inspect** the core action, the path to first value and the mechanics you already have.
2. **Classify** the project. The profile decides which mechanics are allowed.
3. **Start with onboarding** if you don't yet measure an activation event.
4. **Audit** six levers, using evidence from your code.
5. **Propose one change**, then wait for your approval.
6. **Ship it behind a feature flag** with events, so data decides whether it stays.

**For strategy questions**, it directs Claude to answer from the reference files, state how strong the evidence is and check current sources when facts may have changed.

### Project profiles

| Profile | Examples | Direction |
|---|---|---|
| **Minors** | Any app users under 18 might use | Mastery, specific praise, calm endings, parent controls |
| **Daily habit (adults)** | Games, puzzles, adult learning | Forgiving streaks with an off switch, small relative leagues |
| **Data or contribution** | Surveys, ratings, submissions | Insight reveals, no rewards for volume or speed |
| **B2B** | Invoicing, team tools | Smart defaults, honest progress, full export |
| **High stakes** | Legal, visa, finance, health | Clear steps and honest status, no gamification |

When more than one profile fits, the strictest wins.

### The six levers

| Lever | The question it asks |
|---|---|
| **Itch** | What real need brings people back without a notification? |
| **Lazy Thumb** | Can the core action start in one tap? |
| **Paved Path** | What happens if the user decides nothing? |
| **Useful Variety** | Does it stay fresh, and is success clear? |
| **Honest End** | Does every session finish clearly? |
| **User-Owned Value** | What does the user gain by staying, and can they take it along? |

## Lines it holds

- For users under 18: no streaks, random rewards, leaderboards between children or push notifications.
- Engagement mechanics for adults come with an off switch.
- No fake progress, scarcity, social proof or notifications.
- No invented statistics.

## What's inside

| File | Contents |
|---|---|
| [`SKILL.md`](skills/app-retention-playbook/SKILL.md) | Workflow, rules and which reference to read |
| [`engagement-playbook.md`](skills/app-retention-playbook/references/engagement-playbook.md) | Profiles, audit, mechanic specs, measurement, compliance map, proposal template |
| [`onboarding-research.md`](skills/app-retention-playbook/references/onboarding-research.md) | First session, sign-up timing, permissions, activation |
| [`engagement-research.md`](skills/app-retention-playbook/references/engagement-research.md) | Research and regulation behind streaks, rewards, rankings and reminders |
| [`six-levers-report.md`](skills/app-retention-playbook/references/six-levers-report.md) | A critical reading of a popular "six levers" framework |

## Privacy

The plugin is made of instructions and reference documents. It ships no scripts, hooks or connectors. Claude may check current sources while using it, depending on the tools you have enabled.

## Limits

- Research and regulation notes were checked in **December 2026** and can go out of date. Some cited laws are still proposals.
- Company-reported figures and vendor benchmarks show direction, not results to expect.
- This is not legal advice. Verify compliance for each market before launch.

## Contributing

Found an outdated rule or a weak source? [Open an issue](https://github.com/tajalaoui/app-retention-playbook/issues) with a link to the evidence.

## License

[MIT](LICENSE)
