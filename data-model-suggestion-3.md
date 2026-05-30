# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Waitlist & Beta Access Manager · Created: 2026-05-24

## Philosophy

Waitlist platforms have a compact core (signups, referrals, cohorts, invitations) surrounded by highly variable data: signup survey responses differ per project, UTM parameters may or may not be present, AI enrichment data varies by provider, fraud signals depend on detection methods, and landing page content is free-form. A JSONB hybrid places the invariant pipeline (every signup has an email, a status, and a referral code) in relational columns while variable data (survey responses, attribution, enrichment, fraud signals) lives in JSONB columns.

This approach is particularly effective for waitlist platforms because:
- **Survey responses vary per project** — one project asks "what's your role?", another asks "what's your budget?" JSONB stores any response shape without a questions-per-row table.
- **AI enrichment data varies by provider** — LinkedIn data, Clearbit data, email reputation data have different shapes. JSONB stores them all.
- **Landing page content is free-form** — headlines, CTAs, colors, images are designer-controlled. JSONB is the natural fit.

The result is a 10-table schema that covers the full platform with fewer JOINs and simpler queries than the normalized model.

**Best for:** Rapid MVP development, indie founders shipping a waitlist tool quickly, and teams comfortable with PostgreSQL JSONB who want maximum flexibility with minimum tables.

**Trade-offs:**
- **Pro:** 10 tables total — dramatically simpler schema
- **Pro:** Survey responses, attribution, enrichment stored inline without separate tables
- **Pro:** New signup fields added without schema changes
- **Pro:** Landing page content fully flexible
- **Con:** JSONB fields lack database-level constraints
- **Con:** Application must validate survey response shapes
- **Con:** Complex cross-signup JSONB queries harder to optimize
- **Con:** Email broadcast metrics less precise without per-recipient table

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR | `consent` JSONB on signups stores consent timestamp and text |
| CAN-SPAM / CASL | `unsubscribed_at` relational column for quick filtering |
| UTM Parameters | Stored in `attribution` JSONB on signups |
| Standard Webhooks | Webhook config with HMAC secret |
| DKIM / SPF / DMARC | Email domain verification in project `settings` JSONB |

---

## Core Tables

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    name TEXT,
    password_hash TEXT,
    role TEXT NOT NULL DEFAULT 'owner',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID NOT NULL REFERENCES users(id),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    status TEXT NOT NULL DEFAULT 'draft',
    settings JSONB NOT NULL DEFAULT '{}',
    -- {"double_opt_in": true, "require_survey": true, "max_signups": 10000,
    --  "captcha_provider": "turnstile", "email_domain": "waitlist.acme.com",
    --  "dkim_verified": true, "spf_verified": true, "dmarc_policy": "quarantine",
    --  "reward_tiers": [
    --    {"name": "Early Bird", "threshold": 3, "type": "badge", "icon": "🐦"},
    --    {"name": "VIP", "threshold": 10, "type": "early_access", "icon": "⭐"}
    --  ],
    --  "survey_questions": [
    --    {"id": "role", "label": "What's your role?", "type": "select",
    --     "options": ["Founder", "Engineer", "PM", "Other"]},
    --    {"id": "use_case", "label": "How will you use this?", "type": "text"}
    --  ]}
    landing_page JSONB NOT NULL DEFAULT '{}',
    -- {"headline": "Join the waitlist for Acme AI",
    --  "subheadline": "Be among the first to experience...",
    --  "cta_text": "Join Now", "background_color": "#1a1a2e",
    --  "logo_url": "https://...", "og_image_url": "https://..."}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Signups

