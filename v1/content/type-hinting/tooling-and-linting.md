---
title: "Tooling and Linting"
weight: 239
---

Type hints pay off most when paired with static analysis across both interactive editing and CI/CLI workflows.

## Built-in Linting in ThingsCode

[ThingsCode](https://github.com/thingsdb/ThingsLint#installation) includes built-in linting as you edit, using your workspace and connection context to surface type mismatches, narrowing issues, and invalid hints directly in the editor.

## Command-Line Linting with `tilint`

For scripts, pre-commit hooks, and CI pipelines, use **tilint** from [ThingsLint](https://github.com/thingsdb/ThingsLint):

1. Export a schema snapshot from ThingsDB:

   ```bash
   tilint -host localhost:9200 -token "$THINGSDB_TOKEN" -save schema.mp
   ```

2. Lint local code against the snapshot (optionally passing initial variable types):

   ```bash
   tilint -f schema.mp -vars vars.json path/to/script.ti
   ```

3. Or lint directly against a live ThingsDB instance (procedures, type methods, and enum methods):

   ```bash
   tilint -host localhost:9200 -token "$THINGSDB_TOKEN" -live
   ```

### Initial Variable Types (`vars.json`)

Pass initial variable types to `tilint -vars` as a JSON object mapping variable names to hint strings:

```json
{
  "user_id": 1,
  "payload": {"id": 123, "name": "Iris"},
}
```

## Querying Interfaces for Type Hinting

{{% notice tip %}}
Use `interfaces(..)` to fetch interfaces for type hinting, and `interface(..)` to inspect a single interface (such as `str.lower` or `set_type`). See [interface](../../collection-api/interface) and See [interfaces](../../collection-api/interfaces) for full parameters and return shapes.
{{% /notice %}}