# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Waitlist & Beta Access Manager · Created: 2026-05-24

## Philosophy

A waitlist platform manages a clear pipeline: signups arrive, referrals propagate, cohorts form, invitations go out, access is granted, feedback returns. Each stage in this pipeline has distinct data requirements and relationships. A normalized relational model gives every concept — waitlists, signups, referrals, cohorts, invitations, broadcasts, surveys — its own table with explicit foreign keys tracing the full funnel from first click to activated user.

The referral chain is a self-referential relationship on the `signups` table: each signup optionally references a `referred_by` signup. Combined with a `referral_depth` column, this enables both direct referral counts and multi-level viral loop analysis. Cohort membership is a junction table, allowing a signup to be tagged into multiple cohorts and released in stages.

UTM attribution is normalized into its own table rather than stored as columns on signups, because UTM analysis (which campaign drove the most high-quality signups?) requires efficient filtering and grouping across all five UTM parameters.

**Best for:** Teams wanting a clear, auditable funnel from signup to activation with precise referral tracking, cohort management, and normalized analytics queries.

**Trade-offs:**
- **Pro:** Complete funnel traceability via foreign keys
- **Pro:** Referral chains queryable with recursive CTEs
- **Pro:** UTM attribution normalized for efficient campaign analysis
- **Pro:** Cohort membership explicit and auditable
- **Con:** 20+ tables — more schema surface than needed for simple waitlists
- **Con:** Survey responses require question-per-row storage
- **Con:** Adding custom signup fields requires schema changes
- **Con:** Email broadcast tracking adds multiple tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR (EU 2016/679) | `consent_given_at` and `consent_text` on signups; `gdpr_erasure_requests` table |
| CAN-SPAM / CASL | `unsubscribed_at` on signups; unsubscribe tracked per broadcast |
| DKIM / SPF / DMARC | Email sending domain config in `email_domains` table |
| UTM Parameters | Normalized `signup_attribution` table with all 5 UTM fields |
| Standard Webhooks | Webhook config with HMAC secret for payload signing |
| CloudEvents 1.0 | Webhook payloads follow CloudEvents envelope |
| RFC 7807 | API error responses follow Problem Details format |

---

## Core Tables

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID NOT NULL,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft',
    -- draft, active, paused, closed
    settings JSONB NOT NULL DEFAULT '{}',
    -- {"double_opt_in": true, "require_survey": false, "max_signups": null}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    name TEXT,
    password_hash TEXT,
    role TEXT NOT NULL DEFAULT 'owner',
    -- owner, admin, viewer
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE project_members (
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role TEXT NOT NULL DEFAULT 'admin',
    PRIMARY KEY (project_id, user_id)
);

