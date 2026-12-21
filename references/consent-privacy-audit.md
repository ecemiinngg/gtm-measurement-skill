# Consent, privacy and identity guardrails (audit guide)

Sources: Google Tag Manager Help – "Tag Manager consent mode support", "Consent mode reference"; Google for Developers – consent mode guides and template APIs (`setDefaultConsentState`, `updateConsentState`, `isConsentGranted`, `addConsentListener`). The identity and session rules below are measurement-governance requirements for analytics integrations.

## 1. Consent Mode v2 signals

| Signal | Controls |
| --- | --- |
| `ad_storage` | Storage (cookies) related to advertising |
| `analytics_storage` | Storage related to analytics (e.g. visit duration, `_ga`) |
| `ad_user_data` | Sending user data related to advertising to Google (enhanced conversions, conversion tracking) |
| `ad_personalization` | Personalized advertising / remarketing |
| `functionality_storage` | Storage for site functionality (e.g. language) |
| `personalization_storage` | Storage for personalization (e.g. recommendations) |
| `security_storage` | Storage for security (authentication, fraud prevention) |

Rules:

- **Defaults first.** Consent defaults (`denied` where consent is required) must be set **before** any tag that could write storage or send data. Use the **Consent Initialization – All Pages** trigger for the CMP / default tag. It fires before Initialization and all other triggers.
- Defaults should be region-scoped where the law differs by region.
- **Updates** happen when the user interacts with the banner; returning visitors must get their stored choice re-applied on every page before measurement tags run.
- In custom templates, use `setDefaultConsentState` / `updateConsentState`, not `gtag('consent', ...)`, because gtag commands are queued and may run too late.

## 2. Built-in vs additional consent checks

- **Built-in consent checks**: Google tags (Google tag, GA4, Google Ads, Floodlight) change their own behaviour based on consent (cookieless pings when denied). Built-in checks do not stop the tag from loading.
- **Additional consent checks** (tag > Advanced Settings > Consent Settings): "Require additional consent for tag to fire" blocks the tag unless **all** listed consent types are `granted`.
- **Third-party and Custom HTML tags have no built-in checks.** Every non-Google tag (Meta, TikTok, LinkedIn, Hotjar, Custom HTML, custom templates without consent logic) must have additional consent checks configured, or implement its own consent gating. Use **Consent Overview** (Admin > Container Settings > Enable consent overview) to find tags with consent "Not set".

## 3. Zero PII / no `user_id` without consent

When consent is **not** granted, `user_id` and any user-identifying or personal data must **never** be collected or transmitted. Personal data includes: user/customer IDs, email, phone, name, address, hashed identifiers used for matching, precise identifiers placed in URLs, and free-text form values.

Checks:

1. **Data layer**: with consent denied (fresh session, banner rejected), inspect the dataLayer in Preview. No `user_id`, `email`, `phone`, or hashed PII keys should be present. Prefer pushing identity only after the consent update event.
2. **Preview mode**: confirm tags that carry identity did not fire, or fired without identity fields. Check each event's resolved variables.
3. **Network payloads**: in DevTools > Network, filter requests to collection endpoints (`collect`, `g/collect`, `facebook.com/tr`, vendor endpoints) and server-side endpoint (`/g/collect` on your tagging domain). Search payloads for `uid`, `user_id`, `em=`, `ph=`, `external_id`, emails, phone numbers. None may appear while denied.
4. **Cookies / localStorage / sessionStorage**: Application tab. No identity cookie or stored user ID while denied. Only strictly necessary storage.
5. **URL**: no PII in query strings or fragments that page_location would send.
6. **Server-side GTM**: inspect incoming requests and outgoing vendor requests in the server preview; ensure transformations/redaction remove identifiers when consent is denied.

## 4. Constant `session_id` within a session

`session_id` (GA4 `ga_session_id`, or a first-party session identifier) must stay **constant for the whole session**.

Risks that accidentally reset it:

- Regenerating the ID on every page view instead of reading the stored value.
- SPA route changes re-running initialisation code.
- Consent updates mid-session that re-initialise tags or clear storage.
- Multiple tags/containers generating their own IDs.
- Server-side GTM forwarding that drops or rewrites the session cookie / `session_id` parameter, or sets cookies without the correct domain.
- Session timeout handled inconsistently between client and server.

Checks: record `session_id` (e.g. `sid` in GA4 requests) on landing, after SPA navigation, after accepting/rejecting consent mid-session, and on the server-side forwarded request. All values must match within the session; a new session should only start after the defined inactivity timeout or campaign rules.

## 5. Post-consent `user_id` and returning-user recognition

Once consent **is** granted:

- `user_id` may be collected (e.g. set on login or from the logged-in state) and sent with events.
- When the same user returns in a later session, they should be recognised: persist the identifier in a consent-allowed first-party store or re-derive it from the logged-in state, and send the same `user_id` so sessions are stitched.
- If the user later withdraws consent, stop sending `user_id` and clear stored identifiers that consent covered.
- Never use `user_id` for users who did not consent, and never put PII (email, phone) directly into `user_id`.

Checks: log in and consent → `user_id` present. Close tab, return later (new session) → same `user_id` sent, same user recognised. Reject/withdraw → `user_id` absent.

## 6. Practical audit workflow

1. Prepare: clean browser profile, DevTools open (Network with "Preserve log", Application tab), GTM Preview connected.
2. **Denied by default**: load page before interacting with the banner. Verify defaults are `denied`, no identity data in dataLayer, no PII in network requests, no non-essential cookies.
3. **Reject all**: verify state stays denied and no identity is stored or sent across page views.
4. **Accept all**: verify consent `update` to `granted`, tags fire, `user_id` appears only now (if logged in).
5. **Session continuity**: navigate across pages and SPA routes, change consent mid-session; confirm `session_id` is unchanged.
6. **Returning visit**: new session later; confirm recognised `user_id` (consented users) and a new `session_id`.
7. **Server-side**: repeat 2–6 on the server container preview and outgoing requests.
8. **Container review**: Consent Overview – every non-Google tag configured; CMP tag on Consent Initialization.
9. Document findings with screenshots of Preview, Network payloads and storage.
