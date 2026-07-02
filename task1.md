# Task 1 — GTM Event Tracking Schema for OrthoNow

## Overview

This document defines the complete GTM event tracking schema for OrthoNow's website. Every interaction that influences booking conversion is tracked — from first page view to confirmed appointment. This schema powers GA4 reporting, Google Ads conversion optimisation, and remarketing audience segmentation.

---

## Why GTM Cannot Detect Multi-Step Forms Automatically

GTM's built-in triggers watch for DOM changes, clicks, and page URL changes. A multi-step booking form rendered as a **single-page flow** — where each step is shown/hidden via JavaScript without a URL change — produces **no navigation event** that GTM can observe on its own.

GTM's Form Submit trigger only fires when an actual `<form>` element submits to a server (causing a page load or XHR with a redirect). It cannot distinguish Step 1 from Step 2 from Step 3 in a JS-driven wizard because all three steps live on the same DOM, behind the same URL.

**Result:** GTM sees one page, one URL, zero funnel steps — making funnel drop-off analysis impossible without developer intervention.

---

## Why Frontend Developers Must Implement dataLayer Pushes

The `dataLayer` is the agreed-upon communication contract between your application code and GTM. Only the application knows:

- Which step the user is currently on
- What data the user entered (clinic, specialty, name, phone)
- Whether a validation error occurred
- Whether the API call to the booking backend succeeded

None of this is observable from the outside. The frontend developer **must** push a structured JSON object into `window.dataLayer` at each meaningful moment. Without these pushes, GTM is blind to everything happening inside the form.

This is a deliberate architectural decision: it keeps the tracking layer decoupled from the marketing tools (GTM, GA4, Ads) while giving those tools rich, accurate data.

---

## How GTM Listens Using Custom Event Triggers

When your code calls:

```js
window.dataLayer.push({ event: "booking_step_complete", ... });
```

GTM's data layer listener intercepts this push. If you have configured a **Custom Event trigger** with the event name `booking_step_complete`, GTM fires that trigger, which in turn fires any tags attached to it (GA4 Event tag, Google Ads Conversion tag, etc.).

Configuration in GTM:
- Trigger Type → **Custom Event**
- Event Name → `booking_step_complete` (exact match or RegEx)
- Tag attached → GA4 Event tag reading `{{DLV - step_number}}`, `{{DLV - clinic_location}}`, etc.

GTM Data Layer Variables (`DLV`) read values from the most recent push, so every parameter you push is available as a variable inside GTM.

---

## How GA4 Funnel Exploration Measures Drop-offs

In GA4, go to **Explore → Funnel Exploration**. Define each step as an event:

| Step | GA4 Event |
|------|-----------|
| 1 | `booking_step_complete` where `step_number = 1` |
| 2 | `booking_step_complete` where `step_number = 2` |
| 3 | `booking_confirmed` |

GA4 calculates the percentage of users who completed each step versus those who started. The gap between steps shows exactly where patients are abandoning the booking flow — enabling targeted UX fixes (e.g., if 60% drop at Step 2, the date picker or phone field is causing friction).

**Closed funnel** mode counts only users who completed steps in order, making the data accurate even if a user revisits Step 1 multiple times.

---

## GTM Event Tracking Schema

> All events follow GA4 recommended naming convention: `snake_case`, no spaces, no special characters.

### Page View Events

