# Standards & API Reference

> Project: Waitlist & Beta Access Manager · Generated: 2026-05-03

## Industry Standards & Specifications

### Privacy & Data Protection Regulations

**General Data Protection Regulation (GDPR) — EU Regulation 2016/679**
- URL: https://gdpr-info.eu/
- The primary EU legal framework governing collection and processing of personal data. Directly relevant to waitlist signup forms: requires a lawful basis for processing (Article 6), explicit and affirmative consent (Article 7), right to erasure ("right to be forgotten", Article 17), and data minimisation principles. Controllers must maintain auditable consent records. Email waitlists must offer an easy unsubscribe mechanism and must not use pre-ticked opt-in boxes.

**GDPR — ePrivacy Directive (2002/58/EC, "Cookie Law")**
- URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32002L0058
- Applies to electronic marketing communications and complements GDPR. Generally requires explicit prior consent before sending marketing emails (including waitlist notifications), regardless of any GDPR legitimate-interest argument. Relevant to transactional vs. marketing email classification within a waitlist platform.

**CAN-SPAM Act (US, 15 U.S.C. § 7701 et seq.)**
- URL: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- US federal law governing commercial electronic messages. Requires: a physical postal address, a clear opt-out mechanism, no deceptive subject lines, and prompt honouring of unsubscribe requests within 10 business days. Less restrictive than GDPR (opt-out rather than opt-in model) but mandatory for US-based waitlist email broadcasts.

**Canada's Anti-Spam Legislation (CASL, S.C. 2010, c. 23)**
- URL: https://crtc.gc.ca/eng/com500/guide.htm
- Canadian law that requires express consent before sending commercial electronic messages. Stricter than CAN-SPAM: recipients must affirmatively opt in. Violations carry fines up to $10 million per infraction for organisations. Any waitlist platform targeting Canadian signups must implement CASL-compliant consent flows.

---

### W3C & IETF Standards

**RFC 9110 — HTTP Semantics (IETF, 2022)**
- URL: https://datatracker.ietf.org/doc/html/rfc9110
- The current foundational specification for HTTP request methods, status codes, headers, and content negotiation. Supersedes RFC 7231. Directly governs the behaviour of all REST APIs that waitlist platforms expose or consume (signup endpoints, webhook delivery, API authentication flows). All REST endpoints should follow this specification for correct status code usage (201 Created for signup, 422 Unprocessable Entity for validation errors, etc.).

**RFC 8030 — Generic Event Delivery Using HTTP Push (IETF, 2016)**
- URL: https://tools.ietf.org/html/rfc8030
- Describes a standard protocol for real-time event delivery using HTTP/2 server push. The push notification model is architecturally adjacent to webhook delivery. Delivery requests MUST use HTTPS, MUST use the POST method, and MUST carry a Content-Type header. Relevant to the design of a waitlist platform's webhook dispatch engine.

**Standard Webhooks Specification (industry open standard)**
- URL: https://www.standardwebhooks.com/ · GitHub: https://github.com/standard-webhooks/standard-webhooks
- An industry-developed open specification (backed by Svix, Zapier, Twilio, and others) that defines a consistent, secure format for HTTP webhook payloads: HMAC-SHA256 payload signing, standard headers (`webhook-id`, `webhook-timestamp`, `webhook-signature`), and retry semantics. Adopted by a growing set of SaaS platforms as a de-facto interoperability standard for webhook security.

**CloudEvents v1.0.2 — CNCF Graduated Specification (2024)**
- URL: https://cloudevents.io/ · Spec: https://github.com/cloudevents/spec
- CNCF-graduated specification for describing event data in a vendor-neutral common format. Defines required attributes (`id`, `source`, `specversion`, `type`) and optional attributes for any event payload. CloudEvents' HTTP Webhook delivery spec (https://github.com/cloudevents/spec/blob/main/cloudevents/http-webhook.md) defines how events are POSTed to HTTP endpoints and how the delivery target validates authenticity. Applicable to the event streaming architecture of a waitlist platform (user.signed_up, user.invited, cohort.released events).

**RFC 8288 — Web Linking (IETF, 2017)**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the `Link` header and link relations for hypermedia APIs. Relevant to pagination in REST API responses (e.g., retrieving large waitlist member lists) using standard `next`, `prev`, and `last` link relations.

---

### Data Model & API Specifications

**OpenAPI Specification v3.1 / v3.2**
- URL: https://spec.openapis.org/oas/v3.2.0.html · Initiative: https://www.openapis.org/
- The industry-standard format for describing REST APIs in a machine-readable YAML or JSON document. OpenAPI 3.1 aligns Schema Objects fully with JSON Schema, enabling automated validation, code generation, and interactive documentation (Swagger UI, Redoc). A waitlist platform API should publish an OpenAPI document for its public REST endpoints covering signups, cohorts, invitations, referrals, and webhook configuration.

