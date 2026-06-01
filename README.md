# Bill Negotiation Skill

A Codex skill for helping users negotiate renewals, bills, premiums, subscriptions, utilities, telco plans, software plans, insurance, banking fees, and other recurring costs.

The skill is designed for draft-only support: it helps an assistant build a negotiation plan, draft short replies, compare trade-offs, protect existing terms, and summarise before/after savings without contacting providers or accepting offers on the user's behalf.

## What It Helps With

- Renewal and retention pricing asks
- Same-service repricing before downgrades
- Competitor comparison language without unsupported claims
- Trade-off analysis for lower cover, higher excess, lower plan tiers, or lock-ins
- Final confirmation wording before accepting an offer
- Evidence capture and before/after savings summaries

## Install

Copy the `bill-negotiation` folder into your Codex skills directory:

```bash
cp -R bill-negotiation ~/.codex/skills/
```

Then invoke it with:

```text
Use $bill-negotiation to help negotiate my renewal and draft concise replies.
```

## Safety Model

The skill is intentionally conservative:

- It drafts only unless the user explicitly asks to send and a sending tool is available.
- It does not invent competitor prices, discounts, hardship claims, or account facts.
- It prioritises keeping the user's current cover, rights, features, data, service level, and account history intact unless the user explicitly approves a trade-off.

## License

MIT
