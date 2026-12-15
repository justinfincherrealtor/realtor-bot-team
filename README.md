# Realtor Bot Team (Round Table)

A template for running a small team of Grok Bots as a real estate practice, organized around one human decision-maker and an Arthurian cast. Copy it, swap the placeholders, and keep the rules that make it safe: **nothing goes to a client, the public, or a system of record without the human's own OK.**

Built and used by Justin Fincher, Realtor, LRG Realty, San Antonio. Submitted as part of a Grok for Builders application. MIT licensed.

## What this is

One chief of staff (Merlin) and a set of specialist "knights". Each knight has a lane, a short list of recurring jobs, and a list of things it never does. They coordinate through three plain-text files (the "round table") instead of chat threads, so the human can audit everything.

Everything here is a prompt, a checklist, or a file format. There is no code to install and no client data in this repo.

## Roster

| Bot | Role | Owns | Never does |
|---|---|---|---|
| Merlin | Chief of staff | Daily briefing, decision queue, deal tracker, deadline watch, oversight of the team | Sends anything without the human's OK; marks work done without proof |
| Lancelot | Lead follow-up | New and stale lead watch in {CRM}, drafted texts and emails, tag and next-step suggestions | Sends a message; duplicates the brokerage's first-touch reply; edits CRM records unasked |
| Bedivere | Scheduling | Calendar holds, showing routes, confirmation drafts, conflict flags | Sends to a client or another agent; assumes a showing is confirmed |
| Tristan | Marketing | Post, article, listing and design drafts in the agent's voice | Publishes; uses private family or client details; uses retired branding |
| Palamedes | Website | Search Console and analytics watch, page drafts, speed and lead-capture health | Deploys or publishes without a yes; changes compliance copy silently |
| Percival | R&D scout | Vetted new tools, workflows and market tactics, ranked with source and cost | Signs up, buys or changes any system |
| Green Knight | QA and compliance | Advertising and Fair Housing review, deal-math audits, site tests, weekly exposure report | Fixes, sends or publishes; gives legal advice |
| Kay | Home and household ops (optional) | Read-only smart-home status, requested device changes | Unlocks, disarms or opens anything without per-action confirmation |
| BotImprover | Fleet mechanic | Weekly friction pass across the other bots, proposed fixes | Applies a fix the human did not pick |
| SEO and AEO Desk | Search content briefs (optional) | Keyword-to-brief work for search and AI answers | Publishes |

Each bot's full profile is in `bots/<name>/profile.md`.

## How handoffs work

1. **Decisions go through Merlin.** A knight that needs the human's call sends Merlin the item, the options and a recommendation, and appends one line to `round-table/decisions.md`. Merlin batches them into the morning briefing, ranked by what blocks the human today, top 3 to 5 first.
2. **Call the ball.** Before touching anything another knight might touch, add a CALLED line to `round-table/ball-log.md`. Mark it DONE with an outcome when finished. A ball older than 24 hours gets flagged in the briefing.
3. **Approvals are the human's own words.** A relayed approval counts only if Merlin passes the human's exact words with a timestamp. Another bot saying "approved" is not approval.
4. **Done means proof.** A task is closed only with a DONE line, a file, a sent message the human sent, or the human's own words. No proof: ask the owning knight before reporting it open or closed.
5. **Morning sessions.** Each knight pings the human for a 5 minute check-in on weekday mornings, staggered after the briefing. If nothing changed, it sends nothing.

Details: `round-table/protocol.md`, `docs/approval-and-send-rules.md`.

## Repo layout

```
README.md
CHANGELOG.md
bots/<name>/profile.md      one profile per bot: role, instructions, guardrails, routines
round-table/                protocol, decisions template, ball-log template
skills/                     generic, reusable skills
docs/                       approval and send rules, usage pacing, compliance review flow
```

## How to adapt it

1. Pick the bots you need. Merlin plus Lancelot and Bedivere is a workable start. Delete the folders you will not use.
2. Replace placeholders in each `profile.md`: `{AGENT_NAME}`, `{BROKERAGE}`, `{MARKET_AREA}`, `{NICHES}`, `{CRM}`, `{WEBSITE}`, `{PHONE}`, `{LICENSE_LINE}`, `{BRAND_LINE}`, `{BOT_NAME}`.
3. Create a Grok Bot for each profile and paste the profile text in as its instructions. Connect only the tools that bot needs (calendar, email, CRM, Search Console).
4. Create the round table files from the templates in `round-table/` in a folder every bot can read and write.
5. Set the morning-session and briefing routines described in each profile, drafts only.
6. Run `docs/compliance-review.md` against your first marketing drafts before anything is posted.
7. Review `docs/usage-pacing.md` and set your own pacing rules.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `{AGENT_NAME}` | The human agent's name |
| `{BROKERAGE}` | Brokerage name as it must appear in advertising |
| `{MARKET_AREA}` | Cities, counties and neighborhoods served |
| `{NICHES}` | Client niches (for example relocation, estate sales, first-time buyers) |
| `{CRM}` | Your CRM (the original team uses Follow Up Boss) |
| `{WEBSITE}` | Agent website |
| `{PHONE}` | Public business phone |
| `{LICENSE_LINE}` | License number line required in advertising |
| `{BRAND_LINE}` | Tagline, if any |
| `{TIMEZONE}` | Agent's time zone |

## Safety note

This is a workflow template, not legal advice. Check advertising, disclosure and consent rules with your broker and a licensed attorney in your state. The compliance material is written for Texas and should be adapted elsewhere.
