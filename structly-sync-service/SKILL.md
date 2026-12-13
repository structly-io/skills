---
name: structly-sync-service
description: Use this skill to sync or refresh the Structly Service Catalog for one Organization, including the implemented-in link to a Repository. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Service Catalog

Sync only the Service Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Treat each application that exposes an interface as a Service. Look up a known handle with `stly services list --handle <handle>`. Otherwise compare exact names across pages. Confirm identity with `services get` and the source repository. For a new Service, propose both handle and name. Resolve conflicts before any create or update. Link it to the Repository that contains its code with `implemented-in`: `stly relations update service <id>` adds a target of type `repository`. Verify the link against the Repository ID. If the Repository is missing, defer the link and propose `structly-sync-repository` for the unresolved Repository.

`structly-sync-endpoint` selects this Service by id and stores `provided-by`. `uses-host` is `structly-sync-host`.
