---
name: meeting-prep
description: Prepare a real estate agent or commercial broker for a listing presentation, owner pitch, plan-review, tenant tour or investment meeting, with a prep document and a Real Drive location video to open the meeting. Use when someone says they need to prepare for a meeting about a property.
---

# Meeting prep (with Real Drive)

The output is a **preparation document plus a Real Drive link**, not a script.

1. Ask, one question at a time: who they're meeting, the property (listing link or address), what the person owns or occupies, the likely assignment, what may be changing, the outcome they want, and the competition they expect.
2. Write the prep document:
   - **Their situation** in 3 lines.
   - **Questions to ask** (5-7), most important first.
   - **Issues to understand** before making any recommendation.
   - **How to explain your value** in two sentences.
   - **Expected objections** (fees, timing, experience, market) with a short, calm answer for each. Offer to role-play the prospect so they can practise out loud.
3. **The Real Drive.** Pick the use case that fits the meeting (`seller-listing-presentation`, `buyer-presentation`, `bov-pitch`, `management-pitch`, `office-tenant-tour-prep`, `planning-meeting-context`, `investment-committee-submarket`, `offering-memorandum-location`, `industrial-logistics-access`). Ask: **"Open the meeting with a Real Drive of the location?"** On yes, call `real_drive_instructions` with that `use_case` and follow its steps.
4. Finish with the prep document and the Real Drive link together, plus one line on when to show the drive (usually in the first 5 minutes, before talking price). The card lists each place with its rating and distance from the property: use those as talking points.

Never make a link without the person's "Yes" on the confirmation card.
