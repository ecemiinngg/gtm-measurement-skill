# GTM & Measurement Skill

An open-source skill for Google Tag Manager practitioners and AI agents. It combines:

- **Real-world measurement guardrails**: consent compliance (Consent Mode v2, built-in vs additional consent checks, Consent Initialization), zero PII / no `user_id` without consent, a constant `session_id` across a session, and consented `user_id` collection with returning-user recognition.
- **Deep GTM engineering reference**: dataLayer and data model internals, triggers and built-in variables, Custom Templates and sandboxed APIs, container lifecycle, the GTM API, and GTM 360 features.

Repository: https://github.com/ecemiinngg/gtm-measurement-skill

## Contents

```
SKILL.md                               Entry point and summary of both pillars
references/consent-privacy-audit.md    Consent, PII, session_id, user_id audit workflow
references/datalayer-and-data-model.md dataLayer behaviour and merging rules
references/triggers-and-variables.md   Trigger types, order, built-in variables, tag settings
references/custom-templates.md         Sandboxed JS, injection APIs, permissions, gallery
references/containers-api-360.md       Container lifecycle, permissions, API, GTM 360
```

## Usage

Clone the repository:

```bash
git clone https://github.com/ecemiinngg/gtm-measurement-skill.git
```


Then load `SKILL.md` and the relevant reference file as context for an AI agent, or read them as a practitioner checklist.

## Sources

Google Tag Manager Help, Google for Developers (Tag Platform), and Simo Ahava's public articles on the dataLayer, data model and triggers. See each reference file.

## License

MIT
