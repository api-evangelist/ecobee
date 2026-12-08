# ecobee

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

ecobee makes smart Wi-Fi thermostats, room sensors, cameras, and other connected home devices. The ecobee API is a REST-like JSON interface, based at https://api.ecobee.com/1/, that lets authorized third-party applications read and control registered ecobee thermostats - retrieving live runtime state, settings, sensors, and equipment status, updating programs and comfort settings via thermostat functions, pulling historical runtime and meter reports, grouping thermostats, and (for EMS and Utility accounts) organizing thermostats in a management-set hierarchy and issuing demand response events. Authorization uses OAuth 2.0 with an ecobee PIN flow or the standard authorization-code flow, plus refresh tokens. NOTE - as of late 2024 ecobee closed its developer program to new API-key registrations; existing keys continue to function.

**Areas:** Smart Home · Thermostat · IoT · HVAC · Energy · Home Automation · Demand Response

## ecobee on APIs.io

Everything profiled for ecobee is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/ecobee/](https://apis.io/providers/ecobee/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [ecobee Authorization API](https://apis.io/apis/ecobee/ecobee-authorization-api/) — OAuth 2.0 PIN and authorization-code flows and token refresh.
- [ecobee Demand Response API](https://apis.io/apis/ecobee/ecobee-demand-response-api/) — Utility demand response events.
- [ecobee Group API](https://apis.io/apis/ecobee/ecobee-group-api/) — Group registered thermostats.
- [ecobee Hierarchy API](https://apis.io/apis/ecobee/ecobee-hierarchy-api/) — EMS/Utility management-set hierarchy of thermostats, sets, and users.
- [ecobee Reports API](https://apis.io/apis/ecobee/ecobee-reports-api/) — Historical runtime and meter reports.
- [ecobee Thermostat API](https://apis.io/apis/ecobee/ecobee-thermostat-api/) — Read thermostat state and poll for changes.
- [ecobee Thermostat Update API](https://apis.io/apis/ecobee/ecobee-thermostat-update-api/) — Update writable properties and run thermostat functions.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [ecobee Agentic Access](https://apis.io/agentic-access/ecobee/ecobee-agentic-access/)

#### JSON Schema (13)

The data models the API reads and writes.

- [DemandResponseRequest](https://apis.io/schemas/ecobee/ecobee-demand-response-request/)
- [GroupRequest](https://apis.io/schemas/ecobee/ecobee-group-request/)
- [GroupResponse](https://apis.io/schemas/ecobee/ecobee-group-response/)
- [HierarchySetRequest](https://apis.io/schemas/ecobee/ecobee-hierarchy-set-request/)
- [HierarchyThermostatRequest](https://apis.io/schemas/ecobee/ecobee-hierarchy-thermostat-request/)
- [HierarchyUserRequest](https://apis.io/schemas/ecobee/ecobee-hierarchy-user-request/)
- [PinResponse](https://apis.io/schemas/ecobee/ecobee-pin-response/)
- [RuntimeReportResponse](https://apis.io/schemas/ecobee/ecobee-runtime-report-response/)
- [StatusResponse](https://apis.io/schemas/ecobee/ecobee-status-response/)
- [ThermostatResponse](https://apis.io/schemas/ecobee/ecobee-thermostat-response/)
- [ThermostatSummaryResponse](https://apis.io/schemas/ecobee/ecobee-thermostat-summary-response/)
- [TokenResponse](https://apis.io/schemas/ecobee/ecobee-token-response/)
- [UpdateThermostatRequest](https://apis.io/schemas/ecobee/ecobee-update-thermostat-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Ecobee Context](https://apis.io/jsonld/ecobee/ecobee-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [ecobee API](https://apis.io/collections/ecobee/open-ecobee/)
- [ecobee Authorization API](https://apis.io/collections/ecobee/open-ecobee-authorization-api/)
- [ecobee Authorization Demand Response API](https://apis.io/collections/ecobee/open-ecobee-demand-response-api/)
- [ecobee Authorization Group API](https://apis.io/collections/ecobee/open-ecobee-group-api/)
- [ecobee Authorization Hierarchy API](https://apis.io/collections/ecobee/open-ecobee-hierarchy-api/)
- [ecobee Authorization Reports API](https://apis.io/collections/ecobee/open-ecobee-reports-api/)
- [ecobee Authorization Thermostat API](https://apis.io/collections/ecobee/open-ecobee-thermostat-api/)
- [ecobee Authorization Thermostat Update API](https://apis.io/collections/ecobee/open-ecobee-thermostat-update-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [ecobee Authorization Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-authorization-api-phrasing-overlay/)
- [ecobee Demand Response Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-demand-response-api-phrasing-overlay/)
- [ecobee Group Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-group-api-phrasing-overlay/)
- [ecobee Hierarchy Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-hierarchy-api-phrasing-overlay/)
- [ecobee Reports Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-reports-api-phrasing-overlay/)
- [ecobee Thermostat Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-thermostat-api-phrasing-overlay/)
- [ecobee Thermostat Update Api Phrasing Overlay](https://apis.io/overlays/ecobee/ecobee-thermostat-update-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [ecobee API Rules](https://apis.io/rules/ecobee/ecobee-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [ecobee Authentication](https://apis.io/security/ecobee/ecobee-authentication/)
- [ecobee Domain Security](https://apis.io/security/ecobee/ecobee-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [ecobee Plans Pricing](https://apis.io/plans/ecobee/ecobee-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [ecobee Rate Limits](https://apis.io/rate-limits/ecobee/ecobee-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [ecobee Finops](https://apis.io/finops/ecobee/ecobee-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.ecobee.com)
- [Documentation](https://www.ecobee.com/home/developer/api/introduction/index.shtml)
- [Getting started](https://developer.ecobee.com/home/developer/api/introduction/index.shtml)
- [Sign up](https://www.ecobee.com/en-us/register/)
- [Support](https://support.ecobee.com/s/?language=en_US)
- [Terms of service](https://www.ecobee.com/en-us/terms-of-sale/)
- [Privacy policy](https://www.ecobee.com/en-us/privacy-policy)
- [GitHub](https://github.com/ecobee)
- [Status](https://status.ecobee.com/)

## API Evangelist rating

**Kin Score 28.6** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 55.8 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 29.8 |
| Access clarity | 4.3 |

**Agent readiness 26.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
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
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 4.9** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/ecobee/](https://apis.io/providers/ecobee/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for ecobee: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/ecobee/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
