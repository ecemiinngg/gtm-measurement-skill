# dataLayer and GTM's data model

Sources: Simo Ahava, "Google Tag Manager's Data Model" (2014) and "100+ Google Tag Manager Learnings" (2017); "#GTMTips: Data Layer Variable Versions Explained"; Google Tag Platform data layer docs; community Q&A on the `dataLayer.push()` return value.

## Two different things

- **`dataLayer`** is a plain global JavaScript array on the page. It is tool-agnostic: any script can read it.
- **GTM's data model** is GTM's internal store. GTM treats `dataLayer` as a message queue: every object pushed is processed (first in, first out) and merged into the data model. Variables such as the Data Layer Variable read from the data model, not from the array.

Consequences:

- Removing an object from the `dataLayer` array does **not** remove its values from the data model. To clear a key, push `undefined` (or `null`) for it.
- `window.google_tag_manager['GTM-XXXX'].dataLayer` exposes the data model. Its `.get(key)` / `.set(key, value)` read and write the model. Calling `.reset()` clears GTM's data model (not the array on the page).

## Initialising

```js
window.dataLayer = window.dataLayer || [];
```

Always push; never overwrite `dataLayer` after GTM has loaded, because overwriting drops GTM's `.push()` listener.

## Array length cap

The GTM container library **caps the `dataLayer` array at 300 entries**. When the 301st item is pushed, the oldest entry is removed from the array. The data model is not affected, because messages are processed as they are pushed.

## What can be pushed

| Push | Effect |
| --- | --- |
| `dataLayer.push({ ... })` | Plain object message. Processed into the data model. Only an `event` key can trigger tags. |
| `dataLayer.push({...}, {...})` | Several messages in one call; each is processed in order. |
| `dataLayer.push(function() { ... })` | Function message. Inside it, `this` is the data model interface with `this.get(key)` and `this.set(key, value)`. Use it to read or transform model values. |
| `dataLayer.push(['key.push', 4, 5])` | Command array: first element is `"key.method"`, the rest are arguments (e.g. array `push`, `splice`). |

Only `.push()` is observed by GTM. Other array methods do not notify GTM.

## Return value of `dataLayer.push()`

- Before GTM loads, `dataLayer` is an ordinary array, so `push()` returns the new array length.
- After GTM loads, GTM has replaced `dataLayer.push()` with its own listener. The call returns a **boolean**: `false` if a tag fired in response to the push, `true` if no tag fired. (Observed and explained in community Q&A; the boolean reflects GTM's processing, not array length.)
- GTM also adds `gtm.uniqueEventId` to processed messages.

## Merging: objects and arrays

When a message is merged into the data model:

- **Primitive values** (string, number, boolean): the latest pushed value wins.
- **Plain objects** are **recursively merged**: shared keys are updated, new keys are added, untouched keys stay.
- **Arrays are objects too**, with numeric keys `0, 1, 2, ...`. Pushing an array onto an existing array **recursively merges by index**: indices present in the new array overwrite, indices missing from the new array keep their old values.
  - Example: model has `items: [1, 2, 3]`; push `{items: [4, 5]}`; result is **`[4, 5, 3]`**.
  - To replace or append to an array cleanly, reset it first (push `undefined`) or use a command array.
- If the type of a key changes (e.g. object to string), the new value replaces the old one.

### Data Layer Variable versions

- **Version 2** (default): supports dot notation for nested keys and array indices (`products.0.name`), and returns the recursively merged value.
- **Version 1**: no dot notation; returns only the most recently pushed value for the key, with no merge. Useful for Enhanced Ecommerce objects so earlier payloads are not re-sent.

## Event timing

- Triggers fire only when an `event` key is pushed. Variable values are frozen for the tags of that event; values pushed after the event are not visible to tags fired by it.
- `eventCallback`: a function in a pushed object that runs once all tags triggered by that event have finished (or timed out via `eventTimeout`).
- `gtm.start` is the timestamp recorded when the container snippet runs, used for timing.

## Snippet

The container snippet (1) creates `dataLayer` if missing, (2) pushes `{'gtm.start': <timestamp>, event: 'gtm.js'}`, and (3) loads `gtm.js` asynchronously. It belongs in `<head>` but works almost anywhere. The `<noscript>` part loads an HTML file in an iframe for browsers with JavaScript disabled.
