# Backstage Plugin for WSO2 API Platform

The Backstage Plugin for WSO2 API Platform is an open-source plugin suite that integrates [WSO2 API Platform](https://wso2.com/api-manager/) with [Backstage](https://backstage.io).

It automatically synchronizes your WSO2 API Platform content directly into the Backstage Software Catalog. It discovers your wso2 APIs, API products, MCP servers, Services on a customizable schedule, providing a unified portal for API discovery. It also discovers APIs from self-hosted and OpenChoreo gateways, and for those gateway APIs it now lets you attach documents and an API definition, and publish them to the WSO2 API Portal — all from within Backstage.

## Why use this plugin?

Organizations that use WSO2 API Platform for API management and Backstage as their internal developer portal often have to context-switch between:

- **Backstage** — for service catalog, documentation, ownership, and developer tooling.
- **WSO2 API Platform Publisher and Developer portals** — for API discovery and management tasks.

This same friction applies to organizations using **OpenChoreo** — developers working across API Platform and their developer portal have to navigate separate interfaces to access API information.

Additionally, self-hosted gateways managed through WSO2 API Platform SaaS are not visible from within developer portals, making it harder to discover and understand the full API landscape.

This plugin addresses all of this: it lets developers view selected WSO2 API Platform information from within Backstage or OpenChoreo, provides discoverability of self-hosted and OpenChoreo gateways registered in WSO2 API Platform SaaS, and — for those gateway-discovered APIs — lets you enrich them with documents and an API definition and publish them to the WSO2 API Portal.

## Plugin Suite Overview

The plugin suite is available as three installable packages.

| Package                                                   | Role                                                                                                                      |
| -----------------------------------------------------------| ---------------------------------------------------------------------------------------------------------------------------|
| `@wso2/backstage-plugin-wso2-api-platform`                 | Frontend plugin — the UI, pages, and entity cards                                                                         |
| `@wso2/backstage-plugin-wso2-api-platform-backend`         | Backend plugin — handles communication with WSO2 API Platform, and gateway API storage                                   |
| `@wso2/backstage-plugin-catalog-backend-module-wso2-api-platform` | Catalog module — discovers and ingests WSO2 APIs, products, MCP Servers, and services into the Backstage software catalog |

## Capabilities

Capabilities differ by where an API comes from — on-prem WSO2 API Platform, or a gateway (self-hosted or OpenChoreo). This split is the single most important thing to understand about this release.

| Capability | On-prem APIM APIs | Gateway APIs (self-hosted / OpenChoreo) |
| --- | --- | --- |
| Discovery and metadata | Yes | Yes |
| API definition — view | Yes | Yes, once a definition is attached |
| API definition — attach / update / remove | No | Yes (requires [storage](setup/storage-and-database.md)) |
| Documents — view | Yes | Yes |
| Documents — add / edit / delete | No | Yes, markdown only (requires storage) |
| Policies | View only | View only |
| Try Out console | Yes | Yes, once a definition is attached |
| API key generation | Yes, if eligible | No |
| Publish to WSO2 API Portal | No | Yes (requires storage + `apiPortal.enabled`) |

These gateway-API capabilities need `wso2ApiPlatform.storage.enabled` (on by default) — see [Storage and Database](setup/storage-and-database.md), and then [Working with Gateway APIs](gateway-apis/overview.md) for how to use them.

## Supported Entities

| API Type               | Definition View            | Try It Out / Console     | Documents | Policy Viewer | API Key Generation |
| ------------------------| ----------------------------| --------------------------| -----------| ---------------| --------------------|
| HTTP / REST API        | OpenAPI / Swagger          | Swagger Console          | Yes       | Yes           | Yes (if eligible)  |
| SOAP API               | API Definition + WSDL      | Swagger Console          | Yes       | Yes           | Yes (if eligible)  |
| GraphQL API            | GraphQL schema             | GraphQL Console          | Yes       | Yes           | Yes (if eligible)  |
| WebSocket API          | Async/WebSocket schema     | WebSocket Console        | Yes       | Yes           | Yes (if eligible)  |
| WebSub API             | Async schema               | WebSub Console           | Yes       | Yes           | Yes (if eligible)  |
| SSE API                | Async schema               | SSE Console              | Yes       | Yes           | Yes (if eligible)  |
| MCP Server             | Tools view                 | Not supported            | Yes       | —             | —                  |
| API Product            | API Definition + Resources | Swagger Console          | Yes       | Yes           | —                  |
| Discovered Gateway API | Yes, once attached          | Yes, once a definition is attached | Yes, markdown | Yes | —          |

!!! info "Try It Out availability"
    Interactive consoles are available for all API types. However, **API key generation for invocation is supported only for subscriptionless, deployed, API key-bound, non-discovered APIs**. For other API types, you can use the console manually with your own credentials.

## Limitations

- On-prem APIM APIs remain view-only in Backstage: creating, modifying, or deleting them is done directly from WSO2 API Platform.
- The plugin never writes to the gateway. An attached definition is stored by the plugin and used for viewing, Try Out, and API Portal publishing — deploying artifacts to the gateway itself is done through your own pipeline (an OpenChoreo workflow or otherwise).
- Gateway API document attachments are markdown only.
- Policies are view-only for every API, on-prem or gateway-discovered.
- API Portal publishing supports the platform-login authentication method only in this release; IdP authentication is planned for a future release.
- API Platform changes are reflected in Backstage only after a catalog sync is completed.
- API key generation for invocation is supported only for API key-enabled, deployed, subscriptionless, non-discovered APIs.
- Self-hosted and OpenChoreo gateway discovery (via `gateways[].managementApiUrl`, typically `/rest-apis`) only discovers APIs that were onboarded through the WSO2 API Platform Publisher. APIs created directly as Kubernetes CRDs on the gateway (e.g. via OpenChoreo's `api-management` trait) are not surfaced by the gateway controller's discovery endpoint and are therefore **not discovered** by this plugin, even though they may still be deployed and operational on the same gateway.
