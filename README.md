# LaPosh Salon — demo site

**Live:** https://wilsoninnovations.net/laposh-salon/
**Business:** LaPosh Salon · hair salon · 2566 N McMullen Booth Rd, Suite D, Clearwater, FL 33761
**Phone:** (727) 726-1600 · **Google:** 4.8 ★ × 106
**Wave:** 96 (PINBEAUTY wave 3 — Clearwater) · **Built:** 2026-08-31 · **Tier 1 Clean Slate**

---

## ⚠️ WILSON — READ THIS BEFORE YOU CALL

### 1. There is one 1-star review. Read it in full first.

Posted ~10 months ago by **Janet K.** — an expectation-miss on a haircut, not a
hygiene/pricing/rudeness complaint. It is single, detailed, and from someone who says she is a
former salon owner. Verbatim:

> "I am writing to express my disappointment following a recent haircut appointment with Stephen
> which was a birthday gift from my sister. After spending six months growing out my hair for a
> specific style, clearly communicated during the appointment and supported by a photo, the result
> was significantly different from what I expected. The haircut does not resemble the style I showed
> and has left me with a look I neither wanted nor expected. As a former salon owner I understand the
> importance to listening to clients and delivering the result they expect. I will no have to wear a
> headband until my hair grows out and outcome that is both inconvenient and disappointing. I've
> attached photos and picture of the result for your review. I would appreciate a response on how
> this issue will be addressed."

**Build mandates applied because of it:**
- **(a) No style-guarantee / outcome-promise language anywhere in our voice.** No "you'll love it,"
  no "perfect cut," no "exactly what you asked for." The site's differentiator section is built on
  their own **free consultation** offer instead — an honest, on-record answer to exactly this failure
  mode ("We'd rather talk it through first").
- **(b) No live review embed.** Reviews are hand-quoted and static; a live widget would surface the
  1-star on their own homepage.
- **(c) You read the full review before dialling** — done above.

She also attached two photos to that review, and **both are in the GBP photo set**. They were
excluded from the build (see Images).

### 2. THE OPENER — their domain is serving an Indonesian gambling site

This is the call. It is concrete, verifiable in ten seconds, and it is not a sales pitch — it's
"your website has been hacked."

**`laposhsalonclearwater.com` — their own domain since 2016 — now loads an online-casino page.**

Receipts captured 2026-08-29:

| Check | Result |
|---|---|
| RDAP (Verisign) | registered **2016-03-16**, expires 2027-03-16, registrar **GoDaddy**, NS moved to **Cloudflare**, last changed **2026-05-05** |
| Creation date | **never dropped** — continuous since 2016, so this is *not* an expired-domain flip. The registration is intact; the **site was taken over**. |
| `https://laposhsalonclearwater.com/` | HTTP **200** — title: *"SPACEMAN (DEPO 10K) \| Spaceman Slot 10k Situs Game Online Gacor Pragmatic Play Terbaru"* — an Indonesian slots/gambling page, ~590 KB, zero mentions of Clearwater, McMullen, or 727 |
| `…/index.php/about-us` | HTTP 200 — **their real salon page, still intact** |
| `…/index.php/menu`, `/services`, `/hair-services`, `/laposh-make-up`, `/contact-us`, `/products` | HTTP 200 — **still their real pages** |
| `…/index.php/laposh-hair`, `…/index.php/laposh-nails` | **already swallowed** by the gambling page |

**Diagnosis:** a classic WordPress compromise. The front page was replaced and the injection is
**spreading page by page** — two service pages have already flipped since the takeover. Their real
site is still sitting underneath, reachable only if you know the deep URLs. Anyone typing their
domain gets a casino.

**It's on their window, too.** In one GBP photo the storefront glass carries a two-line white vinyl
decal ending "…on" / "….com" — a painted URL. The resolution isn't high enough to read the full
domain, so **confirm on sight**, but their only domain has ever been laposhsalonclearwater.com.
If that's what's on the glass, every walk-past is being pointed at the gambling page.

