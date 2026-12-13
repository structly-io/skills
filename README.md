# Structly Skills

Agent Skills for authoring API specifications from application code and syncing Structly Catalog records.

## Installing

Requires Node.js 22.20 or later and Git. Install with the pinned [skills CLI](https://github.com/vercel-labs/skills):

```sh
DISABLE_TELEMETRY=1 npx --yes skills@1.7.4 add https://github.com/structly-io/skills/tree/skills-v0.4.1 \
  --skill structly \
  --skill structly-sync \
  --skill structly-sync-repository \
  --skill structly-sync-service \
  --skill structly-sync-endpoint \
  --skill structly-sync-host \
  --skill structly-sync-network-access \
  --skill structly-sync-database \
  --skill structly-sync-queue \
  --skill structly-sync-system \
  --skill structly-sync-workflow \
  --agent codex claude-code --global
```

The command requires the `skills-v0.4.1` tag to be published in this repository. It disables telemetry and remote security scan requests.

Start a new agent session after installation. Default global locations are:

| Agent | Skill directory | Explicit invocation |
| --- | --- | --- |
| Codex | `~/.agents/skills/<skill>` | `$structly`, `$structly-sync` |
| Claude Code | `~/.claude/skills/<skill>` | `/structly`, `/structly-sync` |

The installer may use a shared directory and agent-specific symlinks. Check its installation summary if you use custom agent paths.
For project installation, run the same command from your project without `--global`. Each skill is installed under `.agents/skills/<skill>` and `.claude/skills/<skill>`.

## Skills

Agents select skills when a request matches their description. You can also invoke a skill explicitly.

| Skill | Useful for |
| --- | --- |
| [structly](structly/SKILL.md) | Authoring and updating OpenAPI 3.2.1, AsyncAPI 3.1.0, and Arazzo 1.1.0 documents from local application code; declaring and registering documents; querying, creating, updating, and grouping Hosts with `stly` |
| [structly-sync](structly-sync/SKILL.md) | Syncing every supported Catalog for one Organization in one pass, including a periodic sync |
| [structly-sync-repository](structly-sync-repository/SKILL.md) | Syncing the Repository Catalog, including AsyncAPI and Arazzo source |
| [structly-sync-service](structly-sync-service/SKILL.md) | Syncing the Service Catalog |
| [structly-sync-endpoint](structly-sync-endpoint/SKILL.md) | Syncing the Endpoint Catalog by importing OpenAPI |
| [structly-sync-host](structly-sync-host/SKILL.md) | Syncing the Host Catalog, including the apex parent and `uses-host` |
| [structly-sync-network-access](structly-sync-network-access/SKILL.md) | Syncing Network Peers and Access Entries for recorded firewall access and vendor IP registrations |
| [structly-sync-database](structly-sync-database/SKILL.md) | Syncing the Database Catalog and the structures for its engine |
| [structly-sync-queue](structly-sync-queue/SKILL.md) | Syncing the Queue Catalog |
| [structly-sync-system](structly-sync-system/SKILL.md) | Syncing the System Catalog |
| [structly-sync-workflow](structly-sync-workflow/SKILL.md) | Syncing the Workflow Catalog |

For example:

> Write an OpenAPI document for this app. Inspect the entire app and reflect its current code behavior.

The skill uses `docs/openapi.yml`, `docs/asyncapi.yml`, and `docs/arazzo.yml` within the target app unless you specify another path.
It creates only the document types that have corresponding APIs, events, or workflows, and reports missing information rather than inventing values.
Document authoring does not require `stly` or a Structly login.

For Structly registration, the skill declares document paths in the Git root's `structly.yaml`, checks the Repository, and presents a batch dry-run plan for approval before registering documents.
OpenAPI Catalog import is proposed separately. Host operations follow the [Host management guidance](structly/references/hosts.md).
A sync of every Catalog follows [structly-sync](structly-sync/SKILL.md). A sync of one Catalog follows that Catalog's skill in the table. The Organization is whichever Organization the user is syncing. Install the sync skills together so each one can read the shared write rules.
See the [authoring references](structly/references/README.md) and [stly guidance](structly/references/stly.md) for details.

## Updating

Reinstall using a newly published, pinned tag in the installation command. The installer replaces the installed skill; back up local edits first.
Keep persistent custom instructions outside the installation directory, in project instructions or a separate skill.
Do not use `--all` to update unrelated skills or agents.

## Removing

Back up local edits, then remove a skill by its name. Repeat for each sync skill you installed:

```sh
DISABLE_TELEMETRY=1 npx --yes skills@1.7.4 remove structly --agent codex claude-code --global
```

For a project installation, run from that project without `--global`. Check the installer output for remaining references to shared files.
This does not remove the `stly` executable, login credentials, or other skills.

## Version and compatibility

Skills are versioned independently of `stly`. [version.json](version.json) records the skill version, specification versions, installer version, and local CLI checks.
`release.json` records the source commit and SHA-256 hashes of the published files.
Catalog operations discover available commands through the installed CLI's help and schema. Local CLI checks do not establish compatibility with a live server; no server integration version range is guaranteed.
