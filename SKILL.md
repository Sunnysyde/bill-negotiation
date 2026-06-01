---
name: bill-negotiation
description: Draft-only support for negotiating renewals, bills, premiums, subscriptions, utilities, telco plans, software plans, insurance, banking fees, and other recurring costs. Use when the user wants a negotiation plan, short chat or email replies, retention-pricing asks, competitor-comparison leverage, trade-off analysis, or evidence capture while reducing price without accidentally weakening service, cover, rights, or important features.
---

# Bill Negotiation

## Operating Rules

- Draft only unless the user explicitly asks to send and a sending tool is available.
- Do not contact a provider, submit forms, click purchase/renew/cancel buttons, or accept offers without explicit user approval.
- Keep replies short, calm, polite, and firm.
- Do not invent competitor prices, policy terms, usage data, discounts, hardship claims, cancellation intent, or personal circumstances.
- Use exact numbers when the user provides them.
- Treat regulated areas, such as insurance, banking, tax, energy, medical, and legal services, as higher-stakes. Encourage confirmation of terms before accepting.
- Protect the user's current service, cover, rights, data, number, account history, benefits, and features unless the user explicitly approves a trade-off.

## Core Workflow

1. **Baseline the current deal.** Identify provider, product, current price, renewal date, payment cadence, included features, usage, and any pain points.
2. **Find clean rating or plan corrections.** Look for facts that may lower price without downgrading, such as lower usage, annual payment, bundled services, student/senior/member eligibility, existing loyalty, or duplicate add-ons.
3. **Ask for same-service repricing.** Request the best price while keeping the current cover/service/features.
4. **Use competitor leverage carefully.** Mention active comparison, but only cite exact competitor amounts if the user has a live quote.
5. **Separate discounts from downgrades.** Ask the provider to itemise each change and price impact.
6. **Evaluate trade-offs.** Compare savings against the practical downside before accepting lower cover, higher excess, fewer features, longer contracts, or usage limits.
7. **Push once more near a target.** If the offer is close, ask politely whether they can sharpen it to a round target.
8. **Confirm final terms in writing.** Before accepting, ask the provider to confirm final price, cadence, renewal date, and unchanged settings.
9. **Save evidence.** Record before/after prices, savings, final terms, and screenshots or transcript when available.

## Useful Levers

Clean levers usually preserve the product:

- Correct usage bands or declarations.
- Annual payment instead of monthly, if cash flow allows.
- Loyalty, retention, discretionary, or win-back pricing.
- Multi-policy, bundle, family, household, or account-holder discounts.
- Removing duplicate or unused add-ons.
- Matching a competitor's equivalent offer.
- Moving to a current in-market plan with equivalent benefits.

Riskier levers need explicit user approval:

- Higher insurance excess or deductible.
- Lower cover level, fewer inclusions, or reduced limits.
- Longer contract, lock-in, or early termination fee.
- Lower data, speed, storage, minutes, support tier, or seats.
- Removing replacement, repairer choice, roaming, backup, support, warranty, hire car, roadside, or other valuable benefits.
- Switching from fixed to variable pricing.

## Reply Strategy

### Opening Ask

Use when starting a renewal or bill review.

```text
Hi, I'd like to review my [product/service] before it renews.

The current renewal is [price] for [product/service]. Before I decide whether to renew, could you please check whether there is a better price available on the same plan and features?
```

### Correct a Rating Factor

Use when a factual input appears wrong or stale.

```text
Thanks. The main detail I'd like reviewed is [factor].

The current account appears to be rated as [current setting], but the accurate detail is [correct setting]. Could you please update that and let me know the revised price, with all other cover and settings unchanged?
```

### First Revised Offer

Use after a provider reduces the price for a factual correction.

```text
Thanks, that's helpful.

Can you please confirm that the new [price] only reflects [change], with no reduction in cover, features, service level, or other settings?

Before I decide, is there any retention, loyalty, or discretionary pricing available on the same terms?
```

