# Triggers, auto-events and built-in variables

Sources: Google Tag Manager Help (About triggers, Page view triggers, Built-in variables, Prioritization); Simo Ahava "#GTMTips: Enable And Fire Triggers In Google Tag Manager" and "Track Form Engagement With Google Tag Manager".

## Page-load trigger order

1. **Consent Initialization** (`gtm.init_consent`) – consent defaults / CMP tags. Fires before everything else.
2. **Initialization** (`gtm.init`) – Google tag and tags others depend on.
3. **Page View / Container Loaded** (`gtm.js`).
4. **DOM Ready** (`gtm.dom`).
5. **Window Loaded** (`gtm.load`).

Each web container includes **Consent Initialization - All Pages** and **Initialization - All Pages** triggers by default.

## Trigger types (web)

Consent Initialization, Initialization, Page View, DOM Ready, Window Loaded, Click – All Elements, Click – Just Links, Element Visibility, Form Submission, Scroll Depth, YouTube Video, Custom Event, History Change, JavaScript Error, Timer, Trigger Group.

Underlying dataLayer events include `gtm.click`, `gtm.linkClick`, `gtm.formSubmit`, `gtm.elementVisibility`, `gtm.scrollDepth`, `gtm.video`, `gtm.historyChange`, `gtm.timer`, `gtm.pageError`.

- **Click – All Elements** pushes `gtm.click`; **Click – Just Links** pushes `gtm.linkClick` and resolves to the `<a>` element even when a nested child was clicked. If a site calls `event.stopPropagation()`, the click may never reach GTM's document-level listener.
- **History Change** listens to `pushState`, `replaceState` and `popstate`.
- **JavaScript Error** fires on uncaught errors (not errors handled by `try...catch`).
- **YouTube Video** works only with YouTube embeds.

## "Enable this trigger when…" vs "Fire this trigger on…"

Listener-based auto-event triggers (Just Links, Form Submission, Timer, and similar) have an **Enable this trigger when…** condition that decides **on which pages the listener is attached at all**. Use page variables (Page URL, Page Path) there, not click/form variables, which only exist after the event.

## Just Links and Form Submission options

- **Wait for Tags** (Just Links): delays navigation until tags fired by the click finish or the timeout passes.
- **Check Validation** (Form Submission): fires only if the form's default action was not prevented (`preventDefault`).

## Built-in variables for elements

- **Click Element** returns the DOM element that was clicked (an HTML object). **Form Element** returns the DOM element of the submitted form (an HTML object). Both return element objects, so both can be used the same way, e.g. `{{Form Element}}.querySelector(...)` or "matches CSS selector".
- Click Classes / Click ID / Click Text / Click URL return strings; **Click Element** is the one to use with "matches CSS selector" when you need to match the element or its ancestors.
- **DOM Element** variable returns the text content or a chosen attribute of the first matching element (by ID or CSS selector).

## Tag settings

- **Tag firing options**: Once per event, Once per page, Unlimited.
- **Tag sequencing**: fire a setup tag before, and a cleanup tag after, the main tag. Setup/cleanup can require the previous tag to succeed; Custom HTML tags can signal this with `onHtmlSuccess()` / `onHtmlFailure()`.
- **Tag firing priority**: higher numbers start first among tags fired by the same event; it does not wait for earlier tags to finish.
- **Custom tag firing schedule**: start and end date/time under Advanced Settings. The schedule is evaluated in the time zone selected in the tag's schedule settings (you pick the time zone together with the start and end dates), not automatically the visitor's browser clock.
- **Additional Tag Metadata** (Advanced Settings) attaches key/value metadata to the tag, exposed in the object passed to `eventCallback`.
