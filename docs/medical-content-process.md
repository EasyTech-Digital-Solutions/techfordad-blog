# Medical content: how we research, source and update (AI-assisted, transparent)

Applies first to: medical alerts, hearing aids, blood pressure monitors, fall prevention, GPS trackers for dementia,
pill organizers, sleep trackers, smartwatches (health features). Google treats these as "your money or your life" topics,
so they need the most care.

## Principles (what keeps the site fair, transparent and legal)

1. **AI helps research and draft; it is never the source.** Every health fact needs a named source a reader can open.
   If no source can be opened, the sentence is softened to what is verified, or removed.
2. **No invented experience.** We do not claim hands-on testing, medical review, credentials or quotes we do not have.
   The site already says this (About, How We Review). Keep it true on every page.
3. **Say how the page was made.** The About and How We Review pages disclose that AI helps gather specs and draft guides.
   Google's guidance asks for this ("who, how, why"); it does not ban AI content, it penalises unhelpful, unsourced content.
4. **Affiliate honesty.** Keep the Amazon Associates sentence and the disclosure box; never let a commission change a ranking.
5. **Not medical advice.** Health pages point readers to their doctor or pharmacist for decisions.
6. **Canada and USA stay in step.** A health fact fixed on one page is checked on its twin (Health Canada, Hypertension Canada
   and CRTC wording differ from the US ones).

## Per-page procedure (one medical page at a time)

1. List every health claim: numbers, thresholds, regulatory statements, "recommended by", "validated", risk multipliers.
2. For each claim, open a primary source (government, professional body, maker documentation, peer-reviewed or
   independent lab test). Prefer: CDC, NIH/NHLBI/NIDCD, FDA, Health Canada, Hypertension Canada, AHA/AMA/AARP, maker pages.
3. Classify each claim: **confirmed** (wording matches source), **soften** (source says less than we do), **remove**
   (no source), or **unverifiable** (source blocks automated reads; do not cite what you could not open).
4. Edit the sentence to match the source and link it inline (`target="_blank" rel="noopener"`).
5. Add the same source to `scripts/sources.json` with `used_for` worded as exactly what the page covers, then run
   `python3 scripts/build_sources.py --verify` and `python3 scripts/build_nav.py`.
6. Only if the content really changed, move `dateModified`. Never change a date without a content change.
7. Log it below.

## Tools that block automated reads (record, do not bypass)

heart.org, mayoclinic.org and validatebp.org return 403 to scripted fetches; open them in a browser and cite only what a person
has read. The AHA "Eastern States" affiliate and CDC/NHLBI pages were readable.

## Log