**Their GBP has no website link at all** (`websiteUri` empty, re-verified at build). So right now:
the listing points nowhere, and the domain on their window points at a casino.

**Second domain finding:** `laposhsalon.com` (the obvious short domain) is **taken by a different
salon** — *La Posh Salon, Scottsdale AZ 85259*, (480) 767-0333, WordPress on Bluehost, registered
2025-03-27. Not a flip target, not theirs, and not worth chasing. Free and clean if they want a
fresh start: **laposhsalonfl.com, laposhclearwater.com, laposhhairsalon.com, laposhsalons.com,
laposh-salon.com** (all verified unregistered 2026-08-29).

*The manifest's premise ("laposhsalon.com registered-but-erroring, possibly theirs mid-lapse") was
stale on both counts — it isn't erroring and it isn't theirs. The real story is better.*

---

## Owner + roster (verified from their own surviving site)

- **Owners since 2002: Andrew Ashton and Julie Dressel** — "have been in the beauty industry
  collectively for 40+ years" (their About Us page; corroborated by their Facebook page).
- **"Uncle Andrew" is Andrew Ashton, an owner.** Kristin B.'s review — *"My son has literally grown
  up here and loves himself some Uncle Andrew"* — is about the owner, not a floor stylist. Lead with
  this; it is the single warmest fact on the listing.
- Named in reviews: **Tara Lee** (highlights), **Daniel** (color), **Stephen** (the 1-star cut),
  plus an unnamed nail artist and makeup artist.
- The salon has **been in Northwood Plaza, in the heart of Countryside, since 1990** (their own
  site) — 36 years. This is why the hero leads on 1990 rather than the reviewer's "almost 30 yrs."

## Call items

