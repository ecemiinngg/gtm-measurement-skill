# Custom Templates and sandboxed JavaScript

Sources: Google for Developers – Custom template APIs (web), Custom template permissions, Server-side tagging APIs.

## Model

- Templates (tag, variable, and on the server: client, tag, variable) are written in **sandboxed JavaScript**: a restricted subset with no direct access to `window`, `document`, `eval`, or arbitrary globals. Everything external goes through APIs obtained with `require()`.
- Each API has **permissions** (e.g. `inject_script`, `inject_hidden_iframe`, `access_globals`, `read_data_layer`, `get_cookies`). Permissions are declared in the template and shown to the user when importing.

## Injecting things into the page (web)

| API | What it injects | Permission |
| --- | --- | --- |
| `injectScript(url, onSuccess, onFailure[, cacheToken])` | a `<script>` loaded asynchronously | `inject_script` |
| `injectHiddenIframe(url, onSuccess)` | an invisible `<iframe>` | `inject_hidden_iframe` |
| `sendPixel(url, onSuccess, onFailure)` | an image pixel request (`<img>`-style) | `send_pixel` |

There is no general API to inject arbitrary `<div>` elements. So the element types templates can inject are **scripts, image pixels and hidden iframes**.

## Useful web APIs

- `callInWindow(path, ...args)` – call a global function.
- `copyFromWindow`, `copyFromDataLayer`, `setInWindow`, `aliasInWindow`, `createQueue`, `createArgumentsQueue`.
- `callLater(fn)` – schedules `fn` to run **after the current code returns** (like `setTimeout(fn, 0)`), i.e. asynchronously.
- `addConsentListener`, `isConsentGranted`, `gtagSet` (e.g. `ads_data_redaction`, `url_passthrough`).
- `sha256` exists but is asynchronous; variable templates must return synchronously, so it is unsuitable there.
- Templates cannot manage GTM users or container configuration; that is the job of the GTM API.

## Server-side APIs

- `getGoogleScript(script[, options])` retrieves one of a predetermined set of Google scripts and returns a promise. **Supported values: `'ANALYTICS'`, `'GTAG'`, `'GTM'`.**
- Server containers have **Clients** that claim incoming HTTP requests and turn them into event data for tags.

## Community Template Gallery

- A template repository on GitHub needs `template.tpl`, `metadata.yaml` and `LICENSE` (README recommended).
- Anyone can submit; verified-vendor status is not required. Tests are good practice.
