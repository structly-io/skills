# Managing Hosts with stly

## Identify the target and inspect its inventory

Check `stly version`, `stly hosts --help`, `stly host-groups --help`, `stly relations --help`, and `stly schema <command path>` for supported commands and inputs. Use the same server and authentication mode for all reads and writes. In User mode, find the requested organization's handle and ID with `stly org list --auth-mode user` and compare the ID with `current_organization_id` from `stly user get --auth-mode user`. If a switch is needed, run `stly org select <id> --auth-mode user`, verify the ID again, and tell the user about the change. In Agent mode, verify that the credential belongs to the target organization.

Read all results from `stly hosts list` and `stly host-groups list`, including every page when paginating. Reconstruct the hierarchy from `stly relations list --relation-type member-of`. Read every page and pass the first page's `graph_revision` with `--graph-revision` on later pages. Each Relation's source is the child Host or Host Group, and its target is the parent. Use `stly owned-domains list` to count Hosts whose names equal an owned domain or end with it at a dot boundary. Count fixed IP addresses separately.

For inventory requests, summarize kinds, usage status, and existing parents. `hosts list --unreferenced true` checks linked Services and name matches against Endpoints, OpenAPI documents, Databases, and Kafka Clusters. Check Repository references with `stly hosts references <id>`. The unreferenced result is independent of stored `usage_status`. Inventory and tree previews are read-only. For requests to create, update, or group Catalog entries, apply the requested changes and verify them.

## Create or update a Host

- **Create.** Compare the exact requested FQDN or fixed IPv4 or IPv6 address used for direct connections. Lowercase FQDNs, remove the trailing dot, and normalize numeric IP notation. A partial `--q` search alone cannot establish identity. Reuse an existing match's ID and current state. For a new Host, run `stly hosts create --input <file>`. Supply the required `name` and any known `purpose`, `owner_note`, and `usage_status`. The server determines `kind`. Then set the parent as described in [Set or move a parent](#set-or-move-a-parent).
- **Place.** Apply the domain boundaries below even to an explicitly named parent. Reuse a numbered group when its name, domain, and environment match. For example, place `cache-03.dev.example.com` with its 01 and 02 siblings. Otherwise, find the nearest existing eligible parent. Leave a root item without a `member-of` Relation. Otherwise, give it exactly one `member-of` Relation whose target is the actual parent Host or Host Group. A single Host creation does not authorize moving other Hosts.
- **Update.** Fetch the current Host and ETag with `stly hosts get <id>`. The command `stly hosts update <id> --if-match '<etag>' --input <file>` performs a full PUT. Include `purpose`, `owner_note`, and `usage_status`, replacing only the requested values. The body has no parent; the server rejects a `parent` field with 400. Change the parent only through Relations. Usage status accepts `unknown`, `in_use`, and `unused`. Preserve existing notes verbatim. Name and kind are outside this update contract. Do not delete and recreate a Host to rename it.

## Set or move a parent

A parent is a `member-of` Relation from the child (`host` or `host-group`) to one Host or Host Group.

1. Find the current parent with `stly relations list --source-type <host|host-group> --source-id <id> --relation-type member-of`.
2. Get the Relation ETag with `stly relations get <host|host-group> <id>`.
3. Run `stly relations update <host|host-group> <id> --if-match '<etag>' --input <file>`. To move an item, remove the old Relation and add the new one in the same batch:

```json
{"changes":[{"op":"remove","id":"<old Relation ID>"},{"op":"add","relation":{"type":"member-of","target":{"type":"host-group","id":"<parent ID>"}}}]}
```

Use `stly relations validate` with the same arguments to check a batch without saving it. The server rejects cycles (`cycle`) and paths deeper than 32 levels (`depth_limit`). After a 412 response, read the current Relations again before retrying.

## Domain hierarchies and numbered groups

Exclude **every Internet top-level domain (TLD)**, including generic, country-code, and internationalized TLDs. Trim leading and trailing dots, normalize case, and compare internationalized names in IDNA ASCII form. Consult the [IANA root zone TLD list](https://data.iana.org/TLD/tlds-alpha-by-domain.txt).

- Always skip single-label roots, including when the list is unavailable or a TLD was recently added. Examples include `.APP`, `kr.`, and the internationalized TLD `xn--3e0b707e`.
- Skip compound public suffixes at every level. For `api.example.co.kr`, start at `example.co.kr` and never create a `co.kr` group. Check owned domain and public suffix boundaries before grouping.
- Inspect the **entire proposed path** before creating, renaming, or moving an item. Exclude paths through a TLD or public suffix even when reusing a group. If there is no eligible parent, use the root or an existing purpose-specific group.

1. Map each in-scope Host ID to its original and desired parent. Follow verified organizational boundaries for internal namespaces. Leave uncertain parents unresolved. Reuse a registered Host at the same path as a parent Host. Create Host Groups only for necessary intermediate branches. Keep IP addresses and out-of-scope manual classifications in place.
2. Create a numbered group when at least two siblings share a parent and domain and differ only in a trailing hyphen and digits in the leftmost label. For example, group `cache-01.dev.example.com` and `cache-02.dev.example.com` under `cache.dev.example.com`. Preserve environment prefixes and digits elsewhere in names. Check the existing group's position and members when adding members or rerunning.
3. Create parents first with `stly host-groups create --input <file>`. Supply `name`, then link the group to its own parent with a `member-of` Relation. Group names are unique within an organization. Reuse a group only if its name and intended position match. Report same-name groups in other positions and conflicts with manual parents separately. Check for cycles and respect the maximum depth of 32.
4. Move only Hosts whose parent differs, using a fresh Relation read and a conditional `stly relations update`. After an ETag conflict or lost response, read the current state first. Skip completed changes and defer conflicting concurrent edits. If group creation has an uncertain outcome, compare the name and parent before continuing.

Dismantling existing public suffix groups requires a separate request. When requested, identify destinations for direct Hosts and child groups, move them, and delete a group only after a fresh read confirms it is empty.

After creating or updating a Host, verify the ID and requested fields with a detail read, and verify the parent with a `member-of` Relation list. After a batch, reread both lists and the `member-of` Relations, and compare every planned ID and parent. Check existing Host context and out-of-scope relationships. Report counts for created, moved, already matching, and deferred items with representative paths.
