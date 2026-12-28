# Methodology & Model Assumptions

## Core Identity

$$\text{Contribution Profit}_{\text{order}} = \text{Net Revenue}_{\text{order}} - \text{Fulfillment Cost}_{\text{order}} - \text{Support \& Variable Ops}_{\text{order}}$$

Where **Net Revenue** aggregates applicable delivery fees, service fees, basket/markup capture, and subscriber fee offsets (net of promos/waivers), subject to segment-level price elasticity.

## Key Guardrails for Pricing Reviews

1. **No volume-only victories:** A fee cut that lifts orders while compressing contribution margin below breakeven needs an explicit LTV/retention or attach-rate thesis.
2. **Basket-tier distortion:** Flat fees penalize small convenience baskets disproportionately; tiered or subtotal-aware structures should be checked against cart abandonment and item-count shifts.
3. **Segment heterogeneity:** Metro, suburban, and subscriber cohorts rarely share one elasticity curve or fulfillment cost structure.

## Known Limitations (Synthetic Prototype)

- Static/local elasticity approximations do not capture multi-period habit formation, competitor price matching, or driver supply bottlenecks.
- Missing real-world ledger noise: refunds, credits, chargebacks, payment processing tiers, and tax/regulatory pass-throughs should be added before production forecasting.
