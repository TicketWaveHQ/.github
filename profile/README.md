<!-- The public page of github.com/TicketWaveHQ. Its history and reasons are in the company's private records. -->

<div align="center">

# TicketWave HQ

**Brand and technology for UK businesses and homes, and the record of how we run them.**

TicketWave HQ Ltd is one registered company. It sells two kinds of work, brand and technology,
mostly through three trading names: Dacros (formerly VerySEOly), JorTech and JorVision.

[![Companies House](https://img.shields.io/badge/Companies%20House-17143167-d6d3e0?style=flat-square&labelColor=0b0620)](https://find-and-update.company-information.service.gov.uk/company/17143167)
[![Sub-processors](https://img.shields.io/badge/Sub%E2%80%91processors-published-3dff8e?style=flat-square&labelColor=0b0620)](https://ticketwavehq.com/data-processors)

[**About the company**](https://ticketwavehq.com/about) · [**Practices**](https://ticketwavehq.com/practices) · [**Governance**](https://ticketwavehq.com/governance) · [**Contact**](#contact)

</div>

---

## What this company is

**TicketWave HQ Ltd** is a UK professional services company, registered in
England and Wales, number **17143167**.

It sells consulting, implementation, agency delivery and managed services
through two client-facing practices, Brand and Technology. A third practice,
Publishing, is the company's own directories and guides, and is not work sold
to clients. The company sits in a wider group of which it is, for now, the only
incorporated company. The rest of the group is planned rather than registered.

A practice is a capability and a brand is a shop front.

| Practice | Promise | Sold through |
|---|---|---|
| **Brand** | How a business looks, how customers find it, and how it wins and keeps them | [Dacros](https://dacros.com), formerly VerySEOly: websites, search, and the marketing and business systems behind them, built and run for UK businesses. [JorVision](https://www.jorvision.com): photography, video and graphic design, every commission quoted on request |
| **Technology** | Support, maintain, integrate and secure the technology a business or a home depends on | [JorTech](https://www.jortech.co.uk): repairs and tech help for homes and small offices, at your door or online, and event tech and live streaming |
| **[Publishing](https://ticketwavehq.com/practices/publishing)** | The company's own directories and guides, each under its own name | Not sold to clients. The sites are listed at [github.com/TicketWave-Ventures](https://github.com/TicketWave-Ventures) |

Integrations between business systems, database and platform migrations,
white-label delivery, security audits of deployed systems, vendor review,
disaster-recovery planning, technical due diligence and the
[fractional CTO](https://ticketwavehq.com/fractional-cto) retainer are contracted
with TicketWave HQ directly. Business systems on Odoo are Dacros work.

---

## Work you can read

Procurement asks for a capability statement and gets prose. These are the
working documents and tools instead: public, licensed, tested, and usable by
people who will never hire us. Several began as code that runs our own sites
and backups.

| Repository | What it is |
|---|---|
| [`eu-sovereignty-checklist`](https://github.com/TicketWaveHQ/eu-sovereignty-checklist) | The checklist we apply to our own estate before a vendor is approved, plus a verification script that runs. CC BY 4.0 |
| [`eu-sovereign-stack`](https://github.com/TicketWaveHQ/eu-sovereign-stack) | EEA and UK alternatives to common US SaaS, with the trade-offs each choice carries written down |
| [`uk-gdpr-dpa-templates`](https://github.com/TicketWaveHQ/uk-gdpr-dpa-templates) | Article 28 data processing agreements, sub-processor disclosure, and an AI processing addendum |
| [`website-care-checklist`](https://github.com/TicketWaveHQ/website-care-checklist) | What ongoing website maintenance should actually include, so a client can check whether they are getting it |
| [`astro-performance-budget`](https://github.com/TicketWaveHQ/astro-performance-budget) | A performance budget that fails the build rather than filing a warning nobody reads |
| [`static-csp`](https://github.com/TicketWaveHQ/static-csp) | A hashed Content-Security-Policy for any static build, failing the build on inline handlers and `javascript:` URLs. MIT |
| [`site-dead-ends`](https://github.com/TicketWaveHQ/site-dead-ends) | Finds what leads nowhere in a built site: dead links and menu anchors, redirect loops, pages nothing links to, and unused media. MIT |
| [`next-export-strip-js`](https://github.com/TicketWaveHQ/next-export-strip-js) | Removes the Next.js runtime from a static export when no page needs JavaScript, and refuses when one does. MIT |
| [`pages-to-caddy`](https://github.com/TicketWaveHQ/pages-to-caddy) | Cloudflare Pages and Netlify `_headers` and `_redirects` as Caddyfile rules, refusing any rule it cannot translate exactly. MIT |
| [`person-entity-check`](https://github.com/TicketWaveHQ/person-entity-check) | Checks that one person's profile pages agree: JSON-LD names, `sameAs` links and canonicals. MIT |
| [`serverless-backup-sentinel`](https://github.com/TicketWaveHQ/serverless-backup-sentinel) | Checks from outside that a recent backup exists in S3-compatible storage, and alarms when it does not. MIT |
| [`age-offsite-backups`](https://github.com/TicketWaveHQ/age-offsite-backups) | Encrypts backups with age before they leave the machine, and proves on another that every copy decrypts. MIT |
| [`odoo-json2`](https://github.com/TicketWaveHQ/odoo-json2) | TypeScript and Python clients for Odoo's JSON-2 API, with a migration guide from XML-RPC. MIT |

---

## How we run

**Where each part runs is written down.** The company site runs on a server the
company administers, at OVHcloud in France. The brand sites are hosted on Vercel,
a US company, so nothing here calls the service UK or EU hosted. The processors
behind the company site and the company's own operations are on its
[sub-processors page](https://ticketwavehq.com/data-processors), each with its
region and the exceptions to the UK and EEA default. Dacros names its own on
[its sub-processor page](https://dacros.com/sub-processors).

**Backups are encrypted before they leave the server that makes them**, and
uploaded to Scaleway in France and to Exoscale in Switzerland. Restores are
rehearsed on a schedule, onto a second provider, and not assumed to work.

**Twenty-one registers**, named individually at
[/governance](https://ticketwavehq.com/governance): entities, intercompany
agreements, transfer pricing, vendors and sub-processors, data processing,
DPIAs, AI systems, model risk, open-source IP, IP assignment, incidents, product
portfolio, retention, domains, international transfers, social presence,
credentials, recovery objectives, services, legal requirements, and recurring
costs.

**AI governance treated as operational**, not forthcoming. EU AI Act Article 50
transparency obligations apply now; where a decision is automated we record
whether it is wholly or partly so, and human review has to be capable of reaching
a different answer.

---

## Contact

| For | Where |
|---|---|
| Press and partnerships | [hello@ticketwavehq.com](mailto:hello@ticketwavehq.com) |
| Data protection requests | [hello@ticketwavehq.com](mailto:hello@ticketwavehq.com) · [privacy notice](https://ticketwavehq.com/privacy) |
| Security disclosure | [hello@ticketwavehq.com](mailto:hello@ticketwavehq.com) · [scope and policy](https://ticketwavehq.com/security) |

<div align="center">
<sub>TicketWave HQ Ltd · Company no. 17143167 · Ground Floor, Radley House, Richardshaw Road, Pudsey, LS28 6LE · Registered in England and Wales</sub>
</div>
