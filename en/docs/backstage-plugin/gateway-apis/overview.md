# Working with Gateway APIs

This section covers APIs discovered from a gateway registered under `wso2ApiPlatformGateway` — whether that gateway is self-hosted or running on OpenChoreo. **Nothing in this section applies to on-prem WSO2 API Platform APIs**, whose documents, definitions, and policies continue to come from WSO2 itself and are unaffected by anything described here.

## Why this section exists

Gateway discovery gives you an API's runtime metadata, but a gateway does not expose a document store or, in most cases, a full API definition. Before this release, that meant gateway-discovered APIs had an empty Definition tab, no Try Out console, and no documents. This release closes that gap by letting you attach that content directly in Backstage.

## What you can do

- [Attach markdown documents](documents.md) to a gateway API.
- [Attach an API definition](api-definitions.md), which unlocks the Definition tab and a working Try Out console.
- [Publish the API to the WSO2 API Portal](publish-to-api-portal.md), including its metadata, definition, and documents.

Policies remain view-only for gateway APIs, exactly as they are for on-prem APIs — there is no policy editor in this release.

## What you cannot do

**The plugin never writes to the gateway.** Everything you attach — documents, definitions — is stored by the plugin itself, not pushed to the gateway. This is deliberate: the OpenChoreo-centered workflow this release is built around assumes artifacts reach the gateway through your own deployment pipeline, and Backstage is where you enrich and publish what's already there. If you need to change what's actually deployed, do it through that pipeline, not through Backstage.

## Prerequisite

Everything on this page requires `wso2ApiPlatform.storage.enabled` (on by default). See [Storage and Database](../setup/storage-and-database.md) for configuration and backup guidance.

!!! warning "Any signed-in user can attach or delete a gateway API's documents and definition"
    Storage writes are gated only on "authenticated Backstage user" — there is no per-API or per-team ownership check yet. Any user who can sign in to Backstage can attach, edit, or delete documents and the definition for any gateway-discovered API, regardless of who owns it. Every write records who made it, but nothing yet prevents an unrelated user from making it. Treat this as a real exposure until a permissions model ships, and factor it into who you grant Backstage access to.
