---
name: codebase-cleanup
description: Read-only audit of a project for dead and duplicate code, then a test-guarded cleanup one cut at a time. Use when the user asks to clean up, slim down, de-duplicate or remove dead code, unused pages, packages, test data or leftover files from a project.
---

# Codebase cleanup

A two-phase procedure: audit first and change nothing, then cut one piece at a time behind tests. Refined on a real static-site generator, where it removed about 8,100 dead lines and 3.5 GB of leftovers with zero change to the live site.

## Phase 1: Read the whole project. Change nothing.

Hunt for five things:
1. Two pieces of code doing the same job: duplicate functions, scripts that replaced other scripts, the same helper pasted in several places.
2. Pages, buttons and functions nobody can reach: never called, never linked, never rendered.
3. Packages, assets, scripts or sections installed or added once and never used again.
4. The same button or form built several different ways.
5. Old test data, logs, backups (`*.bak`, `*.broken`, `*2.py`), screenshots and intermediate media.

How to look, so the findings are facts and not impressions:
- For each script, list who imports or runs it. For each function, count references across ALL source files, not only the file it lives in.
- For each candidate "unreachable" page or class, search every file type: code, templates, JSON, data files, JS, CSS. Links hide in data. (In the original run, a "nobody links here" page was linked from a data file, and the build broke when it went.)
- For CSS, only exact duplicates in the same media context are true duplicates. The same selector with different declarations is usually a deliberate override: report it, do not cut it.
- For media and archives, confirm a copy exists somewhere else (same byte size, or the original is on the user's machine) before calling it safe.
- Note anything that is NOT a problem too (one consistent button system, one shared form builder). It tells the user where not to look.

## Phase 1 report: what the user sees

A numbered list, grouped as:
- **Sure, safe to cut**: no references anywhere, copies exist.
- **Sure, but touches what customers run**: low risk, still needs a test after.
- **Guessing, needs a closer look**: say exactly what you would check first.
- **Not code, only the user can do it**: hosted settings, store themes, account settings.

For every item: what it is in plain words, lines it saves, what could break. End with the total lines and disk saved, and the plan. Then stop and wait for the user's yes (all, or by number).

## Phase 2: Safety net before the first cut

1. Version control. If the project has none, set it up, ignore large media and build archives, commit the current state as the baseline, then make a branch for the cleanup.
2. Golden output test: rebuild the project and compare the output with the version that is live right now. It must be identical before any cut. **Delete every generated folder before each rebuild**: stale output from an earlier build will hide a break. (In the original run, a cut that dropped a whole template passed until the output folder was wiped.)
3. Behaviour snapshot: drive the interactive features (search, forms, wizards, chat) at desktop and phone size, record what they show plus any page errors, and compare later runs with that baseline. Wait for real conditions (options filled in, reply text appeared), never fixed sleeps. Run the baseline twice: it must pass twice in a row before you trust it.
4. Visual check for stylesheet cuts: pixel-compare key pages rendered with the old and new stylesheet.
5. Prove the net catches things: re-apply one known-bad change and confirm the tests fail.

## Phase 3: Cut one piece at a time

For each approved item:
1. Make exactly that cut. Remove code by its exact named span (the function from `def` to its last line), not by "up to the next blank line". Check the diff stat before committing: a two-line cut that shows 170 deleted lines is wrong.
2. Run the full test set. Say in advance which output files are expected to change; anything else is a failure.
3. Pass: commit with a message naming the cut. Fail: revert, find out why, and either fix the cut or move the item to "keep" with the reason.
4. Before merging duplicated helpers, check scope: copies living in separate closures or modules cannot share one definition without adding a global. If merging saves no lines and adds coupling, keep them and say so.

## Finish

- Report: what was cut (commit list), what was kept and why (each guess that turned out wrong), lines and disk saved, and what changed in the shipped output (ideally one file or nothing).
- Nothing goes live from the cleanup without the user's separate go. If the shipped output changed, it follows the project's normal deploy route.
- Leave the tests in the project; they are the net for the next change too.
