---
name: structly-sync-endpoint
description: Use this skill to sync or refresh the Structly Endpoint Catalog for one Organization by importing OpenAPI, including document call settings. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Endpoint Catalog

Sync only the Endpoint Catalog. OpenAPI import is this sync.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Each Git repository that holds documents has one `structly.yaml` at that repository's root. Follow the [stly guide](../structly/references/stly.md) for path rules and for how `--approve-all` treats deletion candidates. Declare a document only from the repository that contains the file. Do not point a manifest at a file outside its repository.

Identify the Repository from `git remote` and `stly repositories list`, then `stly spec-documents list --repository <id>` and `spec-documents get`. A `--q` substring does not identify a document.

Registration approval does not approve import. For each OpenAPI document, run the plan from that repository. Pass `--manifest` when the current directory is outside that repository. Prefer the manifest path entry. When you pass a document ID and `--file`, the CLI selects the manifest entry by the path stored on the document, not by a relocated copy.

Pass `--service` with the Service id from `structly-sync-service`. When that Service is not recorded, defer import and propose `structly-sync-service` for separate approval. Do not pass `--create-service` for a Service this sync already recorded.

Show the plan, including deletion candidates. Get approval for creates and updates as the stly guide describes. Ask separately about each deprecation or deletion. Use explicit change IDs for partial approval. Run `import` only for approved changes with the same manifest, file, Service selection and plan token. Verify imported operations and their Service links.

For an HTTP route that no imported operation represents, compare it with `stly endpoints list` and record it with `endpoints create` or `endpoints update`. When an OpenAPI document is the authority for an Endpoint, edit that document and import it again. `sourced-from` on an Endpoint is created by import. Do not add it with `relations update`. Include deletion candidates still undecided in the report.
