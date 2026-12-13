---
name: structly-sync-system
description: Use this skill to sync or refresh the Structly System Catalog for one Organization, including contains links to Services and Databases. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the System Catalog

Sync only the System Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Record a System when the application groups Services and Databases as one system. Check the handle and exact name with `stly systems list` and `systems get`. Include handle and name on create. Compare current `contains` targets before proposing changes. When one System contains another, record the contained System first. `contains` runs from the System to a System, Service, or Database: `stly relations update system <id>`. When a Service or Database to link is missing, propose `structly-sync-service` or `structly-sync-database` for separate approval. Defer a missing or cyclic dependency. Verify the direct links and compare `systems components` with the intended composition after the change.
