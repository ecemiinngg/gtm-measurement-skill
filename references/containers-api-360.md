# Containers, permissions, GTM API, GTM 360

Sources: Google Tag Manager Help (release notes, publishing/versions/approvals, Zones), Tag Manager API overview and reference, Google blog "Tag Manager 360: From Approvals to Zones", Bounteous "What Features Are Available in Google Tag Manager 360?".

## Container types

Web, iOS (Firebase), Android (Firebase), AMP, Server. Mobile app containers do not support Custom HTML / arbitrary JavaScript tags; custom logic uses Function Call tags mapped to functions in the app.

## Container creation

- **New containers create an initial version automatically** (GTM release notes). This lets Tag Assistant / preview work on a brand-new container.
- A container without a published version does not serve a working `gtm.js`.
- Some built-in variables (e.g. Page URL, Page Hostname, Page Path, Referrer, Event) are enabled by default.

## Permissions

- Account level: Administrator, User.
- Container level: No access, Read, Edit, Approve, Publish.
  - **Edit**: create/edit tags, triggers, variables and workspaces; cannot create versions or publish.
  - **Approve**: Edit rights plus creating versions.
  - **Publish**: full control including publishing.
- An account administrator does not automatically have access to every container; container permissions are set separately.
- Workspace access cannot be restricted per workspace.

## Workspaces, versions, environments

- Standard GTM: up to 3 workspaces (Default + 2). GTM 360: unlimited workspaces.
- Default environments: **Live**, **Latest**, **Now Editing** (plus custom environments).

## GTM API (REST v2)

Can manage accounts, containers, destinations, workspaces, tags, triggers, variables, built-in variables, clients, templates, transformations, folders, zones, environments, versions (create, publish, get, live), and user permissions. Authorization: OAuth 2.0.

- Container versions can be exported/imported as JSON in the UI; the API exposes version resources (`versions.get`, `workspaces.create_version`) rather than a dedicated export/import workflow.
- Zones have API resources (`...workspaces.zones.create`), so zones can be created through the API.

## GTM 360 vs standard

GTM 360 adds enterprise features: **Zones**, the **Approval Queue / Approvals** workflow, **unlimited workspaces**, plus SLA and support. Environments and server containers are available in standard GTM.

## Zones

Zones let a main container load other linked containers on pages within defined boundaries, optionally with type restrictions on which tags/triggers/variables the linked containers may use.

## Preview and debug

- Preview mode uses Tag Assistant. Tags still execute and can send requests in preview; preview does not block hits.
- Debug communication between the page and the preview UI uses `window.postMessage`.

## Other platform facts

- Custom JavaScript variables are evaluated with `eval`-style execution, which is why a strict CSP needs `unsafe-eval`.
- The GTM library bundles a Sizzle-derived selector engine (jQuery-inspired code); it does not load jQuery.
- Accounts can hold up to 500 containers.
- Safari ITP restricts cookie lifetime; it does not block GTM from loading.
