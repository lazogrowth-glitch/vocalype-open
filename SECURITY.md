# Security Policy

## Reporting a Vulnerability

Please do not open public issues for vulnerabilities or private data exposure.

Send a private report to the maintainer with:

- affected area
- impact
- reproduction steps
- screenshots or logs with secrets removed
- whether user data, transcripts, auth tokens, billing data, or local files may be affected

## Public Repository Boundary

This public repository intentionally excludes:

- authentication implementation
- backend implementation
- billing and licensing logic
- admin tooling
- deployment workflows
- private environment variables
- model download and verification internals
- local secret storage implementation

## Sensitive Data

Never include any of the following in issues, pull requests, or discussions:

- API keys
- JWTs or refresh tokens
- Stripe data
- PostHog keys
- database URLs
- email credentials
- customer data
- call transcripts
- private business documents
