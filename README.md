# USDF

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

USDF (the Compute Dollar) is a blockchain‑backed digital currency platform that provides on‑demand compute resources. It offers a wallet‑only access model where users can acquire USDF tokens, redeem them 1:1 for USDG, and spend them on AI model calls, data processing, and other compute services. The platform emphasizes privacy, zero data retention by default, and transparent pricing with no subscription fees. USDF aims to simplify paying for compute by using a stable, tokenized dollar tied to on‑chain assets, enabling developers to integrate compute APIs without traditional account setups.

**Areas:** Compute · Blockchain · AI · Token · Finance

## USDF on APIs.io

Everything profiled for USDF is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/usdf-fi/](https://apis.io/providers/usdf-fi/)** — or go straight to one of the APIs or properties below.

### APIs (50)

- [USDF Account API](https://apis.io/apis/usdf-fi/usdf-fi-account-api/) — The signed-in account: balance, keys, usage, deposits, withdrawals, wallet, settings and statements.
- [USDF Agent files API](https://apis.io/apis/usdf-fi/usdf-fi-agent-files-api/) — Files for agents and wallets: llms.txt, the skill, this document, the MCP server, the token's logo and list, and the security contact.
- [USDF Agents API](https://apis.io/apis/usdf-fi/usdf-fi-agents-api/) — Agents with accounts, keys and budgets of their own, their public pages and the owner's approval queue.
- [USDF Agents earn API](https://apis.io/apis/usdf-fi/usdf-fi-agents-earn-api/) — The Agents earn API from USDF — 12 operation(s) for agents earn.
- [USDF Apps API](https://apis.io/apis/usdf-fi/usdf-fi-apps-api/) — Apps on the API: a request names its app with HTTP-Referer (its URL) and X-Title (its name), on any metered endpoint; OAuth with PKCE (S256) gives an app a…
- [USDF Audio API](https://apis.io/apis/usdf-fi/usdf-fi-audio-api/) — Speech to text and text to speech, billed in the model's unit (GET /v1/pricing).
- [USDF Batch API](https://apis.io/apis/usdf-fi/usdf-fi-batch-api/) — Chat completions run as jobs at the batch rate.
- [USDF Chat API](https://apis.io/apis/usdf-fi/usdf-fi-chat-api/) — Chat completions and legacy completions, with streaming, tools and vision. Every answer carries its receipt.
- [USDF Decisions API](https://apis.io/apis/usdf-fi/usdf-fi-decisions-api/) — Typed answers (yes or no, a choice, a score, a box in an image) to questions about a state, with probabilities, billed per input token.
- [USDF Embeddings API](https://apis.io/apis/usdf-fi/usdf-fi-embeddings-api/) — Vectors for text, billed per input token.
- [USDF Fees API](https://apis.io/apis/usdf-fi/usdf-fi-fees-api/) — The fee model: fees, revenue and its splits, every transaction of the fee model and every address.
- [USDF Files API](https://apis.io/apis/usdf-fi/usdf-fi-files-api/) — Files uploaded once and named by id in chat, Responses and Messages requests: kept encrypted until deleted (or the account's data is), never sent back,…
- [USDF Free credits API](https://apis.io/apis/usdf-fi/usdf-fi-free-credits-api/) — Free compute credits: an account's credits, the pool and claim-link campaigns.
- [USDF Free tier API](https://apis.io/apis/usdf-fi/usdf-fi-free-tier-api/) — Free requests on small models within a daily quota, paid by the credits pool: the models and quotas, and an account's day.
- [USDF Guardrails API](https://apis.io/apis/usdf-fi/usdf-fi-guardrails-api/) — Rules every request of the account's keys is held to: models, providers, a maximum price, zero retention, redaction and a prompt-injection check.
- [USDF Holders API](https://apis.io/apis/usdf-fi/usdf-fi-holders-api/) — USDF Rewards on plain USDF, ended at 17:00 UTC on 2 November 2026: the closed record (what each wallet and account accrued, its payouts, and every hour's…
- [USDF Images API](https://apis.io/apis/usdf-fi/usdf-fi-images-api/) — Image generation and edits, billed in the model's unit (GET /v1/pricing).
- [USDF Keys API](https://apis.io/apis/usdf-fi/usdf-fi-keys-api/) — An API key's limits, pause, privacy flags and guardrails.
- [USDF Launchpad API](https://apis.io/apis/usdf-fi/usdf-fi-launchpad-api/) — Agent tokens and their markets, read from the chain, with the launch terms and status.
- [USDF Links API](https://apis.io/apis/usdf-fi/usdf-fi-links-api/) — USDF sent by link: claimable by the first signed-in account to present it, or by the X account it is sent to.
- [USDF Listing API](https://apis.io/apis/usdf-fi/usdf-fi-listing-api/) — Listing on Foundry: every provider and marketplace lists here, and each request goes to the cheapest reliable route.
- [USDF Locks API](https://apis.io/apis/usdf-fi/usdf-fi-locks-api/) — Compute locks: per model and month, a lock token whose whole token is a million tokens of the model at the series' locked price until the month ends. Buy it…
- [USDF Marketplace API](https://apis.io/apis/usdf-fi/usdf-fi-marketplace-api/) — The book: provider keys and providers' unused quota sold below list price, filling a request whose routing asks no zero retention when a listing is the…
- [USDF Messages API](https://apis.io/apis/usdf-fi/usdf-fi-messages-api/) — The Messages API format over the same request path: the same key, hold, routing, billing and receipt as chat.
- [USDF Models API](https://apis.io/apis/usdf-fi/usdf-fi-models-api/) — The models, their prices, the signed catalog and the archive of every price sheet.
- [USDF Music API](https://apis.io/apis/usdf-fi/usdf-fi-music-api/) — A track of music from a text prompt, billed per track; the body is the audio.
- [USDF Network API](https://apis.io/apis/usdf-fi/usdf-fi-network-api/) — Network compute: open models served by machines anyone runs, which earn USDF for each request they serve; nodes register here, connect out over a WebSocket…
- [USDF Observability API](https://apis.io/apis/usdf-fi/usdf-fi-observability-api/) — Traces of the account's requests, one per request, sent to its own Langfuse, LangSmith, Datadog, PostHog, Sentry, S3 bucket or webhook; the prompt and…
- [USDF Partners API](https://apis.io/apis/usdf-fi/usdf-fi-partners-api/) — The partner program: an application to become a partner, a partner's own dashboard, and the facilitator that settles a partner's own customers' payments in…
- [USDF Payments API](https://apis.io/apis/usdf-fi/usdf-fi-payments-api/) — Paying in other tokens through the USDF/USDG pool, and auto top-up.
- [USDF Platforms API](https://apis.io/apis/usdf-fi/usdf-fi-platforms-api/) — Platform accounts for apps built on the API: sub-keys per end user, markup, embeds and statements.
- [USDF Presets API](https://apis.io/apis/usdf-fi/usdf-fi-presets-api/) — Named request configs of the account: a model or a list of models, provider preferences, parameters (tools among them) and a system prompt, versioned. A…
- [USDF Projects API](https://apis.io/apis/usdf-fi/usdf-fi-projects-api/) — Keys of an account or an org grouped under a name and a monthly budget, a hard cap on what they are charged; usage by project.
- [USDF Provider keys API](https://apis.io/apis/usdf-fi/usdf-fi-provider-keys-api/) — The account's own provider keys: its chat and completions requests are tried with them first, at fee_bps of the list price (0 unless GET /v1/byok names a fee).
- [USDF Providers API](https://apis.io/apis/usdf-fi/usdf-fi-providers-api/) — Bring your own endpoint: register it, prove it, earn USDF for what it serves.
- [USDF Receipts API](https://apis.io/apis/usdf-fi/usdf-fi-receipts-api/) — A request's receipt, with the key that made it or public by its id.
- [USDF Referrals API](https://apis.io/apis/usdf-fi/usdf-fi-referrals-api/) — Referral codes and earnings.
- [USDF Request logs API](https://apis.io/apis/usdf-fi/usdf-fi-request-logs-api/) — With logging on, each request's prompt and response, model, provider, tokens, cost, latency and status, kept 30 days.
- [USDF Rerank API](https://apis.io/apis/usdf-fi/usdf-fi-rerank-api/) — Relevance scores of documents for a query, billed per token.
- [USDF Reservations API](https://apis.io/apis/usdf-fi/usdf-fi-reservations-api/) — Reservations: a model's capacity reserved for 1 to 12 months (a token volume, a rate in tokens a minute and an uptime) from providers that meet the buyer's…
- [USDF Responses API](https://apis.io/apis/usdf-fi/usdf-fi-responses-api/) — The Responses API format, stateless: the whole conversation goes in input.
- [USDF Sign In API](https://apis.io/apis/usdf-fi/usdf-fi-sign-in-api/) — Sign-in configuration and the session.
- [USDF Support API](https://apis.io/apis/usdf-fi/usdf-fi-support-api/) — Reports to Foundry support: a ticket with what happened and the context the page captured (never a secret, a key or a prompt), its number and a confirmation…
- [USDF Switch API](https://apis.io/apis/usdf-fi/usdf-fi-switch-api/) — The switch program: a bonus for moving from another gateway (a share of the spend its key reads, once per old account), unlocked in USDF as the account…
- [USDF Teams API](https://apis.io/apis/usdf-fi/usdf-fi-teams-api/) — Orgs: members (owner, admin, member, viewer), invites, a shared balance and org keys.
- [USDF Tools API](https://apis.io/apis/usdf-fi/usdf-fi-tools-api/) — The Tools API from USDF — 8 operation(s) for tools.
- [USDF Transparency API](https://apis.io/apis/usdf-fi/usdf-fi-transparency-api/) — Reserve, supply, settlements, the money path, the public usage log, attestations and status.
- [USDF Video API](https://apis.io/apis/usdf-fi/usdf-fi-video-api/) — Video generation jobs: billed when the clip is first fetched.
- [USDF X API](https://apis.io/apis/usdf-fi/usdf-fi-x-api/) — X accounts: who an X handle is, for the preview of a send to it, as X answers.
- [USDF X402 API](https://apis.io/apis/usdf-fi/usdf-fi-x402-api/) — Every model endpoint per request with no account: an unpaid request is answered 402 with the quote, and the same request with a signed payment is served.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [USDF Agentic Access](https://apis.io/agentic-access/usdf-fi/usdf-fi-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Balance](https://apis.io/schemas/usdf-fi/usdf-fi-balance/)
- [ChatCompletionRequest](https://apis.io/schemas/usdf-fi/usdf-fi-chat-completion-request/)
- [Generation](https://apis.io/schemas/usdf-fi/usdf-fi-generation/)
- [Model](https://apis.io/schemas/usdf-fi/usdf-fi-model/)
- [RequestDetail](https://apis.io/schemas/usdf-fi/usdf-fi-request-detail/)
- [Reserve](https://apis.io/schemas/usdf-fi/usdf-fi-reserve/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Usdf Fi Context](https://apis.io/jsonld/usdf-fi/usdf-fi-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [USDF API Rules](https://apis.io/rules/usdf-fi/usdf-fi-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [USDF Authentication](https://apis.io/security/usdf-fi/usdf-fi-authentication/)
- [USDF Domain Security](https://apis.io/security/usdf-fi/usdf-fi-domain-security/)
- [USDF Vulnerability Disclosure](https://apis.io/security/usdf-fi/usdf-fi-vulnerability-disclosure/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://usdf.fi/)
- [Documentation](https://docs.usdf.fi/)
- [API reference](https://docs.usdf.fi/llms.txt)
- [Support](https://usdf.fi/support)
- [Security](https://docs.usdf.fi/security#disclosure)
- [Terms of service](https://usdf.fi/terms)
- [Privacy policy](https://usdf.fi/privacy)

## API Evangelist rating

**Kin Score 48.4** — developing · rubric 0.27.0 · scored 2026-11-27

| Facet | Score |
|---|---|
| Discoverability | 65.0 |
| Contract quality | 59.9 |
| Contract governance | 79.1 |
| Operational transparency | 10.5 |
| Developer ergonomics | 49.3 |
| Access clarity | 21.1 |

**Agent readiness 44.4** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |

**Regulatory alignment 28.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/usdf-fi/](https://apis.io/providers/usdf-fi/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for USDF: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/usdf-fi/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
