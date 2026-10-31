# Feature Pack 017: CDM Lifecycle, Party and Security Model

![linux/mac support](https://badgen.net/badge/linux%2Fmac/supported/green?icon=linux) ![windows support](https://badgen.net/badge/windows/not%20supported/red?icon=windows)

Status: Implemented
Track: `functional`
Lineage role: `optional`
Previous state: `009-order-management-matcher`

This pack puts the [FINOS Common Domain Model](https://cdm.finos.org) (CDM 7.8.0, `cdm-java`)
underneath TraderX, in answer to [finos/traderX#379](https://github.com/finos/traderX/issues/379).

- **Parties, persons and securities are CDM records.** A new `cdm-service` owns them as CDM `Party`,
  `NaturalPerson` and `Security` objects. account-service, people-service and reference-data keep
  their 009 shapes, served as projections.
- **Every order and trade event becomes CDM, before and after the trade.** An order is a CDM
  proposal that the venue approves (`WorkflowStepApproval`), or rejects, and that a cancel corrects
  with status `Cancelled`. Each fill is its own child instruction: a proposed step, then an accepted
  step carrying the qualified execution `BusinessEvent`, whose `after` is the fill's `TradeState`.
  The trade's record is that `TradeState`, with a link to the step that produced it. Direct trades
  are a proposed → accepted workflow of their own, and positions are a CDM `PortfolioState` listing
  the trade states behind each holding. The mapping specification explains this as a pre-trade use
  of CDM, with the FIX alignment and the gaps found
  ([section 1.2](contracts/cdm-mapping.md#12-cdm-as-a-pre-trade-model),
  [section 11](contracts/cdm-mapping.md#11-semantic-gaps)).
- **Every compared field is lossless.** The account, person, stock, trade and position projections
  carry an optional `cdmRef` that resolves to the full CDM object, and round trips through CDM are
  tested field by field. A few fields are not lossless by design; they are listed below and in
  [`contracts/cdm-mapping.md` section 12](contracts/cdm-mapping.md#12-projection-loss-table).
- **Lifecycle mirroring never blocks trading.** Every 009 API, NATS subject and screen keeps working.
  Order and trade events are turned into CDM asynchronously, so a failure in that mirroring never
  blocks or fails an order or a trade.
- **Master data depends on cdm-service.** Accounts, people and reference data are CDM records, so
  while cdm-service is down account-service, people-service and reference-data answer 503, and a
  trade submitted then fails with 500 (gap
  [G8](contracts/cdm-mapping.md#11-semantic-gaps)). Compose starts those services only once
  cdm-service is healthy.
- **You can see it.** The **CDM** tab of the TraderX UI shows each order as a tree (the proposal and
  the venue's approval, the fills nested beneath with their trade states, the cancel), each trade
  starting from its trade state, and each position with the trade states that sum to it, with parties,
  security, execution type, validation and raw CDM JSON.

## Before and after

State 009 (orders and the matching engine), which this pack builds on:

![TraderX 009 trade screen](screenshots/before-009-trade.png)

With state 017, the same screen gains a **CDM** link on every trade and a **CDM** tab:

![TraderX 017 trade screen](screenshots/cdm-1-trade.png)

The **CDM** tab: every order, trade, rejection and position held as validated CDM 7.8.0 objects.

![CDM overview](screenshots/cdm-3-cdm-overview.png)

One order as CDM: the proposal approved by the venue, two partial fills each with its own trade state,
then a cancel of the remaining 500.

![CDM order lineage](screenshots/cdm-4-order-lineage.png)

A trade starts from its CDM `TradeState` and shows the fill workflow that produced it:

![CDM trade state](screenshots/cdm-5-trade-state.png)

Start here:

- [`quickstart.md`](quickstart.md): generate, start, test, and open `http://localhost:8080/cdm`.
- [`contracts/cdm-mapping.md`](contracts/cdm-mapping.md): the mapping specification, with golden CDM
  JSON, translation rules, semantic gaps, projection losses and the migration path.
- [`contracts/contract-delta.md`](contracts/contract-delta.md): REST, NATS, schema and UI changes.
- [`tests/smoke/README.md`](tests/smoke/README.md): what the scenario tests prove.
- [`research.md`, "Decision log"](research.md#decision-log-r1r68): every "Ruling Rnn" cited in the
  code and documents, with its reason and consequence.

Core artifacts:

- `spec.md`
- `requirements/functional-delta.md`
- `requirements/nonfunctional-delta.md`
- `research.md`
- `data-model.md`
- `quickstart.md`
- `contracts/contract-delta.md`
- `contracts/cdm-mapping.md`
- `contracts/examples/` (golden CDM JSON)
- `system/architecture.model.json`
- `system/runtime-topology.md`
- `system/messaging-subject-map.md`
- `generation/generation-hook.md`
- `generation/runtime-overrides/cdm-service/` (source of the new service)
- `tests/smoke/README.md`

Not lossless through CDM, by design (details in `contracts/cdm-mapping.md` section 12):

- TraderX trade state `Settled`: CDM records `Executed` because TraderX has no settlement event, so
  `New`, `Processing` and `Settled` cannot be told apart on the way back.
- Trade and position `updated` timestamps: row bookkeeping, with no CDM field.
- Person `department` and `photoUrl`: kept exactly, but as TraderX-scheme identifiers, because CDM
  has no such concepts.

Runs on Linux and macOS with Docker and `docker compose` only, like state 009. The generated snapshot
branch `code/generated-state-017-cdm-lifecycle-mapping` is defined in the catalog. Publishing it, with
GHCR images, comes with the upstream PR.
