# AI Guardrail

AI Guardrail is a Slack-first AI tool approval desk for small businesses.

It answers a narrower, safer question than “is this AI tool safe?”:

> Is this vendor/product/plan tier approved for this data class under the current policy and evidence snapshot?

## MVP

- Curated fixture directory for common AI tools
- Deterministic policy-as-rules decisions: Approved, Needs review, Not approved
- Evidence provenance, freshness, and confidence indicators
- Admin policy controls and explicit approval workflow
- Review queue and auditable decision history
- Slack-shaped response preview for the future `/check-ai` flow
- Read-only demo mode with no live fetches and no employee message retention

## Security posture

This demo intentionally does not claim “safe,” does not use weighted risk scores, and does not allow automation to create an approval. An approval must be backed by curated evidence or an explicit admin decision. Live crawling, Slack OAuth/signature verification, durable jobs, tenant isolation, and server-side persistence are integration work for the next phase.

## Run

Open `index.html` directly, or deploy the repository as a static Vercel project.

## Roadmap

1. Add authenticated tenant persistence with Postgres/Supabase and RLS.
2. Add Slack OIDC, signed slash-command verification, replay protection, and minimal scopes.
3. Add a hardened queued fetcher with DNS pinning, redirect revalidation, size limits, and content provenance.
4. Add human-reviewed evidence ingestion and an extraction/evaluation harness.
5. Add production observability, dependency scanning, CODEOWNERS, and deployment protection.