ALTER TABLE projects ADD CONSTRAINT fk_owner FOREIGN KEY (owner_id) REFERENCES users(id);
```

---

## Signups & Referrals

```sql
CREATE TABLE signups (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    email TEXT NOT NULL,
    name TEXT,
    referral_code TEXT NOT NULL UNIQUE,
    -- unique code for this signup to share
    referred_by UUID REFERENCES signups(id),
    referral_depth INT NOT NULL DEFAULT 0,
    referral_count INT NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'pending',
    -- pending, verified, invited, activated, rejected, unsubscribed
    priority_score REAL,
    -- AI intent score (0-100)
    position INT,
    -- waitlist position
    ip_address INET,
    user_agent TEXT,
    consent_given_at TIMESTAMPTZ,
    consent_text TEXT,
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
```

---

## UTM Attribution

```sql
CREATE TABLE signup_attribution (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE UNIQUE,
    utm_source TEXT,
    utm_medium TEXT,
    utm_campaign TEXT,
    utm_term TEXT,
    utm_content TEXT,
    referrer_url TEXT,
    landing_page_url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_attribution_source ON signup_attribution(utm_source);
CREATE INDEX idx_attribution_campaign ON signup_attribution(utm_campaign);
```

---

## Cohorts & Staged Rollout

```sql
CREATE TABLE cohorts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft',
    -- draft, scheduled, releasing, released, paused
    release_strategy TEXT NOT NULL DEFAULT 'manual',
    -- manual, scheduled, adaptive
    scheduled_release_at TIMESTAMPTZ,
    max_size INT,
    selection_criteria JSONB NOT NULL DEFAULT '{}',
    -- {"min_priority_score": 70, "utm_source": "producthunt", "referral_count_min": 3}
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
    -- sent, opened, clicked, activated, expired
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

## AI Intent Scoring

```sql
CREATE TABLE intent_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    overall_score REAL NOT NULL,
    -- 0-100
    signals JSONB NOT NULL DEFAULT '{}',
    -- {"survey_fit": 82, "email_quality": 95, "company_size_match": 70,
    --  "use_case_relevance": 88, "referral_quality": 60}
    enrichment_data JSONB NOT NULL DEFAULT '{}',
    -- {"company_name": "Acme Inc", "company_size": "50-200", "industry": "fintech",
    --  "linkedin_url": "...", "email_domain_age_days": 3650}
    model_version TEXT NOT NULL,
    computed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_intent_scores_signup ON intent_scores(signup_id);
```

---

## Surveys & Feedback

```sql
CREATE TABLE surveys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    survey_type TEXT NOT NULL DEFAULT 'signup',
    -- signup, beta_feedback, nps
    questions JSONB NOT NULL DEFAULT '[]',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_responses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id UUID NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    responses JSONB NOT NULL DEFAULT '{}',
    -- {"use_case": "API monitoring", "company_size": "11-50", "role": "CTO",
    --  "urgency": "need_now", "how_heard": "twitter"}
    ai_analysis JSONB NOT NULL DEFAULT '{}',
    -- {"sentiment": "positive", "intent_signals": ["high_urgency", "technical_buyer"],
    --  "themes": ["monitoring", "api"]}
    submitted_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (survey_id, signup_id)
);

CREATE INDEX idx_survey_responses_survey ON survey_responses(survey_id);
CREATE INDEX idx_survey_responses_signup ON survey_responses(signup_id);
```

---

## Email Broadcasting

```sql
CREATE TABLE email_domains (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    domain TEXT NOT NULL,
    dkim_verified BOOLEAN NOT NULL DEFAULT FALSE,
    spf_verified BOOLEAN NOT NULL DEFAULT FALSE,
    dmarc_policy TEXT,
    verified_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE broadcasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    subject TEXT NOT NULL,
    body_html TEXT NOT NULL,
    body_text TEXT,
    from_name TEXT NOT NULL,
    from_email TEXT NOT NULL,
    target_filter JSONB NOT NULL DEFAULT '{}',
    -- {"status": ["verified", "invited"], "cohort_id": "uuid", "utm_source": "producthunt"}
    status TEXT NOT NULL DEFAULT 'draft',
    -- draft, scheduled, sending, sent, canceled
    scheduled_at TIMESTAMPTZ,
    sent_at TIMESTAMPTZ,
    total_recipients INT NOT NULL DEFAULT 0,
    total_delivered INT NOT NULL DEFAULT 0,
    total_opened INT NOT NULL DEFAULT 0,
    total_clicked INT NOT NULL DEFAULT 0,
    total_bounced INT NOT NULL DEFAULT 0,
    total_unsubscribed INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE broadcast_recipients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    broadcast_id UUID NOT NULL REFERENCES broadcasts(id) ON DELETE CASCADE,
    signup_id UUID NOT NULL REFERENCES signups(id),
    status TEXT NOT NULL DEFAULT 'queued',
    -- queued, sent, delivered, opened, clicked, bounced, unsubscribed
    sent_at TIMESTAMPTZ,
    opened_at TIMESTAMPTZ,
    clicked_at TIMESTAMPTZ,
    bounced_at TIMESTAMPTZ,
    UNIQUE (broadcast_id, signup_id)
);

CREATE INDEX idx_broadcasts_project ON broadcasts(project_id, created_at DESC);
CREATE INDEX idx_broadcast_recipients_broadcast ON broadcast_recipients(broadcast_id, status);
```

---

## Referral Rewards

```sql
CREATE TABLE reward_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    referral_threshold INT NOT NULL,
    -- number of referrals to unlock
    reward_type TEXT NOT NULL DEFAULT 'badge',
    -- badge, early_access, custom
    reward_description TEXT NOT NULL,
    icon_url TEXT,
    sort_order INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE signup_rewards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    reward_tier_id UUID NOT NULL REFERENCES reward_tiers(id),
    unlocked_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (signup_id, reward_tier_id)
);
```

---

## Fraud Detection

```sql
CREATE TABLE fraud_signals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signup_id UUID NOT NULL REFERENCES signups(id) ON DELETE CASCADE,
    signal_type TEXT NOT NULL,
    -- disposable_email, vpn_detected, duplicate_device, rapid_signup, bot_pattern
    confidence REAL NOT NULL,
    details JSONB NOT NULL DEFAULT '{}',
    -- {"provider": "mailinator.com"} or {"device_fingerprint": "abc123", "seen_count": 5}
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE fraud_decisions (
    signup_id UUID PRIMARY KEY REFERENCES signups(id) ON DELETE CASCADE,
    decision TEXT NOT NULL DEFAULT 'pending',
    -- approved, flagged, blocked
    risk_score REAL NOT NULL DEFAULT 0,
    reviewed_by UUID REFERENCES users(id),
    reviewed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fraud_signals_signup ON fraud_signals(signup_id);
```

---

## Landing Pages

```sql
CREATE TABLE landing_pages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    slug TEXT NOT NULL,
    template_id TEXT,
    content JSONB NOT NULL DEFAULT '{}',
    -- {"headline": "Join the waitlist", "subheadline": "...", "cta_text": "Sign up",
    --  "background_color": "#fff", "logo_url": "..."}
    is_published BOOLEAN NOT NULL DEFAULT FALSE,
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, slug)
);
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
    -- {'signup.created', 'signup.verified', 'cohort.released', 'invitation.activated'}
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

## GDPR Compliance

```sql
CREATE TABLE gdpr_erasure_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    email TEXT NOT NULL,
    signup_id UUID REFERENCES signups(id),
    status TEXT NOT NULL DEFAULT 'pending',
    -- pending, processing, completed
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at TIMESTAMPTZ
);
```

---

## Example Queries

### Referral leaderboard

```sql
SELECT s.email, s.name, s.referral_count, s.priority_score
FROM signups s
WHERE s.project_id = 'project-uuid'
  AND s.status != 'unsubscribed'
ORDER BY s.referral_count DESC
LIMIT 20;
```

### Referral chain (multi-level)

```sql
WITH RECURSIVE referral_chain AS (
    SELECT id, email, referred_by, referral_depth, 0 AS level
    FROM signups
    WHERE id = 'signup-uuid'

    UNION ALL

    SELECT s.id, s.email, s.referred_by, s.referral_depth, rc.level + 1
    FROM signups s
    JOIN referral_chain rc ON s.referred_by = rc.id
    WHERE rc.level < 5
)
SELECT * FROM referral_chain ORDER BY level, referral_depth;
```

### Campaign attribution analysis

```sql
SELECT sa.utm_source, sa.utm_campaign,
       COUNT(*) AS total_signups,
       COUNT(*) FILTER (WHERE s.status = 'activated') AS activated,
       AVG(s.priority_score) AS avg_intent_score
FROM signup_attribution sa
JOIN signups s ON s.id = sa.signup_id
WHERE s.project_id = 'project-uuid'
GROUP BY sa.utm_source, sa.utm_campaign
ORDER BY activated DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core | 3 | projects, users, project_members |
| Signups | 2 | signups, signup_attribution |
| Cohorts | 2 | cohorts, cohort_members |
| Invitations | 1 | invitations |
| AI Scoring | 1 | intent_scores |
| Surveys | 2 | surveys, survey_responses |
| Email | 3 | email_domains, broadcasts, broadcast_recipients |
| Referral Rewards | 2 | reward_tiers, signup_rewards |
| Fraud | 2 | fraud_signals, fraud_decisions |
| Landing Pages | 1 | landing_pages |
| Integration | 2 | webhooks, api_keys |
| GDPR | 1 | gdpr_erasure_requests |
| **Total** | **22** | |

---

## Key Design Decisions

1. **Self-referential referral chain** — `signups.referred_by` references another signup, with `referral_depth` tracking chain depth. `referral_count` is a denormalized counter updated on each new referral, enabling instant leaderboard queries without COUNT subqueries.

2. **Normalized UTM attribution** — `signup_attribution` as a separate table enables efficient campaign analysis: "which utm_source drives the highest activation rate?" is a simple GROUP BY, not a scan of all signups.

3. **Cohort membership as junction** — `cohort_members` allows a signup to belong to multiple cohorts (e.g., "VIP" and "Week 2 Release"). Cohorts have `selection_criteria` JSONB for automated member selection.

4. **Invitation tracking per signup** — Each invitation has its own lifecycle (sent → opened → clicked → activated → expired). The `invitation_code` is unique and separate from the referral code.

5. **Fraud detection as separate signals** — `fraud_signals` stores individual signals (disposable email, VPN, duplicate device). `fraud_decisions` aggregates them into a final risk score and decision. This separation enables reviewing which signals triggered a block.

6. **Broadcast recipient tracking** — Per-recipient delivery status enables email analytics (open rate, click rate, bounce rate) at the broadcast level. The `broadcast_recipients` table grows proportionally to signups × broadcasts.

7. **Intent scores with model versioning** — `intent_scores` stores both the overall score and contributing signals, with `model_version` tracking which AI model produced the score. Historical scores are preserved when models are updated.

8. **GDPR erasure as explicit workflow** — `gdpr_erasure_requests` tracks the full erasure lifecycle. When completed, the signup's PII is anonymized but the referral chain structure (counts, depth) is preserved for analytics.
