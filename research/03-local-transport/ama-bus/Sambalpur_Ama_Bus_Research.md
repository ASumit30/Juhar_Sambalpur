# Sambalpur Ama Bus — detailed research and data

**Research checked:** 27 December 2026; timetable rechecked 30 December 2026, India time  
**Scope:** Ama Bus routes and passenger information relevant to Sambalpur, Burla, Hirakud and connected nearby towns. This is a desk-research collection for the future city website. No site visit, calls, bookings, app test or live bus check was performed.

## Read this before using the data

**A newer official timetable has been located; live running status and current fares remain unverified.** CRUT's [link page](https://linktr.ee/crut_bbsr) labels its Sambalpur timetable 1 December 2026, but the embedded [PDF](https://ugc.production.linktr.ee/f04d0007-0068-44b8-b86f-5b8a1c929a96_Ama-Bus-Sambalpur-Schedule---w.e.f.18.12.2026.pdf) is headed effective 18 December 2026. We transcribed 767 terminal departures across 18 variants; see the [December source note](Sambalpur_Ama_Bus_December_2026_Source_Notes.md), [departure records](Sambalpur_Ama_Bus_Departures_2026-12-18.csv) and [terminal summaries](Sambalpur_Ama_Bus_Route_Terminals_2026-12-18.csv). The old 1 December timetable URL still returned 404 when checked 30 December. The PDF is a dated schedule, not proof of current operation.

The stops PDF produced column-flattened text. Its source-extract position is **not** a verified physical stop sequence or direction of travel. Route numbers 211 and 214 have split OCR headings and were associated with secondary route listings; both need a visual check. Every extracted stop remains a candidate until the original document and real boarding position are checked. Do not infer GPS points, travel time or accessibility.

## What has been collected

| Dataset | Size | What the count means |
|---|---:|---|
| Route observations | 24 observations for 17 route numbers/variants | Nine December 2026, 11 April 2026 and four May 2025 observations; the same route may appear more than once. |
| Stop observations | 629 | 508 extracted from the December stop document and 121 selected from a May 2025 source. They are not 629 distinct current bus stops. |
| Historical terminal departures | 657 | All extracted from an April 2026 schedule for routes 200–210; no claim that these times apply now. |
| Generic fare and pass references | 81 | 51 standard distance stages, 18 express distance/mode entries and 12 pass/mode options. Their applicability to Sambalpur today is unverified. |

Files: `Sambalpur_Phase_03_Bus_Routes.csv`, `Sambalpur_Ama_Bus_Stops.csv`, `Sambalpur_Ama_Bus_Historical_Departures_2026-04-01.csv`, `Sambalpur_Ama_Bus_Fare_And_Pass_References.csv` and `Sambalpur_Phase_03_Transport_Records.csv`.

## Route inventory

**Newer source:** The 18 December timetable conflicts with earlier stop-document endpoint labels for routes 208 and 210. See the December source note; the older observations below remain historical.

A listing proves only that a document listed the service on a stated date. The December document does not cover every earlier number and omission is not evidence of cancellation. Selected via points below are not a verified order.

