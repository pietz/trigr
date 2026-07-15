# Landing Page Content

---

## Section 1: Hero

**Make your AI agent autonomous.**

trigr wakes your AI agent on schedules, events, and messages — so it works while you're away.

[GitHub] [PyPI]

> Visual: Split layout. Left side has the headline, subtitle, and CTA buttons. Right side has an animated terminal showing the agent loop:
>
> ```
> $ trigr watch
> Waiting for events...
>
> # (pause — the agent is asleep, a subtle pulse or cursor blink)
>
> [poller:check-prs] New pull request: "Refactor auth module" (#42)
>
> $ claude "Review PR #42, post comments, then go back to sleep"
> Reviewing PR #42...
> Posted 3 comments.
>
> $ trigr watch
> Waiting for events...
> ```
>
> The terminal auto-plays on loop. The key moments: the agent sleeps, something happens in the background, the agent wakes and does real work, then goes back to sleep. Keep the animation slow enough to read.

---

## Section 2: The Problem

**Powerful but passive.**

Your AI agent can write code, review PRs, and fix bugs. But it only works when you tell it to. Close the terminal, go to a meeting, go to sleep — the agent goes dark. Every task requires you to be there, typing the prompt.

That build that failed at 2am? You'll find out in the morning. That PR sitting open for three days? Nobody reviewed it. The daily report that should just exist? Someone still has to ask for it.

AI agents are stuck in a prompt box. They react, but they can't act on their own.

**trigr changes that.** It gives your agent the one thing it's missing: the ability to wake up when something happens, without you in the loop.

> Visual: Two terminal windows side by side, labeled "Without trigr" and "With trigr."
>
> Left terminal shows a human manually prompting over and over — the agent does nothing between prompts. Each prompt is timestamped with long gaps (9:15am, 11:30am, 2:45pm). The gaps are visually empty/idle.
>
> Right terminal shows trigr events arriving automatically — a cron fires at 9:00am, a poller detects a change at 11:12am, a message arrives at 2:30pm. The agent responds to each one. No human typing. The gaps are filled.

---

## Section 3: Three Event Sources

Everything in trigr flows through three types of events. Each one is a different way your agent gets woken up.

**Messages** — Direct triggers from the outside. A script, a CI pipeline, another agent, or you from another terminal. Explicit and immediate.

```
trigr emit "Deploy finished — run smoke tests"
trigr emit "Follow up on proposal" --delay 48h
```

**Cron jobs** — Scheduled, recurring tasks. Define a schedule, and your agent wakes up on time, every time.

```toml
[crons.daily-standup]
command = "echo 'Write the daily standup summary'"
cron = "0 9 * * 1-5"  # weekdays at 9am
```

**Pollers** — Detect changes by running a command at intervals. Only fires when the output changes — no duplicate noise.

```toml
[pollers.new-prs]
command = "gh pr list --json number,title --limit 5"
interval = 300  # every 5 minutes
```

> Visual: Three cards in a row. Each card has a label, a one-line description, and the code snippet above. Use distinct icons: a lightning bolt for messages, a clock for crons, a radar/refresh icon for pollers. Cards should feel lightweight and scannable.

---

## Section 4: Use Cases

**A PR reviewer that never sleeps**
A poller checks for new pull requests every 5 minutes. When one appears, your agent wakes up, reviews the diff, and posts comments — at 2am on a Saturday, if that's when the PR lands.

**A deployment pipeline that closes the loop**
Your CI emits an event when a deploy finishes. The agent wakes up, runs smoke tests, checks error logs, and pings you on Slack only if something broke. No manual checking.

**An agent that follows up on its own work**
After sending an email, the agent schedules its own wake-up: `trigr emit "check for reply" --delay 48h`. Two days later, it wakes up, checks the inbox, and takes the next step. Continuity without you keeping track.

> Visual: Three use case cards, stacked vertically or in a single row. Each has a short bold title and 2-3 lines of description. Keep it clean — no expanding cards or hover effects. Optionally show a tiny terminal snippet alongside each one (the trigr command or config that powers it).

---

## Section 5: Get Started

**Step 1 — Install**

```bash
uvx trigr init
```

Creates `trigr.toml` in your project. That's your config.

**Step 2 — Configure**

```toml
[pollers.new-issues]
command = "gh issue list --json number,title --limit 5"
interval = 600

[crons.weekly-review]
command = "echo 'Review open PRs and summarize progress'"
cron = "0 9 * * 1"
```

**Step 3 — Run**

```bash
trigr watch    # your agent calls this and sleeps until an event arrives
```

The server starts automatically. No setup, no daemon management. Your agent calls `trigr watch`, blocks until something happens, gets the message on stdout, and acts on it.

> Visual: Three steps, numbered, with code blocks. Clean terminal-style presentation. The steps should feel effortless — install is one command, config is a few lines, running is one command. No extra explanation needed.

---

## Section 6: Details

- **Zero infrastructure** — The server starts itself when needed and runs in the background. Nothing to manage.
- **Stdout protocol** — `trigr watch` prints the event message and exits. Any agent that reads stdout can use trigr.
- **Project-local** — Each project gets its own server, config, queue, and PID file. No shared state.
- **Delayed events** — `trigr emit --delay 48h` lets agents schedule their own future wake-ups.
- **Deduplication** — Pollers only fire when output actually changes. Identical consecutive results are silently skipped.
- **Auth built in** — One line in the config: `token = "..."`. Required for non-localhost access.
- **No SDK** — Pure CLI. Works with any agent that can run a shell command.

> Visual: A compact, scannable list. Two columns on wide screens, single column on narrow. Small monospace labels or subtle icons to the left of each item. Think spec sheet — dense but readable. This section is for the developer who's already interested and wants to confirm the details.

---

## Section 7: Footer

**Your agent was built to work. Let it.**

```bash
uvx trigr init
```

GitHub · PyPI · MIT License