| Date | Page | Result |
|------|------|--------|
| 2026-10-05 | best-blood-pressure-monitors-for-seniors | Confirmed: upper-arm and validated monitors, 5 min rest, 2 readings 1 min apart, 180/120 emergency threshold, AFib fivefold stroke risk (AHA). Softened: "leading risk factor" to CDC wording ("increases the risk"); removed unsourced "5 mmHg" and "10 to 15 mmHg" figures. Added CDC and AHA sources. |
| 2026-10-05 | best-hearing-aids-for-seniors, hearing-aids guide | Confirmed FDA OTC rule (adults 18+, perceived mild to moderate, Oct 17 2022), Medicare (no coverage for hearing aids or fitting exams), NIDCD prevalence (1 in 3 ages 65-74). Removed unsourced: "third most common chronic condition", "7 year wait", "$4,600 average", Medicare Advantage dollar range, FSA/HSA "eligible: yes" (IRS 502 only confirms hearing aids are medical expenses). |
| 2026-10-05 | best-hearing-aids-canada | Corrected: Ontario ADP is 75% up to $500 per side (no "every five years" or "age 19" confirmed); Manitoba seniors program is up to $2,000 for 65+ with household net income under $80,000 (the 80% figure is the children's program); Alberta AADL is 25% cost share up to $500 per family per year; BC funding is up to $2,000 per aid for people on income/disability assistance; StatCan 78% (ages 60-79); DTC and METC wording from CRA. Removed unverified Ontario OTC consultation claim; AirPods hearing feature status cited to Apple's own statement (July 2025). |
| 2026-10-05 | best-medical-alert-systems (+Canada), life-alert-vs-medical-guardian, medical-alert-no-monthly-fee | CDC: falls are the leading cause of injury death for 65+ (43,000+ deaths in 2024). NCOA: Original Medicare does not pay for medical alert systems; most Medicaid does not. Ontario ADP does not fund medical alert systems ("life-alert systems" are listed as not covered). Life Alert vs Medical Guardian rewritten with attributed figures (NCOA, company pages); removed unsourced response-time rankings and absolute claims. Conflict noted: Medical Guardian's page says cancellation fees may apply; NCOA says none. |
| 2026-10-05 | best-blood-pressure-monitors-canada | StatCan 2023 (19.9% adults, 45.0% of 65+, self-reported); Hypertension Canada list confirms 4 of 5 monitors and its wrist-monitor stance; Medical Devices Regulations s.23(3) for bilingual labelling. Removed unverified Heart and Stroke 1-in-4 and 10-20 mmHg wrist figures. |
| 2026-12-21 | best-hearing-aids-canada | OTC: BC first (B.C. release, June 17 2026); Apple Canada (Oct 2026) says OTC is permitted in AB, BC, NB, PEI and SK and turned on the AirPods Pro Hearing Aid feature there (AirPods Pro 2+, iOS 27.2+, 18+); Ontario announced OTC on Oct 20 2026 but it was not yet in effect (CASLPO; the ADP page, updated Nov 9, still requires a prescription). Products: Infinio is now Infinio Ultra (AutoSense OS 7.0, up to 31 h) and Phonak lists Audéo EON as new; ReSound Sensia (GN, Aug 2026); Oticon Canada features Reveal and lists Zeal. Removed unsourced claims: "12 million sound scenes", "GN Audio", Quebec CISSS presence, "most effective option", RQAP. Costco (costco.ca, rendered in headless Chrome): warranty varies by model, 180-day trial, loss and damage cover, membership $65 or $130. Provinces: Alberta seniors get 1 or 2 aids every 5 years by income; BC needs prior approval and gives a 60-day trial; Ontario adults can test with a hearing instrument specialist, prescription by audiologist or doctor; Saskatchewan is Supplementary Health Benefits (not SAIL); Nova Scotia Dalhousie program for Income Assistance; New Brunswick Social Development up to $1,000 per aid; NL Provincial Hearing Aid Program; VAC POC 3 (not "full coverage"). Card claims: Phonak's "speech understanding in noise" line is footnoted "(using Roger)", so the page now ties it to the Roger microphones; ReSound Vivia bullets now follow ReSound's page (all-day battery, LE Audio, Auracast Assistant), dropping "mild to profound" (ReSound points severe to profound loss to Enzo IA) and the unsourced comparison with Phonak and Oticon; HearCANADA's brand page lists only Widex and Signia, so the ReSound button now goes to ReSound Canada's clinic finder and the card names HearingLife Canada (its brand page lists Phonak and ReSound); Costco's pages mention neither free fitting nor licensed staff, so those lines went, as did "Intent is often the recommendation". |
| 2026-12-21 | best-hearing-aids-canada (AirPods Pro 3 pick) | Added Apple AirPods Pro 3 as pick 5, the only Amazon.ca link on the page. Health Canada licence 112369 "Hearing Aid Feature" (Apple, AirPods Pro firmware, first issued 2024-12-11; read from the MDALL API). Apple Canada's availability page lists the Hearing Aid feature for AB, BC, NB, PEI and SK only and the Hearing Test for all of Canada. The Canadian newsroom gives iOS 27.2+, 18+, perceived mild to moderate loss, the 5-minute test and audiogram setup. Apple's Canadian specs give up to 8 h listening with ANC but no hearing-aid-mode figure, so none is quoted. Price $329 at Apple Canada; Amazon.ca B0FQG8RW95 was $243, sold by Amazon.ca, on 2026-12-21. Not added: Ceretone and Jinghao are licensed and sold on Amazon.ca, but NCOA (Oct 2026) found Ceretone's sound less consistent and no independent tests were found for Jinghao. The US page's OTC picks (ELEHEAR, Sennheiser All-Day Clear, Audien) have no Health Canada licence. |
| 2026-10-05 | best-smartwatches (US, Canada), best-gps-trackers (US), gps-trackers guide, pill organizers, sleep trackers, fall-prevention and home-safety guides | CDC fall figures; Alzheimer's Association (6 in 10 wander; call 911 if not found in 15 minutes); Alzheimer Society of Canada (ethics, no device guarantees). Removed the "CDC 125,000 deaths" non-adherence claim (its origin is not CDC); corrected 65+ sleep guidance to CDC's 7 to 8 hours; softened unsourced absolutes ("most falls happen in the bathroom", etc.). |

## Open items for a human

- Medical Guardian: the monthly price and cancellation terms differ between its own page ($34.95, fees may apply) and NCOA ($38.95, no cancellation fees). Run the monthly price audit on the Medical Guardian lines in the US medical alerts article.
- guides/hearing-aids.html still lists older products (Sony CRE-E10, Lexie B2, Jabra Enhance Plus) that its own newer section and the US article say are discontinued or replaced.
- best-hearing-aids-canada (2026-12-21): the Quebec (RAMQ), PEI, Yukon, NWT, Nunavut and NIHB lines now say they were not re-checked; open those governments' pages in a browser and restore sourced details. Ontario: check on ola.org whether Bill 143 and the OTC regulations are in force, then update the OTC section.
- Costco Canada hearing aid prices: costco.ca shows no prices or brands, and the only report found (comparedesk.co.uk) dates from July 2026 and misnames Rexton's maker; confirm in a warehouse or with two recent reports before the next price audit.
- Samsung's Galaxy Buds Hearing Aid feature got a Health Canada licence on 2026-11-23 (licence 116662), but Samsung Canada's newsroom said it isn't available in Canada. When Samsung launches it here, add it beside AirPods Pro 3 on best-hearing-aids-canada for Android users.
- Open in a browser (they block scripted reads): heart.org, mayoclinic.org, validatebp.org, canada.ca pages, cdc.gov pages, ramq.gouv.qc.ca, princeedwardisland.ca, yukon.ca, sac-isc.gc.ca, ola.org.

## Next in line

Hearing aids (US, then Canada), medical alerts (US, Canada), fall prevention guide, GPS tracker/dementia guide, pill organizers.
