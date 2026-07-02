# Loom Walkthrough Script — OrthoNow Assignment

**Recording duration target:** 8–12 minutes  
**Screen setup:** Browser (index.html open) + VS Code side by side

---

## INTRO (0:00 – 0:45)

> "Hi, I'm [Name] — this is my submission for the OrthoNow senior frontend and martech engineer assignment. I'll walk you through all three tasks: the GTM tracking schema, the landing page, and the architecture document. Let me start with what the end user actually sees."

---

## SECTION 1 — LANDING PAGE WALKTHROUGH (0:45 – 4:30)

### Hero & Header (0:45)
> "Open index.html in the browser. Starting from the top — sticky header with logo, the 4.8-star rating, 12,000+ patients count, and a call CTA. All trust signals above the fold."

> "The hero headline — 'You Shouldn't Have to Live With Knee Pain. Get Real Answers Today.' This is written for a 38-year-old IT manager sitting at a desk with chronic knee pain, not for a medical textbook. Emotional hook, then the supporting copy with four specific benefit bullets."

### Form Demo (1:30)
> "The consultation form is in the hero — maximum visibility, no scrolling required on desktop. Let me demonstrate the validation."

*Clear the name field, submit → show inline error with no alert()*

> "Notice: no browser alert(), no page reload. The error appears inline, the field gets a red border, and a polite ARIA live region announces the error for screen readers."

*Fill in all fields correctly, click submit → show loading state → show thank-you*

> "After submit, the form is replaced by the thank-you block. The patient's name and masked phone number appear in the message. This confirms the dynamic dataLayer push happened."

### Open DevTools Console (2:45)
> "In the console, I can show the dataLayer array. You'll see consultation_form_submitted with patient_name, preferred_city, and phone_hash — the SHA-256 hash of the phone. Raw phone numbers never appear here, which is DPDP Act compliant."

*Point to the dataLayer array in console*

### Mobile View (3:15)
> "Switching to mobile simulation — 375px. The floating CTA bar appears at the bottom. The form is full-width. The hero stack adjusts to single column. The header trust badges hide on mobile to reduce clutter."

### Scroll Depth (3:45)
> "As I scroll — watch the dataLayer. At 25%, 50%, 75%, 90% I'll see scroll_depth events firing. These are throttled via requestAnimationFrame so they don't create scroll jank."

### FAQ (4:10)
> "FAQ accordion — keyboard navigable, aria-expanded on each button, CSS max-height animation. No JavaScript height calculation — pure CSS transition."

---

## SECTION 2 — GTM TRACKING SCHEMA (4:30 – 7:30)

*Switch to task1.md in VS Code*

> "Open task1.md. The schema covers 14 distinct event types in a professional markdown table — event name, purpose, trigger type, GTM trigger config, GA4 event, parameters, which report it populates, Google Ads conversion flag, and audience."

### Why GTM can't detect multi-step forms (5:00)
> "Key architectural decision explained here: GTM's Form Submit trigger only fires on server-round-trip form submissions. A JavaScript wizard with hide/show steps — like our booking flow — produces zero navigation events GTM can observe. The frontend developer must push to window.dataLayer at each step."

### Booking Funnel JSON (5:30)
> "Each step has a real, production-ready dataLayer push. Step 1 includes clinic_location, specialty, session_id. Step 2 adds preferred_date, time_slot, phone_hash. Step 3 — booking_confirmed — includes the booking_id returned by the backend API, and a conversion_value for Google Ads Target ROAS bidding."

*Scroll to the Google Ads conversion section*

### Google Ads Conversion Recommendation (6:15)
> "Primary conversion: booking_confirmed. Not form_submit, not CTA_click. The reason: Smart Bidding needs a signal that correlates with real business value. A softer event trains the algorithm on a 3x larger but unqualified pool. booking_confirmed only fires after the backend returns HTTP 200 with a booking ID — it's a real appointment."

### GA4 Funnel Exploration (6:50)
> "The funnel exploration setup: four steps mapped to events, closed funnel mode, breakdowns by city, specialty, and device. This will show exactly where the current 2.1% conversion rate breaks down — is it Step 1 to 2, or Step 2 to confirm?"

---

## SECTION 3 — ARCHITECTURE DOCUMENT (7:30 – 10:00)

*Switch to task3.md*

> "The end-to-end flow: browser form submit → Lambda API → HubSpot CRM → Karix WhatsApp → Google Ads Conversion API."

### HubSpot Deduplication (8:00)
> "Critical detail: HubSpot deduplicates by email, not phone. Two leads with the same phone but different emails create duplicates. Our Lambda function runs a contacts search by phone before create or update. I've shown the exact API call — filter on phone property, E.164 normalised format."

### Retry and Fallback (8:45)
> "If HubSpot or Karix fails: exponential backoff (1s, 2s, 4s), then SQS Dead Letter Queue, then a polling Lambda every 5 minutes. After 3 DLQ cycles — DynamoDB failed_leads table and PagerDuty alert. Zero lead loss architecture."

### WhatsApp SLA (9:20)
> "Karix guarantees 60-second delivery. If no delivery receipt webhook in 90 seconds, retry. After 3 failures — fall back to SMS via AWS Pinpoint. Patient always gets confirmation in under 5 minutes."

---

## CLOSING (10:00 – 10:30)

> "To summarise: production-quality landing page with real tracking, a complete GTM schema with actual dataLayer JSON, and an architecture that handles failures gracefully with zero lead loss. The conversion journey from 2.1% to 6-8% starts with accurate measurement — you can't fix what you can't see. Everything here is built to give OrthoNow that visibility."

> "Happy to walk through any section in more detail. Thanks for your time."

---

## Recording Tips

- Use 1080p, 60fps
- Disable notifications before recording
- Use browser zoom 110% for readability
- Pin the console open during the form demo
- Pause briefly after each section transition
- Speak at 80% of your natural pace
