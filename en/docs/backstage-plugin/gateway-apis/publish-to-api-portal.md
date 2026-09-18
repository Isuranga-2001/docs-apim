# Publishing to the API Portal

Gateway-discovered APIs — self-hosted or OpenChoreo — can be published to the WSO2 API Portal directly from Backstage: metadata, the attached API definition, and attached markdown documents. **Policies are not sent** — the portal's publish payload has no field for them.

This is not available for on-prem WSO2 API Platform APIs, which are managed and published through WSO2 API Platform itself.

## Prerequisites

- [Storage](../setup/storage-and-database.md) enabled.
- An [API definition attached](api-definitions.md) to the API.
- `wso2ApiPlatform.apiPortal.enabled: true`.
- Any `labels` and `subscriptionPlans` you plan to use in `apiPortal.defaults` (or override in the dialog) must already exist in the org — the portal links to them by name and does not create them.

## The Publish to API Portal dialog

Opened from the Overview tab of a gateway API, the dialog has the following fields:

![Publish to API Portal Dialog](../../assets/img/backstage-plugin/publish-to-api-portal-dialog.png)

| Field | Notes |
| --- | --- |
| Platform API Access Token | Held in memory for the current browser session only — never persisted. Defaults to the last token you used, and is always overridable. |
| Display Name | Defaults to the entity's title. |
| Production Endpoint | Required. Defaults to the gateway's runtime URL; becomes a dropdown when several are configured. Always overridable. |
| Sandbox Endpoint | Optional, offered the same way as the production endpoint. |

## Authentication

**Platform login is the only supported authentication mode in this release.** The backend holds no API Portal credentials of its own — the frontend obtains an access token on your behalf and forwards it on every publish call; the backend simply relays it to the API Portal.

Setting `apiPortal.auth.mode: idp` fails Backstage startup with a clear error — IdP-based authentication is planned for a future release, not implemented yet.

## Configuration

```yaml
wso2ApiPlatform:
  apiPortal:
    enabled: true
    baseUrl: ${WSO2_API_PORTAL_BASE_URL}
    basePath: /api-portal/api/v0.9
    auth:
      mode: platform-login
    defaults:
      status: PUBLISHED
      agentVisibility: VISIBLE
      labels: [default] # must already exist in the org
      subscriptionPlans: [] # must already exist in the org
    requestTimeoutSeconds: 30
    tls:
      rejectUnauthorized: true
```

See [References](../references.md) for the full list of `apiPortal.*` keys.

## Errors you may hit

- **`503`** — the API Portal isn't reachable. The plugin checks reachability before sending the publish request.
- **`401`** — the Platform API Access Token is missing or expired. Re-enter it in the dialog.

## Verifying the publish

Once the publish completes, open the WSO2 API Portal to confirm the API, its definition, and its documents are all visible there:

![Published API in the API Portal](../../assets/img/backstage-plugin/published-api-in-portal.png)
