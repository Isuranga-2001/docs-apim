# Storage and Database

APIs discovered from self-hosted gateways and OpenChoreo have no document or definition store of their own — a gateway only exposes runtime API configuration. To let you attach documents and an API definition to these APIs (and to power [publishing to the WSO2 API Portal](../gateway-apis/publish-to-api-portal.md)), the plugin owns a small relational store for that content.

This page does not apply to on-prem WSO2 API Platform APIs — their documents and definitions continue to come from WSO2 itself.

## What storage holds

- Markdown documents attached to gateway-discovered APIs.
- API definitions attached to gateway-discovered APIs.

## Enabling storage

Storage is on by default:

```yaml
wso2ApiPlatform:
  storage:
    enabled: true # default; false disables document/definition routes (501) and the related UI
    documents:
      maxFileSizeMb: 10
      maxInlineSizeKb: 512
      allowedExtensions:
        [pdf, txt, doc, docx, xls, xlsx, odt, ods, json, yaml, yml, md, png, jpg, jpeg, svg]
    binary:
      backend: database # only backend implemented in this release
    definitions:
      maxSizeKb: 1024
```

With `storage.enabled: false`, the Docs and Definition actions on gateway APIs return `501` from the backend and the corresponding tabs fall back to a read-only state — the same behavior the plugin had before this release.

See [References](../references.md) for the full list of `storage.*` keys and their defaults.

## Default database

By default, storage uses an embedded SQLite database through Backstage's own `backend.database` configuration — no extra configuration is required:

```yaml
backend:
  database:
    client: better-sqlite3
    connection:
      directory: backstage-data
```

If your Backstage instance already uses PostgreSQL (`backend.database.client: pg`), storage follows automatically — no plugin-specific change is needed.

## Pointing only this plugin at a different database

To use a different database for gateway API storage than the rest of your instance, use Backstage's native per-plugin database override with the plugin ID `wso2-api-platform`:

```yaml
backend:
  database:
    plugin:
      wso2-api-platform:
        client: pg
        connection:
          host: ${WSO2_DOC_DB_HOST}
          port: 5432
          user: ${WSO2_DOC_DB_USER}
          password: ${WSO2_DOC_DB_PASSWORD}
          database: backstage_plugin_wso2_api_platform
```

## Migrations

Migrations run automatically once at plugin startup. There is no automatic rollback path — rolling back requires running the corresponding `down` migration manually.

!!! warning "Include this database in your backups"
    Attached documents and API definitions for gateway APIs now live in this database — a file under `backstage-data` on SQLite, or your configured PostgreSQL database. Make sure it is included in your backup scope. Losing it means losing every document and definition you've attached to gateway APIs (the gateway itself is unaffected, since the plugin never writes to it).

## Size limits

The frontend validates uploads against `storage.documents.maxFileSizeMb`, `storage.documents.maxInlineSizeKb`, `storage.documents.allowedExtensions`, and `storage.definitions.maxSizeKb` before uploading, so oversized or disallowed files are rejected immediately rather than after a round trip to the backend.

## Next Steps

With storage enabled, continue to [Working with Gateway APIs](../gateway-apis/overview.md) to attach documents and definitions.
