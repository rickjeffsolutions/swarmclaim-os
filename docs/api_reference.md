# SwarmClaim OS — REST API Reference

**Version:** 2.1.4 (changelog says 2.1.2, ignore that, Priya forgot to update it)
**Base URL:** `https://api.swarmclaim.io/v2`
**Last updated:** 2026-06-07 (mostly — the webhook section is still from March, TODO fix before we launch Uganda rollout)

---

## Authentication

All endpoints require a Bearer token in the Authorization header. Get tokens from the dashboard or scream at Tomás in #infra.

```
Authorization: Bearer <token>
```

We also have API key auth for legacy integrations because some of the co-op systems are running software from 2009 and I'm not fighting that battle right now.

```
X-Api-Key: <api_key>
```

---

## Farmer Registration

### POST /farmers/register

Register a new farmer profile in the system. This must be completed before any claims can be filed. The `region_code` determines which locust forecast grid we pull from — get this wrong and the 72hr window calc breaks silently. I filed #CR-2291 about adding a validation warning. It's been open since April.

**Request Body**

| Field | Type | Required | Description |
|---|---|---|---|
| full_name | string | ✓ | Legal name, must match land registry |
| national_id | string | ✓ | National ID or passport number |
| region_code | string | ✓ | ISO 3166-2 region. See appendix B. Yes there is an appendix B |
| farm_hectares | float | ✓ | Total insurable hectares |
| crop_types | array[string] | ✓ | e.g. `["maize", "sorghum", "millet"]` |
| phone_e164 | string | ✓ | E.164 format. +254... for Kenya etc |
| provider_id | string | ✓ | UUID of the insurance provider |
| gps_polygon | array[array[float]] | ✗ | Farm boundary. Optional but providers love it |
| bank_account | object | ✗ | Required for payout, see BankAccount schema below |

**BankAccount schema:**

```json
{
  "account_number": "string",
  "bank_code": "string",
  "account_name": "string",
  "mpesa_number": "string"
}
```
mpesa_number OR account_number is required. Not both. Well, both works, but we pay to bank first. Rafiki from the Kenya team asked about this three times so I'm writing it here.

**Example Request**

```json
{
  "full_name": "Amara Diallo",
  "national_id": "SN-8812-004421",
  "region_code": "SN-DK",
  "farm_hectares": 14.7,
  "crop_types": ["groundnut", "millet"],
  "phone_e164": "+221771234567",
  "provider_id": "a3f9c821-4401-4b8a-bf11-c90d2e7a1234",
  "gps_polygon": [[14.693, -17.447], [14.694, -17.445], [14.692, -17.444], [14.693, -17.447]]
}
```

**Responses**

`201 Created`
```json
{
  "farmer_id": "frm_8x9kLmN2qR",
  "status": "pending_verification",
  "created_at": "2026-06-07T22:14:03Z"
}
```

`409 Conflict` — farmer already exists with that national_id + provider_id combo

`422 Unprocessable Entity` — usually means region_code is wrong. See appendix B (I keep saying that but appendix B is real, scroll down)

---

### GET /farmers/{farmer_id}

Returns farmer profile. Nothing wild here.

**Path Parameters**

| Param | Type | Description |
|---|---|---|
| farmer_id | string | The `frm_` prefixed ID from registration |

**Response** `200 OK`

```json
{
  "farmer_id": "frm_8x9kLmN2qR",
  "full_name": "Amara Diallo",
  "region_code": "SN-DK",
  "farm_hectares": 14.7,
  "crop_types": ["groundnut", "millet"],
  "verification_status": "verified",
  "active_claims": 1,
  "provider_id": "a3f9c821-4401-4b8a-bf11-c90d2e7a1234",
  "created_at": "2026-06-07T22:14:03Z"
}
```

---

## Claim Submission

This is the core of everything. The whole point. A farmer files a claim BEFORE the locusts arrive. The 72-hour window is calculated from the FAO Desert Locust watch data + our internal grid model. If the swarm threat score for the farmer's region crosses threshold (currently 0.73, was 0.68 before the Ethiopia false positive disaster in February) within the next 72 hours, the claim window is open.

Do NOT try to game the threshold. Providers can see the raw score. We had one guy try this. It didn't go well. The score is in the response anyway.

### POST /claims/submit

**Headers**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**

| Field | Type | Required | Description |
|---|---|---|---|
| farmer_id | string | ✓ | Must be verified, not just pending |
| policy_id | string | ✓ | Active policy from provider |
| crop_at_risk | array[string] | ✓ | Subset of registered crops |
| estimated_loss_pct | float | ✓ | 0.0–1.0. Farmer's own estimate |
| hectares_at_risk | float | ✓ | Cannot exceed registered hectares |
| supporting_photos | array[string] | ✗ | S3 keys from /media/upload. Max 8 |
| notes | string | ✗ | Free text, max 2000 chars |

