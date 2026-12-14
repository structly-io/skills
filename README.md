# Structly Skills

Agent Skills for writing OpenAPI, AsyncAPI, and Arazzo specifications and syncing the Structly Catalog.

## Installing

Run from your project with Node.js 22.20 or later and Git installed.

```sh
npx skills add https://github.com/structly-io/skills
```

Choose your agent in the installer, then start a new session. For Catalog sync, install all Structly skills together so the shared reference is available.

## Skills

| Skill | Useful for |
| --- | --- |
| [structly](structly/SKILL.md) | Writing and registering API specifications and managing Hosts |
| [structly-sync](structly-sync/SKILL.md) | Syncing all Catalogs for one Organization |
| [structly-sync-repository](structly-sync-repository/SKILL.md) | Syncing repositories and refreshing AsyncAPI and Arazzo documents |
| [structly-sync-service](structly-sync-service/SKILL.md) | Syncing services and their repository relationships |
| [structly-sync-endpoint](structly-sync-endpoint/SKILL.md) | Importing OpenAPI operations into the Endpoint Catalog |
| [structly-sync-host](structly-sync-host/SKILL.md) | Syncing hosts, parent domains, and service relationships |
| [structly-sync-network-access](structly-sync-network-access/SKILL.md) | Syncing network peers and access entries |
| [structly-sync-database](structly-sync-database/SKILL.md) | Syncing databases and their structures |
| [structly-sync-queue](structly-sync-queue/SKILL.md) | Syncing queues and the services that use them |
| [structly-sync-system](structly-sync-system/SKILL.md) | Syncing systems and their service and database relationships |
| [structly-sync-workflow](structly-sync-workflow/SKILL.md) | Syncing workflows and their endpoint and workflow calls |

Example prompt: “Write an OpenAPI document for this app.”
