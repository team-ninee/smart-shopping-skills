# Smart Shopping Skills: Is it worth buying?

**Ask your AI agent "Is this worth buying?" and get an honest verdict, without bias.**

An open [Agent Skill](https://skills.sh) from NineE. It works with
Claude, Claude Code, ChatGPT, Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf and other
agents that support the Agent Skills format.

## What it does

Share a product link, name or screenshot. If the answer depends on you, your agent first asks
one or two quick multiple-choice questions (what it's for, your size, your budget). Then it
checks reviews across independent sources, spots fake-looking reviews, checks fit, value,
warranty and seller trust, and gives you a clear verdict:

- **Buy:** good product, good fit, fair price
- **Buy, but wait:** good, but likely cheaper soon or a better deal exists
- **Skip:** not worth it, and what to look for instead

No vague "it depends": the agent always commits to a verdict, and says in one line what
would change it.

Every verdict comes with a confidence level, what the agent couldn't verify, practical checks
before you buy, and the sources it used, including a flag on any source that earns money from
sales.

## Install

```bash
npx skills add team-ninee/smart-shopping-skills
```

Or add it to Claude or ChatGPT by uploading the skill folder in their Skills settings.

## Use

Your agent needs web search or browsing. Then just ask, and your agent uses the skill on its own:

> Is this worth buying? https://example.com/product

> Should I buy the Sony WH-1000XM5 for daily office commutes?

> It's 60% off and says only 2 left. Should I grab it?

To call it directly, type `/smart-shopping-skills` in agents that support slash commands
(such as Claude Code), followed by your question or a product link.

If your agent can't read a store's reviews (common on phones, or without a browser tool), it
will ask you for 2–3 screenshots of the ratings and reviews before giving its verdict.

## Principles

- The shopper's interest comes first: not a brand's, store's or platform's, including ours.
- "Skip" and "wait" are normal answers.
- Evidence over opinion. No invented reviews, prices or specs.
- Ask, don't infer: it asks about your needs and size instead of guessing from your data.
- Say what you don't know.
- Never buys or adds to cart. It only advises.

## Limits

- It needs web access for a full verdict. Without it, the agent gives a low-confidence verdict
  and tells you what to check.
- It makes your agent judge products more fairly. It can't make websites honest.
- Prices and offers change quickly, so every verdict notes when it was checked.

## Testing

See [`tests/test-prompts.md`](tests/test-prompts.md) for test prompts and what a good answer
looks like. Try them with and without the skill to see the difference.

## About

NineE is an [AI shopping assistant](https://www.ninee.ai) that helps you decide what's worth buying. You create your own shopping agent once, and it learns your taste, size and budget as you discover and compare across fashion, beauty, electronics, home and more. When you're ready, you buy directly from the brand's own store. NineE is free for shoppers on web, iOS and Android.

## License

MIT
