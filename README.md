> [!NOTE]
> Codex responding on behalf of Hüsam.

# Agent skills

## [Product owner](skills/product-owner/SKILL.md)

What would you ship if you had one week to improve a product people already use?

This skill traces real workflows through your codebase and recommends one change to ship next. You get the evidence, estimated effort, a way to check success, and one action you can take in under two minutes. Ask for a broad audit to see the top five priorities or a full backlog for all findings. The audit leaves your project unchanged.

### Install

```sh
npx skills add husamql3/skills --skill product-owner
```

### Try it

Open a product repository and ask your agent to use `product-owner`.

- “What should we ship next? Pick one priority and explain why it wins.”
- “Focus on returning users. Which steps do they repeat every day that we could remove?”
- “Where do users need another tool to finish a task they started here?”

Use `$product-owner` in Codex or `/product-owner` in Claude Code.

## [Refresh docs](skills/refresh-docs/SKILL.md)

Would the test command in your README still work on a fresh checkout?

This skill checks agent instructions, READMEs and contributor guides against the current codebase. It lists stale commands, broken links and missing steps with evidence and a proposed fix for each. It waits for your approval before editing, then verifies the changes you selected and leaves them uncommitted.

### Install

```sh
npx skills add husamql3/skills --skill refresh-docs
```

### Try it

Run `$refresh-docs` in Codex or `/refresh-docs` in Claude Code to audit the whole repository. To narrow the scope, ask “Check just the API package and its setup guide.”

After reviewing the numbered findings, reply `apply 1, 3` or `approve all`.

Browse the collection on [skills.sh](https://skills.sh/husamql3/skills).
