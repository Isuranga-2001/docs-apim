# Troubleshooting

This page covers known issues, error patterns, and how to resolve them when using the WSO2 Backstage plugin suite. Before proceeding, please make sure you have completed the [setup process](setup/installation-and-configuration.md) correctly.

## Plugin fails to initialize due to incorrect architecture setup

When setting up the plugins, make sure you follow the guide that matches your Backstage architecture:

- If you use the **New Backend System**, follow the [Latest Setup](setup/latest-setup.md).
- If you use the **Legacy Backend System**, follow the [Legacy Setup](setup/legacy-setup.md).

If you have a **hybrid setup** (e.g., using the New Backend System with the Legacy Frontend System, or vice versa), simply follow the specific backend/frontend instructions suited for your instance.

## Gateway Discovery Warning is displayed on the APIs tab

If you see a Gateway Discovery Warning on the APIs tab:

![Gateway Discovery Warning](../assets/img/backstage-plugin/gateway-discovery-warning.png)

First, check if WSO2 API Platform and WSO2 API Platform Gateway are enabled in your app-config.yaml:
```yaml
wso2ApiPlatform:
  enabled: true
  
wso2ApiPlatformGateway:
  enabled: true
```

The WSO2 API Platform and WSO2 API Platform Gateway integrations work independently. If you only need to use one of them (e.g., just the WSO2 API Platform), you can simply set enabled: false for the other in your configuration. The plugin will continue to function normally without displaying offline warnings for the disabled component.

## Connection fails due to self-signed certificate (TLS) errors

If WSO2 uses a self-signed certificate, ensure tls.rejectUnauthorized: false is set in the config (for development/internal environments only).

## Troubleshooting authentication credentials or missing scope errors

Ensure that the user or service account associated with your auth.clientId and auth.clientSecret has been granted the **required access** in WSO2. The specific scopes needed by the plugin are defined in your app-config.yaml file. 

Also, double-check that your auth.clientId, auth.clientSecret, and auth.tokenUrl are entered correctly.

## Changes in WSO2 API Manager are not syncing to Backstage

The catalog provider runs on a schedule. If you have done some changes to WSO2 API Manager and it's still not reflected in Backstage, it might be due to the catalog sync. You have to wait until the next sync is done.

## Generate New Key button is not available for an API

**Symptom:** The API key generation action is not shown for an API.

**Resolution:** API key generation is only available when all of these conditions are met:

- The API is subscriptionless.
- API key invocation is enabled in the WSO2 configuration.
- The API is deployed (has an active revision/deployment).
- The API was discovered through WSO2 (not a self hosted gateway or from a third party gateway like AWS etc).

We provide user-friendly notifications and error messages directly from the Try Out panel to help diagnose the issue. However, if these messages are not helpful, you can check the configurations in the WSO2 API Manager directly.

## Definition or Docs actions are missing, or requests return 501

`wso2ApiPlatform.storage.enabled` is `false`. Gateway API document and definition routes return `501` while storage is disabled, and the corresponding tabs fall back to a read-only state. See [Storage and Database](setup/storage-and-database.md).

## Try Out is empty for a gateway API

No API definition has been attached yet. The Try Out console for a gateway API renders from its attached definition — see [Attaching an API Definition](gateway-apis/api-definitions.md).

## I attached a definition but the gateway did not change

This is expected. The plugin never writes to the gateway — an attached definition is stored by the plugin only, and is used for the Definition tab, Try Out, and API Portal publishing. If the artifact deployed on the gateway needs to change, do that through your own deployment flow (an OpenChoreo workflow or otherwise).

## A mismatch warning appeared when attaching a definition

On first attach, the plugin compares what you supply against the API artifact the gateway actually reports and shows you the differences if they don't match. It does not block you — confirming the warning stores the definition as supplied. On a later update, the comparison is against the definition already stored by the plugin, not the gateway. See [Attaching an API Definition](gateway-apis/api-definitions.md).

## Publish to API Portal fails with 503 or 401

- **503** — the API Portal isn't reachable from the backend. Check `apiPortal.baseUrl` and network connectivity.
- **401** — the Platform API Access Token is missing or expired. Re-enter it in the Publish dialog.

## Published successfully, but labels or subscription plans are missing

Labels and subscription plans are linked by name, not created. Any `labels` or `subscriptionPlans` you publish with must already exist in the org.

## Backstage fails to start with an API Portal auth error

`wso2ApiPlatform.apiPortal.auth.mode` is set to `idp` while `apiPortal.enabled` is `true`. IdP authentication is not implemented in this release — set `auth.mode: platform-login`.

## Document upload rejected

Check the file against `storage.documents.maxFileSizeMb`, `maxInlineSizeKb`, and `allowedExtensions`/`allowedMimeTypes`. Also remember that gateway-discovered APIs accept markdown documents only, regardless of these limits.

## Documents vanished after an OpenChoreo redeploy

Documents are keyed partly by the ID the gateway reports for the API. ID stability across an OpenChoreo `RestApi` redeploy hasn't been verified — if the ID changed, the API's existing documents are still stored, just no longer associated with the API you see now. See [Attaching Documents](gateway-apis/documents.md).

## Attached content is missing after a redeploy or restore

Documents and definitions for gateway APIs live in the plugin's own storage database, not in Backstage's catalog data. If it wasn't included in your backup or restore, everything attached to gateway APIs is gone even though the catalog entities themselves are fine. See the backup guidance in [Storage and Database](setup/storage-and-database.md).