| Event Name | Purpose | Trigger Type | GTM Trigger | GA4 Event | Parameters | GA4 Report | Google Ads Conversion | Audience |
|---|---|---|---|---|---|---|---|---|
| `page_view_homepage` | Track homepage visits and traffic sources | Page View | Page URL equals `/` or hostname matches `orthonow.in` | `page_view` | `page_title: "OrthoNow Home"`, `page_location: {{Page URL}}`, `traffic_source: {{Referrer}}` | Acquisition → Traffic | No | All visitors — remarketing seed list |
| `page_view_clinic` | Measure which clinic pages attract most interest | Page View | Page URL contains `/clinic/` | `page_view` | `clinic_name: {{DLV - clinic_name}}`, `clinic_city: {{DLV - clinic_city}}`, `page_location: {{Page URL}}` | Engagement → Pages | No | Clinic interest segment |
| `page_view_doctor` | Understand doctor profile engagement and speciality interest | Page View | Page URL contains `/doctor/` | `page_view` | `doctor_name: {{DLV - doctor_name}}`, `doctor_specialty: {{DLV - doctor_specialty}}`, `clinic_name: {{DLV - clinic_name}}` | Engagement → Pages | No | High-intent visitors |
| `page_view_blog` | Track content consumption and organic reach | Page View | Page URL contains `/blog/` | `page_view` | `blog_title: {{DLV - blog_title}}`, `blog_category: {{DLV - blog_category}}`, `word_count: {{DLV - word_count}}` | Engagement → Pages | No | Educational content readers |

---

### Scroll Tracking

| Event Name | Purpose | Trigger Type | GTM Trigger | GA4 Event | Parameters | GA4 Report | Google Ads Conversion | Audience |
|---|---|---|---|---|---|---|---|---|
| `scroll_depth` | Identify how far users read before bouncing | Scroll Depth | Vertical scroll — 25%, 50%, 75%, 90% thresholds | `scroll` | `percent_scrolled: {{Scroll Depth Threshold}}`, `page_type: {{DLV - page_type}}`, `page_location: {{Page URL}}` | Engagement → Scroll | No | Engaged readers (75%+ scroll = high intent) |

---

### CTA and Contact Events

| Event Name | Purpose | Trigger Type | GTM Trigger | GA4 Event | Parameters | GA4 Report | Google Ads Conversion | Audience |
|---|---|---|---|---|---|---|---|---|
| `cta_click` | Track all call-to-action button interactions | Click — All Elements | CSS selector matches `[data-cta]` | `select_content` | `cta_text: {{Click Text}}`, `cta_location: {{DLV - section_name}}`, `page_type: {{DLV - page_type}}` | Engagement → Events | No | CTA clickers — mid-funnel |
| `whatsapp_click` | Measure WhatsApp channel engagement | Click — Just Links | Click URL contains `wa.me` | `contact` | `contact_method: "whatsapp"`, `clinic_name: {{DLV - clinic_name}}`, `page_location: {{Page URL}}` | Engagement → Events | Secondary | WhatsApp inquirers |
| `call_now_click` | Track phone call intent from mobile | Click — Just Links | Click URL contains `tel:` | `contact` | `contact_method: "phone"`, `phone_number: {{Click URL}}`, `page_location: {{Page URL}}` | Engagement → Events | Secondary | Phone intent visitors |
| `pdf_download` | Measure content download engagement | Click — Just Links | Click URL contains `.pdf` | `file_download` | `file_name: {{Click URL}}`, `file_type: "pdf"`, `page_location: {{Page URL}}` | Engagement → Events | No | Content downloaders |

---

### Appointment Booking Funnel

| Event Name | Purpose | Trigger Type | GTM Trigger | GA4 Event | Parameters | GA4 Report | Google Ads Conversion | Audience |
|---|---|---|---|---|---|---|---|---|
| `booking_funnel_start` | Track when user initiates booking flow | Custom Event | Event name = `booking_funnel_start` | `begin_checkout` | `funnel_entry_point: {{DLV - entry_point}}`, `page_location: {{Page URL}}`, `session_id: {{DLV - session_id}}` | Funnel Exploration | No | Funnel starters |
| `booking_step_complete` | Step 1 — Clinic + Specialty selected | Custom Event | Event name = `booking_step_complete` | `checkout_progress` | `step_number: 1`, `step_name: "location_specialty_selected"`, `clinic_location: {{DLV - clinic_location}}`, `specialty: {{DLV - specialty}}` | Funnel Exploration | No | Step 1 completers |
| `booking_step_complete` | Step 2 — Patient details entered | Custom Event | Event name = `booking_step_complete` | `checkout_progress` | `step_number: 2`, `step_name: "patient_details_entered"`, `preferred_date: {{DLV - preferred_date}}`, `clinic_location: {{DLV - clinic_location}}` | Funnel Exploration | No | Step 2 completers — high intent |
| `booking_confirmed` | Step 3 — Appointment confirmed by backend | Custom Event | Event name = `booking_confirmed` | `purchase` | `booking_id: {{DLV - booking_id}}`, `clinic_location: {{DLV - clinic_location}}`, `specialty: {{DLV - specialty}}`, `doctor_name: {{DLV - doctor_name}}` | Conversions | **PRIMARY ✅** | Confirmed bookers — exclusion list |
| `consultation_form_submitted` | Landing page lead form submission | Custom Event | Event name = `consultation_form_submitted` | `generate_lead` | `patient_name: {{DLV - patient_name}}`, `preferred_city: {{DLV - preferred_city}}`, `phone_hash: {{DLV - phone_hash}}` | Conversions | Secondary | Form submitters |

