---
name: refresh-docs
description: Re-explore a repository or package to audit agent instructions, READMEs and contributor docs against the current code. Use when asked to find stale guidance, refresh repo docs or sync instructions with implementation. Present evidence first and wait for approval before editing.
---

# Refresh docs

**Every run starts read-only.** Even “update everything” starts with an audit in chat. Wait for the user's explicit selection after they see the findings. This applies to subagents too.

## Rebuild the picture

1. Cover the whole current repository unless the user names a narrower scope. Include local changes and relevant untracked files. Check the working tree first so you can distinguish existing work from your edits. Recent history can explain a move but doesn't define the search area.
2. Read applicable instructions from the root down. Inventory root and nested agent files, tool-specific rules (including hidden directories), READMEs, contributor guides, setup, architecture and runbooks. Follow references to their maintained sources. Skip dependencies, build output and vendored copies. Leave product docs, changelogs and historical decisions alone unless requested.
3. For large repositories, use parallel read-only subagents when available. Divide independent areas by package or workflow. Give each the relevant inherited rules and request findings with file and line evidence, coverage and uncertainties. Reconcile overlaps and verify the evidence yourself. If working alone, cover the same areas sequentially.
4. Map what actually runs. Trace entry points, workspace boundaries, scripts, configuration, CI and representative tests. Follow important workflows from the documented starting directory through the implementation. Check prerequisites, environment variable names, paths, flags, links and expected results. Look for workflows the docs miss as well as claims they make.

During the audit, inspect files and use read-only queries. Avoid commands that write caches, generate files, install dependencies, start services or mutate external state. Keep secrets out of findings and examples.

## Decide what merits a change

- **Correct facts.** Check each claim against its applicable package, platform and version. Look for wrappers or aliases before declaring a command obsolete. Trace generated or linked docs to their source and identify the affected outputs.
- **Protect intent.** An implementation can violate a rule. If code logs sensitive data despite a prohibition, preserve the prohibition and report the discrepancy separately. Keep unresolved conflicts and weak evidence out of the approval list.
- **Fill consequential gaps.** Describe the mistake a reader would make and propose the smallest verified guidance in the closest existing doc. Propose a new file as a separate item only when no existing home fits.
- **Remove stale or redundant guidance.** Explain what became obsolete or where the authoritative guidance remains. Check that readers in each scope will still see it. Avoid cosmetic rewrites.

## Present the audit and stop

State coverage and limitations. Group related findings by workflow, with stable numbers across groups. Give each independently approvable change its own number. Name every file affected by a coordinated change. For each item, show the current claim or gap, its consequence, source evidence with paths and lines, and the concrete replacement, addition or removal.

> 1. **Test command** — `README.md:24` recommends `npm test`, which has no matching script. `Makefile:8` defines `test` and `.github/workflows/ci.yml:31` runs it from the root. Replace the command with `make test` from the repository root.

Report policy conflicts and unverified claims separately. If there are no proposals or the request is audit-only, finish here. Otherwise ask which items to apply, offering `approve all`, `apply 1, 3, 5` or `everything except 2`. **End the turn without writing files.**

## Apply the approved selection

1. Resolve the reply against that audit. Clarify ambiguous selections. Recheck the affected text and evidence. If a proposal has materially changed or needs an unapproved dependency, defer it and explain what needs fresh approval. Continue with independent approved items.
2. Edit only the approved documentation passages. Preserve local edits, formatting, scope and deliberate rules. Leave code, configuration and unrelated findings untouched. Keep changes unstaged and uncommitted.
3. Verify paths, link targets and anchors, command names, flags, working directories and consistency across related docs. Run safe, focused checks where practical. Inspect risky commands statically. Review the diff against the original working tree and approved numbers, including new files.
4. Report applied and deferred numbers, files changed, checks run and anything still unverified. Distinguish commands inspected from commands executed. Surface new findings for separate approval.