```sql
CREATE TABLE signups (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    email TEXT NOT NULL,
    name TEXT,
    referral_code TEXT NOT NULL UNIQUE,
    referred_by UUID REFERENCES signups(id),
    referral_count INT NOT NULL DEFAULT 0,
    referral_depth INT NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'pending',
    -- pending, verified, invited, activated, rejected, unsubscribed
    position INT,
    priority_score REAL,
    attribution JSONB NOT NULL DEFAULT '{}',
    -- {"utm_source": "producthunt", "utm_medium": "social", "utm_campaign": "launch_day",
    --  "referrer_url": "https://producthunt.com/posts/acme", "landing_page": "/waitlist",
    --  "ip_address": "203.0.113.1", "user_agent": "Mozilla/5.0..."}
    survey_responses JSONB NOT NULL DEFAULT '{}',
    -- {"role": "Founder", "use_case": "API monitoring for our SaaS",
    --  "company_size": "11-50", "urgency": "need_now"}
    ai_scoring JSONB NOT NULL DEFAULT '{}',
    -- {"overall_score": 87.5, "model_version": "v2.1",
    --  "signals": {"survey_fit": 82, "email_quality": 95, "company_match": 85},
    --  "enrichment": {"company_name": "Acme Inc", "industry": "fintech",
    --                  "company_size": "50-200", "email_domain_age_days": 3650},
    --  "computed_at": "2026-05-24T10:00:00Z"}
    fraud JSONB NOT NULL DEFAULT '{}',
    -- {"risk_score": 0.12, "decision": "approved",
    --  "signals": [{"type": "disposable_email", "confidence": 0.95},
    --              {"type": "vpn_detected", "confidence": 0.3}],
    --  "device_fingerprint": "abc123"}
    consent JSONB NOT NULL DEFAULT '{}',
    -- {"given_at": "2026-05-24T09:00:00Z", "text": "I agree to...",
    --  "ip_address": "203.0.113.1", "double_opt_in": true}
    rewards JSONB NOT NULL DEFAULT '[]',
    -- [{"tier": "Early Bird", "unlocked_at": "2026-05-25T10:00:00Z"},
    --  {"tier": "VIP", "unlocked_at": "2026-05-30T14:00:00Z"}]
    verified_at TIMESTAMPTZ,
    invited_at TIMESTAMPTZ,
    activated_at TIMESTAMPTZ,
    unsubscribed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, email)
);

CREATE INDEX idx_signups_project ON signups(project_id, created_at DESC);
CREATE INDEX idx_signups_referral_code ON signups(referral_code);
CREATE INDEX idx_signups_referred_by ON signups(referred_by);
CREATE INDEX idx_signups_status ON signups(project_id, status);
CREATE INDEX idx_signups_priority ON signups(project_id, priority_score DESC NULLS LAST);
CREATE INDEX idx_signups_attribution ON signups USING GIN (attribution);
CREATE INDEX idx_signups_survey ON signups USING GIN (survey_responses);
CREATE INDEX idx_signups_fraud ON signups USING GIN (fraud);
```

---

## Cohorts

```sql
CREATE TABLE cohorts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'draft',
    release_strategy TEXT NOT NULL DEFAULT 'manual',
    selection_criteria JSONB NOT NULL DEFAULT '{}',
    -- {"min_priority_score": 70, "utm_source": "producthunt", "referral_count_min": 3}
    stats JSONB NOT NULL DEFAULT '{}',
    -- {"member_count": 50, "invited_count": 48, "activated_count": 35,
    --  "activation_rate": 72.9, "avg_time_to_activate_hours": 4.2}
    scheduled_release_at TIMESTAMPTZ,
    released_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE cohort_members (
    cohort_id UUID NOT NULL REFERENCES cohorts(id) ON DELETE CASCADE,
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    added_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (cohort_id, signup_id)
);

CREATE INDEX idx_cohorts_project ON cohorts(project_id);
CREATE INDEX idx_cohort_members_signup ON cohort_members(signup_id);
```

---

## Invitations

```sql
CREATE TABLE invitations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    cohort_id UUID REFERENCES cohorts(id),
    invitation_code TEXT NOT NULL UNIQUE,
    status TEXT NOT NULL DEFAULT 'sent',
    sent_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    opened_at TIMESTAMPTZ,
    clicked_at TIMESTAMPTZ,
    activated_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ
);

CREATE INDEX idx_invitations_signup ON invitations(signup_id);
CREATE INDEX idx_invitations_code ON invitations(invitation_code);
```

---

## Email Broadcasts

```sql
CREATE TABLE broadcasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    subject TEXT NOT NULL,
    body_html TEXT NOT NULL,
    body_text TEXT,
    from_name TEXT NOT NULL,
    from_email TEXT NOT NULL,
    target_filter JSONB NOT NULL DEFAULT '{}',
    -- {"status": ["verified"], "attribution": {"utm_source": "producthunt"}}
    status TEXT NOT NULL DEFAULT 'draft',
    scheduled_at TIMESTAMPTZ,
    sent_at TIMESTAMPTZ,
    metrics JSONB NOT NULL DEFAULT '{}',
    -- {"total_recipients": 500, "delivered": 495, "opened": 210, "clicked": 85,
    --  "bounced": 5, "unsubscribed": 2, "open_rate": 42.4, "click_rate": 17.2}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_broadcasts_project ON broadcasts(project_id, created_at DESC);
```

