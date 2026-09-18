# Attaching an API Definition

Gateway discovery does not return an API definition — a gateway only reports runtime configuration. Before this release, that meant gateway-discovered APIs had no content on the Definition tab and no Try Out console. Attaching a definition fills that gap.

This page does not apply to on-prem WSO2 API Platform APIs, whose definitions remain view-only and come from WSO2 itself.

## Attaching a definition for the first time

When you attach a definition to a gateway API for the first time, the plugin compares what you supply against the API artifact the gateway actually reports, to check that it really is the definition for that API.

![Attach Definition Dialog](../../assets/img/backstage-plugin/gateway-api-attach-definition.png)

If the two don't match, the **Add Definition** dialog shows you the differences and warns you before you save — but **it does not block you**. Confirming the warning stores the definition as supplied. This is a check to help you catch mistakes, not an enforcement gate.

![Definition Mismatch Warning](../../assets/img/backstage-plugin/gateway-api-definition-mismatch.png)

## Updating an attached definition

When you update a definition that's already attached, the diff shown compares your new content against the definition **currently stored by the plugin** — not against the gateway. This is worth remembering, because the two checks genuinely differ: the gateway comparison only ever happens on first attach.

## What the plugin does with an attached definition

The definition is stored like any other attached content and used for:

- The Definition tab.
- The Try Out console.
- [Publishing to the WSO2 API Portal](publish-to-api-portal.md).

![Definition Tab](../../assets/img/backstage-plugin/gateway-api-definition-tab.png)

!!! warning "The plugin never pushes the definition to the gateway"
    Attaching or updating a definition only changes what's stored in Backstage. It never deploys anything to the gateway. If the artifact on the gateway needs to change, that happens through your own deployment flow (an OpenChoreo workflow or otherwise) — Backstage is where you enrich and publish what's already deployed, not where you deploy it.

## Removing an attached definition

Removing a definition takes the API back to its pre-attachment state: the Try Out console stops working (there's no definition to render a console from), and publishing to the API Portal has nothing to send until a definition is attached again.

## Size limit

Attached definitions are limited by `wso2ApiPlatform.storage.definitions.maxSizeKb` (default `1024`). See [References](../references.md).

## Try Out for gateway APIs

Once a definition is attached, the Try Out tab renders a Swagger UI console for the API, including an editor for custom request headers — useful for gateways that expect headers beyond what the console sends by default.

![Try Out Console with Custom Headers](../../assets/img/backstage-plugin/gateway-api-tryout-swagger.png)
