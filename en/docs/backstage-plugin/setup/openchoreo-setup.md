# Setting up in OpenChoreo

If you are deploying your Backstage application to OpenChoreo, you will need to use a combination of the standard backend and legacy frontend setups.

Make sure you have completed the [Installation and Configuration](./installation-and-configuration.md) steps before proceeding here.

## 1. Backend Setup

Follow the standard backend setup by adding the plugin imports to your `packages/backend/src/index.ts` file:

```typescript
backend.add(import('@wso2/backstage-plugin-catalog-backend-module-wso2-api-platform'));
backend.add(import('@wso2/backstage-plugin-wso2-api-platform-backend'));
```

## 2. Frontend Setup

For the frontend, Choreo requires the legacy setup. Follow the [Legacy Frontend Setup](./legacy-setup.md#legacy-frontend) instructions to configure your application's UI.

## 3. Gateway Discovery

OpenChoreo gateways are discovered through **the same mechanism as self-hosted gateways** — there is no OpenChoreo-specific discovery path. Register the gateway under `wso2ApiPlatformGateway.gateways` with its `managementApiUrl` and credentials:

```yaml
wso2ApiPlatformGateway:
  enabled: true
  gateways:
    - name: OpenChoreo-Gateway-1
      environmentType: Development
      runtimeUrls:
        - ${WSO2_GATEWAY_RUNTIME_URL}
      managementApiUrl: ${WSO2_GATEWAY_MANAGEMENT_API_URL}
      managementApiUsername: ${WSO2_GATEWAY_MANAGEMENT_API_USERNAME}
      managementApiPassword: ${WSO2_GATEWAY_MANAGEMENT_API_PASSWORD}
      organizationId: ${WSO2_GATEWAY_ORGANIZATION_ID}
      description: 'OpenChoreo gateway (config_dump discovery)'
```

This provides the following benefits:

- APIs deployed through your OpenChoreo gateway are automatically discovered in your catalog, alongside your on-prem WSO2 API Platform APIs.
- Developers can view API metadata and invocation details alongside all other catalog entities, without leaving Backstage.

## 4. What OpenChoreo-discovered APIs get once storage is enabled

Gateway discovery alone gives you metadata and runtime details, but no document store or full API definition. Once [storage](./storage-and-database.md) is enabled — the default — OpenChoreo-discovered APIs can also have:

- [Attached markdown documents](../gateway-apis/documents.md)
- [An attached API definition](../gateway-apis/api-definitions.md), which also unlocks a working Try Out console
- [Publishing to the WSO2 API Portal](../gateway-apis/publish-to-api-portal.md)

!!! important "The plugin does not deploy to the gateway"
    This is deliberate, not a gap: the plugin never pushes definitions or any other content to the gateway. Artifacts reach your OpenChoreo gateway through your own OpenChoreo workflow — Backstage is where you enrich and publish what's already deployed there.

## Limitation: APIs created via the `api-management` trait

APIs created using OpenChoreo's `api-management` cluster trait, rather than onboarded through the WSO2 API Platform Publisher, are not exposed through the gateway's `managementApiUrl` discovery endpoint. As a result, these APIs are not currently discoverable by the plugin, even though they may be deployed and operational on the same gateway.