---

### Error Events

| Event Name | Purpose | Trigger Type | GTM Trigger | GA4 Event | Parameters | GA4 Report | Google Ads Conversion | Audience |
|---|---|---|---|---|---|---|---|---|
| `form_validation_error` | Track friction points inside forms | Custom Event | Event name = `form_validation_error` | `exception` | `error_field: {{DLV - error_field}}`, `error_message: {{DLV - error_message}}`, `form_step: {{DLV - form_step}}` | Engagement → Events | No | Form abandoners |
| `booking_api_error` | Alert on booking API failures | Custom Event | Event name = `booking_api_error` | `exception` | `fatal: true`, `error_code: {{DLV - error_code}}`, `clinic_location: {{DLV - clinic_location}}` | Engagement → Events | No | Error-impacted users |
| `js_error` | Catch uncaught JavaScript runtime errors | Custom Event | Event name = `js_error` | `exception` | `error_message: {{DLV - error_message}}`, `error_source: {{DLV - error_source}}`, `fatal: {{DLV - is_fatal}}` | Engagement → Events | No | Error-impacted users |

---

## Real dataLayer JSON Implementations

### Booking Funnel — Step 1: Clinic + Specialty Selected

```js
// Triggered when patient clicks "Next" after selecting clinic and specialty
// GTM: Custom Event trigger → booking_step_complete
// GA4 Tag: reads step_number, clinic_location, specialty via DLV variables

window.dataLayer = window.dataLayer || [];

window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Koramangala",       // populated from dropdown value
  clinic_city: "Bengaluru",             // derived from clinic selection
  specialty: "Orthopaedics",            // from specialty dropdown
  sub_specialty: "Knee Replacement",    // optional secondary dropdown
  session_id: "sess_20240615_xk92p",    // generated at session init
  timestamp: new Date().toISOString()
});
```

### Booking Funnel — Step 2: Patient Details Entered

```js
// Triggered when patient clicks "Next" after entering name, phone, preferred date
// Phone is NEVER pushed raw — always SHA-256 hashed for DPDP Act compliance
// GTM: Custom Event trigger → booking_step_complete (step_number = 2)

window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  clinic_location: "Koramangala",
  clinic_city: "Bengaluru",
  specialty: "Orthopaedics",
  preferred_date: "2024-06-20",         // ISO 8601 date, no time
  preferred_time_slot: "Morning",        // Morning / Afternoon / Evening
  phone_hash: "a3f9d2...",              // SHA-256 of phone number
  session_id: "sess_20240615_xk92p",
  timestamp: new Date().toISOString()
});
```

### Booking Funnel — Step 3: Booking Confirmed

