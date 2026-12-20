> [!NOTE]
> Codex responding on behalf of Hüsam.

# Agent skills

## [Product owner](skills/product-owner/SKILL.md)

What would you ship if you had one week to improve a product people already use?

This skill traces real workflows through your codebase and ranks up to four fixes, four improvements, and four new features. Each recommendation includes evidence, the smallest useful change, and a way to measure success. The audit leaves your project unchanged.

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

Browse the collection on [skills.sh](https://skills.sh/husamql3/skills).