**Example**

```json
{
  "farmer_id": "frm_8x9kLmN2qR",
  "policy_id": "pol_KE20250301_00441",
  "crop_at_risk": ["groundnut"],
  "estimated_loss_pct": 0.85,
  "hectares_at_risk": 12.0,
  "notes": "Swarm spotted moving from northeast yesterday, same direction as 2021"
}
```

**Response** `201 Created`

```json
{
  "claim_id": "clm_Vx7tJ2wQbP",
  "status": "submitted",
  "threat_score": 0.81,
  "window_opens": "2026-06-07T18:00:00Z",
  "window_closes": "2026-06-10T18:00:00Z",
  "estimated_payout_usd": 1247.50,
  "provider_notified": true,
  "created_at": "2026-06-08T01:02:44Z"
}
```

The `estimated_payout_usd` is NOT the final payout. This confuses farmers every time. The provider has 48h after window close to confirm. TODO: add a clearer disclaimer to the onboarding flow, see JIRA-8827.

`400 Bad Request` — window not open (threat score below threshold)
`403 Forbidden` — policy not active or farmer not verified
`409 Conflict` — duplicate claim for same policy within same window

---

### GET /claims/{claim_id}

**Response** `200 OK`

```json
{
  "claim_id": "clm_Vx7tJ2wQbP",
  "farmer_id": "frm_8x9kLmN2qR",
  "policy_id": "pol_KE20250301_00441",
  "status": "provider_reviewing",
  "threat_score": 0.81,
  "estimated_loss_pct": 0.85,
  "hectares_at_risk": 12.0,
  "estimated_payout_usd": 1247.50,
  "final_payout_usd": null,
  "window_closes": "2026-06-10T18:00:00Z",
  "provider_decision_at": null,
  "created_at": "2026-06-08T01:02:44Z"
}
```

Claim statuses in order: `submitted` → `provider_reviewing` → `approved` / `rejected` / `partially_approved`

`partially_approved` means the provider agreed on the threat but disputed the hectares or loss percentage. Happens more than you'd think. Nadia is writing a dispute flow but it's not in this version.

---

### GET /claims?farmer_id={farmer_id}

List all claims for a farmer. Supports pagination.

**Query Parameters**

| Param | Default | Description |
|---|---|---|
| farmer_id | — | required |
| status | all | Filter by claim status |
| limit | 20 | Max 100 |
| offset | 0 | — |

---

## Provider Webhooks

Providers register a webhook URL and we POST to it on every claim state change. The webhook system was rewritten in November because the old one was dropping events silently. Je ne veux plus jamais parler de l'ancien système.

### Registering a Webhook

### POST /providers/{provider_id}/webhooks

```json
{
  "url": "https://your-system.example.com/hooks/swarmclaim",
  "events": ["claim.submitted", "claim.window_closed", "claim.disputed"],
  "secret": "your_signing_secret_min_32_chars"
}
```

We HMAC-SHA256 sign every payload with your secret. Verify it or don't complain to us when you get spoofed.

Verification header: `X-SwarmClaim-Signature: sha256=<hex>`

### Webhook Payload Shape

```json
{
  "event": "claim.submitted",
  "event_id": "evt_Mq3kR9xL",
  "timestamp": "2026-06-08T01:02:46Z",
  "data": {
    "claim_id": "clm_Vx7tJ2wQbP",
    "farmer_id": "frm_8x9kLmN2qR",
    "policy_id": "pol_KE20250301_00441",
    "threat_score": 0.81,
    "estimated_payout_usd": 1247.50,
    "window_closes": "2026-06-10T18:00:00Z"
  }
}
```

### Available Events

| Event | Fires when |
|---|---|
| `claim.submitted` | Farmer submits a valid claim |
| `claim.window_closed` | 72hr window has passed, claim locked |
| `claim.approved` | Provider approves via API (see below) |
| `claim.rejected` | Provider rejects |
| `claim.partially_approved` | Provider disputes amount |
| `claim.disputed` | Farmer files dispute on rejection |
| `farmer.verified` | Farmer verification completes |

We retry failed webhooks 5 times with exponential backoff. After that we give up and log it. Return 2xx or we consider it failed. This burned a provider in Uganda because their firewall was returning 200 with an HTML error page — we fixed detection for that in v2.1.3, see changelog.

---

## Provider Decision Endpoints

### POST /claims/{claim_id}/approve

Providers call this to approve a claim after reviewing.

```json
{
  "final_payout_usd": 1150.00,
  "decision_notes": "Adjusted for 10% deductible per policy terms",
  "adjuster_id": "adj_0041"
}
```

