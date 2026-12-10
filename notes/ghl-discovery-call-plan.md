# GHL White Label booking: call sheet plan (to do at home)

## Problem 1: booking form answers don't show on the opportunity

When someone books on the calendar, their form answers aren't visible on the opportunity.

**Likely cause:** the calendar's form questions save to the **contact** (custom fields), not the opportunity. Or the questions aren't mapped to any custom field at all, so they only show in the appointment details.

**Fix steps:**
1. Settings → Custom Fields: make sure every booking question has its own contact custom field.
2. Calendars → (your calendar) → Forms: link the calendar to a form whose questions use those custom fields. Don't use free-text questions that aren't mapped to a field.
3. Opportunity card: Settings → Opportunities/Pipelines → customize the card fields so those contact custom fields appear on the opportunity. You can also create opportunity custom fields if you prefer.
4. Optional workflow: trigger **Appointment Booked** → action **Create/Update Opportunity** (pipeline + stage). If you need the answers copied into opportunity fields, add **Update Opportunity** with `{{contact.custom_field}}` values.
5. Test: book yourself, then check the contact and the opportunity.

## Problem 2: live call sheet linked to each contact

Goal: a web page I follow during the call. It holds the script, checkboxes, dropdowns and text answers. On submit it calculates a fit score and writes the results back to the GHL contact/opportunity.

**Architecture:**
- **Page:** a single HTML page (hosted on Vercel/Netlify, or a GHL funnel page with custom code). It opens with the contact ID in the URL: `https://<site>/call?cid={{contact.id}}`.
- **Link on the contact:** a custom field "Call Sheet Link" filled by a workflow (Appointment Booked → Update Contact Field = URL with `{{contact.id}}`). Or put the link in the appointment confirmation/internal notification.
- **Prefill:** a small backend (Vercel serverless function) calls the GHL API v2 to fetch the contact and the booking answers and show them at the top.
- **Script sections:** intro, current situation, goals, budget, timeline, decision maker, objections, close/next steps. Each section has what to say plus answer inputs.
- **Scoring:** each answer adds weighted points. Example: budget fit 25, timeline ≤30 days 20, decision maker 20, clear use case 20, tech-ready 15. Totals: ≥70 = Good Fit, 50–69 = Maybe, <50 = Not a Fit.
- **On submit,** the backend calls the GHL API to:
  - update contact custom fields (each answer + `fit_score` + `fit_result`)
  - add tags (`fit-good` / `fit-maybe` / `fit-no`)
  - add a note with the full call summary
  - move the opportunity to a pipeline stage based on the result
- **Security:** keep the GHL Private Integration token server-side only, never in the HTML. Add a simple password or a signed link so only I can open the sheet.

**Alternative (no code):** a GHL Form or Survey used as an internal call sheet, prefilled via URL params, with a workflow that scores it (If/Else + Math/Update Field). It's faster to set up but has a weaker script/UX.

## Needed from me to build it
- [ ] The list of questions/script I want to ask on the call
- [ ] What counts as a "good fit" (criteria + weights)
- [ ] GHL sub-account + a Private Integration token (scopes: contacts, opportunities, notes)
- [ ] Pipeline + stage names for Good / Maybe / Not a fit
- [ ] Where to host (Vercel suggested)