| Number | Dated source | Endpoint labels | Selected stops or notes |
|---|---|---|---|
| 200 | May 2025 stop list; April 2026 timetable | City Railway Station ↔ Khetrajpur Railway Station | 2025 selected stops include Ainthapali, Budharaja, GM University and Modipara. |
| 201 | May 2025; April 2026 | Ainthapali ↔ Ghanteswari Temple | 2025 selected stops include Remed, Hirakud Railway Station, Goshala and Chiplima. |
| 202 | May 2025; April 2026 | Ainthapali ↔ Atal Chowk | 2025 selected stops include Samaleswari Temple, VSSUT, Burla Medical and Sambalpur University. A later secondary list shows a different endpoint; confirm with CRUT. |
| 203 | May 2025; April 2026 | Ainthapali ↔ Hirakud Dam | 2025 selected stops include Remed, Hirakud College and Hindalco. |
| 204 | April 2026 | Ainthapali ↔ Maneswar | Detailed stop list and current operation not verified. |
| 205 | December 2026; April 2026 | Ainthapali ↔ Nuajamada / Nuajamda as printed | December list includes Hirakud College, VSS Chowk, Durga Mandir Chowk and a Nuagujatal label. Do not merge place names without checking. |
| 206 | April 2026 | Samaleswari Temple ↔ Ghanteswari Temple | Stop-level route and current service need checking. |
| 207 | April 2026 | Ainthapali ↔ Huma Temple | A secondary list gives a different endpoint; confirm the latest route. |
| 208 | December 2026; April 2026 | December: NSCB College ↔ Sambalpur University; April: Dhanupali Chowk ↔ Burla Hospital | December lists VSSUT, Burla Hospital, Ainthapali, Sakhipada and Remed. Exact stop order and current service unverified. |
| 209 | April 2026 | Khetrajpur Railway Station ↔ OSOU Sambalpur | Detailed current route unverified. |
| 210 | December 2026; April 2026 | December: Ainthapali ↔ Jamadarpali Dyke; April: Ainthapali ↔ Hirakud Dyke | The labels are not assumed to refer to the same terminal. |
| 211 | December 2026 | Ainthapali ↔ Jharsuguda New Bus Terminal | Rengali, Shyam Metallics, JSW and BTM Chowk are listed. Airport is not on this stop list. Route number needs a visual check of OCR. |
| 212 | December 2026 | Ainthapali ↔ Bargarh Government Bus Stand | Hirakud Railway Station, Goshala, Godbhaga and Attabira appear in the list. |
| 213 | December 2026 | Ainthapali ↔ Belpahar | Via labels name Rengali, Kurla and Bandhabahal. |
| 213A | December 2026 | Ainthapali ↔ Belpahar | Different listed via-pattern includes Dalgaon and Sarandamal. |
| 214 | December 2026 | Ainthapali ↔ Kuchinda | City Railway Station Square, Sindurpank, Parmanpur and Laida. Route number needs a visual check of OCR. |
| 215 | December 2026 | Khetrajpur Railway Station ↔ Government College of Physical Education | Dhanupali, Sindurpank and Padiabahal. A secondary web listing gives different endpoints. |

