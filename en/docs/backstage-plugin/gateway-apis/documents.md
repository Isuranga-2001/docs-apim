# Attaching Documents

Gateway-discovered APIs — self-hosted or OpenChoreo — can have documents at all now. This is new: before this release, the Docs tab for a gateway API had nothing to show, because a gateway has no document store of its own.

This page does not apply to on-prem WSO2 API Platform APIs — their documents remain unchanged and view-only, served from WSO2 itself.

## What you can do

Full CRUD on a gateway API's documents: add, view, edit metadata, and delete. Deletes are hard deletes.

![Adding a Document](../../assets/img/backstage-plugin/gateway-api-add-document.png)

Attached documents are listed on the Docs tab:

![Documents Tab](../../assets/img/backstage-plugin/gateway-api-documents-tab.png)

## Markdown only

Document attachments for gateway APIs accept **markdown only**. This is enforced in code, not a config option — the WSO2 API Portal ingests markdown documents, so that's the only format supported end to end. On-prem APIM document types are unaffected by this restriction.

## Where documents are stored

Documents are stored by the plugin itself — see [Storage and Database](../setup/storage-and-database.md) for the database it uses, how to point it elsewhere, and backup guidance. Uploads are validated client-side against `storage.documents.maxInlineSizeKb` before you can save, so oversized content is rejected immediately.

## Limitation: documents can become unreachable after an OpenChoreo redeploy

Documents are keyed partly by the ID the gateway reports for the API. For self-hosted gateway discovery this is expected to be stable. For OpenChoreo specifically, ID stability across a `RestApi` redeploy has not been verified — if the ID changes, a redeploy could leave a gateway API's existing documents unreachable under the new ID. They are **not deleted**, just no longer associated with the API you see in the catalog.
