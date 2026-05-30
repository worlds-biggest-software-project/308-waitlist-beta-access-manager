# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Waitlist & Beta Access Manager · Created: 2026-05-24

## Philosophy

A waitlist platform is fundamentally a funnel: signup → verify → score → assign cohort → invite → activate. Each stage transition is an event. Event sourcing makes this funnel the source of truth — instead of updating a mutable `status` column through states, each transition is a separate immutable event. This means the system can answer "how long did it take from signup to activation for ProductHunt signups vs. Twitter signups?" by measuring time deltas between events.

The event stream also provides natural training data for AI intent scoring. The sequence `signup → survey.responded → referral.created → referral.created → referral.created` (three referrals before being invited) carries different engagement signal than `signup → (silence for 30 days)`. ML models consume the raw event stream to predict activation probability.

For GDPR compliance, every consent change, unsubscribe, and data access request is an event. The audit trail is built into the data model, not bolted on. And since waitlist members frequently ask "where am I in line?" or "why wasn't I invited?", the event history provides a transparent, reconstructable answer.

**Best for:** Teams that want funnel analytics from raw event data, AI training on engagement sequences, and a complete audit trail of every signup lifecycle transition for GDPR compliance.

**Trade-offs:**
- **Pro:** Complete funnel history — every stage transition timestamped
- **Pro:** Event stream is native ML training data for intent scoring
- **Pro:** GDPR consent history automatic
- **Pro:** Temporal queries natural ("time from signup to activation by source")
- **Con:** Read model eventual consistency
- **Con:** Higher storage from append-only events
- **Con:** Application code more complex for projections
- **Con:** Event versioning needed as the platform evolves

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope follows CloudEvents spec; webhooks deliver CloudEvents payloads |
| GDPR | Consent and unsubscribe events provide audit trail; erasure anonymizes events |
| CAN-SPAM / CASL | Unsubscribe events tracked; preference changes are events |
| Standard Webhooks | Webhook delivery uses standardwebhooks.com signing format |
| UTM Parameters | Attribution captured in `signup.created` event data |

---

## Event Store

```sql
CREATE TABLE event_store (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL,
    stream_type TEXT NOT NULL CHECK (stream_type IN (
        'signup', 'cohort', 'broadcast', 'survey', 'project'
    )),
    stream_id UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    event_type TEXT NOT NULL,
    ce_source TEXT NOT NULL DEFAULT '/waitlist',
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    event_data JSONB NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_number)
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_events_stream ON event_store(stream_id, sequence_number);
CREATE INDEX idx_events_project ON event_store(project_id, occurred_at DESC);
CREATE INDEX idx_events_type ON event_store(event_type, occurred_at DESC);
```

### Event Type Registry

```sql
CREATE TABLE event_type_registry (
    event_type TEXT PRIMARY KEY,
    stream_type TEXT NOT NULL,
    description TEXT NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO event_type_registry (event_type, stream_type, description) VALUES
-- Signup lifecycle
('signup.created',           'signup',    'New waitlist signup'),
('signup.verified',          'signup',    'Email double opt-in verified'),
('signup.scored',            'signup',    'AI intent score computed'),
('signup.position_assigned', 'signup',    'Waitlist position assigned'),
('signup.priority_boosted',  'signup',    'Priority boosted (referrals or manual)'),
('signup.invited',           'signup',    'Invitation sent'),
('signup.activated',         'signup',    'User activated product access'),
('signup.rejected',          'signup',    'Signup manually rejected'),
('signup.unsubscribed',      'signup',    'User unsubscribed from communications'),
('signup.erased',            'signup',    'PII erased (GDPR)'),
-- Referral events
('referral.created',         'signup',    'Signup referred a new member'),
('referral.reward_unlocked', 'signup',    'Referral reward tier unlocked'),
-- Survey events
('survey.responded',         'survey',    'User submitted survey response'),
('survey.feedback_submitted','survey',    'Beta user submitted feedback'),
-- Cohort events
('cohort.created',           'cohort',    'Cohort created'),
('cohort.member_added',      'cohort',    'Member added to cohort'),
('cohort.released',          'cohort',    'Cohort released for invitations'),
('cohort.paused',            'cohort',    'Cohort release paused'),
-- Broadcast events
('broadcast.sent',           'broadcast', 'Email broadcast sent'),
('broadcast.delivered',      'broadcast', 'Email delivered to recipient'),
('broadcast.opened',         'broadcast', 'Recipient opened email'),
('broadcast.clicked',        'broadcast', 'Recipient clicked link'),
('broadcast.bounced',        'broadcast', 'Email bounced'),
-- Fraud events
('fraud.signal_detected',    'signup',    'Fraud signal detected'),
('fraud.blocked',            'signup',    'Signup blocked for fraud'),
('fraud.cleared',            'signup',    'Signup cleared after fraud review'),
-- Project events
('project.created',          'project',   'Waitlist project created'),
('project.activated',        'project',   'Project activated'),
('project.paused',           'project',   'Project paused'),
('project.closed',           'project',   'Project closed');
```

