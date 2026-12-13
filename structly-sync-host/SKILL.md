---
name: structly-sync-host
description: Use this skill to sync or refresh the Structly Host Catalog for one Organization, including owned domains, the apex parent, and Service uses-host links. For every Catalog in one pass, use the structly-sync skill. For an inventory or a single Host edit outside a sync, use the structly skill.
---

# Sync the Host Catalog

Sync only the Host Catalog. Host Groups belong to this Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Follow the [Host guide](../structly/references/hosts.md) for identity, ETags, and `member-of` updates.

Collect DNS hostnames from OpenAPI `servers[].url`, from document and Endpoint `call-metadata` `base_urls`, and from the application's configured public origins. Keep the hostname and drop the scheme and port. Record a numeric IP as an IP Host. Re-collect on every sync. Group the DNS names by the owned domain they belong to.

Propose each domain registration, Host creation and Relation change for approval before executing it. Confirm ownership from existing records or the user. For external names, reuse verified Hosts or report unresolved names without registering an owned domain.

For each owned domain, use this order. Registering an owned domain does not create a parent.

1. Check `stly owned-domains list`. Add a missing, confirmed owned domain with `stly owned-domains add <domain>`. An external hostname alone does not establish ownership.
2. Create the apex Host whose name is that domain when `hosts list` and `hosts get` show it is missing. Leave a new apex at the root. Report an existing apex parent for review without removing it.
3. Create missing subdomain Hosts. Inspect existing parents and group membership before proposing placement.
4. Preserve existing parents, including manual and numbered Host Groups. Keep existing root placements and report unparented subdomains for review. For a new subdomain, reuse an eligible intermediate parent under the Host guide, otherwise propose the apex Host. Do not reorganize siblings during sync. Report conflicting or multiple parents and defer placement. Exclude moves from routine sync. For an explicitly requested move, obtain separate approval of the old and new parents before removal and addition in one conditional batch.
5. Link each Service to the Hosts it calls with `uses-host`. Derive the link from that Service's documents, Endpoint call settings, and configured origins. When the Service is missing, defer the link and propose `structly-sync-service` for separate approval. Resolve a known Service handle with `stly services list --handle <handle>`. If no handle is available, page `services list` and compare exact Service names. When several match, ask. Confirm with `services get`. The source is the Service. Read the ETag with `stly relations get service <id>`, then update:

```sh
stly relations update service <service_id> --server <verified-origin> --auth-mode <user|agent> --if-match '<etag>' --input uses-host.json
```

```json
{"changes":[{"op":"add","relation":{"type":"uses-host","target":{"type":"host","id":"<host id>"}}}]}
```

Add only a missing link. Leave other `uses-host` links in place unless the user asked to remove them.

6. For every subdomain Host, page `stly relations list --source-type host --source-id <id> --relation-type member-of`. Compare the result with the preserved placement or approved new parent. Report unexpected changes without automatic reparenting.

Create each IP Host, including loopback, on its own when it is missing. Do not add `member-of` from an IP Host to a domain Host. Use `uses-host` for Services that call an IP Host. Optional Access Entry references use `host_id` separately in Network Access. Do not stop after the owned-domain command.

A later hostname plan may propose Hosts and `uses-host` links. Preserve these placement rules even when that plan exists. Check `stly hosts --help` before assuming a plan command is installed. Include the parent checks in the report.
