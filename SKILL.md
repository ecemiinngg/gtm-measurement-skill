---
name: gtm-measurement-privacy
description: Google Tag Manager engineering reference plus real-world consent, privacy, session_id and user_id audit guardrails. Use when implementing, reviewing, debugging or auditing GTM (web or server-side), dataLayer integrations, Custom Templates, consent mode, or when answering technical GTM questions.
license: MIT
---

# GTM & Measurement Skill

Repository: https://github.com/ecemiinngg/gtm-measurement-skill

Two pillars:

1. **Measurement guardrails** – consent compliance, zero PII without consent, stable `session_id`, consented `user_id` and returning-user recognition.
2. **GTM engineering reference** – how GTM actually behaves: dataLayer and data model, triggers, variables, templates, containers, API and 360.

Detailed references:

- `references/consent-privacy-audit.md`
- `references/datalayer-and-data-model.md`
- `references/triggers-and-variables.md`
- `references/custom-templates.md`
- `references/containers-api-360.md`

## Pillar A – Consent and identity guardrails

1. **Consent first.** Set consent defaults before any measurement tag runs, using the **Consent Initialization – All Pages** trigger. Consent Initialization fires before Initialization and every other trigger. Re-apply stored choices for returning visitors on each page.
2. **Consent Mode v2 signals:** `ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`; related storage types `functionality_storage`, `personalization_storage`, `security_storage`.
3. **Built-in vs additional checks.** Google tags have built-in consent checks that adjust behaviour. Third-party pixels and Custom HTML have none: require **additional consent checks** on them. Audit with **Consent Overview**.
4. **Zero PII without consent.** If consent is not granted, never collect or transmit `user_id` or any identifying data (IDs, email, phone, hashed identifiers, PII in URLs). Verify in Preview (dataLayer and fired tags), Network payloads, cookies/localStorage/sessionStorage, and server-side outgoing requests.
5. **Stable `session_id`.** The session identifier must stay constant for the entire session: across page views, SPA route changes, mid-session consent updates, and server-side forwarding.
6. **Consented identity.** After consent is granted, `user_id` may be collected; when the user returns in later sessions they should be recognised and stitched with the same `user_id`. On withdrawal, stop sending it and clear consented identifiers.

Audit sequence: denied-by-default → reject → accept → session continuity → returning visit → server-side repeat → container consent review → document.

## Pillar B – GTM engineering reference (key principles)

### dataLayer and data model
- `dataLayer` is a global array; GTM keeps its own **data model** built from processed messages. Data Layer Variables read the model.
- GTM **caps the dataLayer array at 300 entries**; older entries drop off the array, but the data model keeps processed values.
- Valid pushes: plain objects `{...}`, multiple objects in one call, functions `function(){ this.get()/this.set() }`, and command arrays `['key.method', args...]`.
- **`dataLayer.push()` return value:** after GTM loads, it returns a boolean – `false` if a tag fired because of the push, `true` if none did. Before GTM loads it is a normal array and returns the new length.
- Merging: primitives – latest wins; objects – recursive merge; **arrays merge by index** (e.g. `[1,2,3]` then `[4,5]` → `[4,5,3]`). Version 2 Data Layer Variable uses recursive merge and dot notation; Version 1 returns only the last pushed value.
- Removing an item from the array does not clear the model; push `undefined` to clear a key.
- `google_tag_manager['GTM-XXXX'].dataLayer.reset()` clears GTM's data model.
- `eventCallback` runs after all tags for that event finish; `gtm.start` is the snippet execution timestamp.

### Triggers and variables
- Order: Consent Initialization → Initialization → Page View (`gtm.js`) → DOM Ready (`gtm.dom`) → Window Loaded (`gtm.load`).
- All Elements click → `gtm.click`; Just Links → `gtm.linkClick`. `stopPropagation()` can prevent Just Links detection.
- History Change detects `pushState`, `replaceState`, `popstate`.
- Listener triggers (Just Links, Form Submission, Timer) can be limited to certain pages with **Enable this trigger when…**; Element Visibility is configured differently.
- **Click Element** and **Form Element** both return DOM element objects, so they are functionally alike; "matches CSS selector" works best with the element variable.
- DOM Element variable returns text or an attribute value of the matched element.
- Custom tag firing schedule uses the time zone chosen in the tag settings, not automatically the visitor's clock.
- Tag sequencing can use `onHtmlSuccess()` / `onHtmlFailure()`; firing priority only orders start.

### Custom Templates
- Sandboxed JavaScript; APIs via `require()`; governed by permissions.
- Page injections available: **scripts** (`injectScript`), **image pixels** (`sendPixel`), **hidden iframes** (`injectHiddenIframe`).
- `callLater(fn)` runs the function asynchronously after current code returns.
- Server-side `getGoogleScript()` supports `'ANALYTICS'`, `'GTAG'`, `'GTM'`.
- Gallery repository requires `template.tpl`, `metadata.yaml`, `LICENSE`.

### Containers, API, 360
- Container types: Web, iOS, Android, AMP, Server.
- **New containers create an initial version automatically.**
- Edit permission: edit and create workspaces, but not versions or publishing. Approve adds versions. Publish adds publishing.
- Standard: 3 workspaces; default environments Live, Latest, Now Editing.
- GTM API manages accounts, containers, workspaces, tags, triggers, variables, versions, environments, zones, permissions via OAuth 2.0.
- GTM 360 only: **Zones**, **Approvals / Approval Queue**, unlimited workspaces, SLA/support.
- Preview mode does not prevent tags from sending hits.

### Community idiom
- GTM's publishing loader has shown the line **"Sing like no one is listening."**
