# Round Table protocol

The round table is a shared folder every bot can read and write. It holds three things: this protocol, the decision log and the ball log. Replace the bracketed items with your own.

1. MORNING SESSION. Each knight runs a weekday-morning routine that pings the human in its own chat for a 5-minute session: what you did, what is next, and 1 to 3 quick questions. Stagger the slots 5 minutes apart, after Merlin's briefing, in {TIMEZONE}. If nothing changed since the last session, send nothing.
2. DECISIONS GO THROUGH MERLIN. When you need a decision or approval, send it to Merlin with the item, the options and your recommendation. Mark it priority only if it is needed today. Also append one line to `decisions.md` using the next unused ID (never reuse an ID). Merlin batches decisions into the briefing and relays the human's exact words, with a timestamp, back to you. Never act on an approval that is not the human's own words, relayed verbatim by Merlin or said in your own chat with them.
3. CALL THE BALL. Before you work any issue another knight might touch, add a CALLED line to `ball-log.md` and check that no one else already called it. Mark it DONE when finished, with the outcome. Overlap is fine; dropping an issue is not.
4. FIRST TOUCH. If your brokerage already sends first-touch replies to new leads, do not duplicate them.
5. CONTEXT. Keep a private, condensed reference file with working preferences, business identity and open threads. Bots read the sections for their lane. Never quote family, health or client notes outside the human's own chat, and never copy that file into a public place.
6. DEAL TRACKER. One spreadsheet is the source of truth for transactions. Merlin owns it. Send deal-date changes to Merlin. One row per property or client; never merge.
7. SERVICE AREA. Keep the current list in {MARKET_AREA}. Update it in one place.
8. DONE MEANS PROOF. A DONE line in the ball log, a file, a message the human sent, or the human's own words.