---

## Snapshots & Projections

```sql
CREATE TABLE stream_snapshots (
    stream_id UUID NOT NULL,
    stream_type TEXT NOT NULL,
    sequence_number BIGINT NOT NULL,
    snapshot_data JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_number)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id UUID NOT NULL,
    last_sequence BIGINT NOT NULL,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status TEXT NOT NULL DEFAULT 'running'
);
```

---

## Materialised Read Models

### Signup Status

```sql
CREATE TABLE rm_signups (
    id UUID PRIMARY KEY,
    project_id UUID NOT NULL,
    email TEXT NOT NULL,
    name TEXT,
    referral_code TEXT NOT NULL,
    referred_by UUID,
    referral_count INT NOT NULL DEFAULT 0,
    referral_depth INT NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'pending',
    priority_score REAL,
    position INT,
    utm_source TEXT,
    utm_medium TEXT,
    utm_campaign TEXT,
    fraud_decision TEXT DEFAULT 'approved',
    risk_score REAL DEFAULT 0,
    verified_at TIMESTAMPTZ,
    invited_at TIMESTAMPTZ,
    activated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, email)
);

CREATE INDEX idx_rm_signups_project ON rm_signups(project_id, created_at DESC);
CREATE INDEX idx_rm_signups_status ON rm_signups(project_id, status);
CREATE INDEX idx_rm_signups_priority ON rm_signups(project_id, priority_score DESC NULLS LAST);
CREATE INDEX idx_rm_signups_referral ON rm_signups(referral_code);
```

### Referral Leaderboard

```sql
CREATE TABLE rm_referral_leaderboard (
    project_id UUID NOT NULL,
    signup_id UUID NOT NULL,
    email TEXT NOT NULL,
    name TEXT,
    referral_count INT NOT NULL DEFAULT 0,
    highest_reward_tier TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (project_id, signup_id)
);

CREATE INDEX idx_rm_leaderboard ON rm_referral_leaderboard(project_id, referral_count DESC);
```

### Cohort Status

