---
name: structly-sync-repository
description: Use this skill to sync or refresh the Structly Repository Catalog for one Organization, including AsyncAPI and Arazzo source refresh. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Repository Catalog

Sync only the Repository Catalog. Spec documents belong to this Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Match each in-scope Git remote to `stly repositories list`, as the [stly guide](../structly/references/stly.md) describes. When no Repository matches, ask before `repositories create`. Update a changed name, summary, or description with `repositories edit` or `repositories update` and the ETag from `repositories get`.

Register declared spec documents from that repository's root `structly.yaml`. Review the entire registration dry run, skip already bound entries and verify each outcome and manifest binding before relying on its ID. Registration does not approve OpenAPI import. Endpoint sync is `structly-sync-endpoint`.

## AsyncAPI and Arazzo source

Refresh stored source with `spec-documents get`, then `spec-documents update` using that document's ETag. The body replaces `kind`, `name`, `path`, `summary`, `description`, and `content` together. Keep `kind` and `path` unless the file moved inside the same repository. `content` is the file text and at most 1 MiB of UTF-8.

Run the update in the Git repository that contains the file. Its `path` is relative to that repository's root `structly.yaml`. The CLI rejects a path that leaves that directory, contains a symlink, or names a file that lives in another repository. Leave `sourceDescriptions` URLs as the file declares them.

Do not run `import-plan` or `import` on AsyncAPI or Arazzo. Import accepts OpenAPI only. Refreshing this source does not create Queue topics or Workflows.
