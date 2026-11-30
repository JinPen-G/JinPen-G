# Tracing one business change through Zelo OS

A support team wants to classify an open ticket as `support` or `maintenance`. In a multi-tenant application, that small change touches the API contract, current permissions, persistence, the form, and any approval prepared from the old ticket facts.

This guide follows the Example Tickets Core source candidate at [5c0aec88](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/README.md#development-example). Its README identifies the candidate as `0.3.0` and separately documents the published `0.1.4` example. Use the version and deployment instructions belonging to the package you select.

[Zelo OS](https://github.com/JinPen-G/Zelo) supplies shared authentication, organizational RBAC, subscriptions, and an admin shell. An independent business Core owns its domain rules and migrations. This ticket change shows where those responsibilities meet.

## Start with the input and stored shape

`TicketCategorySchema` defines the two category values. A stored ticket's category is nullable and optional. Those states have different meanings. An older receipt can omit the field, while `null` represents an explicitly unclassified ticket in the new structure. Preserving that distinction keeps a historical snapshot faithful to the operation that created it.

`CategorizeTicketSchema` carries `operationId`, `ticketId`, `expectedRevision`, and the selected nullable category. Follow that schema through the consumers before changing the form. [Domain contracts](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/src/contracts.ts).

## Follow the authoritative operation

`TicketsService.categorize` parses the input and enters the existing `change` path. It reads the visible ticket, checks the expected revision, requires the ticket to be open, and updates it through the repository. The same service path produces the operation receipt.

The permission is the exact `example-tickets:ticket:categorize` action. The host also supplies the current principal, Core access, and member scope. A dropdown's visibility is one consumer of those decisions. The service remains responsible for the business operation. [Business service](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/src/service.ts) · [Host and permission integration](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/README.md).

## Keep the migration inside the Core

The additional migration adds a nullable `category` column to `example_tickets`. The guide retains the prior migration bytes and records the new migration in the selected package's data plan. It also describes the ordinary and optional MCP migration chains separately.

API and Web are assembled from the same selected package and deployment lock. Preparing that package, applying its approved migration, and verifying its physical data are separate steps in the documented host workflow. [Category migration](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/migrations/003-ticket-category.sql) · [Core packaging and deployment](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/core-contracts/README.md).

## Trace the form back to the same operation

The React detail page uses `useCoreRequest`, `useCoreForm`, and the shared `SaveButton`. Its form represents the empty choice as `unclassified`, converts that value to `null`, and calls the registered `categorize` operation. The category editor uses the exact permission and the ticket's current state.

The page also keeps the original operation identity while handling a failed or uncertain response. A developer can follow the reconciliation action to the original receipt before proposing another write. [Detail page and operation handling](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/admin/index.tsx).

## Include prepared AI work in the change map

AI Native and MCP are optional. If the selected host includes the Tickets AI example, category is part of the ticket facts used during preparation. Changing it advances the revision and fact digest. The documented execution path checks those facts again, so an approval prepared for an earlier revision must be reviewed against the current operation state.

The Core's ordinary service and current authorization still handle execution. Historical inputs and receipts keep their original fields and operation identities. [AI integration and debugging](https://github.com/JinPen-G/Zelo/blob/5c0aec88d7cf451d54ca19dcb189b86cc434a9ce/packages/example-tickets-core/examples/ai-integration/README.md).

## Use the map for a bounded contribution

A review can now trace one field through its schema, permission, service, migration, HTTP contract, form, and optional approval consumer. Record which files and links you checked, and describe any runtime verification you actually performed.

For a documentation starting point, the maintainer has two open tasks covering [dedicated MySQL setup](https://github.com/JinPen-G/Zelo/issues/5) and [an English Tickets admin guide](https://github.com/JinPen-G/Zelo/issues/6). English questions are welcome on those issues.

Prepared with AI assistance from the fixed public source linked above. This walkthrough was checked by reading the referenced source and documentation.