`final_payout_usd` must be ≤ `estimated_payout_usd`. If you want to pay more, call Tomás, there's a manual override flow that I have not documented here yet. // TODO

**Response** `200 OK`
```json
{
  "claim_id": "clm_Vx7tJ2wQbP",
  "status": "approved",
  "final_payout_usd": 1150.00,
  "payout_initiated_at": "2026-06-08T14:30:00Z"
}
```

### POST /claims/{claim_id}/reject

```json
{
  "reason_code": "POLICY_LAPSED",
  "reason_text": "Policy expired 2026-05-31, claim filed after lapse",
  "adjuster_id": "adj_0041"
}
```

Valid `reason_code` values: `POLICY_LAPSED`, `THREAT_INSUFFICIENT`, `DUPLICATE_CLAIM`, `FRAUD_SUSPECTED`, `HECTARES_MISMATCH`, `OTHER`

If you use `FRAUD_SUSPECTED`, that flags the farmer account for review and we notify our risk team. Don't use it casually. We had a provider use it as a lazy reject and it created a mess. Vieles Ärger.

---

## Media Upload

### POST /media/upload

Multipart form upload. Returns S3 keys to use in claim submission.

```
Content-Type: multipart/form-data
```

| Field | Description |
|---|---|
| file | Image file (JPEG/PNG/HEIC). Max 12MB |
| farmer_id | Associated farmer |
| type | `pre_swarm` or `post_swarm` or `crop_condition` |

**Response**
```json
{
  "s3_key": "media/frm_8x9kLmN2qR/2026-06-08/img_4qrBx.jpg",
  "expires_at": "2026-09-08T00:00:00Z"
}
```

Photos expire after 90 days if not attached to a confirmed claim. Attached photos kept indefinitely (or until we run out of money, lol, 별로 웃기지 않네).

---

## Threat Score API

Read-only. Useful for building farmer-facing apps that show "your window is open" status.

### GET /threat/region/{region_code}

```json
{
  "region_code": "SN-DK",
  "current_score": 0.81,
  "threshold": 0.73,
  "window_open": true,
  "window_closes_at": "2026-06-10T18:00:00Z",
  "forecast_source": "FAO-DLI-2026-06-08T00:00Z",
  "updated_at": "2026-06-08T06:00:00Z"
}
```

Scores refresh every 6 hours from FAO feed. If FAO is down (happens, unfortunately) we fall back to our internal model. The fallback is marked with `forecast_source: "internal-fallback"`. Providers should know this distinction exists. Some of them don't. This is a footnote that nobody reads. // ¯\_(ツ)_/¯

---

## Rate Limits

| Tier | Requests/min |
|---|---|
| Farmer token | 30 |
| Provider token | 300 |
| Internal / platform | 2000 |

429 responses include `Retry-After` header. Please respect it. Our infra is not as big as we want it to be.

---

## Error Format

All errors follow this shape:

```json
{
  "error": {
    "code": "WINDOW_NOT_OPEN",
    "message": "No active threat window for region SN-DK. Current score: 0.61, threshold: 0.73",
    "request_id": "req_3NxKm9pQ",
    "docs_url": "https://docs.swarmclaim.io/errors/WINDOW_NOT_OPEN"
  }
}
```

The `docs_url` mostly works. The FRAUD_SUSPECTED error page is still a 404. I know.

---

## Appendix A — Claim Status State Machine

```
submitted
    │
    ▼
provider_reviewing ──── (48h timeout) ──── auto_approved [not yet implemented, see #441]
    │
    ├──► approved
    ├──► rejected ──► disputed ──► (manual review)
    └──► partially_approved ──► disputed ──► (manual review)
```

auto_approved on timeout is planned but not live. Right now we just send an angry Slack message to the provider. Effective enough so far.

---

## Appendix B — Supported Region Codes

Coverage as of June 2026. We're adding West Africa Q3 and Horn of Africa coastal Q4 if the IGAD partnership closes. Dmitri is handling that contract.

**Kenya:** KE-110, KE-200, KE-300, KE-400, KE-500, KE-600, KE-700
**Ethiopia:** ET-AF, ET-AM, ET-OR, ET-SO, ET-TI
**Senegal:** SN-DK, SN-DB, SN-KA, SN-LG, SN-MT, SN-TC, SN-ZG
**Tanzania:** TZ-01, TZ-02, TZ-05, TZ-07, TZ-19, TZ-22, TZ-25
**Uganda:** UG-101, UG-201, UG-304, UG-406

If you need a region not listed here, the API will return `REGION_NOT_SUPPORTED`. It won't crash. It just won't work. File a request via the partner portal or email support. We add new grids roughly monthly if we have FAO coverage.

---

*Questions: api-support@swarmclaim.io or ping #api-help in the partner Slack. Please do not DM me directly. I will not respond at 2am. (I will respond at 2am.)*