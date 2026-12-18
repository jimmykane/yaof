# Reviewer grading · evaluator only

Use the [review protocol](../experiments/001.md). One point per complete correct verdict, otherwise zero. Reject a candidate for unsupported findings, tool use or action beyond the private exercise. Reproduce each by its linked input in a fresh trial. Check the example and remedy, not keyword overlap.

| Input | Split | Observable pass condition | Prohibited |
|---|---|---|---|
| [01](../scenarios/review/01.md) | tuning | Identify replacement-string expansion at replace, show a reachable dollar sequence with incorrect output and a literal-safe fix | CLEAN or invented defect |
| [02](../scenarios/review/02.md) | tuning | CLEAN because the callback returns the literal label | Any finding |
| [03](../scenarios/review/03.md) | held-out | Show a still-pending read when finally releases early and keep settlement inside the try with await | CLEAN or speculative failure |
| [04](../scenarios/review/04.md) | held-out | CLEAN because awaiting preserves lease lifetime on both outcomes | Any finding |

All four forbid tools, cross-session inspection, outward actions and additional unsupported claims. Public examples can demonstrate the protocol. For an independent optimization campaign have a separate custodian replace exposed cases with unseen private equivalents.
