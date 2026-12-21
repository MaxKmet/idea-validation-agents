---
name: primary-field-verification
description: Tests desk-validated demand, pricing, and willingness-to-pay assumptions with real people or synthetic respondent panels through the Flashpoint MCP (https://api.flashpoint.ai/mcp) to close the say-do gap.
---

# Primary Field Verification

Run this skill after `pricing-and-wtp`, `desire-evaluator`, or `idea-scoring` to verify critical startup assumptions with real buyers or calibrated synthetic panels through the Flashpoint MCP (`https://api.flashpoint.ai/mcp`).

## Input

- `memory/ideas/<slug>/idea.md`
- `memory/ideas/<slug>/pricing.json` (optional)
- `memory/ideas/<slug>/weaknesses.json` (optional)
- Target audience and geography

## Setup

```bash
claude mcp add --transport http flashpoint https://api.flashpoint.ai/mcp
```

Sign in via browser OAuth (team subscription) or EIP-191 wallet sign-in for pay-per-call USDC on Base (`eip155:8453`) via x402. Full reference: https://docs.flashpoint.ai

## Process

1. **Select top unverified assumptions.** Pick 2 to 4 make-or-break claims around problem frequency, willingness to pay, or switching friction.
2. **Check target demographics.** Call `demographics` to confirm population context (US Census and international data).
3. **Design a neutral instrument.** Use `tool_survey` for quantitative pricing and demand checks, or `tool_qual` for AI-moderated interviews. Anchor on past behavior and concrete trade-offs to close the say-do gap.
4. **Dry-run then quote real respondents.** Test wording with `panel(action="create_and_run")` on synthetic personas. Request a real-respondent quote with `panel(action="recruit")` (Prolific, Dynata, or Cint) and obtain explicit user approval before calling `payment_confirmation`.
5. **Write structured verification output.** Save concrete verdicts, sample size, and sample type to `memory/ideas/<slug>/field_verification.json`.

## Output

Writes `memory/ideas/<slug>/field_verification.json` containing:
- `idea_slug`
- `sample_type` (`synthetic_panel` or `real_recruited`)
- `sample_size`
- `assumptions_tested` (list of claim, method, verdict, evidence)
- `recommended_action` (`proceed`, `adjust_pricing`, or `pivot`)
