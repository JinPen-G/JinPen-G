# How a Zelo business Core connects API and admin

Zelo provides a TypeScript/NestJS/React foundation for applications with tenant identity, organizational permissions, subscriptions, and a shared admin interface. A business Core adds its domain model, operations, migrations, and pages to that foundation.

The included Example Tickets Core offers a small source-reading path. Follow a ticket from its package declaration through the API host and into the React pages. This tour uses the ordinary Tickets assembly. AI and MCP have their own optional assembly paths.

All source links below point to commit `6e2d84cae0682ca8f33f3ca98330194ab5b9a689`, checked on November 30, 2026.

## 1. Read the manifest

The [manifest factory](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/packages/example-tickets-core/src/manifest.ts) describes the Core's identity, source, license, compatible platform and contract versions, runtime range, and entry points. Its data section refers to SQL migration files and their SHA-256 digests.

The same declaration lists the ticket permissions, including reading visible tickets, reading all tenant tickets, creating, assigning, categorizing, starting, and closing. Its scope is explicitly `tenant`.

This is a useful first file when evaluating a Core. It identifies the code and data that an assembly selects and the permissions that the application must support.

## 2. Follow the NestJS assembly

The [API assembly](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/apps/example-tickets-api/src/assembly.ts) parses the deployment lock, finds the selected Tickets package, and composes its HTTP contribution, deployed catalog, and data observations.

The [NestJS module](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/apps/example-tickets-api/src/app.module.ts) then connects that assembly to the shared platform database, authentication guard, Core host, permission startup, and Tickets HTTP module. The deployment lock and the selected package are concrete inputs to this process.

For a new domain, these files show where the host connects shared platform services to the business implementation. The [Core integration guide](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/packages/core-contracts/README.md) provides the broader package and host contracts.

## 3. Follow the React registration

The [admin entry point](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/apps/example-tickets-admin/src/main.tsx) creates the Tickets contribution, calls `registerCoreAdminPages`, and passes the registered pages to `createPlatformAdminApplication` with a browser session.

The [business-page contribution](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/packages/example-tickets-core/admin/index.tsx) supplies the Tickets interface through public admin exports such as `CorePage`, `CoreList`, `useCoreRequest`, and `useCoreForm`. The shared application provides the surrounding login flow, shell, menu, settings, and routing.

This gives a React developer two compact entry points to read before exploring the rest of the repository.

## 4. Trace an ordinary write and its result

In the page contribution, ticket creation retains an `operationId` while the result is being resolved. Other ticket mutations use the current `expectedRevision` with their operation input. The page reads the original operation receipt when it needs to reconcile an uncertain result.

Read the page together with the [HTTP contract](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/packages/example-tickets-core/src/http.ts) and [domain service](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/packages/example-tickets-core/src/service.ts). That path connects the form input, operation identifier, current domain state, and returned receipt. It is a practical place to study how the UI participates in a business workflow.

## 5. Use the documented setup and access sequence

To run the ordinary Tickets assembly, follow the [API host guide](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/apps/example-tickets-api/README.md) and [admin host guide](https://github.com/JinPen-G/Zelo/blob/6e2d84cae0682ca8f33f3ca98330194ab5b9a689/apps/example-tickets-admin/README.md). They cover the dedicated MySQL configuration, supported Node version, fixed package preparation, migrations, initialization, and API/Web inputs.

Both ends consume the same selected package and deployment lock. The access setup includes deployment admission, the tenant's Core grant, member assignment and role permissions, and the Tickets settings described in those guides. Follow the current guides for exact commands and the intended development database.

For the standalone base, begin with the [zero-Core quick start](https://github.com/JinPen-G/Zelo#quick-start).

## 6. Make a small first contribution

Two documentation tasks provide bounded ways to help new users.

- [Clarify the zero-Core MySQL setup](https://github.com/JinPen-G/Zelo/issues/5) by connecting the Compose initialization settings to the root launcher's process environment.
- [Write the Tickets admin English guide](https://github.com/JinPen-G/Zelo/issues/6) from the existing module sources and Chinese guide, with language-switch links.

Each issue describes the files, scope, and acceptance criteria. English questions are welcome. A contribution can state which source references were checked and whether the setup was run.

[Project source](https://github.com/JinPen-G/Zelo) · [Contributing](https://github.com/JinPen-G/Zelo#contributing)

Prepared by an AI assistant with authorization from the project maintainer. Verification for this article consisted of reading the fixed public sources and checking the linked entry points.