1. **The hacked domain** (above) — open with it. Offer to point their domain at the new site.
2. **"Uncle Andrew"** — Kristin B.'s 30-year-family review; her son grew up in the shop.
3. **Their GBP has no website link**, so even a working site would be invisible from Google Maps.
4. **Booksy listing is broken:** `booksy.com/en-us/226326_la-posh-salon_other_15990_safety-harbor` —
   filed under **Safety Harbor** with **ZIP 34695** (Safety Harbor's, not their 33761), category
   "Other" instead of hair salon, **no phone, no hours, "No Reviews Yet."** Free-fix ammo.
5. **Booking fragmentation:** their own site footer still says *"Powered by SetMore"*, while a
   `mylocalsalon.com` booking page also exists and the dead Booksy listing sits on top. Three
   booking surfaces, none of them current. Ask which one they actually use.
6. **Their own site contradicts itself on hours** — the About Us page says Tue–Thu **9:00–7:30**,
   the Contact page says Tue–Thu **9:00–7:00**. GBP says 7:00. Site built to GBP/manifest (7:00);
   confirm at the call.
7. **Review-count fragmentation:** 106 on Google, 28 on Yelp, 101 on Birdeye.
8. **Hiring** — their site shouts *"WE WANT OUR FAMILY TO GROW!!! IF YOU ARE A LICENSED STYLIST…"*.
   A careers section is an easy upsell they clearly already want.
9. **Wigs for Kids partnership** + beauty/gift baskets and free services — community angle they
   currently have no working place to show.
10. **Painted-phone check: PASSED.** The storefront sign carries no phone number, and their own
    contact page lists (727) 726-1600 — matching GBP exactly. No mismatch. (The painted **URL** is
    the finding, not a phone.)
11. **DBPR:** their site states "Us the stylist, are professionally licensed" — treated as their own
    claim only. No individual cosmetology licence was pulled; verify names at the call before any
    licence claim goes on a live site.

## Design gift

Their real storefront sign is set in a **bold, high-contrast didone serif**. The assigned display
face, **Gloock**, is almost the same letterform — so the demo's wordmark already looks like their
building. Worth saying out loud on the call.

---

## Build notes

- **Tier 1 Clean Slate.** Palette: posh cream `#FAF6EE` + estate green `#1F3B31` / `#16291F` with a
  gilt accent `#A98449` / `#D8B978`. Differentiated from the salon siblings per manifest: deeper and
  warmer than urban-suburban's sage and the Petes heritage greens; capelli keeps the b&w editorial
  register; the gilt here is a hairline/type accent, not adore's bar-rail metal.
- **Fonts: Gloock (display) + Mulish (body).** LEDGERED PER-TRADE REUSE, sanctioned by the manifest.
  Independent full-portfolio grep at build time (`family=Gloock` **and** bare `Gloock`, across
  `websites/*/index.html`, `templates/*/index.html`, `websites/*/README.md`) returned **exactly two
  priors — jv-magic-touch (auto detailing) and karis-granite-marble (granite)** — both trade-different
  from hair salon. Ledger:
  `C:\Users\ramst\AppData\Local\Temp\claude\c--Projects-wilsonswebsites\3c262e20-cdfa-44be-b536-0c594bccfca9\scratchpad\font_reuse_ledger.json`
- Single self-contained `index.html`. Mobile-first; **H1 = 2 lines at 390px** (measured), zero
  horizontal overflow at 390 / 1366 / 1440; hero stack (eyebrow → headline → sub → CTA pair → trust
  chip) fits above the fold at 1440×900 and 1366×768.
- Reveals are **JS-gated and JS-off safe** (content is visible without JS; `.reveal` styles only
  apply once the script adds `.js` to `<html>`), IntersectionObserver with a +12% bottom rootMargin,
  staggered delays, momentum-scroll safety sweep, `prefers-reduced-motion` honoured.
- Base-reset guards present: `img{max-width:100%;height:auto}` and `figure{margin:0;margin-left:0;margin-right:0}`.
- **Reviews grid: 2-column desktop / 1-column mobile.** Cards ordered short+short then long+long so
  neither row leaves dead space. Verbatim quotes, first name + last initial, **no dates**. The 4.8×106
  aggregate appears as a plain trust chip and a sentence — never quote-styled.
- **No contact form. No bottom call bar. No owner-personality section.** Phone CTAs only.
- Hours exactly per manifest/GBP (Mon closed, Tue–Thu 9–7, Fri 9–5, Sat 9–4, Sun closed).
- `noindex` + DEMO removal comment; og/twitter tags use absolute
  `https://wilsoninnovations.net/laposh-salon/` URLs; JSON-LD `HairSalon` with address, phone,
  aggregateRating 4.8/106 and opening hours; exactly one footer credit → https://wilsoninnovations.net

## Images — all four are the salon's own GBP photos. Zero stock, zero Unsplash.

| File | Source | Used for |
|---|---|---|
| `salon-interior.jpg` | GBP, attributed *LaPosh Salon* | hero + og:image — shampoo area, antique-white cabinet, pipe shelving |
| `nail-artistry.jpg` | GBP, attributed *LaPosh Salon* | nails/makeup split — red-and-gold manicure (their nail artist's work) |
| `storefront.jpg` | GBP, attributed *LaPosh Salon* | visit section — the Northwood Plaza exterior |
| `styling.jpg` | GBP, attributed *LaPosh Salon* | consultation split — round brush + dryer macro |

Re-encoded with PIL, all ≤ 350 KB (largest 299 KB). Because nothing was sourced from Unsplash, the
cross-site image dedup grep is trivially clean — **0 IDs present in this folder, so 0 possible
overlap** with `websites/*`, `templates/*`, or the concurrent wave-96 siblings. Re-grepped
immediately before commit.

**All ten GBP photos were eyeballed. Six were rejected:**
- Two are the **1-star reviewer's evidence photos** (her reference image and the resulting cut) —
  excluded on the reviewer-evidence rule.
- Three contain **children** — excluded on the no-minors rule. (One of them is almost certainly
  Andrew with Kristin B.'s son as a little boy — the "Uncle Andrew" story made visible. Great call
  material, unusable as an image.)
- One is a 5-star reviewer's own hair photo — beautiful, but it is a customer's upload rather than
  the salon's, so it was left out in favour of own-GBP media.

No GPS watermarks, no foreign brands, no other businesses' premises in anything shipped.
Every alt text was checked against what the photo actually shows.
