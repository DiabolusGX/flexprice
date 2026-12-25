# Subscription pricing in two modes

**Phase 1 design proposal · Revised 18 December 2026 · Reviewed against `5d5e0f905`**

[Advance example](#what-happens-to-a-prepaid-month) · [Charge rules](#how-far-price-dates-alone-take-us) · [Gap list](#gaps-and-release-decisions) · [Interactive example](2026-12-17-subscription-pricing-modes-erd.html) · [ERD](#phase-1-erd) · [Invoice IDs](#keep-the-invoice-reference) · [Seats](#premium-seat-at-100) · [Delivery](#delivery-and-rollout) · [Future pins](#later-move-from-v3-to-v7-while-v10-is-live)

**Build 1A and 1B as two increments of one release.** 1A provides the shared reader, billing references, write restrictions and metered usage. 1B adds ordinary fixed fees in advance or arrears and one-time signup fees. A subscription with a monthly platform fee and metered usage needs both. Test usage-only first, then enable mixed plans once the entire invoice works. Never silently drop a fee or use a second source for part of the plan.

Keep one field on each subscription. A customer can hold subscriptions in both modes on the same plan in the same environment. Only `latest` skips writing plan lines. The subscription line table and the invoice line table both stay.

| | `manual` · default | `latest` · explicit opt-in |
| --- | --- | --- |
| Source of subscription lines | Existing `subscription_line_items` and associated prices | Matching `PLAN` prices, resolved for the charge's applicable dates |
| At creation | Write lines as today, even with zero overrides | Build the same domain objects in memory, write zero plan lines |
| Plan changes | Today's usage-price sync and fixed-price behavior | Read the effective schedule directly, skip sync |
| Seats, fixed quantity edits, line coupons, overrides, individual add/edit/delete | Existing validation and writes | Reject on creation and on later edits |
| Invoice line reference | Existing stored line ID | Stable derived line ID |
| Existing subscriptions | All remain here | No automatic migration |

A million latest subscriptions with 12 prices avoid 12 million copied lines. A rate replacement should update only the catalogue for those subscriptions. Manual subscribers on the same plan still incur their existing sync work. Eliminating work per subscriber also requires skipping customer-by-customer cache invalidation for latest.

## What happens to a prepaid month

Price dates answer “Which rate is available on April 16?” The missing decision is “What did the April 1 invoice buy?” A subscriber may already have bought service through May 1. **I recommend honoring that coverage.** The plan updates immediately for new buyers. Existing advance fees change at each subscriber's next charge-period opening. This is a deliberate exception to immediate repricing. It requires no per-subscriber operation at publication and no plan version pin.

Assume one monthly unit, anniversary billing, UTC, no tax or discounts and proration enabled. Rate A is $100. Rate B replaces it at midnight on April 16.

| When | Subscriber who started April 1 | Subscriber who starts April 16 |
| --- | --- | --- |
| April 1 | Bill $100 for April 1 through April 30. | — |
| April 16 | Continue service at A. No new invoice or credit. | Bill $160 for April 16 through May 15. |
| May 1 | Bill $160 for May. With $20 April usage in arrears the renewal invoice totals **$180**. | Already covered until May 16. |

If the business wants the new rate applied to **the remaining 15 days of April**, the total for April becomes $50 + $80 = $130. The customer already owes $100. The adjustment is **+$30**, or **−$20** if the new rate is $60. Removing the fee entirely would mean a $50 credit. This requires accounting for what was billed, applicable discounts, taxes, credits and voids exactly once. An immediate settlement touches each affected subscription. Deferring the adjustment until renewal avoids a publication sweep but still needs that reconciliation on cancellation, renewal and replay. Leave both out of phase 1.

### Why copying the catalogue dates fails

[Invoice preparation](../../internal/ee/service/billing.go#L1748) takes current advance items at opening and current arrears plus next advance at closing. Renewal does not automatically adjust a past advance. [The duplicate check](../../internal/ee/service/billing.go#L2079) matches a concrete price ID and overlapping service dates. B has a different ID. [Cancellation](../../internal/ee/service/line_item_proration.go#L303) skips lines that ended before cancellation and [credit calculation](../../internal/ee/service/proration.go#L171) can fall back to list price when the line has no billed amount.

I supplied the two candidate sets below to the current Go services in temporary tests. These are alternative inputs to the existing functions. The results illustrate risks in a proposed reader, without implying today's stored-line path overcharges.

| Operation | Copy A's end and B's start as April 16 | Give A coverage through May 1 and B from May 1 |
| --- | --- | --- |
| Calculate April in advance from scratch | $50 + $80 = $130 | One $100 line, then $160 in May |
| Revisit April's opening with A already invoiced for $100 | The filter removes A and leaves B. B alone prices at **$80**, with no offset for the unused $50. | Only A covers April. Its price ID matches the invoice. B has no April service. |
| Cancel on April 25 at midnight, with six days left | Both raw lines produced a **$32** credit at B's rate. Supplying only the prematurely ended A produced **$0**. | Original A and its billed reference produced **$20** (6/30 × $100). |

The results are separate scenarios. The $80 is a candidate charge on a repeated opening calculation. No automatic second invoice was issued in the test. A fixed fee in arrears has no prepaid April amount to reconcile. The same April split produced $130 in arrears with proration enabled and $100 with it disabled.

## How far price dates alone take us

| Charge | Rule to ship in phase 1 | Later or manual |
| --- | --- | --- |
| Recurring usage in arrears | Use event time, including late events. At a switch from 10¢ to 8¢, 100 calls on either side cost $18. The event at the switch gets 8¢. | Cross-version tier accumulation, minimums or buckets with no agreed reset rule. |
| Fixed recurring in advance | Choose the rate and default quantity effective at the opening of the charge period. Keep them for that period. Adds, removals and replacements take effect at the next opening for existing customers. | Repricing an open prepaid period, including settlement on the next bill. |
| Fixed recurring in arrears | With proration enabled, intersect rate windows with actual service and use existing proration at close. With proration disabled use the opening rate for the period. | Bespoke change policies or cadence changes during a period. |
| Fixed one-time | Charge each root eligible at subscription start once, in advance, at its signup rate. A new root or replacement after signup creates no obligation on existing subscriptions. Retry the same occurrence. | Scheduled or repeated attachments and upsells after signup. |
| Mixed | Resolve every eligible charge together. Preserve usage, fixed and setup fee timing independently. | Negotiated terms, prepaid allowances with commitments and advance usage estimates. |

The first release covers simple plans whose applicable recurring rates match the subscription's period and count. Quantity comes from the price default. A customer-specific quantity requires manual even when the unit rate is standard. An unsupported plan must fail explicit latest enrollment before billing. Manual remains available with its existing behavior.

## Phase 1 ERD

Only `subscriptions.pricing_mode` is a new column. The dotted relationships produce a Go `SubscriptionLineItem` on read. The box for that result has no backing table. Existing tenant and environment columns are omitted for clarity.

```mermaid
erDiagram
    PLANS ||--o{ SUBSCRIPTIONS : supplies
    PLANS o|--o{ PRICES : owns_plan_rates
    SUBSCRIPTIONS o|--o{ PRICES : owns_manual_overrides
    SUBSCRIPTIONS ||--o{ SUBSCRIPTION_LINE_ITEMS : manual
    PRICES ||--o{ SUBSCRIPTION_LINE_ITEMS : prices
    SUBSCRIPTION_LINE_ITEMS o|--o{ COUPON_ASSOCIATIONS : line_coupon
    PRICES ||..o{ RESOLVED_LINE : latest
    SUBSCRIPTIONS ||..o{ RESOLVED_LINE : latest
    SUBSCRIPTION_LINE_ITEMS o|..o{ RESOLVED_LINE : manual
    RESOLVED_LINE o|..o{ INVOICE_LINE_ITEMS : billed_as

    SUBSCRIPTIONS {
        string id PK
        string plan_id
        string pricing_mode "new, defaults to manual"
        string currency
        string billing_period
        timestamp start_date
        timestamp end_date
    }
    PLANS {
        string id PK
    }
    PRICES {
        string id PK
        string entity_type
        string entity_id
        string parent_price_id
        timestamp start_date
        timestamp end_date
        decimal amount
        decimal min_quantity
        string billing_period
        string invoice_cadence
    }
    SUBSCRIPTION_LINE_ITEMS {
        string id PK
        string subscription_id FK
        string price_id
        decimal quantity
        timestamp start_date
        timestamp end_date
    }
    COUPON_ASSOCIATIONS {
        string id PK
        string subscription_line_item_id FK
    }
    RESOLVED_LINE {
        string id
        string subscription_id
        string price_id
        decimal quantity
        timestamp start_date "service start"
        timestamp end_date "service end"
    }
    INVOICE_LINE_ITEMS {
        string id PK
        string subscription_line_item_id "opaque reference"
        string price_id
        decimal quantity
        decimal amount
        timestamp period_start
        timestamp period_end
    }
```

A manual subscription with no lines is still manual. A latest subscription must ignore any old stored lines. Use read-only comparisons on existing manual subscriptions during rollout.

## Keep the invoice reference

**A null ID is legal in PostgreSQL and unsafe for ordinary subscription charges.** [Invoice lines](../../ent/schema/invoice_line_item.go) have a nullable, immutable `varchar(50)` with no foreign key to subscription lines. [Line coupons](../../ent/schema/coupon_association.go) do have that foreign key. Keeping those coupons manual avoids a schema change.

I ran a temporary test against [draft reconciliation](../../internal/ee/service/invoice.go) with the in-memory stores. Each draft started with two distinct charges. Each recompute returned two lines. Reading back the persisted lines exposed the difference.

| IDs supplied on the two charges | After first recompute | After second | Original first invoice line ID |
| --- | ---: | ---: | --- |
| Two stable derived IDs, no backing subscription lines | 2 | 2 | Preserved |
| Both null | 2 | 2 | Replaced each time |
| First null, second a stored ID | 3 | 4 | A new copy was inserted each time |

When every ID is missing, `reconcileLineItems` removes and recreates the rows. When any ID exists, the keyed path leaves an old unkeyed ordinary row untouched and inserts its replacement. A mixed invoice could arise from an add-on, even if the initial release excludes add-ons.

Other consequences apply even to an invoice with only plan charges.

- **Cancellation credits.** [Billed amounts](../../internal/repository/ent/invoice_line_item.go) are grouped by subscription line ID. In the same probe a $100 charge with a $25 invoice discount had a [credit basis](../../internal/ee/service/proration.go) of $75 with the ID and $100 without it. This measures the input to proration, before the unused fraction is applied.
- **Accounting.** For ordinary non-wallet lines, [billing journal posting](../../internal/ee/service/billingjournal/billingjournal.go) uses the reference to distinguish deferred revenue from direct revenue. [Recognition](../../internal/ee/service/revrec/invoice.go) and [performance obligations](../../internal/ee/service/pob/pob.go) skip unlinked lines.
- **Usage and reporting.** [Meter billing](../../internal/ee/service/billing_meter_usage.go) groups charges by domain line ID before invoice persistence. [Billing-period grouping](../../internal/ee/service/billing.go) skips unkeyed rows. [Revenue facts](../../ent/schema/revenue_fact.go) include the line ID in their uniqueness key.

### A cheap, reversible ID

For a read-only plan, one concrete price can occur only once on a subscription. Use **(subscription ID, concrete price ID)** as the logical key. The root alone would collapse consecutive rate versions. A price ID alone collides across subscribers, including in the credit query. Neither the invoice window nor the mutable end date belongs in this key.

One encoding is `slp1_` plus unpadded base64url of the two 16-byte ULIDs in that order. It fits in **48 characters**. A local Go check round-tripped 10,000 generated pairs. Use the identical value in creation previews, line reads, usage calculations, invoice lines, analytics and webhooks. A replacement price gets a new ID. An unchanged price keeps its ID across renewals. Keep the ordinary invoice line's own ID and existing period and component reconciliation fields.

[Standard Flexprice IDs](../../internal/types/uuid.go) use prefixed ULIDs. For this encoding, require canonical `subs_` and `price_` IDs for opted-in subscriptions and their plans, including future imports. Verify client prefix assumptions before rollout. For lookup, decode and load both records with tenant and environment from context. Check subscription access, mode, ownership, compatibility and projected service coverage, including any prepaid period beyond the catalogue end. An authorized historical lookup can also prove coverage from the original invoice. A decoded value never grants access. The old ID path stays intact. There is no ID registry and no write on a read.

## How latest reads work

1. **Create.** Accept an optional typed `pricing_mode`. Omission preserves manual. Reuse [price selection and line construction](../../internal/ee/service/subscription.go), assign derived IDs before downstream work, retain `sub.LineItems` in memory and pass an empty persisted slice to `CreateWithLineItems` for latest. Skip the sync watermark read. Keep the mode fixed for the subscription's lifetime in phase 1.
2. **Find candidate rates.** Batch by plan and required dates. Expand the read back to the opening of the charge period even for a mid-period lookup or cancellation. Include the next period when quoting renewal and the signup instant when evaluating a setup fee. Query disjoint windows separately if needed. Do not scan every price since signup on every renewal. The generic [price filter](../../internal/repository/ent/price.go) uses creation time and by default excludes prices expired today. Use explicit effective dates and include ended prices.
3. **Build the same domain object.** Copy ownership, plan and display details from the subscription and plan. Populate published status, concrete price ID, type, meter, currency, units, period/count, cadence and the hydrated price. Usage starts at zero. Use [ApplyQuantityDefault](../../internal/domain/price/model.go) for fixed charges. Preserve currency and price eligibility checks. Validate the billing period count explicitly.
4. **Compute service dates for the charge.** Use the rules below. Apply subscription activation, actual service end, cancellation and pause exclusions in the appropriate billing or credit calculation. Preserve the original full period for the proration denominator. Never truncate the billed period before calculating an early cancellation credit.
5. **Use one committed schedule per calculation.** Read from the primary. Reuse the same resolved lines for preview logic, rating and invoice construction. Check for concurrent publication and revalidate stale quotes before payment. Recompute drafts for their original periods, excluding the draft itself. A finalized invoice covering an advance period takes precedence even if issued early. Corrections use the existing credit or void flows.

```sql
-- Candidate rows for a batch within one tenant, environment and expanded horizon [$4, $5).
SELECT p.*
FROM prices p
WHERE p.tenant_id = $1 AND p.environment_id = $2
  AND p.entity_type = 'PLAN' AND p.entity_id = ANY($3)
  AND p.status = 'published'
  AND (p.start_date IS NULL OR p.start_date < $5)
  AND (p.end_date IS NULL OR p.end_date > $4)
```

### Turning candidate rates into service dates

- **Usage and prorated arrears.** Intersect the price interval with the subscription's service interval. Follow the existing [start precision rule](../../internal/domain/price/model.go#L222) at creation. Exclude empty intervals. Use half-open windows and a switch instant representable by the meter store. [The legacy active check](../../internal/domain/subscription/line_item.go) accepts equality at the end, so it cannot decide which adjacent rate owns a boundary event.
- **Advance and unprorated fixed fees.** On the subscription's billing grid, select each eligible root's price where `start <= opening < end` with missing bounds open. Use the actual first billable start for a partial first period. Keep the original anchor and timezone. For a line's displayed lifetime, move both catalogue bounds forward to the first eligible opening on or after each bound, limited by service dates. Skip a version that spans no opening. A mid-April lookup of the example must still return A. A lookup on May 1 returns B. A change exactly on May 1 belongs to May. No per-subscriber row or timer is required.
- **One-time fees.** Evaluate membership at signup even on a later retry. Use the signup billing date as the occurrence. Preserve the existing one-time point-in-time semantics and [advance-only validation](../../internal/api/dto/price.go#L424). Do not pass a later successor's date into the one-time classifier. Use the existing invoice status and operation guards to prevent duplicate billing.
- **Previously invoiced service.** Read the actual invoice line's concrete price, derived reference, period, quantity, amounts, discounts and previous credits for settlement. Use the original line even when its catalogue end has passed. A fresh quote for a new signup may legitimately show a different price. If billed evidence required to issue a credit cannot be read, fail and retry. Never silently grant credit at a replacement list price.

[Price replacement](../../internal/ee/service/price.go#L1016) already ends A and starts B in one transaction. Preserve that. Require non-overlap per root and keep ended amounts and lineage readable. [An omitted fixed start](../../internal/api/dto/price.go#L482) defaults to [January 1, 2000](../../internal/domain/price/model.go#L25), which could make today's new fee appear due at every prior signup. For participating plans, use publication time when a new rate omits its effective date. Reject retroactive additions, destructive archival and in-place changes that would alter served periods. Preserve existing defaults for other plans.

## Premium Seat at $100

The price answers **how much per seat**. The subscription line answers **how many seats during which dates**. Two subscriptions on the same price can have three and fifty seats. No query over their shared plan price can tell them apart. Changing `min_quantity` changes a shared default and cannot represent either customer's purchase.

**Phase 1.** A latest subscription uses the shared default quantity of the applicable fixed price. A non-default initial quantity or any later seat edit requires manual mode. A manual subscription can have a standard $100 rate and five seats without negotiating a different unit price.

At signup, [`override_line_items`](../../internal/api/dto/subscription.go) accepts a quantity alone. [`ProcessSubscriptionPriceOverrides`](../../internal/ee/service/subscription.go) still creates a subscription-scoped price and records the quantity on the line. Later, the [quantity-change flow](../../internal/ee/service/subscription_modification_quantity.go) versions the line while preserving its price ID. Keep both paths, including payment gating, proration, line history and retries. To answer “how many seats now?”, read the active quantity at the requested instant. A merged invoice can contain multiple months of seats.

I exercised a $100 monthly fixed rate with three seats increasing to five exactly halfway through a period. The service ended the three-seat row and opened its five-seat successor at the same instant. Both referenced the same price. Deriving from the price alone returned one seat.

| Billing cadence | At the change | Service for this period | Next full month at five seats |
| --- | --- | ---: | ---: |
| Advance | $100 adjustment after $300 at the start | $400 | $500 |
| Arrears | No immediate invoice | $150 + $250 = $400 | $500 |

The probes measured the adjustment and the arrears calculation. The $500 column is rate × quantity. No renewal or gateway was run.

**Phase 2, only if buyers need live usage rates and editable seats on the same subscription.** Keep deriving usage. Persist just the explicitly selected seat charge as a normal fixed line with its existing quantity history. Exclude that root from the derived set before billing. Reuse the current quantity APIs against its real ID and restrict edits to quantity. Choose the seat charge explicitly at enrollment. Never infer it from the display name or from every fixed charge.

The smallest hybrid keeps that purchased seat rate fixed while usage follows the plan. If the seat **rate** must follow the plan too, key the purchased quantity periods by subscription and root price. Intersect those periods with concrete price windows. Preserve separate segment identity for each quantity change, since two seat periods can now share one concrete price. A single `subscriptions.quantity` cannot handle Premium and Standard seats, partial months or historical recalculations.

## Gaps and release decisions

The **ship now** column is the acceptance checklist for removing stored plan lines from eligible subscriptions. Existing features outside this scope stay on manual. If a customer explicitly requests latest with an unsupported feature, reject it before side effects. Manual subscriptions retain their existing line edits and sync. One constraint applies to a shared plan. Once a latest subscription depends on it, a destructive or incompatible catalogue edit must be rejected for the plan as a whole. A manual subscriber can still negotiate its own rate.

### Billing and contract gaps

| Gap | Ship now | Defer |
| --- | --- | --- |
| 1. Where a line comes from | **1A** · Use `subscriptions.pricing_mode` exclusively. Keep a resolved empty result distinct from “not loaded.” Never fall back to stale stored lines. | Converting live subscriptions or mixing stored and derived lines within one subscription. |
| 2. Which prices belong | **1A** · Validate scoped plan, currency, units, cadence, eligible roots and compatible defaults. Read ended, current and scheduled versions for the requested window. Keep explicit selection, including an empty `include_price_ids`, manual. | Custom subsets, multiple charge calendars and independent billing anchors. |
| 3. Publication and history | **1A** · Serialize enrollment with incompatible plan edits. Require an effective instant, immutable billing inputs, contiguous replacements and readable history. Validate new and bulk edits against participating plans with a scoped existence check. | Backdating, retrospective corrections by editing the plan and immutable version pins. |
| 4. Usage across price changes | **1A** · Rate on event time. Test late, duplicate and boundary events, tier and bucket resets, credits and rounding. Gate models where a mid-window split would change carried usage or reset a minimum incorrectly. | New tier carryover rules, repricing already finalized usage or arbitrary historical rerating. |
| 5. Which fixed period was sold | **1B** · Apply the [charge rules](#how-far-price-dates-alone-take-us) to new, replaced and removed roots. Use each subscription's opening, never the worker run date. Test delayed billing, short initial periods and exact renewal boundaries. | Mid-cycle debits and credits triggered by catalogue changes. |
| 6. One-time obligations | **1B** · Resolve the setup fee once at signup. Test retries, no fee at signup, a price added later, a successor, renewal and void/reissue. | Arbitrary future attachments and user-selected repeated purchases. |
| 7. Reference and duplicate prevention | **1A + 1B** · Keep stable [invoice references](#keep-the-invoice-reference). Preserve reconciliation keys, status checks, invoice idempotency and locks. Before issuing an advance, check already billed coverage for the same subscription, root and charge window even across price IDs. Exclude the draft being recomputed and voided bills. | New identity for multiple independent purchases of one rate. |
| 8. Cancellation and lifecycle | **1B** · Support activation, renewal, immediate and scheduled cancellation, undo of scheduled cancellation and end of term. Rebuild dates on delayed activation. Settle against the original billed line before shortening service. Skip writes to derived rows. | Keep trials, pause/resume, phases, grouped subscriptions and in-place plan changes manual until both directions and adjustments are tested. |
| 9. Purchased quantities and overrides | **1A** · Reject quantity, inline price, line coupon, override, metadata and line add/edit/delete operations on latest. Block direct creation of subscription prices too. **1B** uses only shared default quantities. | [Editable seats](#premium-seat-at-100), negotiated prices and line coupons within latest. Their current manual behavior stays. |
| 10. Related purchases and promises | **1A** · Enforce [commitment](../../internal/ee/service/commitment_guards.go) and [grant eligibility](../../internal/ee/service/entitlement_grant_subscriptions.go#L141) checks. Reject unsupported combinations even if a stored-row query would return zero. | Add-ons, bespoke allowances, line commitments, minimum spends, instalments and true-ups that require customer-specific state. |
| 11. Money after rating | **1A + 1B** · Reuse decimal calculations, currency rounding, subscription-wide discounts, taxes, wallet and payment checks. Reconcile net billed amounts and credits already issued. Verify journals, recognition and revenue facts retain their references. | Separate settlement workflows or integrations that require a physical subscription line. |

### Read, write and scale gaps

Extend the current line reads with one batched loader for a set of subscriptions and a time range. Keep queries in the Ent repository and share the mapping with creation and previews. A second subscription repository would duplicate lifecycle code. Updating only `GetWithLineItems` misses several independent reads.

| Gap | Ship now | Defer |
| --- | --- | --- |
| 12. Single, list and direct reads | **1A** · Cover [GetWithLineItems and eager loads](../../internal/repository/ent/subscription.go), `ListBySubscription`, direct IDs and historical lookups. Fetch stored lines only for manual subscriptions, batch prices by distinct plan and window and merge by subscription ID. | Additional caching or precomputed views after measurement. |
| 13. Invoice and usage consumers | **1A + 1B** · Cover [listActiveLineItems](../../internal/ee/service/billing.go#L1670), [periodLineItems](../../internal/ee/service/invoice.go#L726), [ListUsageLineItems](../../internal/ee/service/meter_usage.go), subscription usage, [revenue rollup](../../internal/ee/service/revenue/rollup.go#L94), previews, historical drafts, wallet, alerts, debugging and exports. Require the same IDs, service dates and totals. | No silent omissions on supported paths. Keep unverified combinations manual. |
| 14. API, history and integrations | **1A** · Keep [line endpoints](../../internal/api/router.go), sorting, counts and pagination across both sources. Derive predecessor and successor links from effective versions, skipping versions never applied. Check SDKs, provider mappings and webhook consumers for ID assumptions. Record actual plan and subscription changes, with no synthetic per-customer write events. | Dedicated global search indexes and per-subscriber change notifications. |
| 15. Other writers and races | **1A** · Enforce [write restrictions](../../internal/ee/service/subscription_line_item.go) in services, including imports, checkout callbacks, admin jobs, scheduled work, Kafka and Temporal. Recheck under the owning lock before price, invoice, payment or coupon writes. Revalidate checkout terms before collection. | Allowing mutable line actions on latest. |
| 16. Sync still finds subscribers | **1A** · Restrict [V1 and V2](../../internal/ee/service/plan.go#L423) and [discovery SQL](../../internal/repository/ent/plan_price_sync_v2.go), counts, inserts, termination, watermark updates and stale workflow retries to manual. Use a scoped manual-only index. Latest never reports out of sync. | Removing synchronization for manual customers. |
| 17. Cache invalidation still scans the plan | **1A** · [Rollup eligibility](../../internal/ee/service/usage_rollup.go#L167) pages through active customers. Ensure every consumer safely bypasses cached eligibility for customers with latest subscriptions, including mixed customers. Use exact usage reads first. Then exclude latest from price-triggered invalidation. Measure ClickHouse load. | A plan-aware rollup cache if exact reads prove too expensive. |
| 18. Isolation, rollout and recovery | **1A + 1B** · Filter every lookup by tenant and environment, including decoded IDs. Preserve billing-entity scope. Deploy compatible readers everywhere before enabling writes. Target new subscriptions only. Roll back by stopping enrollment. | Backfill and migration of existing PLG subscribers after mapping historical IDs, open obligations and pending operations. |

For line searches by meter or price, narrow candidate plans before matching subscriptions. Global exact counts can still be expensive. Keep them off billing paths. Check query plans for mixed-mode loads and high override density. A price lookup for a latest subscription must never scan other subscribers' overrides. Add an effective-date index only if the scoped price query needs it.

## Delivery and rollout

**One release, two increments.** The prior rough backend estimate is 2–4 engineer-weeks for 1A and 1–3 more for 1B, or 3–7 in sequence. This is a planning range for a controlled rollout. Global search, provider compatibility, usage load and migration have no measured estimate.

1. **Deploy 1A readers first.** Add the typed field with a manual default, validators, Ent and in-memory mappings, DTOs and regenerated Swagger. Deploy API, workers and consumers before allowing latest creation. No customer flag, new tables or subscriber backfill. Compare a sample of read-only manual and resolved results, accounting for intentional sync lag and different IDs. Canary usage-only plans.
2. **Complete 1B before enabling mixed plans.** Verify April 1 signup, April 16 replacement, May 1 renewal and the separate April 25 cancellation above. Also test lower prices, removals, multiple replacements before renewal, one-time retries, two subscriptions with different anchors, and a mixed invoice with usage, advance, arrears and setup. Compare preview, persisted draft after two recomputations, finalization, void/reissue and payment retry. Require no duplicate or missing amounts.
3. **Prove the scale benefit before expansion.** Measure publication writes, scanned rows, query counts and p95 wallet and invoice time as latest subscriptions grow. Require zero latest line inserts, terminations, stamps or customer-by-customer invalidations on a plan edit. Test mixed-mode batches, many manual overrides and isolation between tenants and environments. Existing PLG subscribers retain their current sync cost until migrated.
4. **Keep a safe way back.** Stop new enrollment while retaining the latest reader for existing customers. Flipping them to manual would expose empty stored lines. A future conversion must materialize effective lines, preserve invoice references and switch routing atomically.

### Evidence and limits

Focused Go tests passed for invoice reconciliation, billing-period grouping, quantity changes, line versioning, rollback, payment concurrency, plan sync, override validation, price scope and usage rollups. [One rollup test](../../internal/ee/service/usage_rollup_test.go#L254) expects an unsynced price to be ignored. Preserve that behavior for manual and add the opposite expectation for latest.

Temporary Go test overlays exercised the ID, seat, rate change and cancellation cases against existing services and in-memory stores. The April tests used `CalculateFixedCharges`, `FilterLineItemsToBeInvoiced` with a finalized April invoice, and `CalculateSubscriptionCancellationProration`. Replacing projected coverage with raw price dates made both the single-charge assertion and the $20 credit assertion fail. Restoring projected coverage made both pass alongside six existing billing and cancellation tests. These probes do not implement the reader or prove production SQL performance, provider behavior or a full payment cycle. No runtime behavior changed.

## Later move from V3 to V7 while V10 is live

Add a third mode only when customers need an immutable commercial schedule. [Today's sync watermark](../../internal/repository/ent/plan_price_sync_v2.go) tracks published usage prices only. [Ending a price changes its sequence](../../internal/repository/ent/price.go). If price A had sequence 3, then was ended at 8 and replaced at 9, a filter of `sequence <= 7` would lose A. Its current end date also cannot describe what V7 promised.

Publish an immutable, scoped plan revision containing the exact price membership, agreed effective dates and immutable billing inputs for every charge type. Record dated subscription pins separately. If historical versions were never captured, start with a verified baseline. Do not invent V3 or V7 from today's prices.

A targeted workflow takes the subscription, expected pin V3, target V7, effective renewal edge and operation key. Validate both revisions belong to the same scoped plan. Preview the difference. Under the subscription lock, verify the expected pin and payment state, close V3 at the edge and insert V7 atomically. Replaying the same operation returns its result. A conflicting pin fails. Historical service before the edge still reads V3. Skip V4–V6 entirely and leave V10 and latest subscribers untouched. Any reversal is another dated change.