Bargarh, Jharsuguda and Belpahar are outside Sambalpur district. Retain the geography as connected services, not local Sambalpur places. A [2025 third-party copy of the stop document](https://www.scribd.com/document/884284262/AMA-BUS-Sambalpur-Route-Stoppages-03-05-2025) supports the selected May stop candidates; its OCR is noisy and its age matters.

## How the stop CSV must be used

- `source_effective_date` identifies the date printed in the source, not the date a stop was verified on the street.
- `source_extract_item_not_route_order` helps trace a text extraction. It is **not** a route sequence. `stop_sequence`, `latitude` and `longitude` remain empty.
- `source_direction_label` is populated as UP or DOWN only where the document itself labels the 205 page; other directions are left unspecified.
- Duplicate names can represent separate route occurrences, direction-specific observations, spelling differences or extraction issues. They must not be blindly merged.
- The 2025 rows are selected candidates, not the full contents of that document. The 2026 text extraction may also omit, split or misread a name. Check every record before publication.

## Timetable: April 2026 archive, not a current trip planner

The 657 departure observations were extracted from a [third-party-hosted copy of a schedule labelled effective 1 April 2026](https://www.scribd.com/document/1035338670/Ama-Bus-Sambalpur-Schedule-wef-01-04-2026-1-260402-095103). They are terminal departure observations, not arrival times at each intermediate stop. Each record carries a historical warning. Exact valid dates, days of week, exceptions and the meaning of the `S` suffix are unknown. A missing `AC` annotation does not automatically establish a non-AC vehicle.

| Route | Historical departures extracted, both listed directions |
|---|---:|
| 200 | 100 |
| 201 | 46 |
| 202 | 90 |
| 203 | 96 |
| 204 | 90 |
| 205 | 36 |
| 206 | 11 |
| 207 | 74 |
| 208 | 27 |
| 209 | 39 |
| 210 | 48 |

These are counts of printed departure entries, **not fleet size or proof of daily frequency**. Do not publish them as today's timetable. The December timetable was not accessible during the original 27 December research; it was subsequently located and is recorded separately as a dated snapshot, not a live timetable.

## Fares and passes: generic operator references

CRUT's [fare page](https://www.comprehensiveregiontransport.in/ama-bus-fares) labels its standard AC and non-AC stage tables effective **1 December 2019**. It also lists express stages without an explicit effective date. The current applicability of any of these tables to Sambalpur was not confirmed; the CSV is a source archive, not a present-day fare calculator. The distance-stage boundaries are copied as printed, and the page does not clarify boundary inclusivity.

CRUT's [general service page](https://www.comprehensiveregiontransport.in/transit-services/ama-bus) also lists the following pass options. The page does not establish that these exact offers or prices are currently available in Sambalpur. **Confirm locally before publication or purchase.**

| Pass | Listed single-fare band | 1-day offer | 30-day offer |
|---|---|---|---|
| City | Up to ₹30 | 6 trips: ₹40 non-AC / ₹60 AC | 120 trips: ₹550 non-AC / ₹750 AC |
| Magic | Up to ₹50 | 6 trips: ₹80 non-AC / ₹120 AC | 90 trips: ₹1,100 non-AC / ₹1,500 AC |
| Long Route | Above ₹50 | 3 trips: ₹150 non-AC / ₹180 AC | 60 trips: ₹3,000 non-AC / ₹3,500 AC |

The generic page describes a digital-wallet discount and luggage charges; neither has been verified as current or applicable to every Sambalpur service. Its [reduced-fare page](https://www.comprehensiveregiontransport.in/reduced-fare-eligibility) lists certain child, disability and companion concessions; eligibility, documents, present policy and local applicability need confirmation.

There is also a source conflict about pass format: a 31 August 2025 news report says passes were digital-only after the announced change, whereas the undated CRUT general page still mentions physical passes at Bhubaneswar counters. Do not extrapolate either statement to the current situation at Ainthapali; ask CRUT.

## Ticketing, app and passenger help

- **CRUT helpline:** [1800-5700-218](https://www.comprehensiveregiontransport.in/contact-us), published for 6:00 a.m.–10:00 p.m. daily. Not called during research.
- **WhatsApp:** a [3 September 2025 payment-partner press release](https://bsmedia.business-standard.com/_media/bs/data/announcements/bse/03092025/6e48015a-1e58-41de-9895-9d433ad88504.pdf) identifies **+91 90780 50218**, says to send “Hi”, names Sambalpur in the initial rollout and describes English/Odia support. The bot and coverage were not tested.
- **CRUT AMA BUS app:** [Android](https://play.google.com/store/apps/details?id=com.chalo.crut) and [iOS](https://apps.apple.com/in/app/crut-ama-bus/id6477328031). CRUT describes planning, live information, QR tickets and passes; local route coverage and real-time accuracy have not been tested.
- **NCMC:** a [31 August 2025 news report](https://sambadenglish.com/latest-news/odisha-cm-launches-cruts-digital-mobility-initiatives-for-commuter-ease-9772008) names Ainthapali Bus Stand as a card availability location. Its availability, hours and terms were not checked.
- **Feedback:** CRUT lists [crut.grievance@odisha.gov.in](mailto:crut.grievance@odisha.gov.in) on its contact page. No message was sent.

## Airport and railway transfers

Jharsuguda Airport's [June 2026 post](https://x.com/aaijrgairport/status/2063110265387069750) announced a Sambalpur–airport bus link, but route 211's December stop list names Jharsuguda New Bus Terminal and does **not** list the airport. Verify the airport service separately; this does not prove the previously announced service stopped.

Khetrajpur / Sambalpur Junction, Sambalpur City and Hirakud railway station appear in different bus documents. Check which trains stop at each, the actual side of the road and the bus direction. Sambalpur Road / Fatak station should **not** be listed as operational; Fatak remains a possible area or landmark reference.

## Website data that must still be collected

1. Reconfirm the 18 December official timetable, applicable days, first/last departures and later route/service notices with CRUT.
2. Verified stop names, aliases in Odia/English, stop order in each direction, physical boarding-side and coordinates acquired with permission or a usable open licence.
3. Current origin–destination fares, AC/non-AC classification, payment options, pass eligibility and discount terms.
4. Accessibility for each actual stop and vehicle; safe crossings, ramps, step heights, shelter and lighting.
5. Airport-bus endpoint, pickup point and timetable; route 208 VSSUT boarding points; all route 211/214 OCR issues.
6. Source URL, publication/effective date, checked date, person who verified it, expiry/review date and a public correction channel for every item.
7. A permission/licence review before reusing map tiles, complete route geometry, photographs, reviews or third-party feeds.

If live tracking is added in the future, obtain an authorised source or feed and prove Sambalpur coverage. The existence of tracking in CRUT's app does not itself provide our project with usable live location data.
