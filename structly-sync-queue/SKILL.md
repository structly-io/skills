---
name: structly-sync-queue
description: Use this skill to sync or refresh the Structly Queue Catalog for one Organization, including Kafka clusters, topics, and topic usage. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Queue Catalog

Sync only the Queue Catalog. Topic and its usage belong to this Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). Queue records a Kafka cluster and its topics. AsyncAPI source does not create them. Refreshing that source is `structly-sync-repository`. Do not connect to a broker.

Match a cluster by name with `stly messaging-clusters list` and `messaging-clusters get`. Create or update it after approval. Record each topic with `stly kafka-topics create --cluster <id>` or `kafka-topics update`, using the topic name and the settings the application declares. Do not fill an unset retention or cleanup policy with a product default.

Compare existing usages in the Topic detail, retaining IDs and unrelated fields. Ask if the application and direction do not identify a unique use. Record a produce or consume use with `stly kafka-usages put <usage_id> --topic <topic_id> --input <file> --if-match '<topic-etag>' --relations-if-match '<relations-etag>'`. Take both the Topic ETag and Relations-ETag from the current `stly kafka-topics get <topic_id>` response. On conflict, refresh both the Topic and its Relations.

`usage-service` runs from the topic to the Service and carries the usage id in the relation context. Confirm the context with `stly schema relations update`. When that Service is missing, defer the link and propose `structly-sync-service` for separate approval. Verify the saved usage and its Service link.
