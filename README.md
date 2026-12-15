# Claude skills

Skills for [Claude](https://claude.ai) and Claude Code. Each folder is one skill: a `SKILL.md` that tells Claude how to do one kind of job well.

## Skills

| Skill | What it does |
| --- | --- |
| [codebase-cleanup](codebase-cleanup/SKILL.md) | Audits a project for dead code, duplicates and leftover files without changing anything, then removes what you approve one cut at a time, with a test after every cut. |

### codebase-cleanup

Most cleanup goes wrong in one of two ways: something "unused" turns out to be linked from a data file, or a batch of deletions breaks the build and nobody can tell which one did it. This skill avoids both:

1. **Audit, change nothing.** Claude reads the whole project and reports duplicates, unreachable code, unused packages, inconsistent components and leftover files, sorted into "safe to cut", "touches what customers run", "needs a closer look" and "only you can do this". Then it stops and waits for your yes.
2. **Build a safety net.** Version control, a rebuild that must match what is live today, a snapshot of how interactive features behave, and proof that the tests actually catch a break.
3. **Cut one thing at a time.** Each cut is tested and committed on its own. Anything that fails is reverted and explained.

On the project it was built on, it removed about 8,100 dead lines and 3.5 GB of leftovers with zero change to the live site.

Credit: this started from [@PrajwalTomar_'s cleanup prompt](https://x.com/PrajwalTomar_/status/2132195602087952720). I ran it on a live store, then hardened it into a test-guarded, one-cut-at-a-time process.

Ask for it in plain words: "clean up this project", "find dead code", "what can I delete from this repo?"

## Install

**Claude Code:** copy the skill folder into your skills folder.

```bash
git clone https://github.com/bestodds/claude-skills.git
cp -r claude-skills/codebase-cleanup ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [codebase-cleanup.zip](codebase-cleanup.zip) from this repo, then add it in Claude's settings under skills.

## License

MIT. Use it, change it, share it.