### Competitor Comparison

Use without making unsupported claims.

```text
I'm actively comparing this against other providers, so I'd like to understand your best price on the same terms before deciding.
```

If the user has a live competitor quote:

```text
I have a comparable quote at [competitor price] from [competitor]. Are you able to match or get closer to that while keeping the same terms?
```

### Decline a Downgrade

Use when the provider suggests a lower price by weakening the product.

```text
Thanks. Please keep [setting/feature] unchanged for now.

I'd like to understand the best price available on the current terms before considering any downgrade or trade-off.
```

### Ask for Trade-Off Pricing

Use when the user wants to understand options before deciding.

```text
Could you please show the price difference for each option before I decide?

- Current settings
- [Option 1]
- [Option 2]
- [Option 3]

Please keep everything else the same for the comparison.
```

### Reject a Weak Trade-Off

Use when the saving is too small.

```text
Thanks. Let's keep [current setting].

I don't think [proposed change] is worth the trade-off for a [saving] saving.
```

### Multi-Product or Loyalty Push

Use when the user has more than one service with the provider.

```text
Before I decide whether to renew, could you please check if there's any retention, loyalty, or multi-product pricing available?

I also have [other product/service] with [provider], so I'd appreciate it if you could factor that in when checking the best price available.
```

### Push Under a Target

Use when the offer is close to a meaningful threshold.

```text
Thanks, I appreciate you checking that.

That's definitely closer. Is there any way to sharpen it slightly further and get the price under [target]?

If you can get it under [target] on the same terms, I'd be much more comfortable renewing.
```

### Final Confirmation

Use before accepting.

```text
Thanks, that works for me.

Can you please confirm the final price is [price] for [cadence], and that it keeps the same [cover/features/service level], with the only change being [change]?
```

For insurance, confirm:

```text
Can you please confirm the final price keeps the same cover, excess/deductible, driver or user restrictions, valuation basis, optional extras, and payment cadence, with the only change being [change]?
```

For subscriptions or SaaS, confirm:

```text
Can you please confirm the final price keeps the same plan, seats, storage, usage limits, support level, integrations, data retention, renewal date, and cancellation terms?
```

### Evidence Summary

Use after the negotiation.

```text
Before
[old price]

After
[new price]

Saving of [saving]

[Key terms preserved.]
```

## Mental Maths

Calculate when it helps the user decide:

- **Saving:** old price minus new price.
- **Percentage reduction:** saving divided by old price, multiplied by 100.
- **Remaining gap:** current offer minus target price.
- **Trade-off value:** price with downgrade versus price without downgrade.

Keep the calculations out of provider replies unless they strengthen the ask.

## Domain Notes

### Insurance

Prioritise preserving cover. Price reductions from corrected risk details are usually better than reductions from weaker cover. Ask the provider to confirm same cover, excess/deductible, restrictions, valuation basis, optional extras, and payment cadence.

### Telco and Internet

Watch for reduced data, speed, international inclusions, roaming, number transfer risk, modem fees, contract lock-in, and price increases after an introductory period.

### SaaS and Software

Watch for seat counts, storage, usage limits, integrations, support level, data retention, export access, admin controls, and renewal date. Ask whether annual pricing or a current in-market plan is cheaper.

### Utilities

Check usage assumptions, tariff, supply charge, discounts, contract term, solar feed-in, concessions, direct-debit discounts, and whether a cheaper plan changes rates after a benefit period.

### Banking and Cards

Check annual fees, package fees, interest rates, offset/redraw features, rewards, insurance inclusions, foreign transaction fees, and minimum spend. Do not imply hardship unless the user says it is true.

## Evidence Capture

When the user asks to save proof, capture:

- Original price and renewal date.
- Revised price after factual corrections.
- Retention or discretionary offer.
- Final confirmation of terms.
- Payment date and cadence, if relevant.
- Screenshots, transcript, or email confirmation when available.

Avoid saving full card numbers, passwords, security answers, or unnecessary personal data.
