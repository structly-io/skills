---
name: structly-sync-workflow
description: Use this skill to sync or refresh the Structly Workflow Catalog for one Organization, including calls to Endpoints and other Workflows. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Workflow Catalog

Sync only the Workflow Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). A Workflow is a manual Catalog record. Saving an Arazzo document does not create one. Read the application's multistep flows and match `workflow_key` first, using an exact name only as a candidate with `stly workflows list` and `workflows get`. For an authorized Arazzo source refresh, use `structly-sync-repository`.

Each step calls one Endpoint or Workflow. `calls` runs from the Workflow and is tied to that step. Resolve each target before saving. If an OpenAPI Endpoint is missing, defer that Workflow and propose `structly-sync-endpoint` for separate approval. A Workflow may also record `sourced-from` to the Arazzo document that describes it. `depends-on` points from this Workflow to a prerequisite Workflow. Defer self-references and cycles across Workflow calls and dependencies.

## Save the structure and calls together

Use `stly schema workflows create` or `stly schema workflows update`. Each step needs exactly one outgoing `calls` link in the resulting state. Include new calls in the same request's `relation_changes` array. For a new step use its final `step_key` as the context selector. A separate `relations update` requires an existing `step_id` and cannot establish a new step's initial call.

Example create body (replace the synthetic target ID with a verified Endpoint ID):

```json
{
  "handle": "order-lookup",
  "workflow_key": "order_lookup",
  "name": "Order lookup",
  "steps": [{"step_key": "getOrder"}],
  "relation_changes": [
    {"op": "add", "relation": {
      "type": "calls",
      "target": {"type": "endpoint", "id": "00000000001"},
      "context": {"kind": "workflow-step", "step_key": "getOrder"}
    }}
  ]
}
```

For an update, read the full Workflow and its outgoing Relations. Include every retained step with its ID, including renamed steps. Use `step_id` for existing call contexts. Omitting an ID creates a new step. Preserve existing calls, dependencies and source links unless explicitly changed. Submit only approved relation changes. Use both `--if-match` and `--relations-if-match` from the same Workflow detail response for validation and update.

Run `stly workflows validate --operation create --input <file>` or `stly workflows validate --operation update <id> --input <file> --if-match '<etag>' --relations-if-match '<relations-etag>'`. After approval use the corresponding `workflows create` or `workflows update` with the same inputs. Verify step IDs, keys, call contexts and targets, dependencies and source links after saving.
