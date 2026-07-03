# Task 03 — Integration Design

## Architecture

Here's how I'd wire this up end to end.

On the client side, when the patient submits the consultation form, two things happen in the browser: the JS pushes `consultation_form_submitted` to `window.dataLayer` (which GTM picks up and fires the Google Ads conversion tag through the GA4–Google Ads link), and it sends the form data via an AJAX POST to a server-side endpoint.

For the server-side piece, I'd use a GCP Cloud Function (or AWS Lambda — same idea). I'm deliberately not using Zapier or Make here because those are polling-based. Zapier's webhook triggers can add anywhere from 5-30 seconds of latency depending on plan tier, and that's risky when we need the WhatsApp message out within 2 minutes. A Cloud Function gives me control over execution timing.

The Cloud Function receives the form payload (name, phone, clinic preference) and makes two API calls in parallel:

**HubSpot** — I'd use the Contacts API v3 (`POST /crm/v3/objects/contacts`) with search-then-create-or-update logic. Here's a gotcha that's easy to miss: HubSpot deduplicates contacts by *email* by default, not by phone number. Since we're only collecting phone on this form (no email — which is standard for healthcare lead gen in India), I need to set up `phone` as a custom unique identifier property and use the `idProperty` parameter in the API call to match on it. Without this, if the same person submits twice with slightly different names, we'd get duplicate contacts in the CRM. Properties I'd set: `firstname`, `phone`, `clinic_preference` (custom property), `lead_source` = "Google Ads - Consultation Landing Page", `hs_lead_status` = "New Enquiry".

**Karix WhatsApp** — Direct API call (`POST /v1/messages`) with the patient's phone number and a pre-approved HSM template like "Hi {{name}}, thanks for booking a consultation at OrthoNow {{clinic}}. Our team will confirm your slot within 24 hours." This goes straight from the Cloud Function — no queue in between — so it fires within a few seconds of form submission.

The Google Ads conversion tracking is handled entirely on the client side through GTM. The `dataLayer.push` fires the conversion tag. Nothing server-side needed for that part.

## Biggest Failure Point

The Karix WhatsApp call failing silently. If Karix is down or returns a 5xx error, the patient gets no confirmation and nobody on the team knows about it. My fallback: the Cloud Function retries 3 times with exponential backoff. If all attempts fail, it logs the payload to a dead-letter collection (Firestore or SQS) and sends a Slack webhook alert. A scheduled job picks up dead-letter items every 5 minutes and retries.

## WhatsApp SLA — What Could Break It

Three things worry me here: (1) Karix rate limits or downtime — I'd monitor this through their delivery status webhooks. If no callback comes within 60 seconds, fire the Slack alert. (2) Cloud Function cold starts adding latency — mitigated by keeping minimum instances at 1. (3) The HSM template getting revoked by Meta — if that happens, all messages silently fail. I'd keep a backup template pre-approved and check template status weekly.

For monitoring, every form submission logs a timestamp and every Karix response logs a timestamp + delivery status. Even a simple Google Sheet (populated by the Cloud Function) plotting `time_from_submit_to_delivered` would work as a basic dashboard. Anything over 120 seconds triggers an alert.
