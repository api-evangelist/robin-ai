# Robin AI

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Robin AI is a London-headquartered legal intelligence platform founded in 2019 by former Clifford Chance disputes lawyer Richard Robinson and machine learning researcher James Clough. The platform automates contract review, drafting, search, obligation tracking, and structured extraction for enterprise legal teams via a Microsoft Word add-in, a web workspace, and a public REST API. Robin AI shipped on Anthropic's Claude models (Claude 3 entered the stack in March 2024) and processed 500k+ documents for customers including KPMG, PwC, Pfizer, GE, UBS, and PepsiCo, advertising 80% faster contract review and 3-second clause search. The company's public-facing Robin Legal Intelligence Platform API (openapi 3.1.0, version 0.2.0-dev, base URL https://api.robinai.com, X-API-Key auth) exposes Documents, Templates, Tables, Properties, and Groups — the Tables API is the flagship extraction surface that turns unstructured legal text into clean structured data tables for CLMs, CRMs, ERPs, BI dashboards, and risk engines. NOTE Robin AI collapsed in late 2025 after failing to close a $50M funding round; the managed services arm was acquired by Scissero in December 2025 and the engineering team was acqui-hired by Microsoft in January 2026 to strengthen Word's legal AI capabilities. This profile documents the API surface as it was published at robinai.com/robin-api.

**Areas:** Legal · Legal Tech · Contract Review · Contract Analysis · Contract Lifecycle Management · Document Extraction · Structured Data · Legal AI · Artificial Intelligence · Word Add-In · Playbooks · Redlining

## Robin AI on APIs.io

Everything profiled for Robin AI is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/robin-ai/](https://apis.io/providers/robin-ai/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Robin AI Documents API](https://apis.io/apis/robin-ai/robin-ai-documents-api/) — Upload and manage legal documents
- [Robin AI Groups API](https://apis.io/apis/robin-ai/robin-ai-groups-api/) — Organizational containers for documents and tables
- [Robin AI Properties API](https://apis.io/apis/robin-ai/robin-ai-properties-api/) — Typed custom property definitions for documents
- [Robin AI Tables API](https://apis.io/apis/robin-ai/robin-ai-tables-api/) — Bulk structured extraction from contract portfolios
- [Robin AI Templates API](https://apis.io/apis/robin-ai/robin-ai-templates-api/) — Reusable prompt sets that drive Table extraction

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Robin AI Agentic Access](https://apis.io/agentic-access/robin-ai/robin-ai-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [Robin AI Document](https://apis.io/schemas/robin-ai/robin-ai-document/)
- [Robin AI Table](https://apis.io/schemas/robin-ai/robin-ai-table/)
- [Robin AI Template](https://apis.io/schemas/robin-ai/robin-ai-template/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Robin AI Document Structure](https://apis.io/json-structure/robin-ai/robin-ai-document-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Robin Ai Context](https://apis.io/jsonld/robin-ai/robin-ai-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Robin AI Vocabulary](https://apis.io/vocabularies/robin-ai/robin-ai-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Robin AI Create Document Example](https://apis.io/examples/robin-ai/robin-ai-create-document-example/)
- [Robin AI Create Table Example](https://apis.io/examples/robin-ai/robin-ai-create-table-example/)
- [Robin AI List Table Results Example](https://apis.io/examples/robin-ai/robin-ai-list-table-results-example/)

#### Collections (6)

Postman and Open Collection request collections.

- [Robin Legal Intelligence Platform API](https://apis.io/collections/robin-ai/open-robin-ai/)
- [Robin Legal Intelligence Platform Documents API](https://apis.io/collections/robin-ai/open-robin-ai-documents-api/)
- [Robin Legal Intelligence Platform Documents Groups API](https://apis.io/collections/robin-ai/open-robin-ai-groups-api/)
- [Robin Legal Intelligence Platform Documents Properties API](https://apis.io/collections/robin-ai/open-robin-ai-properties-api/)
- [Robin Legal Intelligence Platform Documents Tables API](https://apis.io/collections/robin-ai/open-robin-ai-tables-api/)
- [Robin Legal Intelligence Platform Documents Templates API](https://apis.io/collections/robin-ai/open-robin-ai-templates-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Robin AI — jsonschema rules](https://apis.io/rules/robin-ai/robin-ai-jsonschema-spectral-rules/)
- [Robin AI API Rules](https://apis.io/rules/robin-ai/robin-ai-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Robin AI Authentication](https://apis.io/security/robin-ai/robin-ai-authentication/)
- [Robin AI Domain Security](https://apis.io/security/robin-ai/robin-ai-domain-security/)
- [Robin AI Trust Center](https://apis.io/security/robin-ai/robin-ai-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Robin AI Plans Pricing](https://apis.io/plans/robin-ai/robin-ai-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Robin AI Rate Limits](https://apis.io/rate-limits/robin-ai/robin-ai-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Robin AI Finops](https://apis.io/finops/robin-ai/robin-ai-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://robinai.com)
- [Documentation](https://robinai.com/robin-api)
- [Pricing](https://robinai.com/pricing)
- [Support](https://robinai.com/help)
- [Blog](https://robinai.com/news-and-resources/blog)
- [Compliance](https://robinai.com/security)
- [Trust centre](https://security.robinai.com)
- [Terms of service](https://robinai.com/terms)
- [Privacy policy](https://robinai.com/privacy)
- [GitHub](https://github.com/ai-robin)

## API Evangelist rating

**Kin Score 38.6** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 67.9 |
| Contract quality | 62.7 |
| Contract governance | 13.6 |
| Operational transparency | 4.8 |
| Developer ergonomics | 39.3 |
| Access clarity | 33.0 |

**Agent readiness 31.2** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 15.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/robin-ai/](https://apis.io/providers/robin-ai/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Robin AI: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/robin-ai/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
