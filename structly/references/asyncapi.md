# Writing AsyncAPI 3.1.0 documents

| Requirement | Fields and conditions |
| --- | --- |
| Specification | Set `asyncapi: '3.1.0'` and include `info.title` and `info.version`. |
| Operation | When defining an operation, include `operations.<id>.action` and its `channel.$ref`. If you specify `operations.<id>.messages[].$ref`, each reference must identify a message on that channel. |
| Server | When defining a server, include `servers.<name>.host` and its `protocol`. |
| Recommended | Document verified channel addresses and messages, payloads, content types, descriptions, and examples. |

Choose `send` or `receive` from the documented application's perspective. A root operation references a declaration in root `channels`. Its ID is the map key under `operations`. Do not add an OpenAPI-style `operationId` inside the operation. Omitting `messages` selects every message on the channel. Specify the subset if the app handles only some messages.

The specification does not require `channels`, `operations`, `messages`, and `payload` in every document. Omit an unknown `address` or set it to null. Never invent topic names, broker addresses, or payloads. If the app has no events, report what you inspected and omit the file.

## Reading in Structly

Structly stores the source and displays Channels, Operations, Messages, Servers, Schemas, and Traits. Internal references support navigation. External references display as declarations. There is no automatic import into the Kafka Catalog. Do not require Structly UUIDs or new `x-structly-*` fields in source documents.

## Example and checks

The [minimal example](../assets/asyncapi.yml) uses a synthetic address and payload. Trace publishing, subscriptions, serialization, headers, replies, and message formats. Preserve the direction of each operation and document only this application's behavior on shared channels. Mark unresolved URL references and unverified schemas as such.

See the [AsyncAPI 3.1.0 specification](https://www.asyncapi.com/docs/reference/specification/v3.1.0).