---

## Webhooks & API Keys

```sql
CREATE TABLE webhooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    url TEXT NOT NULL,
    secret_hash TEXT NOT NULL,
    events TEXT[] NOT NULL DEFAULT '{}',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    last_triggered_at TIMESTAMPTZ,
    failure_count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    key_hash TEXT NOT NULL UNIQUE,
    key_prefix TEXT NOT NULL,
    scopes TEXT[] NOT NULL DEFAULT '{}',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Signup search with attribution filter

```sql
SELECT email, name, status, priority_score,
       attribution->>'utm_source' AS source,
       survey_responses->>'role' AS role,
       (ai_scoring->>'overall_score')::REAL AS intent_score
FROM signups
WHERE project_id = 'project-uuid'
  AND attribution @> '{"utm_source": "producthunt"}'
  AND status = 'verified'
ORDER BY priority_score DESC NULLS LAST
LIMIT 50;
```

### Fraud review queue

```sql
SELECT email, name, created_at,
       (fraud->>'risk_score')::REAL AS risk_score,
       fraud->'signals' AS fraud_signals,
       fraud->>'decision' AS decision
FROM signups
WHERE project_id = 'project-uuid'
  AND (fraud->>'risk_score')::REAL > 0.5
  AND fraud->>'decision' = 'flagged'
ORDER BY (fraud->>'risk_score')::REAL DESC;
```

### Campaign performance

```sql
SELECT
    attribution->>'utm_source' AS source,
    attribution->>'utm_campaign' AS campaign,
    COUNT(*) AS total_signups,
    COUNT(*) FILTER (WHERE status = 'activated') AS activated,
    AVG((ai_scoring->>'overall_score')::REAL) AS avg_intent_score,
    ROUND(100.0 * COUNT(*) FILTER (WHERE status = 'activated') / COUNT(*), 1) AS activation_rate
FROM signups
WHERE project_id = 'project-uuid'
GROUP BY attribution->>'utm_source', attribution->>'utm_campaign'
ORDER BY activated DESC;
```

### Referral leaderboard

```sql
SELECT email, name, referral_count, priority_score, rewards
FROM signups
WHERE project_id = 'project-uuid'
  AND referral_count > 0
ORDER BY referral_count DESC
LIMIT 20;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core | 2 | users, projects (settings, landing page, survey config all JSONB) |
| Signups | 1 | signups (attribution, survey, AI scoring, fraud, consent, rewards all JSONB) |
| Cohorts | 2 | cohorts (stats as JSONB), cohort_members |
| Invitations | 1 | invitations |
| Email | 1 | broadcasts (metrics as JSONB, no per-recipient table) |
| Integration | 2 | webhooks, api_keys |
| **Total** | **9** | |

---

## Key Design Decisions

1. **Signup as rich document** — Attribution, survey responses, AI scoring, fraud signals, consent, and rewards are all JSONB columns on the `signups` table. A single query returns everything needed for the signup detail page.

2. **Survey questions on project, responses on signup** — `projects.settings.survey_questions` defines the form; `signups.survey_responses` stores answers. No separate `surveys` or `survey_responses` tables. This works because each project typically has one active signup survey.

3. **Broadcast metrics as JSONB** — Instead of a `broadcast_recipients` table (which grows to signups × broadcasts rows), aggregate metrics are stored directly on the broadcast. Trade-off: no per-recipient delivery tracking, but dramatically less storage and simpler queries.

4. **Reward tiers on project** — `projects.settings.reward_tiers` defines the tier structure; `signups.rewards` stores which tiers each signup has unlocked. No separate `reward_tiers` or `signup_rewards` tables.

5. **Landing page as JSONB** — `projects.landing_page` stores the complete page content. No separate `landing_pages` table since most waitlists have exactly one landing page.

6. **Fraud signals inline** — `signups.fraud` stores the complete fraud assessment (risk score, decision, individual signals, device fingerprint). GIN index enables queries like `fraud @> '{"decision": "flagged"}'`.

7. **AI scoring with model version** — `signups.ai_scoring` includes `model_version` and `computed_at`, enabling score comparison across model versions. Enrichment data from external providers is stored inline.

8. **9 tables total** — Compared to 22 in the normalized model. The trade-off: less query flexibility for analytics, but much faster development and simpler operations for the common waitlist use case.
