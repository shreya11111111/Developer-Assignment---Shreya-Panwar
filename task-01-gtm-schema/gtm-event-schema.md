# Task 01 — GTM Event Schema for OrthoNow

## Event Schema

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 1 | `booking_step_complete` (step 1) | Custom Event — dataLayer push when user picks clinic + specialty and hits "Next" | `step_number`, `step_name`, `clinic_location`, `specialty` | Funnel Exploration (booking drop-off); Audience: "Started Booking" |
| 2 | `booking_step_complete` (step 2) | Custom Event — dataLayer push when user fills name/phone/date and hits "Next" | `step_number`, `step_name`, `clinic_location`, `preferred_date` | Funnel Exploration (step 2 completion); Audience: "Provided Contact Info" |
| 3 | `booking_confirmed` | Custom Event — dataLayer push on "Confirm Booking" click (step 3) | `step_number`, `step_name`, `clinic_location`, `specialty`, `booking_id` | Conversions report; Audience: "Booking Confirmed" (exclude from retargeting) |
| 4 | `click_call_now` | Link Click — GTM Click URL trigger matching `tel:` links | `link_url`, `page_location`, `clinic_location`, `button_position` | Events report; Audience: "High Intent — Called" |
| 5 | `click_whatsapp_chat` | Link Click — GTM Click URL trigger matching `wa.me` or `api.whatsapp.com` | `link_url`, `page_location`, `clinic_location` | Events report; Audience: "WhatsApp Engaged" |
| 6 | `patient_guide_form_submit` | Custom Event — dataLayer push after the gated form (name + phone) is submitted | `form_id`, `page_location`, `guide_name`, `user_phone` | Events report; Audience: "Downloaded Guide — Nurture" |
| 7 | `patient_guide_download` | Custom Event — dataLayer push when PDF download starts | `file_name`, `file_url`, `page_location` | Events report (content engagement) |
| 8 | `clinic_page_view` | Page View — GTM trigger on pages matching `/clinics/*` | `page_location`, `clinic_name`, `city`, `page_title` | Pages and screens (by clinic); Audience: "Viewed [City] Clinic" for geo ads |
| 9 | `blog_scroll_depth` | Scroll Depth — GTM built-in at 25%, 50%, 75%, 90% | `scroll_threshold`, `page_location`, `article_title`, `article_category` | Engagement report (avg scroll); Audience: "Blog Readers >75%" |
| 10 | `consultation_form_submitted` | Custom Event — dataLayer push on landing page form submit | `form_id`, `page_location`, `traffic_source`, `clinic_preference` | Conversions report; Audience: "LP Lead — Exclude" |

---

## Booking Form Funnel — dataLayer Implementation

This is the part that matters most. GTM has no way to detect what step of a multi-step form the user is on — it can't inspect internal UI state. So the tracking for each step has to come from the front-end code, not from GTM triggers alone.

The flow works like this:
1. I (or another dev on the team) add `window.dataLayer.push()` calls in the booking form's JS. Each call fires at a specific step transition — after validation passes, before the UI moves forward.
2. In GTM, I set up a Custom Event trigger for the event name (`booking_step_complete` / `booking_confirmed`) and create Data Layer Variables to pull in things like `step_number`, `clinic_location`, etc.
3. Those variables get mapped to GA4 event parameters in the tag config.

The important thing to understand: if nobody writes the `dataLayer.push()` in the front-end code, GTM sees nothing. GTM doesn't auto-detect form steps. So if I'm handing this off to another dev, I'd send them these exact JSON payloads and tell them which callback or button click to hook them onto.

### Step 1 — Location & Specialty Selected

This fires when the user picks a clinic and specialty from the dropdowns and clicks "Next".

```json
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Pain",
  "form_id": "ortho_booking_form"
});
```

GTM trigger: Custom Event, event name = `booking_step_complete`, with a condition checking that `step_number` = 1.

### Step 2 — Contact Details Entered

Fires after the user fills in name, phone, and preferred date, and clicks "Next" to go to the confirmation screen.

```json
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-10",
  "form_id": "ortho_booking_form"
});
```

GTM trigger: same event name, condition `step_number` = 2.

If I'm briefing another developer on this, I'd tell them: hook this push onto the "Next" button's click handler or form validation callback — it needs to fire *after* client-side validation passes but *before* the DOM transitions to step 3. Carry forward `clinic_location` and `specialty` from step 1 state so we keep funnel context intact. Don't fire on page load or on individual field blurs.

### Step 3 — Booking Confirmed

Fires on the final "Confirm Booking" click.

```json
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-10",
  "booking_id": "BK-20260710-0042",
  "form_id": "ortho_booking_form"
});
```

GTM trigger: Custom Event, event name = `booking_confirmed`.

### GA4 Funnel Exploration setup

To actually see the drop-off between steps:

1. Go to GA4 → Explore → Funnel Exploration
2. Add three steps:
   - Step 1: event `booking_step_complete`, parameter filter `step_number` = 1
   - Step 2: event `booking_step_complete`, parameter filter `step_number` = 2
   - Step 3: event `booking_confirmed`
3. Set it as a closed funnel (so only users entering at step 1 are counted)
4. Turn on "Show elapsed time" — helps spot if users are stalling at a particular step
5. Add `clinic_location` as a breakdown dimension to compare drop-off across clinics

What this gives you: you can see, for instance, that 60% of users who pick a clinic never fill in the contact form. That's a signal to look at friction on the step 2 UI — maybe there are too many fields, or the date picker is awkward on mobile.

---

## Google Ads Conversion Import

I'd import `booking_confirmed` as the primary conversion action.

The reasoning is straightforward — this is the event that's closest to actual revenue. The user has picked a clinic, entered their details, and confirmed the booking. Everything else (`click_call_now`, `click_whatsapp_chat`, even `booking_step_complete` at step 1) is some flavour of engagement, not a completed action.

If I imported a softer event like step 1 completions, the conversion column in Google Ads would be inflated with people who started but never finished — Smart Bidding would optimise for those partial completions and the CPA number would be meaningless.

One practical consideration: `booking_confirmed` will have lower volume than softer events. If we're getting fewer than ~30 confirmed bookings per month, Smart Bidding won't have enough data to optimise well. In that case I'd add `booking_step_complete` (step 2) as a *secondary* conversion (set to "Observation" mode, not "Primary") — this gives the algorithm a directional signal without polluting the primary metric.

With one clean conversion action, the team can look at Google Ads and know the CPA number means "cost per confirmed appointment", not some blended number mixing clicks with real bookings.
