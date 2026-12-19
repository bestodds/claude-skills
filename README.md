# Claude skills

Skills for [Claude](https://claude.ai) and Claude Code. Each folder is one skill: a `SKILL.md` that tells Claude how to do one kind of job well.

## Skills

| Skill | What it does |
| --- | --- |
| [codebase-cleanup](codebase-cleanup/SKILL.md) | Audits a project for dead code, duplicates and leftover files without changing anything, then removes what you approve one cut at a time, with a test after every cut. |
| [daily-tribune](daily-tribune/SKILL.md) | Gives you a personal daily newspaper: your AI assistant ranks your day onto a front page, prints it automatically morning and evening, and ends every edition with The Push, the page that names where you are the bottleneck. |

### codebase-cleanup

Most cleanup goes wrong in one of two ways: something "unused" turns out to be linked from a data file, or a batch of deletions breaks the build and nobody can tell which one did it. This skill avoids both:

1. **Audit, change nothing.** Claude reads the whole project and reports duplicates, unreachable code, unused packages, inconsistent components and leftover files, sorted into "safe to cut", "touches what customers run", "needs a closer look" and "only you can do this". Then it stops and waits for your yes.
2. **Build a safety net.** Version control, a rebuild that must match what is live today, a snapshot of how interactive features behave, and proof that the tests actually catch a break.
3. **Cut one thing at a time.** Each cut is tested and committed on its own. Anything that fails is reverted and explained.

On the project it was built on, it removed about 8,100 dead lines and 3.5 GB of leftovers with zero change to the live site.

Credit: this started from [@PrajwalTomar_'s cleanup prompt](https://x.com/PrajwalTomar_/status/2132195602087952720). I ran it on a live store, then hardened it into a test-guarded, one-cut-at-a-time process.

Ask for it in plain words: "clean up this project", "find dead code", "what can I delete from this repo?"

### daily-tribune

A to-do list flattens everything to the same importance. A front page forces a ranking. This skill turns your calendar, email, tasks, and projects into a newspaper that prints itself twice a day:

1. **One setup interview.** Paper name, delivery times, sources, what must never print (the desk-safe list), printer, page budget.
2. **A front page with an editor's judgment.** The day is ranked (hard time today, then people and money waiting, then deadlines, then longest-stuck) and the top item becomes THE BIG STORY, written as narrative, not bullets. Decisions print with their options beside them so you can rule in pen.
3. **Rules that keep it honest.** Freshness checks before anything reprints, finished items purged, every figure traced to a source read that day, and print no matter what, even on a thin day.
4. **The Push.** The last page names the 3-5 places where you are the stopping point, one hard question each. Least comfortable page in the paper; probably the most useful.

Distilled from the Moravec Tribune, a personal newspaper published daily since November 2026. Includes a printable front-page template, a sample content file, and a paste-ready starter prompt for assistants that do not take skill files.

Ask for it in plain words: "build me a daily newspaper", "print my day as a paper", "set up my morning edition."

## Install

**Claude Code:** copy the skill folder into your skills folder.

```bash
git clone https://github.com/bestodds/claude-skills.git
cp -r claude-skills/codebase-cleanup ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [codebase-cleanup.zip](codebase-cleanup.zip) from this repo, then add it in Claude's settings under skills.

## License

MIT. Use it, change it, share it.