**JSON Schema (draft 2020-12)**
- URL: https://json-schema.org/
- The standard for describing and validating the structure of JSON data. Used within OpenAPI to define request and response body schemas. Directly applicable to waitlist API payloads (signup objects, cohort definitions, invitation payloads, referral link objects).

**RFC 7807 — Problem Details for HTTP APIs (IETF, 2016)**
- URL: https://datatracker.ietf.org/doc/html/rfc7807
- Defines a standard JSON format (`application/problem+json`) for returning error details from HTTP APIs. Enables consistent, machine-readable error reporting for signup validation failures, rate limit errors, and permission denials in a waitlist REST API.

---

### Email Authentication Standards

**RFC 7208 — Sender Policy Framework (SPF)**
- URL: https://datatracker.ietf.org/doc/html/rfc7208
- Allows domain owners to publish DNS records that specify which mail servers are authorised to send email on their behalf. Essential for waitlist broadcast email deliverability — misconfigured or absent SPF records result in spam folder placement or rejection.

**RFC 6376 — DomainKeys Identified Mail (DKIM)**
- URL: https://datatracker.ietf.org/doc/html/rfc6376
- Enables email senders to attach a cryptographic signature to outgoing messages, verifiable by receiving servers via DNS lookup. Required alongside SPF for strong email authentication; DKIM signatures survive forwarding (unlike SPF). Waitlist broadcast emails must be DKIM-signed from the platform's sending domain.

**RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance (DMARC)**
- URL: https://datatracker.ietf.org/doc/html/rfc7489
- Builds on SPF and DKIM to give domain owners policy control over how unauthenticated email is handled (none, quarantine, or reject). Also enables aggregate and forensic reporting. A waitlist platform sending from a custom domain should enforce at minimum a `p=quarantine` DMARC policy to protect sender reputation and improve inbox placement.

---

### Security & Authentication Standards

**OAuth 2.0 — RFC 6749 (IETF, 2012)**
- URL: https://oauth.net/2/ · Spec: https://datatracker.ietf.org/doc/html/rfc6749
- The industry-standard authorisation framework. Used by waitlist platforms to allow third-party integrations (CRM, analytics, marketing tools) to access waitlist data via scoped tokens without sharing credentials. The Authorization Code flow with PKCE (RFC 7636) is the recommended pattern for web and mobile integrations.

**OpenID Connect (OIDC) 1.0**
- URL: https://openid.net/developers/specs/
- Authentication layer built on top of OAuth 2.0 that standardises user identity tokens (ID tokens as JWTs), claims, and discovery endpoints. Used for SSO integration — allowing users to authenticate to a waitlist dashboard via Google, GitHub, or corporate identity providers. OIDC Dynamic Client Registration supports programmatic onboarding of integration clients.

**OWASP API Security Top 10 (2023 edition)**
- URL: https://owasp.org/API-Security/
- The leading framework for API security risk categorisation, maintained by OWASP. The top risks directly relevant to waitlist/beta access platforms include: Broken Object Level Authorization (protecting individual waitlist member records), Broken Authentication, Unrestricted Resource Consumption (rate limiting signup endpoints to prevent abuse), and Unrestricted Access to Sensitive Business Flows (preventing bulk automated signups). Implementation guidance for each risk is available at the URL above.

**W3C WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG22/
- The accessibility standard for web content at Level AA is the most commonly required compliance level (required by the EU European Accessibility Act from 2025, ADA guidelines, and similar frameworks). Signup forms, referral widgets, and dashboards must be WCAG 2.2 AA compliant. Standard CAPTCHA implementations often fail WCAG; proof-of-work alternatives (ALTCHA, Friendly Captcha) are accessible alternatives.

---

### Bot Protection & Spam Prevention

**No formal IETF/W3C CAPTCHA standard exists.** The following are the leading de-facto approaches:

- **Google reCAPTCHA v3** — Invisible risk-scoring model; privacy concerns under GDPR due to Google data collection. URL: https://developers.google.com/recaptcha
- **Cloudflare Turnstile** — Privacy-preserving CAPTCHA alternative; GDPR-compatible; free tier available. URL: https://developers.cloudflare.com/turnstile/
- **ALTCHA** — Open-source, WCAG 2.2 AA compliant, proof-of-work CAPTCHA with no external data collection. URL: https://altcha.org/
- **Friendly Captcha** — EU-hosted, GDPR-compliant, invisible proof-of-work verification. URL: https://friendlycaptcha.com/

---

### Campaign Attribution Conventions

**UTM Parameters (de facto industry standard, not an IETF/W3C spec)**
- URL: https://en.wikipedia.org/wiki/UTM_parameters
- The five standard URL query parameters (`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`) originated with Google's Urchin analytics product and have become the universal standard for marketing campaign attribution. Waitlist platforms must capture and store UTM parameters at signup time to enable source attribution reporting. Parameters should be stored as-is (case-preserved; lowercase recommended as convention).

---

## Similar Products — Developer Documentation & APIs

### Prefinery

