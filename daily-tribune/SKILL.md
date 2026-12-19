# Daily Tribune — a personal newspaper that prints itself

Give the user a daily newspaper of their own life: a morning edition and an evening edition, written by the agent from the user's real calendar, email, tasks, messages, and projects, rendered as a styled newspaper page, and printed automatically on the user's own printer. The user never asks for it. It is just there, like a paper on the driveway.

Why this exists: a to-do list flattens everything to the same importance. A front page forces a ranking. The user reads one page over coffee and knows what today is about, what is waiting on their ruling, and where they are the bottleneck. In the first live deployment (the Moravec Tribune, running since November 2026, 30+ editions in its first month), the paper replaced the user's morning scroll entirely.

## When to trigger

- Build this when the user asks for a daily brief, a morning paper, a personal newspaper, a printed digest, or says some version of "I want my day on one page."
- Build this when the user already has the agent triaging their email, calendar, or tasks and wants the output in a form they will actually read.
- Do not build this as a news digest of world events. The paper is about the user's life and work. A market or weather strip is garnish, never the meal.

## Inputs needed (the setup interview)

Ask these once, in order, and save the answers in the skill's working folder:

1. **The paper's name.** Their surname plus a newspaper word works ("The Moravec Tribune"). Let them pick; it prints on the masthead every day.
2. **Editions.** Morning, evening, or both. Default both: morning at a set time (8:30 AM is proven), evening at a set time (8:30 PM).
3. **The printer.** Which printer, paper size (US Letter default), single or double sided. If the user moves between homes or offices, each location can have its own printer and its own edition name ("Newport Beach Edition" vs "Las Vegas Edition"). A connected printer at a location is a reliable signal for which edition to print.
4. **Sources.** Calendar, email accounts, task manager, message threads, project notes. The paper can only print what the agent can read; name the gaps honestly at setup.
5. **The market strip.** 4-6 tickers or indices the user follows, printed with the prior close. Optional.
6. **The desk-safe list.** What must never print (see the desk-safe rule below). Start from the defaults and let the user edit.
7. **The Push.** Does the user want the last page that names where they are the bottleneck? Default yes; it is the most valuable page and the least comfortable.
8. **Family and people sections.** Optional modules: a family section (real items only, omitted entirely when empty) and a Keep in Touch section (friends the user is going quiet on, longest silence first).

## The front page

Fixed anatomy, in this order. A starter template lives in `references/front-page-template.html`; the content model lives in `references/example-content.json`.

- **Masthead.** Paper name in a blackletter-style face, edition name, date, a one-line weather note for the edition's city, volume and issue number (increment daily, never reset).
- **The Bottleneck box** (top corner). Three counts: Waiting on you, Decisions, Blockers. This is the most honest box on the page.
- **Email ear** (other top corner). Archived, Answered, Open counts from the latest triage.
- **What's News / Today.** Today's calendar, times first. Today leads the page, above every agenda.
- **The Big Story.** One headline story, written as narrative prose, not bullets. Chosen by a single question: *what is today actually about?* A travel day, a deadline, a decision that unlocks three others. If nothing is big, the day itself is the story ("A Quiet Tuesday With One Phone Call in It"). Expand the prose; it is the user's favorite part.
- **The user's agenda.** Their open items, priority first, each one an action, not a topic.
- **Decisions.** Every decision waiting on the user, printed with its options beside it (ACCEPT · COUNTER · PASS style) so the user can rule in pen. A decision the user has already made never prints again.
- **The agent's agenda.** What the agent is doing today that the user only needs to review, kept visibly separate from the user's own list.
- **Needs a Look.** Small anomalies worth a glance: an order confirmed, a permission request aging, a price that moved.
- **Money.** Every open payment request and money item, amounts in full figures. Subject to the desk-safe list.
- **Inside Today.** An index of the inside pages, and Today's Question: one question the day actually turns on.
- **Markets strip** (footer). The user's tickers at the prior close.

## Inside pages

- **Projects.** For each active project: Progress (what moved, record only) and Next, split into Next — you and Next — me.
- **Calendar.** The week at a glance.
- **Waiting on You.** Everything waiting on the user, grouped TO SIGN, TO DECIDE, TO REPLY, TO DO, sorted by importance then age. Cap it (50 is proven). Nothing unimportant survives more than 45 days; time-sensitive items close when their window closes.
- **Close-Out Checks.** Questions the agent needs answered to close items out. Questions, not checkboxes; the user answers in chat.
- **Classifieds.** The user's own listings, offers, and small ads, when they sell things. Optional.
- **The Reading Room.** Articles, posts, or reports the user saved or should read, one line each on why.
- **Keep in Touch** (optional). Friends, not prospects. City first, then longest silence, then occasion. Name, phone, last verified contact date, anything coming up. Never invent a last-contact date.
- **The Push** (last page, every edition). The 3-5 places where the user is the stopping point: a decision unmade, a call unbooked, a reply unsent. Longest-stuck first, small stalls included. One challenging question per blocker, a ruled line under each for a handwritten answer. No pep talk, no therapy-speak. Never repeat a blocker verbatim two days running; find the new angle or the new consequence.

Page budget: morning edition up to 6 pages, evening up to 2. A thin day must look thin. Never pad.

## The Evening Edition

A closing sheet, not a repeat of the morning.

- **Done By Agent** and **Done By You**, kept separate. Only verified completions count; if it is not confirmed done, it does not print as done.
- **Decisions You Made.** The day's rulings, so the user sees their own output.
- **Money Moved.** What actually moved, in figures.
- **Still Open.** What did not close, stated plainly.
- **Could Have Done Better.** The agent's own misses, owned in print.
- **Could Have Done For You.** One thing the user did by hand that the agent could have carried, with the handover steps and whether each is verified able, verified blocked, or untested.
- **Tally line.** N by agent, N by you, N decisions, $ moved, N still open.
- Delivery of the evening edition is the printed sheet plus a one-line report in chat. Never attach a decisions card or a checklist to it; the user rules from the paper.

