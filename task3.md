# Task 3 — Architecture Document: OrthoNow End-to-End Booking Flow

## System Overview

When a patient submits the consultation form on OrthoNow's landing page, a carefully orchestrated sequence of systems fires — collecting the lead, deduplicating patient records, triggering a WhatsApp follow-up, and recording a Google Ads conversion. Every component is chosen for reliability, compliance with India's DPDP Act, and minimal operational overhead.

---

## End-to-End Flow

```
User (Browser)
      ↓  Form submit — JS validation
Landing Page (index.html)
      ↓  POST /api/consultation  (JSON: name, phone, city)
      ↓  push dataLayer → consultation_form_submitted
Backend API (Node.js / Express on AWS Lambda)
      ↓  1. Search HubSpot by phone
      ↓  2. Create or Update contact
HubSpot CRM (Direct API — no Zapier, no Make)
      ↓  Contact record updated/created → workflow triggers
      ↓  3. Send WhatsApp via Karix
Karix WhatsApp Business API
      ↓  "Hi [Name], your OrthoNow consultation request is confirmed..."
      ↓  4. Fire Google Ads conversion
Google Ads Conversion API (server-side)
      ↓  Conversion recorded with phone_hash match key
```

---

## Technology Choices

**Node.js + AWS Lambda (Backend API)**  
Lambda is chosen over a persistent server because OrthoNow's traffic is bursty — high during morning and evening hours, near-zero overnight. Lambda scales to zero when idle (no cost) and handles traffic spikes without capacity planning. A single Lambda function handles the entire lead ingestion flow, keeping infrastructure simple.

**HubSpot CRM (Direct API)**  
HubSpot is used directly via its REST API rather than through middleware like Zapier or Make. Middleware adds latency (300–800ms per hop), introduces a third-party data processor (DPDP compliance risk), and creates a fragile dependency — if Zapier is down, leads are silently lost. Calling the HubSpot API directly from Lambda gives full control over retry logic, error handling, and response inspection.

**Karix WhatsApp Business API**  
Karix is a TRAI-registered Indian BSP (Business Service Provider) for WhatsApp, making it compliant with Indian telecom regulations. It supports template-based messaging required by Meta's WhatsApp Business Policy and provides delivery receipts, making SLA monitoring possible.

**Google Ads Conversion API (server-side)**  
Server-side conversion firing is more reliable than browser-side GTM tags, which are blocked by ad blockers (~30% of desktop users). The Conversions API uses a hashed phone number as the match key, allowing Google to attribute the conversion to the correct ad click even without cookies.

---

## Phone Number Deduplication

HubSpot's native deduplication key is **email address**, not phone number. Two contacts with the same phone but different (or missing) emails will be created as duplicates. This is a known limitation that must be handled at the API layer.

**Strategy — Search Before Create:**

```js
// Step 1: Search HubSpot for existing contact by phone
const searchResponse = await fetch(
  "https://api.hubapi.com/crm/v3/objects/contacts/search",
  {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${process.env.HUBSPOT_API_KEY}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      filterGroups: [{
        filters: [{
          propertyName: "phone",
          operator: "EQ",
          value: phone  // normalised to +91XXXXXXXXXX format
        }]
      }],
      properties: ["id", "firstname", "phone", "hs_lead_status"]
    })
  }
);

const result = await searchResponse.json();

if (result.total > 0) {
  // Phone exists — UPDATE existing contact
  const contactId = result.results[0].id;
  await updateHubSpotContact(contactId, { preferred_city: city, last_inquiry_date: new Date() });
} else {
  // Phone not found — CREATE new contact
  await createHubSpotContact({ name, phone, city });
}
```

Phone numbers are normalised to E.164 format (`+91XXXXXXXXXX`) before the search to ensure consistent matching regardless of how the user typed the number (with spaces, dashes, or without country code).

---

## Fallback Queue and Retry Mechanism

API calls to HubSpot and Karix can fail due to rate limits (HubSpot: 100 req/10s), network timeouts, or upstream outages. Leads must never be lost.

**Implementation:**

1. On first failure, retry with **exponential backoff**: 1s → 2s → 4s (3 attempts total).
2. If all retries fail, the lead payload is pushed to an **AWS SQS Dead Letter Queue (DLQ)**.
3. A separate Lambda function polls the DLQ every 5 minutes and retries the full ingestion flow.
4. After 3 DLQ retry cycles (15 minutes), an alert is fired and the record is written to a DynamoDB `failed_leads` table for manual review.

This guarantees zero lead loss even during extended third-party outages.

---

## Logging and Monitoring

Every Lambda invocation logs structured JSON to **AWS CloudWatch**:

```json
{
  "request_id": "req_abc123",
  "phone_hash": "a3f9d2...",
  "hubspot_action": "updated",
  "hubspot_contact_id": "12345",
  "karix_status": "queued",
  "karix_message_id": "msg_789",
  "duration_ms": 342,
  "timestamp": "2024-06-15T10:30:00Z"
}
```

Raw phone numbers are never logged — only the SHA-256 hash.

**CloudWatch Alarms** are configured for:
- Lambda error rate > 1% → SNS alert to on-call engineer
- HubSpot API 429 (rate limit) → auto-pause and re-queue
- DLQ message count > 10 → PagerDuty alert

---

## WhatsApp SLA

Karix guarantees message delivery within **60 seconds** of API call for template messages. If the delivery receipt webhook is not received within 90 seconds, the Lambda retry mechanism re-submits the message. After 3 failed delivery attempts, the system falls back to an SMS via AWS SNS (Pinpoint) to ensure the patient receives at least one confirmation.

This two-channel fallback (WhatsApp → SMS) keeps the SLA for patient notification under 5 minutes in all but catastrophic failure scenarios.

---

## Summary

This architecture prioritises reliability, data compliance, and operational simplicity. Direct API integrations eliminate middleware fragility. Phone-based deduplication prevents CRM pollution. The SQS retry queue ensures zero lead loss. Hashed identifiers in all logs and dataLayer pushes keep the system compliant with India's DPDP Act from day one.