- **Description:** Mature beta management platform specialising in cohort-based access control, staged rollouts, invitation codes, and referral programs for SaaS beta launches.
- **API Documentation:** https://www.prefinery.com/api/v2/docs/
- **Webhooks:** https://www.prefinery.com/api/docs/webhooks/
- **Developer Guide:** https://www.prefinery.com/api/
- **Standards:** REST/JSON over HTTPS; webhook payloads delivered via HTTP POST with JSON body
- **Authentication:** API key (passed in request headers)

---

### GetWaitlist

- **Description:** Simple embeddable waitlist widget with referral tracking, webhook support, and a developer-accessible REST API for managing signups programmatically.
- **API Documentation:** https://getwaitlist.com/docs/api-docs/waitlist
- **Signup API:** https://getwaitlist.com/docs/api-docs/waiter
- **Standards:** REST/JSON; standard HTTP status codes
- **Authentication:** API key

---

### Waitlister

- **Description:** Full-featured waitlist platform for indie hackers and SaaS founders; REST API available on Growth plan and above, with webhook support for external automation.
- **API Documentation:** https://waitlister.me/docs/api
- **Code Examples:** https://waitlister.me/docs/api/examples
- **Standards:** REST/JSON; webhook delivery
- **Authentication:** API key; REST API access requires Growth plan ($39/month minimum)

---

### GrowSurf

- **Description:** API-first developer-friendly referral marketing platform; designed to be embedded programmatically into product flows; full REST API with comprehensive documentation.
- **API Reference:** https://docs.growsurf.com/developer-tools/rest-api/api-reference
- **API Guidelines:** https://docs.growsurf.com/developer-tools/rest-api/api-guidelines
- **Tutorials:** https://docs.growsurf.com/integrate/rest-api/tutorials
- **Webhooks:** Documented within developer portal
- **Standards:** REST/JSON; webhooks for event-driven integration
- **Authentication:** API key; OAuth for some integration patterns

---

### Viral Loops

- **Description:** Referral marketing campaign platform with multiple viral loop templates; exposes a Web API and webhook delivery for campaign participant events.
- **API Documentation:** https://developers.viral-loops.com/reference/overview
- **Web API Reference:** https://documentation.viral-loops.com/en/articles/2850549-web-api-reference
- **Webhooks:** https://developers.viral-loops.com/docs/api/ZG9jOjM1MDU4Nw-webhooks
- **Standards:** REST/JSON; webhook delivery via HTTP POST
- **Authentication:** Campaign API key

---

### KickoffLabs

- **Description:** Landing page and viral contest platform with campaign-level REST API and webhook delivery supporting new lead, score change, fraud, opt-out, and referral events.
- **API Documentation:** https://api.kickofflabs.com/
- **Webhooks:** https://dev.kickofflabs.com/webhooks/
- **Standards:** REST/JSON; webhook events include `__event` field to identify trigger
- **Authentication:** Campaign API key; API must be enabled per campaign in campaign settings

---

### LaunchList

- **Description:** Pre-launch viral waitlist platform with webhook delivery for new signups; webhook integration available via Zapier/Make; full REST API listed as upcoming (roadmap item as of 2026).
- **Webhook Documentation:** https://getlaunchlist.com/help/docs/plugins/webhook
- **Integrations:** https://getlaunchlist.com/integration (Angular, React, Next.js, Webflow, WordPress, Zapier, etc.)
- **Standards:** JSON POST payload via webhook; no public REST API documented yet
- **Authentication:** N/A for webhooks (standard HTTP POST delivery)

---

### EarlyParrot

- **Description:** Referral marketing platform for waitlists, email list building, and pre-launch campaigns; exposes webhook notifications for new subscriber and new referral events.
- **Webhook Setup Guide:** https://www.earlyparrot.com/support/kb/webhooks-integration-setup/
- **Standards:** JSON POST payload delivered to configured webhook URL
- **Authentication:** Webhook secret for payload verification (recommended)

---

## Notes

- **No formal ISO or IEEE standard** specifically governs waitlist or beta access management as a product category. The closest standards are those governing email communications (GDPR, CAN-SPAM, CASL), email authentication (SPF/DKIM/DMARC), REST API design (OpenAPI, RFC 9110, RFC 7807), and webhook delivery (Standard Webhooks, CloudEvents, RFC 8030).
- **Webhook security standardisation is emerging** but not yet universal. The Standard Webhooks specification (standardwebhooks.com) represents the most practical cross-platform alignment point; adopting it for a new waitlist platform would improve interoperability with Zapier, Make, and developer-built integrations.
- **GDPR double opt-in** is not explicitly mandated by the regulation but is the safest evidential practice for demonstrating consent in the EU, particularly in Germany and Austria where courts and regulators treat it as the expected norm. All waitlist platforms targeting EU users should implement double opt-in as the default.
- **reCAPTCHA v2/v3 under GDPR scrutiny**: German data protection authorities have ruled against Google reCAPTCHA under GDPR in several cases. GDPR-compliant alternatives (Cloudflare Turnstile, ALTCHA, Friendly Captcha) should be preferred for EU-targeting waitlist forms.
