# Natural-Language Strategy Builder

The natural-language strategy builder is Guida's signature feature. It lets you create sophisticated trading strategies by simply **describing what you want** — no code, no complex order-entry screens, no steep learning curve.

## The problem it solves

Traditionally, automating a trading strategy meant one of two painful paths:

- **Writing code** — learning a scripting language, an API, and a lot of edge cases.
- **Wrestling a trading terminal** — translating your idea into a maze of dropdowns, order types, and parameters.

Both put a wall between having an idea and acting on it. Most people never get over that wall. The natural-language builder removes it entirely.

## How it works

You type your intent the way you'd explain it to a knowledgeable friend:

> *"Buy $200 of BTC whenever it drops 8% in a day, but never hold more than $2,000 worth, and take profit whenever I'm up 25%."*

Guida interprets this and produces a **structured strategy** with each rule made explicit:

- **Trigger:** BTC falls ≥ 8% within 24 hours
- **Action:** Buy $200 of BTC
- **Max spend:** $2,000
- **Take-profit:** +25%

Crucially, it shows you *exactly* what it understood. You're never trusting a black box — you review the rules, confirm they match your intent, and adjust anything that isn't quite right.

## From words to precise logic

Under the hood, the builder handles the nuances that make a strategy real:

- **Multi-condition logic** — combine triggers with AND / OR groups for sophisticated behavior.
- **Precise thresholds** — turn "a big dip" into an exact, testable percentage.
- **Complete strategies** — entries, exits, sizing, and guardrails, all captured from a natural description.

You get the expressiveness of a hand-coded strategy with the ease of a sentence.

## Review-and-refine: the golden habit

The builder is a collaborator, not a mind-reader. The best workflow is:

1. **Describe** your intent.
2. **Read back** the structured rules Guida generated.
3. **Refine** anything that doesn't match — directly edit thresholds, amounts, or conditions.
4. **Confirm** before testing.

This keeps you fully in command. The AI does the tedious translation; you make the decisions.

## Tips for great results

- **Be specific about numbers.** "Buy the dip" is a vibe; "buy when it drops 5% in 24 hours" is a strategy. The more precise your intent, the more precise the result.
- **Always mention size and exits.** If you don't specify limits, specify them in the review step. Never leave sizing vague.
- **Start simple, then layer.** Describe the core idea first, confirm it, then add conditions.
- **Use templates as a starting point.** Sometimes it's easier to adapt an existing strategy than to describe one from scratch.

---

**Related:** [Strategies](../concepts/strategies.md) · [Your First Strategy](../getting-started/your-first-strategy.md) · [Strategy Cookbook](../cookbook.md)