```js
// Triggered ONLY after booking API returns HTTP 200 with a booking_id
// This is the PRIMARY Google Ads conversion — only fires on real confirmations
// GTM: Custom Event trigger → booking_confirmed
// Google Ads Tag: fires here with conversion_value for Target ROAS bidding

window.dataLayer.push({
  event: "booking_confirmed",
  step_number: 3,
  step_name: "booking_confirmed",
  booking_id: "BK-2024-00841",          // returned by backend API
  clinic_location: "Koramangala",
  clinic_city: "Bengaluru",
  specialty: "Orthopaedics",
  doctor_name: "Dr. Suresh Babu",
  appointment_date: "2024-06-20",
  appointment_time: "10:30 AM",
  consultation_type: "In-Clinic",       // In-Clinic or Video
  phone_hash: "a3f9d2...",              // same hash as step 2
  session_id: "sess_20240615_xk92p",
  conversion_value: 500,                // INR — used by Google Ads ROAS bidding
  currency: "INR",
  timestamp: new Date().toISOString()
});
```

### Consultation Form Submit (Landing Page)

```js
// Triggered after JS validation passes and before/after API call
// Fires on the landing page hero form
// GTM: Custom Event trigger → consultation_form_submitted

window.dataLayer.push({
  event: "consultation_form_submitted",
  patient_name: name,                   // first name only — avoid full name PII
  preferred_city: city,                 // Bengaluru / Hyderabad / Chennai
  phone_hash: hashedPhone,              // SHA-256 hash — never raw digits
  form_location: "hero_section",        // hero_section / sticky_bar / exit_popup
  page_location: window.location.href,
  timestamp: new Date().toISOString()
});
```

### WhatsApp Click

```js
// Can be fired from GTM Click trigger OR from code for richer context
window.dataLayer.push({
  event: "whatsapp_click",
  contact_method: "whatsapp",
  clinic_name: "OrthoNow Koramangala",
  clinic_city: "Bengaluru",
  page_location: window.location.href,
  cta_location: "sticky_header",        // sticky_header / doctor_card / footer
  timestamp: new Date().toISOString()
});
```

### Form Validation Error

```js
// Fired when frontend validation rejects a field
window.dataLayer.push({
  event: "form_validation_error",
  error_field: "phone",
  error_message: "Please enter a valid 10-digit mobile number",
  form_step: 2,
  clinic_location: "Koramangala",
  timestamp: new Date().toISOString()
});
```

### Global JS Error Handler

```js
// Place in <head> BEFORE the GTM snippet to catch all runtime errors
window.addEventListener("error", function (e) {
  window.dataLayer = window.dataLayer || [];
  window.dataLayer.push({
    event: "js_error",
    error_message: e.message,
    error_source: e.filename,
    error_line: e.lineno,
    error_col: e.colno,
    is_fatal: false,
    page_location: window.location.href,
    timestamp: new Date().toISOString()
  });
});
```

---

## Recommended Primary Google Ads Conversion: `booking_confirmed`

Using `booking_confirmed` as the sole primary conversion sends Google Smart Bidding (Target CPA / Maximize Conversions) the signal it needs to find patients most likely to complete the entire booking journey — not just open a form.

Using a softer signal like `consultation_form_submitted` trains the bidding algorithm on a pool ~3× larger but far less qualified, wasting budget on visitors who start but never finish. Even at lower volume, the higher-quality signal produces better ROAS because each optimised click has a measurably higher probability of resulting in a real appointment.

Set `conversion_value: 500` (INR average consultation fee) to enable Target ROAS bidding. If fees vary by specialty, use the dynamic `conversion_value` field already in the Step 3 dataLayer push.

---

## GA4 Funnel Exploration Configuration

Go to **GA4 → Explore → Funnel Exploration** and define:

| Step | Event Name | Filter Condition |
|------|------------|-----------------|
| Funnel Start | `booking_funnel_start` | — |
| Step 1 Done | `booking_step_complete` | `step_number` = `1` |
| Step 2 Done | `booking_step_complete` | `step_number` = `2` |
| Confirmed | `booking_confirmed` | — |

- Mode: **Closed funnel**  
- Breakdown: `clinic_city`, `specialty`, `device_category`  
- Segment: new users vs returning users

This reveals precisely where patients abandon — the actionable data needed to move OrthoNow's conversion rate from 2.1% toward the 6–8% target.
