# Writing OpenAPI 3.2.1 documents

Set `openapi: '3.2.1'`. Set `info.version` to the application's API version.

| Requirement | Fields and conditions |
| --- | --- |
| Specification | Include `openapi`, `info.title`, and `info.version`. Include at least one of `paths`, `components`, or `webhooks`. |
| Structly synchronization | Give each supported operation a nonempty `operationId`, unique within the document, with at most 200 characters and no control characters. Include a `responses` object describing the status codes and responses found in the code. |
| Conditional | Path parameter names must match the path template and have `required: true`. For a parameter, specify exactly one of `schema` and `content`. |
| Recommended | Include summaries, descriptions, request and response schemas, examples, and `servers[].url` where supported by code or configuration. |

## Synchronizing with Structly

Structly can store and display documents whose operations it cannot synchronize to Endpoints. Synchronization supports lowercase `get`, `put`, `post`, `delete`, `options`, `head`, `patch`, and `trace` and requires inputs the Endpoint model can represent. The presence of `query`, `additionalOperations`, or `in: querystring` causes the entire import to be rejected. Document the actual HTTP method and report the limitation.

Synchronization rejects external URL and file references. You may prepare a separate bundle for synchronization using verified local references. Preserve the original document and internal schema references. Do not fetch URL references automatically. The bundle limit is 256 KiB and the depth limit is 64. Cycles outside schema references are rejected.

When the document name is omitted, `info.title` becomes the name and must be 1 to 200 characters after name normalization. Top-level `servers` supplies the Base URL. Omit unknown addresses. Omission alone does not cause synchronization to fail. A `summary` longer than 120 characters or a `description` longer than 2,000 produces a truncation warning. Some fields, including `security` and examples, are stored only. Review warnings when comparing the source with the Catalog. Endpoint ID mappings and plan ETags belong in stly requests and the manifest.

## Example and checks

The [minimal example](../assets/openapi.yml) uses synthetic data. Inspect the API's paths, methods, responses, authentication, inputs, and outputs, including inherited path parameters and shared authentication and response definitions. Preserve existing operation IDs where possible because source mappings and Arazzo references can depend on them.

See the [OpenAPI 3.2.1 specification](https://spec.openapis.org/oas/v3.2.1.html) and [Structly Repository documentation](https://docs.structly.io/ko/catalog/repository/). The public package's `release.json` identifies the installed guide version and source commit.
