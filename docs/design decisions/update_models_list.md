# Update Models List

## Problem

Previously, updating the model catalog required a new seed migration and a server restart. SortedChat can now sync the catalog from the `main` branch of this repository.

## Versioning

Whenever you change [`models/models.json`](../../models/models.json), bump `model_revision_version` in [`models/models_version.json`](../../models/models_version.json) in the same commit. Clients that already have the published revision skip the catalog download.

```json
{
  "json_schema_version": "v1",
  "model_revision_version": "20270101.01"
}
```

### Catalog revision

Keep `model_revision_version` as a quoted string in `YYYYMMDD.revision` format. Use the publication date and start each day's revisions at `01`.

| Catalog change | Example revision |
| --- | --- |
| First update on January 1, 2027 | `"20270101.01"` |
| Second update that day | `"20270101.02"` |
| Tenth update that day | `"20270101.10"` |
| First update on January 2, 2027 | `"20270102.01"` |

SQLite and PostgreSQL select the latest local revision by sorting the date and revision number numerically. For example, `20270101.10` comes after `20270101.2`. The sync check compares revision strings, so `20270101.2` and `20270101.02` trigger a sync even though they sort equally.

### JSON schema version

Keep `json_schema_version` at `v1` for routine changes such as adding a model or updating prices. For an incompatible format change, update the supported schema in SortedChat and keep `json_schema_version` in `models_version.json` aligned with `metadata.json_schema_version` in `models.json`.

## How sync works

SortedChat checks for updates in the background when the chat service starts. Users can also select **Settings → Sync Models List** to run the check manually.

1. Read the latest local version from `shared_models_metadata` and fetch `models_version.json` from GitHub.
2. If the remote schema is unsupported or conflicts with a nonempty local schema version, stop and prompt the user to update SortedChat.
3. If the local and remote revisions match, skip the download. If the local version is missing or the revisions differ, fetch `models.json` and verify its schema.
4. Insert or update the models and their version fields in one transaction. If any write fails, the entire transaction rolls back so the next sync can retry.
