---
name: structly-sync-database
description: Use this skill to sync or refresh the Structly Database Catalog for one Organization, including tables, collections, key patterns, and Cassandra tables. For every Catalog in one pass, use the structly-sync skill.
---

# Sync the Database Catalog

Sync only the Database Catalog. Table, Collection, Key Pattern, and Cassandra Table belong to this Catalog.

Before Catalog access, apply the [Organization and write rules](../structly-sync/references/writes.md). The installed CLI does not read a live database or a migration into Catalog structures. Record the Database, then the child structures for its `engine`.

Match `engine` and name with `stly databases list` and `databases get`. The engine is one of `postgresql`, `mysql`, `mariadb`, `oracle`, `sqlserver`, `mongodb`, `redis`, and `cassandra`. When more than one Database matches, ask. Create or update the Database after approval. `databases validate` checks a candidate without saving it. MySQL and MariaDB stay separate engines.

Use the child command for that engine. Pass `--database <id>` on create and list.

| Engine | Command | Read from the application |
| --- | --- | --- |
| `postgresql`, `mysql`, `mariadb`, `oracle`, `sqlserver` | `stly tables` | Schema migrations: columns, primary key, unique keys, foreign keys, and indexes |
| `mongodb` | `stly collections` | Collection name and the document fields and indexes the application declares |
| `redis` | `stly key-patterns` | Key template, value type, and expiry intent in the application |
| `cassandra` | `stly cassandra-tables` | Table, partition key, clustering columns, and static columns in the application schema |

On create, omit undeclared optional fields. For required fields use only schema-supported representations of missing information. Ask when a required value cannot be established or represented. On update, preserve existing undeclared values and child definitions. Never infer removals from a partial migration.

For example, a new relational column with only a known name and data type still needs all five keys:

```json
{"name":"amount","data_type":"numeric","nullable":null,"default_expression":null,"description":""}
```

For a relational Table, the definition includes `columns`, `primary_key`, `unique_keys`, `foreign_keys`, and `indexes`. Confirm the body with `stly schema <command> create` or `update`. `tables validate` and `databases validate` check candidates without saving them. Take the ETag from `get` before `update`. List the children again after writing.

`used-by-service` runs from the Database, Table, Collection, Key Pattern, or Cassandra Table to a Service. Update that source, not the Service. The source type is `database`, `table`, `collection`, `key-pattern`, or `cassandra-table`, and the target type is `service`. When that Service is missing, defer the link and propose `structly-sync-service` for separate approval.
