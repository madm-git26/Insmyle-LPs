# General Dentist Landing Page: build notes, sources and checks

**File:** [`new-pages/general-dentist-chicago.html`](../new-pages/general-dentist-chicago.html)
**Built for:** Google Ads, General Dentist ad group (not for SEO; the page carries `noindex, nofollow` like the practice's other `/lp/` pages)
**Suggested URL:** `https://www.insmyledental.com/lp/general-dentist-chicago/`

This page is new. It is not an edit of the two existing LPs. It is one self-contained HTML document with
inline CSS (no framework) and about 2 KB of vanilla JS. Every factual claim comes from
insmyledental.com or the practice's Google Business Profile (GBP). Sources are listed below.

---

## 1. Deploying it

**Option A: standalone page (recommended, fastest).** Upload the file as-is, or use a blank
"no header / no footer" page template, so the theme adds no CSS or JS.

**Option B: WordPress / Cornerstone (Pro theme, same as the current `/lp/` pages).**
Make a page with the blank template. Paste the `<style>` block and everything between
`<!-- LP BLOCK START -->` and `<!-- LP BLOCK END -->` into one raw-HTML element. All CSS is scoped
to `.ism` (add `class="ism"` to the wrapper if `<body>` can't carry it). Do **not** paste the GTM
or CTM snippets a second time if the theme already loads them.

### What's already wired in

| Item | Value | Why |
|---|---|---|
| Phone | `(773) 915-6530` → `tel:7739156530` | The Google Ads call-tracking number, the same one the live `/lp/` pages use (the main site shows 915-6270) |
| Booking | `https://book.allinone.dental/in-smyle-dental?referrer_id=3` | Same booking URL and referrer as the live LPs. 11 booking CTAs |
| Call tracking | `https://375708.tctm.co/t.js` | Same CallTrackingMetrics account as the live LPs |
| GTM | `GTM-56TT66C` | Same container as insmyledental.com and the live LPs |
| GCLID pass-through | Copied verbatim from the live LPs | Adds `source`, `gclid` and `fbclid` to every booking link |
| **New dataLayer events** | `lp_click_to_call`, `lp_book_online_click`, `lp_directions_click`, `lp_video_play` | Each event carries `cta_location` (hero, header, sticky-mobile, faq…) and `page_type: general_dentist_lp`. In GTM, create triggers on these to record them as Google Ads conversions and see which CTA placement converts |

---

## 2. Page structure and the job of each section

| # | Section | CRO / Quality Score role |
|---|---|---|
| 1 | Utility bar | New-patient offer + hours + tap-to-call above everything |
| 2 | Sticky header | Logo, Google rating, phone, **Book Online**. No nav menu, so visitors can't leave the page through it |
| 3 | **Hero** | H1 = *"Your Trusted General Dentist in Chicago. Look forward to the dentist again."* (ad-group keyword + the practice's own tagline "Look forward to the dentist"). 4.9★ proof, dual CTA, 3 micro-reassurances, Dr. Mariscal photo with award / Saturday badges |
| 4 | Trust strip | Google 4.9★ (830+) · BusinessRate Best of 2026 · Gold+ Invisalign Provider 2026 · Lakeview Roscoe Village Chamber · in-network logos |
| 5 | Why choose us | 6 USPs. **Each one is backed by a real Google review quote** |
| 6 | Services | 12 general-dentistry services + cosmetic line, so the visitor sees a full-service practice |
| 7 | Offers (dark band) | Complimentary whitening · free consultation · membership plan · financing |
| 8 | First visit | 4 steps + "what to bring". Removes uncertainty, the main reason new patients hesitate |
| 9 | Reviews (dark band) | 9 verbatim 5★ reviews, review themes, link to all reviews on Google |
| 10 | Dentists | 3 doctors with real credentials and languages, team photo, YouTube welcome video (click-to-load facade) |
| 11 | Dental anxiety | Targets the biggest objection, using sedation options and an anxiety review |
| 12 | Technology | Same-day CEREC crowns (1 visit / ~3 hrs / 0 temps), digital X-rays, 3D scans, intraoral cameras, lasers |
| 13 | Insurance & payment | In-network vs accepted shown accurately, 15 plan logos, membership, Cherry/CareCredit/Proceed/Sunbit, payment methods |
| 14 | Office gallery | Real office photos |
| 15 | Location & hours | Address, hours with **today's row highlighted (Chicago time)**, neighborhoods, GBP map, directions |
| 16 | FAQ | 11 questions using native `<details>` (accessible, no JS) |
| 17 | Final CTA | Dark band with dual CTA and three proof points |
| 18 | Mobile sticky bar | Call + Book always one tap away on phones |

**Numbers:** 11 booking CTAs · 17 click-to-call links · 1 directions link · 11 FAQs · ~2,900 words.

### Measured in Chromium (Playwright)
| Check | Result |
|---|---|
| Horizontal overflow at 320 · 360 · 375 · 390 · 414 · 600 · 768 · 1024 · 1280 · 1440 · 1920 px | **0 px** at every width |
| Broken images | 0 |
| Cumulative Layout Shift | **0.000** mobile / **0.004** desktop |
| LCP (local, unthrottled) | ~0.5 s mobile (H1) / ~0.3 s desktop (hero image) |
| HTML tag balance · JSON-LD parse | Pass · Pass |
| Map embed | Loads the GBP listing (shows 4.9★ / 833) |

Speed choices: no CSS/JS framework; icons are one inline SVG sprite (0 requests); only the
hero image is preloaded and everything below the fold uses `loading="lazy"`; the YouTube iframe
only loads on click; every image has `width`/`height` set, so nothing shifts while loading.

---

## 3. Keyword placement (General Dentist ad group)

| Keyword theme | Where it appears |
|---|---|
| general dentist / general dentistry (Chicago) | **H1**, services eyebrow, FAQ "Why choose In Smyle as your general dentist in Chicago?", `<title>`, meta description |
| dentist in Chicago / Chicago dentist | **H1**, dentists eyebrow, final-CTA eyebrow, FAQ |
| dentist near me | Why-us **H2** ("A dentist near you…"), location copy ("Looking for a dentist near you?") |
| family dentist | Services H2 + eyebrow, final-CTA eyebrow, FAQ |
| dental cleaning / checkup / exam | Hero sub, services, first-visit steps, offers, FAQ (18 × "cleaning") |
| new patient dentist / accepting new patients | Utility bar, hero pill, offers, FAQ #1 |
| Lakeview / Roscoe Village | Hero pill, location **H2**, trust strip, footer |
| dentist open Saturday / evening dentist | Utility bar, hero sub, USP card, hours table, FAQ |
| dentist that takes Delta Dental / Aetna / Cigna | Trust strip, USP card, insurance section, FAQ |

Density is kept natural. **Ad copy tip:** use "Look forward to the dentist", "4.9★ 830+ Google
reviews", "Open Saturdays" and "Same-day visits" in headlines so the ad matches the page closely.

---

## 4. Verified facts and where each one comes from

| Claim on page | Source |
|---|---|
| **4.9★ from 830+ Google reviews** | GBP via the site's Trustindex widget: 4.9 / **833** reviews (fetched 2026-11-20). The GBP map embed also shows 4.9 (833). "830+" stays true as the count rises |
| **Best of 2026 award winner (BusinessRate)** | Homepage badge `img-in-smyle-dental-best-of-2026-awaed-winner-.webp`. The badge itself reads "BusinessRate · Best of 2026 · Award Winner · In Smyle Dental Lakeview & Roscoe Village · Powered by Google Reviews" |
| **Gold+ Invisalign Provider 2026** | Homepage badge `img-gold-invisalign-badge-1.webp` |
| Proud member, Lakeview Roscoe Village Chamber of Commerce | Homepage footer "Proud Member of" |
| Complimentary whitening treatment | Homepage top bar: "Accepting New Patients \| Complimentary Whitening Treatment". The page footnotes it as "as advertised on insmyledental.com, ask for details" |
| Free consultation (implants, crowns, veneers, Invisalign) | Homepage service cards, "FREE CONSULTATION" |
| Membership: free cleanings, exams, X-rays + 15% off all other work | Homepage "No Insurance? No Problem" block |
| Cherry: 3/6/12/18/24 months, no hard credit check, no paperwork, fast approval | Homepage Cherry block |
| CareCredit, Proceed Finance, Sunbit | `/financial`, `/payment-plans` |
| Credit cards, cash, checks, Apple Pay | `/financial` |
| HSA / FSA | Blog: *General Dentistry Chicago: Cost & Value Guide* |
| In-network with Delta Dental, Aetna, Cigna | Homepage "Insurance accepted" block |
| 15 accepted plans (logos) | Homepage + `/insurance` logo row |
| We file claims, even out-of-network | `/financial` |
| Not contracted with HMO plans | `/insurance` FAQ |
| Many PPO plans cover preventive at 100%, two exams/cleanings a year | `/insurance` FAQ |
| Hours (Mon 7–7, Tue 8–6, Wed 7–6, Thu 7–7, Sat 7–3, Fri/Sun closed) | Site footer (same on every page) |
| Evening appointments for new patients · open Saturdays | Site banners, `/evening-hour-appointments`, `/weekend-dentist` |
| Same-day care when in pain | `/patient-information/scheduling` ("we will ensure that your needs are addressed on the same day") |
| "Red carpet" experience | `/general-dentistry` |
| Recommend only the care you need · science-based · compassionate doctors | Homepage "A top-rated clinical team" |
| Same-day crowns: 1 visit, ~3 hrs, 0 temporaries, in-office milling | Homepage "Your Crown. Same Day." block |
| Digital X-rays = one-sixth the radiation · intraoral cameras · lasers | `/patient-information/advanced-technology` |
| "See exactly what we see… not just the price" | Blog: *General Dentistry Chicago: Cost & Value Guide* |
| New-patient visit includes cleaning, X-rays & 3D scan | `/office-fees` ("New Patient Cleaning (cleaning, X-Rays, & 3D scan)") |
| What to bring · under-18s with a guardian · treatment can begin same day | `/patient-information/first-visit` |
| Sedation: nitrous, oral, IV, general anesthesia | `/treatments/sedation-dentistry` |
| Services and descriptions | `/general-dentistry`, homepage nav |
| Care for adults and children · checkup every 6 months | `/general-dentistry` FAQ |
| **Dr. Mariscal:** Albany Park native, UIC College of Dentistry, FAGD (7% of dentists), ICOI Mastership, Invisalign & ClearCorrect, English/Spanish/Italian | `/meet-us/jose-m-mariscal-dds` |
| **Dr. Boege:** USP 2008, UIC DMD with honors 2016, OKU, Invisalign, advanced training, English/Portuguese/Spanish | `/meet-us/carolina-boege-dmd` |
| **Dr. Flores-Hutton:** South Side native, UIC DMD, former President of SNDA at UIC, endo & oral surgery training, ADA/AGD/CDS | `/meet-us/nicolas-flores-hutton-dmd` |
| "Dr. Nick" | Patients' own name for him in many Google reviews |
| Neighborhoods: Lakeview, Roscoe Village, Lincoln Park | Homepage: "Proudly serving Lakeview, Roscoe Village, Lincoln Park, and surrounding Chicago neighborhoods" |
| North Center, Avondale, Logan Square | Adjacent neighborhoods; Avondale and Logan Square both appear in the practice's own blog posts |
| Near the Paulina Brown Line station | GBP map embed (station is shown a couple of blocks from the pin) |
| Office photos, team photo, doctor headshots, logo, badges, insurance logos | All served from the practice's own CDN `d11iwgb7g2683x.cloudfront.net` |
| Welcome video | YouTube `2uxxnm3g3pI`, "Welcome to InSmyle Dental – Best Dentists in Lakeview or Roscoe Village" (practice channel) |

### Reviews
All quotes (16 reviewers) come from the GBP review feed: the 255 most recent reviews, **all 5★**. Text is
verbatim. A few are shortened with "…", and none are reworded. Names are shown the way Google shows them
(first name + initial).

**Review themes (from those 255 reviews)**: the page's theme chips and USPs are based on what
patients mention most: long-term loyalty ("years" ×41, including 15-, 20-, 30- and 40-year patients),
thorough explanations ("explain" ×18, "thorough" ×18), family care (×14), modern tech (×11),
same-day visits (×7), on-time appointments (×6), insurance help (×6), gentle/painless (×10),
dental anxiety (×6) and office tours (×4).

---

## 5. Not included because I couldn't verify it

| Left out | Reason |
|---|---|
| Specific prices | `/office-fees` publishes a full fee schedule ($490 new-patient cleaning etc.), but showing list prices on an ads page usually lowers conversion. The cost FAQ explains how coverage works instead. Easy to add if you want price transparency |
| "Open 7 days" / "seven days a week" | `/weekend-dentist` says this, but the posted hours show Friday and Sunday closed |
| Evening hours "Tuesdays and Thursdays" | `/evening-hour-appointments` says this, but Tuesday closes at 6 PM. The page says "until 7 PM Monday & Thursday", which matches the posted hours |
| Team size ("3 dentists" / "4 dentists") | One review says "4 dentists" and another names a "Dr. Wing", but the site lists three current dentists. The page shows the three and never states a count |
| Hygienist / staff names | Only appear inside verbatim reviews, never as staff claims |
| Chamber of Commerce logo | The image URL on the homepage returns *BlobNotFound*, so the page shows the membership as text with an icon |

---

## 6. Inconsistencies on insmyledental.com worth fixing (found during research)

1. **`/insurance` FAQ says "we are not contracted with Denti-Cal, Medi-Cal…"**. Those are California
   programs, likely left over from a template. The LP says only "not contracted with HMO plans".
2. **`/financial` labels all 15 plans "In-Network Insurance Providers"**, while the homepage says
   in-network with Delta Dental, Aetna and Cigna. The LP uses the stricter homepage wording. Please confirm which is right.
3. **`/weekend-dentist`** says "seven days a week" (conflicts with the hours).
4. **`/evening-hour-appointments`** says evening hours on Tuesdays and Thursdays (Tuesday closes at 6 PM).
5. **`/meet-us`** "More about" links point to `/team/dr-alex-boudaie`, `/team/dr-alice-chang`,
   `/team/dr-tania-aceves`, which look like another practice's template. The real bios are at `/meet-us/<name>`.
6. **`/patient-information/advanced-technology`** still names "Drs. Mariscal and Munoz" (Dr. Munoz passed away in 2016).
7. **Doctor name spelling**: `/meet-us` and the URL use "Nicolas", the bio H1 uses "Nicholas". The LP uses "Nicolas" (matching the existing LPs). Please confirm.
8. **Chamber of Commerce logo** in the site footer is a broken image.

---

## 7. Before launch

- [ ] Confirm the **complimentary whitening** terms (who qualifies, any conditions). The page footnotes it.
- [ ] Confirm **(773) 915-6530** is still the Google Ads tracking number (CTM can swap it dynamically).
- [ ] In GTM, add Google Ads conversion tags on `lp_click_to_call` and `lp_book_online_click`.
- [ ] Use the final URL in the General Dentist ad group and run the Ads "Preview & Diagnosis" tool.
- [ ] Update "830+" when the Google count passes 900 (optional; it stays accurate either way).
