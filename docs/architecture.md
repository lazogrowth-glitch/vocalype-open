# Public Architecture Overview

Vocalype is organized around a desktop-first workflow:

1. Capture a user's spoken note.
2. Convert speech into text.
3. Transform the raw note into a workflow-specific output.
4. Let the user review, edit, and paste or send the result in their existing tools.

## Main Product Areas

- Desktop experience: recording controls, settings, history, and review flows.
- Workflow outputs: summaries, follow-ups, candidate messages, CRM notes, and other structured text.
- Integrations: tools such as email, CRM, ATS, calendar, or browser workflows.
- Account and billing: private service-side systems outside this repository.
- Privacy and security: local-first handling where possible, with controlled cloud paths when enabled.

## What Is Not Documented Here

This public architecture does not describe private implementation details such as:

- exact transcription routing
- model selection and fallback logic
- authentication flows
- license signing and verification
- paid plan enforcement
- deployment topology
- admin endpoints
- analytics implementation
- internal automation

Those details are intentionally excluded to protect users and the business.
