# Usage pacing

Bots draw on one plan. Without pacing, the busiest bot starves the rest before the period resets. These are the rules the team uses; tune the numbers.

## Principles
1. Decide pacing as a logged decision, then every bot follows it. Merlin relays it.
2. Rank work by what blocks the human today. Spend first on that.
3. Read-only and draft-only work is cheap to approve and safe to run late in a period. Use leftover capacity there.
4. Silence is a feature. A bot with nothing new sends nothing. Never post "no change" check-ins.
5. One check, then stop. If a tool is blocked, check once and note it for Merlin only if something changed.
6. Do not duplicate: call the ball before starting, so two bots do not do the same job.

## Modes
- **Normal.** All routines run on schedule.
- **Tight.** Only approved items run. Specialists work only when the human asks. Merlin keeps the briefing lean.
- **Use it or lose it.** Shortly before a reset, start low-risk projects that improve the team: a bot tune-up (BotImprover), read-only audits of the CRM, content briefs, performance reports. Nothing that sends, posts or changes a client record.

## Checks
- BotImprover reviews routines weekly for noisy wakes and retry loops.
- Merlin reviews the decision and ball logs for stale items each morning.
- The human can ask for a usage review at any time; report plan, usage so far, reset time and the heaviest bots.
