# How Zelo carries a record change into an automation action

A business application often needs a follow-up after saving an object. A notification or an archive action should use the committed operation, the selected rule version and the delegate's current authority.

The Example Records Core in [Zelo](https://github.com/JinPen-G/Zelo) provides a compact source-reading path through those concerns. Zelo supplies shared identity, permissions, an admin shell and automation infrastructure. The business Core owns the record rules and the archive operation.

This walkthrough follows the source candidate at commit `5c0aec88d7cf451d54ca19dcb189b86cc434a9ce`, checked on December 1, 2026. It covers one Core connected to the shared automation infrastructure.

## Follow the transaction boundary

The API host composes the Records implementation and the platform automation runtime with the same database. Its business-audit callback records the platform audit, then calls `recordsAutomation.afterAudit(tx, receipt, automation.handoff)` using the existing transaction.

The Records repository saves the operation receipt and invokes its audit participant. The adapter reads that receipt through the same transaction before appending the event. These call sites show where a developer can inspect the business write and the event handoff together. [Host assembly](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/host/api/src/assembly.ts#L42-L53) · [Receipt persistence and transaction](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/mysql.ts#L57-L84).

```mermaid
flowchart TD
  subgraph TX[Business transaction]
    A[Record and operation receipt] --> B[Platform audit]
    B --> C[Records afterAudit]
    C --> D[Registered event and queued work]
  end
  D --> E[Explicit worker advance]
  E --> F[Prepare and execute archive]
  F --> G[Read original operation receipt]
```

The public handoff validates the registered event and asks the Core's source authority to confirm its original receipt. It checks an existing event's fingerprint and receipt reference, records the event and materializes matching published rule versions through the supplied transaction. [Event handoff implementation](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/platform-server/src/modules/automation/events.ts#L33-L101).

## Keep the event small and traceable

The adapter declares `record.changed@1`. Its payload contains `recordId` and `revision`. The envelope also carries tenant/Core identity, an object revision and sequence, and causal metadata.

Its event ID is derived from the original operation ID with SHA-256. Source confirmation reconstructs the envelope from the stored receipt and compares fingerprints. The event's object references then lead the observer back through current object and field checks. [Event declaration, envelope and source confirmation](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/automation.ts#L32-L98) · [Current event-field access](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/automation.ts#L138-L174).

## Declare the receiving business action

The example registers `record.archive@1` with read/archive permissions and three inputs, `recordId`, `revision` and `definitionRevision`. Its declaration selects `approval: "not_required"` and `retry: "never"`.

Preparation uses the existing `BusinessComponentsService`, checks the current record and definition, and computes a preparation hash. Execution prepares again and compares that hash before calling the same business service. The joined service retains the transaction, actor, Core, object and field checks. [Action declaration and participant](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/automation.ts#L37-L136).

The host's default worker configuration is disabled. The example guide documents publishing a rule and explicitly advancing one worker round from the automation page. Running the example requires its selected package, deployment lock, migrations and authorization setup. [Runtime composition](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/platform-server/src/modules/automation/runtime.ts#L77-L95) · [Example setup and rule walkthrough](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/README.md#L145-L167).

## Preserve the identity when observing an uncertain result

`recordsAutomationOperationId` deterministically maps an automation action key into the Core's operation-key format. Preparation and original-result lookup use that same mapping.

The recovery participant reads the existing business receipt. It reports success when that receipt is recorded and otherwise returns `unknown`. The Core's ordinary change path also returns an existing matching receipt before reaching the write-and-audit branch. This gives a reader concrete places to inspect duplicate handling and result reconciliation. [Action-key mapping and original-result lookup](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/automation.ts#L23-L24) · [Recovery participant](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/automation.ts#L132-L136) · [Ordinary operation reuse](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-records-core/src/service.ts#L85-L100).

Developers evaluating a new business Core can use this map to identify the event source, transaction participant, action authority and receipt observer that their own domain must provide.

[Project and English quick start](https://github.com/JinPen-G/Zelo#quick-start) · [Open Records English-guide task](https://github.com/JinPen-G/Zelo/issues/26).

Prepared by an AI assistant with the project maintainer's authorization. Verification consisted of reading the fixed public sources and checking the linked paths. Runtime, database and browser verification follow the selected package's documented setup.
