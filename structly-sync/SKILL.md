---
name: structly-sync
description: Use this skill to sync or refresh every supported Structly Catalog for one Organization in one pass, including a periodic Catalog sync. When the user names a single Catalog, use that Catalog's sync skill instead.
---

# Sync every Catalog

Follow this skill when the user asks to sync or refresh every Catalog, or to run a periodic sync. When they name one Catalog, follow that Catalog's skill.

Before Catalog access, apply the [Organization and write rules](references/writes.md).

Follow these skills in order. Each skill owns its procedure.

1. `structly-sync-repository`. Spec documents belong to a Repository.
2. `structly-sync-service`, including `implemented-in`. OpenAPI import selects this Service.
3. `structly-sync-endpoint`, which updates Endpoints and document call settings.
4. `structly-sync-host`, including the apex parent and Service `uses-host` links. Hostnames come from the documents and Endpoints just imported.
5. `structly-sync-network-access`. An Access Entry can reference a fixed IP Host recorded above.
6. `structly-sync-database`. `used-by-service` targets the Service.
7. `structly-sync-queue`. `usage-service` targets the Service.
8. `structly-sync-system`. A System groups Services and Databases recorded above.
9. `structly-sync-workflow`. A step calls an Endpoint recorded above.

## Partial results

Treat the order as a dependency guide. If a step fails, lacks approval or cannot be verified, defer only the operations needing that result. For example, a failed Endpoint import blocks a Workflow step that needs a new Endpoint. An independent Database can still be checked. Reuse existing dependencies only after verifying them. Resume from fresh reads and skip completed changes. An unverified Organization or changed connection stops the entire run.

## Report

Include the Organization ID you verified and, for each product Catalog, what was created, updated, unchanged, skipped because the application has no such asset, failed, blocked by a dependency, or left for approval. Include manifest paths, OpenAPI deletion candidates still undecided, Host parent checks, and relation checks. Quote only Catalog IDs resolved in this session.
