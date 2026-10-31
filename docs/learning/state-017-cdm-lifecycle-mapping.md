---
title: "State 017: CDM Lifecycle, Party and Security Model"
---

# State 017 Learning Guide

## Position In Learning Graph

- Previous state(s): [009-order-management-matcher](/docs/learning/state-009-order-management-matcher)
- Dotted-line parent(s): none
- Next state(s): none

## Convergence Metadata

- Convergence state: `no`
- Convergence level: `none`
- Lineage role: `optional`
- Nearest previous convergence: `none`
- Nearest next convergence: `none`

## Rendered Code

- Generated branch: [code/generated-state-017-cdm-lifecycle-mapping](https://github.com/finos/traderX/tree/code/generated-state-017-cdm-lifecycle-mapping) (published with the upstream PR)
- Authoring branch (spec source): [main](https://github.com/finos/traderX/tree/main)

## Code Comparison With Previous State

- Compare against `009-order-management-matcher`: [code/generated-state-009-order-management-matcher...code/generated-state-017-cdm-lifecycle-mapping](https://github.com/finos/traderX/compare/code%2Fgenerated-state-009-order-management-matcher...code%2Fgenerated-state-017-cdm-lifecycle-mapping)

## Plain-English Code Delta

- **Added:** New `cdm-service` (Java 21, Spring Boot, FINOS `cdm-java` 7.8.0) that owns a versioned CDM store in Postgres and is the system of record for parties, persons and securities (FR-01701 to FR-01707).
- **Added:** Every order and trade event becomes lineage-linked CDM: a `WorkflowStep` chain proposed → accepted → one execution step per fill → cancel, with a qualified execution `BusinessEvent` and a `TradeState` per fill; rejected requests and direct trades use the same shapes (FR-01708 to FR-01716).
- **Added:** Optional `cdmRef` (`cdm:<kind>:<externalKey>`) on account, account-user, person, stock, order, trade and position payloads, resolvable at `/cdm-service/cdm/resolve/{cdmRef}`; round trips through CDM are lossless for the documented fields (FR-01718, FR-01719).
- **Added:** CDM read APIs (order and trade lineage, positions as a CDM `PortfolioState`, rejections, validation summary) and a CDM view in the UI at `/cdm` with lineage, party and security cards and raw CDM JSON (FR-01720 to FR-01722).
- **Added:** New NATS subjects `/trades/booked`, `/orders/rejected` and `cdm.workflow`, `cdm.events`, `cdm.tradestate` (FR-01713, FR-01723).
- **Changed:** account-service, people-service and reference-data serve their 009 shapes as projections of the CDM masters; account and account-user writes go through cdm-service (FR-01704, FR-01705, FR-01707).
- **Changed:** Order fills carry the matcher's `orderId` through trade-service and trade-processor; order events gain `filledQuantity` and `canceledQuantity`; admin force-fill takes an optional `quantity` (FR-01710, FR-01713, FR-01717).
- **Changed:** The matcher seeds only `NEW` demo orders in this state, and cdm-service imports seed trades, open orders and missed fills at startup (FR-01725).

## Run This State

```bash
./scripts/start-state-017-cdm-lifecycle-mapping-generated.sh
```

## Canonical Spec Links

- State spec pack: [/specs/cdm-lifecycle-mapping](/specs/cdm-lifecycle-mapping)
- Architecture: [/specs/cdm-lifecycle-mapping/system/architecture](/specs/cdm-lifecycle-mapping/system/architecture)
- Flows / topology: [/specs/cdm-lifecycle-mapping/system/runtime-topology](/specs/cdm-lifecycle-mapping/system/runtime-topology)
- Research: [link](/specs/cdm-lifecycle-mapping/research)
- Data model: [link](/specs/cdm-lifecycle-mapping/data-model)
- Quickstart: [link](/specs/cdm-lifecycle-mapping/quickstart)


## What This State Teaches

State 017 answers [finos/traderX#379](https://github.com/finos/traderX/issues/379): what does a small
but real trading flow look like when the [FINOS Common Domain Model](https://cdm.finos.org) (CDM) is the
model underneath it? It is a worked example you can run, not a translation table:

- **CDM as the system of record.** Accounts, traders and securities are CDM `Party`, `NaturalPerson`
  and `Security` objects owned by a new `cdm-service` (Java, `cdm-java` 7.8.0). The services you know
  from earlier states keep their simple JSON, served as projections.
- **CDM before the trade, not only after it.** Orders and trades stay in their 009 tables. Every
  event is also turned into CDM: an order is a proposal the venue approves, each fill is a child
  instruction with its own proposed → accepted workflow, and each execution produces a trade state.
  CDM is mostly used after the trade; this state shows it modelling the order flow too, and says
  where it does not fit.
- **Tested round trips.** The account, person, stock, trade and position payloads carry `cdmRef`, a
  key back to their CDM source, and every field the round-trip test compares survives CDM unchanged.
  The few fields that do not (such as the `Settled` label) are listed, with the reason, in the mapping
  specification's projection-loss table.
- **What CDM can and cannot block.** Turning orders and trades into CDM happens after the fact, so a
  failure there never blocks or fails an order or a trade. Accounts, people and securities are
  different: they *are* CDM records, so those services (and trade submits that check them) need
  cdm-service to be up.
- **Honest gaps.** Where TraderX and CDM do not fit, the mapping says so rather than forcing it.

## The Mapping In One Picture

| TraderX | FINOS CDM 7.8.0 |
|---|---|
| Account `22214` | `Party` with a TraderX account-id identifier → `cdm:party:22214` |
| Trader `user01` on an account | `NaturalPerson` (`cdm:person:user01`), linked to the account party with role `TRADER` |
| Order matcher | venue `Party` "TraderX Matching Engine", counterparty, execution facility and approver |
| Ticker `IBM` | `Security` (`Equity`) with ticker, demo ISIN, demo FIGI and name identifiers → `cdm:security:IBM` |
| Order created | proposed `WorkflowStep` holding an `ExecutionInstruction` (the parent instruction) |
| Order accepted by the matcher | the same proposal with the venue's approval (`WorkflowStepApproval`, `approved: true`) |
| Each fill | its own workflow: a proposed step (a child instruction for the fill) and an accepted step carrying the execution `BusinessEvent`, whose `after` is the fill's `TradeState` |
| Trade | its `TradeState`, with a link to the step that produced it |
| Cancel | a correction of the order's proposal with status `Cancelled`; fills untouched |
| Invalid order | proposed + rejected `WorkflowStep`, with the venue's `approved: false` and the reason |
| Trade ticket trade | its own proposed → accepted workflow (`cdm:direct:<tradeId>`) |
| Positions | `PortfolioState` derived from the account's trade states, listing them per holding |

Defaults TraderX never had are stated, not guessed: USD, settlement T+2 business days, delivery versus
payment, cash-equity `SettlementPayout` product.

## Walk An Order Through CDM

1. Start the state (`quickstart`), open `http://localhost:8080`, pick account 22214 and place a limit
   order for 1500 IBM well above the market.
2. The matcher fills half (750), then the rest. TraderX books two trades, exactly as in state 009.
3. In the order blotter, click **CDM** on the order. The CDM view shows the order as a tree: the
   **Order proposal**, "Approved by TraderX Matching Engine", execution type `OnVenue` with its meaning,
   and beneath it **Fills (2)**: "Partial fill 1 (750 @ …) · 750 of 1,500 filled" and "Final fill 2 …
   · 1,500 of 1,500 filled". Each fill shows its trade state inline; "Show proposed and accepted steps"
   opens the fill's own two steps. Everything is `VALID`, with the account party, the venue party and
   the IBM security resolved (ISIN and FIGI marked "demo identifier").
4. Click any row to see its raw CDM JSON. The fill's accepted step contains the execution
   `BusinessEvent`, and that event's `after` is the trade state. Click the trade id: the trade page
   starts from the `TradeState`, then says "Produced by: fill 1 of order …". The fill steps carry the
   order id in their identifiers; CDM has no field that links a child instruction to its parent.
5. Place another order for 1500 IBM well below the market, so the matcher never fills it. Fill part
   of it with the admin force-fill API (the **Admin** tab's Force Fill button always fills the whole
   remainder):

   ```bash
   curl -X POST http://localhost:8080/order-matcher/orders/<orderId>/force-fill \
     -H 'Content-Type: application/json' -d '{"quantity":750}'
   ```

   Then cancel the order from the order blotter. The tree now shows "Partial fill 1" of 750, which
   stands, and a **Cancel (remainder 750)**: a correction of the order's proposal with status
   `Cancelled` whose comment states the 750 cancelled and the 750 executed.
6. Open the **CDM** home for the account: under **Positions**, each holding lists the trade states
   whose signed quantities sum to it.

The same data is available over REST (`/cdm-service/cdm/orders/{orderId}/lineage`,
`/cdm-service/cdm/trades/{tradeId}`, `/cdm-service/cdm/resolve/{cdmRef}`) and live on the NATS
subjects `cdm.workflow`, `cdm.events` and `cdm.tradestate`.

## Design Decisions Worth Discussing

- **CDM's workflow grammar decides the shape.** A CDM workflow runs proposal → corrections → one
  acceptance carrying a business event. A fill cannot hang off the order's proposal (it would have to be
  a "correction" of the order), so each fill is its own workflow, linked to the order by the order id.
- **Each fill is its own CDM trade.** Growing one trade per order with quantity changes would make
  later fills qualify as increases, not executions.
- **The venue's acceptance is an approval, not an execution.** When the matcher takes an order onto its
  book nothing has traded, so there is no business event to accept. CDM's `WorkflowStepApproval`
  records that the venue approved the proposal. The cost: the approved proposal has the same
  identifier and version as the submitted one.
- **cdm-service reconstructs the fill proposals.** The matcher publishes only booked trades, so each
  fill's proposal and acceptance are created together. That matches a central limit order book; on an
  RFQ or block venue they would be two real messages (quote, then acceptance). The mapping
  specification lines this up with FIX messages.
- **Cancel corrects the order, not the trades.** Cancelling an execution in CDM means the trade is
  busted. Cancelling the remainder is a correction of the order's proposal with status `Cancelled`.
- **Execution type has a stated meaning.** Matcher fills are `OnVenue` ("execution via a platform"),
  trade-ticket trades `Electronic`; the API and the CDM view show what each means here.
- **`Settled` becomes `Executed`.** TraderX labels trades "Settled" with no settlement event; CDM
  `SETTLED` without a transfer would misstate what happened.
- **The venue is the counterparty.** TraderX's matcher fills orders against the price feed; there is
  no contra order and no other client on the far side. So the matcher's venue party is the principal
  counterparty of every trade, as well as the execution facility. A central counterparty (via
  novation), a house account, or an agency model with the venue only in the execution details are
  all reasonable alternatives, left open for discussion with the CDM maintainers.
- **Two kinds of key.** The store's SHA-256 key versions and joins stored objects; CDM's own
  `meta.globalKey` is what references inside CDM objects use. The APIs show both, named apart.

## Known Gaps

- CDM cannot link a child instruction (a fill) to its parent (the order); 017 links them by the order
  id in the fill's identifiers.
- A venue accepting an order without executing it can only be an approval, and cancelling an
  unexecuted order only a correction with status `Cancelled`, whose cancelled quantity lives in a
  comment.
- CDM has no "working order" state: open quantity is derived, not stored.
- The matcher's fill policy and its observed price are venue behaviour with no good CDM home.
- An empty `PortfolioState` cannot validate in CDM 7.8.0, so accounts without trades answer "pending".
- A CDM required choice forces content onto the rejected step (the rejected proposal), which happens
  to be the right content.
- TraderX's matcher does not check the ticker or account of an order, so an order for an unknown one
  is accepted and shows up only as a lifecycle failure, not as a rejected order.
- ISIN and FIGI values are synthetic demo data.
- With CDM authoritative for accounts and securities, account, people and reference-data requests
  answer 503 while cdm-service is down, and a trade submitted then fails. Order and trade events
  published during the outage are caught up at the next cdm-service start (seed and missed trades,
  open orders, missed fills and missed cancels); a rejected order request published during the outage
  is not.

The full list, with what 017 does about each: the semantic gaps section of the mapping specification.

## Where To Go Next

- Mapping specification: [/specs/cdm-lifecycle-mapping/contracts/cdm-mapping](/specs/cdm-lifecycle-mapping/contracts/cdm-mapping)
- API, event and schema changes: [/specs/cdm-lifecycle-mapping/contracts/contract-delta](/specs/cdm-lifecycle-mapping/contracts/contract-delta)
- Requirements and their tests: [/specs/cdm-lifecycle-mapping/spec](/specs/cdm-lifecycle-mapping/spec)
- What the scenario tests prove: [/specs/cdm-lifecycle-mapping/tests/smoke](/specs/cdm-lifecycle-mapping/tests/smoke)
- Follow-on idea (migration phase 2): carry CDM identifiers and objects through FDC3 on top of
  [state 014](/docs/learning/state-014-fdc3-intent-interoperability).