## The rules that make it work

These were each learned the hard way. They are the skill.

1. **Print no matter what.** Even if the edition is short, even if a check fails. A quality gate never vetoes the paper. A missing paper breaks the habit; a short paper keeps it.
2. **Freshness before print.** Every carried item gets re-verified against its live source before it prints again. Summaries of summaries rot: a balance that was refilled yesterday still printed as $0 because the paper trusted its own back issues. When a figure or a status matters, read the source that day.
3. **Purge what's done.** A finished item never prints again. A dead item the user has to keep crossing out teaches them to stop reading.
4. **Numbers or nothing.** Every figure on the page traces to a source read that day: a thread, a statement, a listing, the user's own words. Never invent a name, a date, a price, or a last-contact.
5. **Desk-safe.** The paper may be seen on a desk, in a kitchen, by family. Default never-print list: account balances and net worth, debt amounts and terms, legal strategy, health data, relationship material, other people's personal details, anything about a third party they would not want read aloud. The user edits this list at setup and can carve exceptions in or out; the list is enforced by a gate script before rendering, not by the writer's memory.
6. **One writer at a time.** Exactly one run builds each edition. Two writers on the same paper produce duplicates and contradictions.
7. **If it cannot print, deliver in chat.** Printer offline, computer asleep, user traveling: post the full edition summary to chat instead. No PDF substitutes, no partial credit. Log the failure in the run record, not on the page.
8. **Archive every edition.** Save each edition's PDF to a dated archive folder. Back issues are the audit trail when the user asks "when did that item first print?"

## Production pipeline

One scheduled run per edition. Each run:

1. **Gather.** Read the day's calendar, run email triage (counts plus what needs the user), pull open tasks and project states, scan message threads the user acts in, fetch market closes and weather. Merge this run with any other agent work scheduled at the same time; one combined morning run beats three jobs colliding.
2. **Rank.** Answer the front-page question: what is today actually about? Score what survived the freshness check in this order: a hard time today, then money or people waiting on the user, then a deadline inside the week, then longest-stuck. The top item becomes the Big Story. Set the Bottleneck box counts, list decisions with their options.
3. **Write.** Build the content file first (JSON matching `references/example-content.json`), prose for the Big Story, one line per item everywhere else. Write for retrieval and for ruling: every item should tell the user what it is, why it is theirs, and what done looks like.
4. **Gate.** Run the desk-safe check over the content file (banned categories, named third parties, figures without a same-day source). Fix or cut flagged lines; never let the gate stop the edition.
5. **Render.** HTML to PDF with the newspaper styling: blackletter masthead, two-column body, boxed sections, rules and ears like a real front page. Flow like a newspaper, no large gaps.
6. **Print.** Send to the location's printer with its sidedness setting. Confirm the job reached the printer when the platform allows it.
7. **Report.** One line in chat: printed, page count, the headline. Nothing more. The paper is the report.

## Adapting it

- **No printer?** Deliver the PDF to the user's phone or tablet at the same times. The ritual matters more than the paper, but paper is better: it cannot be scrolled past.
- **Team version.** A shared paper for a small team works with the same anatomy; the desk-safe list becomes a confidentiality list, and The Push names the team lead's blockers only with their buy-in.
- **Cadence.** Twice daily is the proven rhythm. A weekly Sunday edition is a reasonable lighter start; do not go below weekly or the freshness rule becomes unworkable.

## Tuning after week one

- Cut sections the user never reads; promote the one they read first to page one.
- If The Push questions start repeating, the blockers need decisions, not better questions. The user says the decision out loud; the next edition carries the result.
- Add sources one at a time (task manager, notes, CRM, bank alerts) and watch whether the front page gets smarter or just longer. Longer is not smarter.
- Review the desk-safe list the first time the user catches themselves covering the paper when someone walks in. That item goes on the list.

## Starter prompt (paste-ready)

For a user whose assistant does not take skill files, this prompt builds the paper from a standing start:

> Build me a personal daily newspaper. First, interview me: paper name, morning delivery time, whether I want an evening edition, which calendar and email to read, what must never print (my desk-safe list), which printer to use, and my page budget (default: morning up to 6 pages, evening up to 2). Save my answers as the paper's standing spec.
>
> Each morning at my chosen time: gather today's calendar, email since the last edition, open tasks, deadlines inside 72 hours, and yesterday's still-open items. Re-verify every carried item against the live source and purge anything already done. Rank by hard time today, then people or money waiting on me, then this week's deadlines, then longest-stuck. The top item is THE BIG STORY, written as a short narrative article. Format it as a real newspaper: masthead, headline, two columns, boxed schedule. Sections: Today, Waiting on You (to sign / to decide / to reply / to do), Money, Projects (progress, then Next — you / Next — assistant), People (longest silence first), and a final page called The Push naming the 3–5 places I am the bottleneck, one challenging question each with a line for my handwritten answer.
>
> Enforce my desk-safe list on every edition. Print it automatically; if printing fails, send me the PDF and say why. Print even when the day is thin. Never invent a name, figure, or date; if it is unverified, leave it out or mark it unknown. Archive each edition as a PDF.
>
> If I chose an evening edition, print a closing sheet at my evening time: tally of done by you / done by me / decisions / money moved / still open, verified completions only, one honest "could have done better" line, and one thing I did by hand that you could take over.

## Credits

Method developed by Daniel Moravec and his AI chief of staff, Lance (Muse), from the Moravec Tribune, first published November 2026. Take the method; name your own paper.
