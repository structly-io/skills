# Writing Arazzo 1.1.0 documents

| Requirement | Fields and conditions |
| --- | --- |
| Specification | Set `arazzo: '1.1.0'` and include `info.title` and `info.version`. |
| Sources | Include at least one entry in `sourceDescriptions`. Verify each source and supply a unique `name` and a `url`. The optional `type` helps readers identify the source. |
| Workflows | Include at least one workflow in `workflows`. Each needs a `workflowId` unique in the document and `steps` with a `stepId` unique in that workflow. |
| Calls | Choose among `operationId`, `operationPath`, `channelPath`, and `workflowId` according to the actual call and the specification's mutual exclusion rules. |
| Conditional or recommended | Include `inputs`, `parameters`, `requestBody`, `successCriteria`, `outputs`, `dependsOn`, and descriptions where the flow needs them. |

Disambiguate operations from multiple sources with `$sourceDescriptions.<name>.<operationId>`. Check calls against local OpenAPI operations, AsyncAPI channels, and referenced workflows. Resolve relative `sourceDescriptions[].url` paths from the Arazzo file without fetching remote URLs. Use a source URL runtime expression and a JSON Pointer for `operationPath` and `channelPath`.

If present, `successCriteria` must be nonempty. List synchronous steps in execution order. For asynchronous receives, verify message success and failure conditions, correlation, timeouts, and dependencies. Confirm the conditions for omitting success criteria, such as having a single success message, before assuming success. Do not invent business steps or output expressions. Omit the file when there is no multistep workflow.

## Reading in Structly

Structly stores the source and supports navigation across workflows, steps, declarations, and internal references. It does not fetch external sources, execute workflows, or automatically import Arazzo into the Workflow Catalog. Catalog fields such as `workflow_key`, `name`, and UUIDs are not required Arazzo fields. Optional provenance in the Workflow Catalog is a separate input.

## Example and checks

The [minimal example](../assets/arazzo.yml) references the [OpenAPI document](../assets/openapi.yml) beside it. Verify call order and input propagation against orchestration code and tests. Check references without executing APIs. Review dependent references before changing a source or identifier.

See the [Arazzo 1.1.0 specification](https://spec.openapis.org/arazzo/v1.1.0.html).
