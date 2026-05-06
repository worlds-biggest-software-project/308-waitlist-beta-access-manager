# Waitlist & Beta Access Manager

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source waitlist and beta access platform that combines email collection, viral referral programs, and intelligent cohort rollout management.

Waitlist & Beta Access Manager helps founders, growth teams, and product managers run controlled pre-launch and beta programs end-to-end: from signup capture and viral referral campaigns to cohort-based staged rollouts. It is purpose-built for SaaS and AI product launches that need both audience growth and disciplined access control, rather than just an email list.

---

## Why Waitlist & Beta Access Manager?

- Incumbents force a trade-off: Prefinery has the strongest cohort and staged-rollout mechanics but a dated UI, slow setup, and no AI capabilities; newer tools like Waitlister and GetWaitlist have clean UX but minimal cohort management.
- AI lead quality scoring is barely addressed — only Baitlist scores intent, and it does so from survey responses alone, ignoring richer signals available from company and profile data.
- Pricing in the category is fragmented: $19/month entry tools lack cohort features, while API-first GrowSurf starts at $175/month, leaving early-stage SaaS teams paying for less than they need.
- None of the analysed tools offer self-hosting or an open-source path, despite waitlists holding sensitive prospect data subject to GDPR and CAN-SPAM.
- Post-signup activation tracking is absent across the category — no incumbent links waitlist data to product activation metrics for end-to-end funnel analysis.

---

## Key Features

### Signup Capture & Landing Pages

- Embeddable signup widget and hosted landing page options
- Drag-and-drop landing page builder with customisable templates
- Double opt-in email capture with GDPR consent handling
- UTM parameter tracking for signup source attribution
- reCAPTCHA and email verification for spam and bot blocking

### Referral & Viral Growth

- Unique referral link generation per waitlist member
- Tier-based referral reward system with points and badges
- Leaderboard display for top referrers
- Gamified mechanics for viral pre-launch campaigns
- Fraud detection to filter bots and incentive-farming signups

### Cohort & Beta Access Management

- Tag-based cohort assignment for user groups
- Staged rollout: release users gradually with activation monitoring between waves
- Invitation codes and VIP access tiers
- Simple invite send workflow
- User feedback survey collection tied to cohorts

### AI Intent & Quality Scoring

- AI intent scoring (0–100) on signup survey responses
- Applicant ranking by fit and likely activation probability
- Lead quality filtering for high-signal beta admission
- Multi-source enrichment candidates: LinkedIn profile, company website, email domain history

### Broadcasting, Analytics & Integrations

- Email broadcasting to waitlist members with open and click tracking
- Conversion analytics: signups, referrals, conversion rate
- Webhook support for Zapier, Make, and custom automation
- REST API for programmatic access and custom integrations
- Dashboard with user list, cohort view, and referral tracking

---

## AI-Native Advantage

Existing tools rely on raw signup volume and manual cohort tagging. This project uses AI to score applicants from multi-source data (survey responses, LinkedIn, company attributes) for activation probability, automatically composes balanced beta cohorts across company size and use case, and adapts rollout pacing in real time based on activation signals from earlier cohorts. AI also generates personalised referral copy per member and combines device fingerprinting, email reputation, and behavioural signals for stronger fraud detection than any incumbent currently offers.

---

## Tech Stack & Deployment

The project targets self-hostable deployment to address the open-source and data-residency gap left by every analysed competitor, with an embeddable widget and hosted landing page model for non-technical teams. A REST API and webhook layer provide the integration surface for CRM, product analytics, and automation tools, aligning with the API-first pattern proven by GrowSurf and Waitlister. Email delivery follows DKIM, SPF, and DMARC standards for deliverability; signup forms use reCAPTCHA and email verification for spam control.

---

## Market Context

The waitlist and pre-launch management category sits within the broader marketing automation and growth tools market estimated at over $10 billion globally, with demand driven by AI product launches, SaaS startups, and PLG companies running controlled rollouts. Incumbent pricing ranges from free tiers (Waitlister, GetWaitlist) and $19–$79/month plans (Waitlister, KickoffLabs, Prefinery) up to $175/month for API-first GrowSurf. Primary buyers are founders and product marketers at pre-launch SaaS or AI products, growth teams running viral referral campaigns, and product teams managing cohort-based beta rollouts.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