```sql
CREATE TABLE rm_cohorts (
    id UUID PRIMARY KEY,
    project_id UUID NOT NULL,
    name TEXT NOT NULL,
    status TEXT NOT NULL,
    member_count INT NOT NULL DEFAULT 0,
    invited_count INT NOT NULL DEFAULT 0,
    activated_count INT NOT NULL DEFAULT 0,
    activation_rate REAL NOT NULL DEFAULT 0,
    released_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Broadcast Metrics

```sql
CREATE TABLE rm_broadcast_metrics (
    broadcast_id UUID PRIMARY KEY,
    project_id UUID NOT NULL,
    subject TEXT NOT NULL,
    total_recipients INT NOT NULL DEFAULT 0,
    delivered INT NOT NULL DEFAULT 0,
    opened INT NOT NULL DEFAULT 0,
    clicked INT NOT NULL DEFAULT 0,
    bounced INT NOT NULL DEFAULT 0,
    unsubscribed INT NOT NULL DEFAULT 0,
    open_rate REAL NOT NULL DEFAULT 0,
    click_rate REAL NOT NULL DEFAULT 0,
    sent_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Funnel Metrics

```sql
CREATE TABLE rm_funnel_metrics (
    project_id UUID NOT NULL,
    period DATE NOT NULL,
    -- daily granularity
    total_signups INT NOT NULL DEFAULT 0,
    verified INT NOT NULL DEFAULT 0,
    invited INT NOT NULL DEFAULT 0,
    activated INT NOT NULL DEFAULT 0,
    unsubscribed INT NOT NULL DEFAULT 0,
    avg_signup_to_verify_hours REAL,
    avg_verify_to_invite_hours REAL,
    avg_invite_to_activate_hours REAL,
    top_utm_source TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (project_id, period)
);
```

---

## Reference Data

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    name TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE reward_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    name TEXT NOT NULL,
    referral_threshold INT NOT NULL,
    reward_type TEXT NOT NULL DEFAULT 'badge',
    reward_description TEXT NOT NULL,
    sort_order INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE surveys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    name TEXT NOT NULL,
    survey_type TEXT NOT NULL DEFAULT 'signup',
    questions JSONB NOT NULL DEFAULT '[]',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    url TEXT NOT NULL,
    secret_hash TEXT NOT NULL,
    events TEXT[] NOT NULL DEFAULT '{}',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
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

### Funnel conversion time by UTM source

```sql
SELECT
    (e_signup.event_data->>'utm_source') AS source,
    COUNT(*) AS total_signups,
    AVG(EXTRACT(EPOCH FROM (e_activate.occurred_at - e_signup.occurred_at)) / 3600)
        AS avg_hours_to_activate
FROM event_store e_signup
JOIN event_store e_activate ON e_activate.stream_id = e_signup.stream_id
    AND e_activate.event_type = 'signup.activated'
WHERE e_signup.event_type = 'signup.created'
  AND e_signup.project_id = 'project-uuid'
  AND e_signup.occurred_at >= now() - INTERVAL '30 days'
GROUP BY e_signup.event_data->>'utm_source'
ORDER BY avg_hours_to_activate;
```

### Engagement sequence for ML training

```sql
SELECT stream_id AS signup_id,
       array_agg(event_type ORDER BY sequence_number) AS event_sequence,
       array_agg(occurred_at ORDER BY sequence_number) AS event_timestamps
FROM event_store
WHERE stream_type = 'signup'
  AND project_id = 'project-uuid'
GROUP BY stream_id;
```

### GDPR consent history

```sql
SELECT event_type, occurred_at,
       event_data->>'consent_text' AS consent_text,
       event_data->>'consent_given' AS consent_given
FROM event_store
WHERE stream_type = 'signup'
  AND stream_id = 'signup-uuid'
  AND event_type IN ('signup.created', 'signup.unsubscribed', 'signup.erased')
ORDER BY sequence_number;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store, event_type_registry, stream_snapshots |
| Projections | 1 | projection_checkpoints |
| Read Models | 5 | rm_signups, rm_referral_leaderboard, rm_cohorts, rm_broadcast_metrics, rm_funnel_metrics |
| Reference Data | 6 | projects, users, reward_tiers, surveys, webhooks, api_keys |
| **Total** | **15** | |

---

## Key Design Decisions

1. **Signup lifecycle as events** — Each status transition (pending → verified → invited → activated) is an event rather than an UPDATE. The time between events is directly computable, enabling funnel velocity analysis.

2. **Referral as event on referrer's stream** — `referral.created` is an event on the referrer's signup stream, incrementing the referral count in the `rm_signups` read model. This preserves the causal chain: the referrer's engagement history includes each referral they generated.

3. **Event sequence as ML feature** — The ordered array of event types per signup is directly usable as a feature for intent scoring models. Signups with `[signup.created, survey.responded, referral.created, referral.created]` are different from `[signup.created, (30 days silence)]`.

4. **Funnel metrics as daily projection** — `rm_funnel_metrics` pre-computes daily conversion rates and average stage-to-stage times. Dashboard queries read from this projection instead of scanning the event store.

5. **Fraud signals as events** — `fraud.signal_detected` and `fraud.blocked` events on the signup stream provide a complete history of fraud assessment. The `rm_signups` read model stores the current fraud decision.

6. **GDPR consent as event chain** — The sequence `signup.created (consent_given: true)` → `signup.unsubscribed` → `signup.erased` provides a complete, immutable consent history. Erasure anonymizes event data but preserves the event structure.

7. **Broadcast delivery as events** — `broadcast.sent`, `broadcast.opened`, `broadcast.clicked` events enable per-recipient delivery analytics. The `rm_broadcast_metrics` read model aggregates totals for dashboard display.

8. **CloudEvents for webhook delivery** — Webhook payloads use the CloudEvents envelope, making them compatible with Standard Webhooks signing and any CloudEvents-compatible event consumer (Zapier, custom pipelines).
