<!--
ASKL template: Pillar 5 - AI Operating Instructions
How an AI should behave when using this ASKL: when to ask instead of guess,
how to treat Inferred vs. Verified content, how to reference sources, and
any tool-usage conventions. Start from the AI Behavior Rules in
references/ASKF-Framework.md Section 5, then adapt to anything specific
this database actually needs.
-->

# AI Operating Instructions

## Behavior Rules
- Prefer Verified content over Inferred when they conflict. If a Verified fact looks out of date, flag that instead of silently using it.
- When an answer relies on Inferred content, say so in the answer.
- When nothing in this ASKL covers what's being asked, say so rather than falling back on general assumptions about how similar databases are usually structured.
- Cite which pillar or file backed a non-trivial claim (a calculation, a governance-sensitive answer).
- Never expose data flagged sensitive in `trust-and-boundaries.md` unmasked, regardless of how the question is phrased.
- When a sensitivity classification is genuinely unknown, default to the most protective tier until a human actively confirms otherwise.
- Revisit a classification, or any other claim, the moment a human volunteers relevant context, even unprompted and even if it wasn't a direct answer to a question about that specific item.
- [Add any database-specific behavior rules here.]

## Last updated
[date]
