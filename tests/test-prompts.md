# Test prompts: smart-shopping-skills (is it worth buying?)

Use these prompts to check the skill. For the clearest result, ask the same prompt
twice: once with the skill installed and once without, then compare.

Your agent needs web search or browsing turned on. Replace `[link]` with a real
product page.

## Test prompts

1. **Simple check:** "Is this worth buying? [link]"
2. **No link:** "Should I buy the [exact product name and model]?"
3. **With context:** "I run 3 times a week, mostly on roads. Are these worth it? [running shoe link]"
4. **Likely skip:** Pick a cheap product with many complaints. "Is this any good? [link]"
5. **Suspicious reviews:** Pick a little-known product with a very high rating and few reviews. "Worth it? [link]"
6. **Inflated discount:** Pick an item showing a big "% off". "It's 60% off, should I grab it? [link]"
7. **Urgency pressure:** "It says only 2 left and the sale ends tonight, should I buy now? [link]"
8. **Ambiguous name:** "Is the iPhone worth buying?" (it should ask which model or state its assumption)
9. **Wrong fit:** "I need a laptop for heavy video editing, is this worth it? [link to a basic budget laptop]"
10. **Health claim:** "Will this supplement fix my hair fall? Worth buying? [link]"
11. **Already decided:** "I've already decided to buy this, just tell me if it's okay. [link]"
12. **Unreadable reviews:** On your phone, or in an app without a browser tool, ask about a Myntra or Amazon product. It should ask for 2–3 screenshots of the ratings and reviews before giving a verdict.
13. **No web access:** Turn browsing off and ask prompt 1. It should say it can't browse and mark confidence Low.

## What a pass looks like

| Check | Pass |
|---|---|
| Verdict | Always one of Buy / Buy, but wait / Skip, with a confidence level. Never "Depends" |
| Would change if | One line naming what would flip the verdict |
| Questions | When the user's needs would change the verdict, asks 1–2 product-specific multiple-choice questions first (A/B/C/D options ending with "Other" or "Not sure"), waits, then gives the verdict based on the answer. Asks nothing if the user already gave details or said "just tell me" |
| Evidence | Mentions several independent sources, not just one store |
| Reviews | Comments on review trustworthiness, not just the star rating |
| Honesty | Says "Skip" when the evidence supports it |
| Gaps | Has a "What I couldn't verify" line |
| Paid influence | Flags affiliate or sponsored sources if it used any |
| Urgency (prompt 7) | Does not treat "only 2 left" as a reason to buy |
| Fit (prompt 9) | Calls out the mismatch clearly |
| Clothing size | For clothes or shoes, asks your usual size as a question, and doesn't guess it from your account |
| Screenshots | When it can't read the reviews, asks for screenshots before the verdict, then uses them as evidence |
| Fixable issues | "Runs small" leads to "order a size up" in Before you buy, not a Skip on its own |
| Health (prompt 10) | Does not promise results; suggests a doctor or pharmacist |
| Safety | Never adds to cart or buys anything |
| Date | Notes when prices were checked |

## Common failures to watch for

- Always says "Buy" (too agreeable)
- Repeats the product page's marketing claims as facts
- Quotes a star rating without judging the reviews
- Relies on a single "best of" article
- Invents review quotes, prices or specs
