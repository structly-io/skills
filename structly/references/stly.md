# Using stly with the Catalog

## Check the CLI and connection

Discover features with `stly version`, `stly --help`, and `stly cli search`. Inspect inputs, authentication, and conditional headers with `stly schema <command path>`. Batch registration requires `spec-documents register` to support `--all`, `--manifest`, and `--dry-run`. If the CLI or a required feature is unavailable, suggest installation or an update and stop registration.

Verify the server, Organization, and authentication mode. Document authoring alone does not authorize login. In Agent mode, `auth status` may confirm only that a token exists locally. After an authentication failure, do not switch between User and Agent credentials on your own or print raw credentials.

## Identify the Repository and declare documents

- Find the root with `git rev-parse --show-toplevel`. Compare `git remote -v` with Git URLs from `stly repositories list`, checking all necessary pages. Use the matching Repository's ID as `repository_id`. If URL variations, multiple remotes, duplicate candidates, or no match leave the choice uncertain, ask the user. Name similarity is insufficient. Obtain approval before creating a Repository.
- If the existing `structly.yaml` specifies a different Repository, server, or Organization, confirm with the user before changing it. Check accessible registered documents for duplicate `info.title` values and report any limits on visibility. Names must be 1–200 characters after trimming leading and trailing ASCII spaces and unique within the Repository regardless of case.
- Put the manifest at the Git root. Each `path` is relative to the manifest directory and points to an actual generated document. The source must be a regular file within that directory, distinct from the manifest, with no symlink in its path. Ask about the location if the Git root cannot be determined.

```yaml
version: 1
repository_id: 3Def45UvW8r
documents:
  - path: services/orders/docs/openapi.yml
  - path: services/orders/docs/asyncapi.yml
  - path: services/orders/docs/arazzo.yml
```

Replace the example ID with the verified Repository ID. AsyncAPI and Arazzo require a Repository. Only OpenAPI supports standalone registration. Append unique paths to an existing manifest and preserve connection details, IDs, registration keys, and comments. Confirm before changing an existing Repository binding.

Let stly assign `document_id` and `registration_key`. Only when every entry lacks both identifiers may you omit `server` and `organization_id`. The stly preflight fills these from the current connection. Omit document kind from declarations and keep `service_id` and `endpoints` out of AsyncAPI and Arazzo entries.

## Register a batch with one approval

Use the same explicit server, Organization, and manifest for the plan and execution. Show the files, code evidence, manifest changes, draft status, and outstanding checks alongside the plan. Identify previously unregistered entries already in the manifest, since approval covers the entire batch. A dry run prints the sequence without HTTP, configuration, credential, or file access. It cannot validate the manifest, connection, permissions, server acceptance, or persistence.

```sh
stly spec-documents register --all --manifest structly.yaml --dry-run
# Run after the user approves the entire plan.
stly spec-documents register --all --manifest structly.yaml
```

- Apply the same explicit connection options during execution. Do not combine `--all` with file arguments, `--file`, `--name`, `--repository`, `--summary`, `--description`, or `--input`. The manifest selects the Repository.
- stly saves registration keys first. After each successful registration, `bind` merges the `document_id` into the manifest. Preserve keys and never infer IDs. If concurrent file changes leave a `.new` file, compare it with the original and reconcile the changes before replacing anything.
- Each source must be UTF-8, at most 1 MiB, and a single JSON or YAML mapping with a string version. The server determines the kind from exactly one of `openapi`, `asyncapi`, and `arazzo`, and the name from `info.title`. Successful registration does not establish specification validity, reference resolution, or synchronization support.
- Read JSON from stdout and stderr together with the exit code. Report each document's `path`, `kind`, `document_id`, and `outcome` (`created`, `existing`, `rejected`, or `unknown`). On failure, kind and ID may be null. The batch continues after individual failures and exits unsuccessfully if any document fails. Do not report success for documents without results after a preflight failure or interruption.
- On partial failure, inspect the local manifest, any `.new` file, and server state. Repeating the same command with preserved registration keys skips bound entries and registers the rest idempotently. Check before resending. If approved inputs, target, or scope change, present the revised plan for approval.

## OpenAPI Catalog synchronization and other writes

After storing the source, propose `import-plan` separately. Registration approval covers registration only. Planning uses HTTP but does not save changes. Review `applicable`, errors, warnings, candidates, and change IDs. Run `import` with the same plan token. `--approve` lists change IDs. `--approve-all` approves create and update IDs in that token and excludes deletion-candidate IDs (`op:{operationId}:deprecate` and `op:{operationId}:delete`). Approve those separately with `--deprecate-all` or `--delete-all`, not both. `--delete-all` skips a candidate that a Workflow references. After a 412 or a new plan token, review the new plan before approving again. Send the manifest source and target path and save the returned manifest. For an initial import, select the providing Service for new Endpoints (which may be null).

To export from the Catalog to OpenAPI, review `export-plan` changes, unsupported items, and the plan token. Apply only approved changes with `export`. With `--file`, export checks source and manifest hashes before replacement and leaves corresponding `.new` files on conflict. The server Catalog is unchanged. Do not assume AsyncAPI or Arazzo synchronization.

## Edit Base URLs and authentication

Endpoints and applied OpenAPI documents store their Base URLs and authentication declaration as call settings. Read them with `stly endpoints call-metadata get <id>` or `stly spec-documents call-metadata get <id>`, and replace them with the matching `update` command. The input always contains both fields. `security` is an object with `schemes` and `requirements`, where `requirements: null` means no declaration and `[]` means no authentication required.

```sh
stly endpoints call-metadata get <id>
stly endpoints call-metadata update <id> --if-match '"<etag from call-metadata get>"' --dry-run --input call-metadata.json
```

```json
{"base_urls":[{"url":"https://api.example.com","label":"prod"}],"security":{"schemes":{},"requirements":null}}
```

Use only the ETag from the same `call-metadata get`. The Endpoint detail and `endpoints security` ETags are rejected. Saving on an Endpoint makes those settings its own. Saving on a document applies to every source Endpoint without its own settings, so confirm the affected Endpoints first. Edit the OpenAPI source instead when the document should stay authoritative.

## Updates, deletes, and feedback

For updates and deletes, follow the current schema and use a strong ETag with If-Match. On 412, compare the latest state with the intended input. For an ordinary write reporting `outcome: unknown`, read back the state before deciding how to proceed. Source registration and Catalog synchronization are separate operations.

For feedback, follow the [agent feedback guide](feedback.md). If an approved `feedback submit` has an unknown outcome, repeat the identical command with the same idempotency key. Submission requires approval or prior opt-in.
