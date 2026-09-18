# References

This page provides the full configuration schema for the WSO2 Backstage plugin suite.

## Configuration Reference

### `wso2ApiPlatform` — on-prem WSO2 API Platform integration

| Configuration Key | Type | Description |
| --- | --- | --- |
| `enabled` | boolean | Enables the on-prem WSO2 API Platform integration. Default: `false`. |
| `requestTimeoutSeconds` | number | Maximum time (in seconds) the plugin waits for a response before aborting. Default: `30`. |
| `baseUrl` | string | The base URL of your WSO2 API Platform instance. Required when `enabled` is `true`. |
| `publisherBasePath` | string | The base path for the Publisher API. Refer to the [Publisher API](https://apim.docs.wso2.com/en/4.7.0/reference/product-apis/publisher-apis/publisher-v4/publisher-v4/) docs. Required when `enabled` is `true`. |
| `developerBasePath` | string | The base path for the DevPortal API. Refer to the [DevPortal API](https://apim.docs.wso2.com/en/4.7.0/reference/product-apis/devportal-apis/devportal-v3/devportal-v3/) docs. Required when `enabled` is `true`. |
| `serviceCatalogBasePath` | string | The base path for the Service Catalog API. |
| `tls.rejectUnauthorized` | boolean | Set to `false` if your WSO2 instance uses a self-signed certificate (development only). Use `true` in production. |
| `auth.clientId` *(secret)* | string | Your WSO2 API Platform application Consumer Key. |
| `auth.clientSecret` *(secret)* | string | Your WSO2 API Platform application Consumer Secret. |
| `auth.tokenUrl` | string | The OAuth2 token endpoint used to request access tokens (e.g. `https://<WSO2_HOST>:9443/oauth2/token`). |
| `auth.username` *(secret)* | string | Basic Auth username, used as an alternative to client-credentials auth. Falls back to `catalog.providers.wso2ApiPlatform.username` if unset. |
| `auth.password` *(secret)* | string | Basic Auth password. Falls back to `catalog.providers.wso2ApiPlatform.password` if unset. |
| `auth.requiredScopes` | string[] | OAuth2 scopes the plugin requests when calling WSO2 APIs. |
| `auth.additionalScopes` | string[] | Extra OAuth2 scopes declared in the schema for forward compatibility. Not yet read by the backend in this release — treat as reserved. |
| `catalogSyncTimeoutSeconds` | number | Timeout for fetching API items from the WSO2 instance during a catalog sync. |

### `wso2ApiPlatform.storage` — document and definition storage for gateway APIs

Backs the [documents](gateway-apis/documents.md) and [API definitions](gateway-apis/api-definitions.md) features for gateway-discovered APIs. See [Storage and Database](setup/storage-and-database.md) for the operational details.

| Configuration Key | Type | Description |
| --- | --- | --- |
| `storage.enabled` | boolean | Master switch for document and definition storage. When `false`, the corresponding routes return `501` and the frontend falls back to a read-only state. Default: `true`. |
| `storage.documents.maxFileSizeMb` | number | Maximum size, in megabytes, for uploaded document files. Default: `10`. |
| `storage.documents.maxInlineSizeKb` | number | Maximum size, in kilobytes, for inline/markdown document bodies. Default: `512`. |
| `storage.documents.allowedExtensions` | string[] | Allowed file extensions for document uploads (no leading dot). An empty array disables extension checking. |
| `storage.documents.allowedMimeTypes` | string[] | Optional stricter MIME-type allow-list. An empty array derives allowed types from `allowedExtensions` instead. |
| `storage.binary.backend` | `'database'` | Where uploaded document bytes are stored. Only `database` is implemented in this release. |
| `storage.definitions.maxSizeKb` | number | Maximum size, in kilobytes, for an attached API definition. Default: `1024`. |
| `storage.policies.maxSizeKb` | number | Maximum size, in kilobytes, for a policy artifact payload. **Reserved** — only matters to the policy editor, which is unreachable in this release. |

### `wso2ApiPlatform.apiPortal` — publishing gateway APIs to the WSO2 API Portal

See [Publishing to the API Portal](gateway-apis/publish-to-api-portal.md) for the full workflow.

| Configuration Key | Type | Description |
| --- | --- | --- |
| `apiPortal.enabled` | boolean | Enables the "Publish to API Portal" capability. Default: `false`. |
| `apiPortal.baseUrl` | string | The WSO2 API Portal base URL. |
| `apiPortal.basePath` | string | The API Portal's API base path. Default: `/api-portal/api/v0.9`. |
| `apiPortal.auth.mode` | `'platform-login' \| 'idp'` | Authentication mode. Default: `platform-login`. Setting `idp` fails Backstage startup — it is not implemented yet. |
| `apiPortal.defaults.status` | `'PUBLISHED' \| 'DEPRECATED'` | Default status assigned to a published API. Default: `PUBLISHED`. |
| `apiPortal.defaults.labels` | string[] | Default labels applied on publish. Must already exist in the org — the portal links by name and does not create them. |
| `apiPortal.defaults.subscriptionPlans` | string[] | Default subscription plans applied on publish. Must already exist in the org. |
| `apiPortal.defaults.agentVisibility` | `'VISIBLE' \| 'HIDDEN'` | Default agent visibility for the published API. Default: `VISIBLE`. |
| `apiPortal.requestTimeoutSeconds` | number | Timeout for API Portal requests. Default: `30`. |
| `apiPortal.tls.rejectUnauthorized` | boolean | Set to `false` only if the API Portal uses a self-signed certificate. Default: `true`. |

### `wso2ApiPlatform.policyHub`

| Configuration Key | Type | Description |
| --- | --- | --- |
| `policyHub.baseUrl` | string | Policy Hub base URL, called directly from the browser. **Reserved for a future release** — the policy editor that would use it is unreachable in this release (policies are view-only). |

### `wso2ApiPlatformGateway` — self-hosted and OpenChoreo gateway discovery

OpenChoreo gateways are registered exactly like self-hosted gateways — there is no separate OpenChoreo config block. See [OpenChoreo Setup](setup/openchoreo-setup.md).

| Configuration Key | Type | Description |
| --- | --- | --- |
| `enabled` | boolean | Enables WSO2 API Platform Gateway discovery. Default: `false`. |
| `enableWriteOperations` | boolean | **Reserved — has no effect in this release.** Hard-locked to `false` in code regardless of this value, because gateway writes have no per-API/per-team authorization model yet. Definitions and documents you attach in Backstage are always stored by the plugin only, never pushed to the gateway. |
| `gateways[].name` | string | The name of the gateway. |
| `gateways[].environmentType` | string | The environment type of the gateway (e.g. `Development`, `Production`). |
| `gateways[].runtimeUrls` | string[] | Base URLs where the gateway serves runtime traffic (e.g. `https://<GATEWAY_URL>`). |
| `gateways[].managementApiUrl` | string | The endpoint used to discover API deployments directly from the gateway (e.g. `<GATEWAY_URL>/rest-apis`). Only APIs onboarded through the WSO2 API Platform Publisher, or created as gateway CRDs through it, are returned. |
| `gateways[].managementApiUsername` *(secret)* | string | Basic Auth username for the gateway's management API. |
| `gateways[].managementApiPassword` *(secret)* | string | Basic Auth password for the gateway's management API. |
| `gateways[].organizationId` | string | Optional organization identifier for the gateway, used for display and disambiguation when multiple orgs share a gateway. |
| `gateways[].description` | string | Optional free-text description of the gateway. |

### `catalog.providers.wso2ApiPlatform` — catalog ingestion schedule

| Configuration Key | Type | Description |
| --- | --- | --- |
| `namespace` | string | Namespace to use for WSO2 catalog entities. |
| `schedule.frequency` | object | The periodic interval between each catalog ingestion sweep (e.g. `minutes: 20`). |
| `schedule.timeout` | object | The maximum allowed duration for a single ingestion task before it is automatically aborted (e.g. `minutes: 5`). |
| `schedule.initialDelay` | object | Delays the first ingestion after the Backstage backend boots up (e.g. `seconds: 15`). |
| `schedule.scope` | string | Determines the execution scope across the cluster. Typically `global`. |
| `username` / `password` *(secret)* | string | Basic Auth credentials for the on-prem WSO2 instance, read as a fallback for `wso2ApiPlatform.auth.username`/`.password` if those are unset. **Not declared in the config schema** — setting them works at runtime, but the config-schema validator and IDE autocompletion won't know about them. |

## Database

Attached documents and API definitions for gateway APIs live in a plugin-owned database (SQLite by default). See [Storage and Database](setup/storage-and-database.md) for enabling it, pointing it at PostgreSQL, and backup guidance.

## More Information

- [WSO2 API Platform Documentation](https://apim.docs.wso2.com)
- [Backstage Documentation](https://backstage.io/docs)
- [Plugin GitHub Repository](https://github.com/wso2/apim-backstage-plugins)
