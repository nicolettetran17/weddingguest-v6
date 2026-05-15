# weddingguest-v6

A standalone **guest portal** for Aria & Marcus's destination wedding at AVA Resort Cancún. Spinoff of the All-In Weddings bride-side Wedding Portal — re-skinned to AVA's brand language (magenta primary, sunset coral, turquoise accent, sandy-cream neutrals, Cormorant Garamond + Montserrat typography) and built around a **personalized weekend itinerary** that surfaces Allie's recommended upsells alongside the wedding party's hosted moments.

This is **v6** of the guest portal — a fresh sibling snapshot of `weddingguest-v5` for a clean deployment URL. The `index.html` is byte-identical to v5 at the time of publish. It carries everything from `weddingguest-v1` and `weddingguest-v2`, plus the four major surfaces added since v2: **Stay-first navigation** with social proof and an educational arc, **per-person assignments** for spa + golf when attending as a couple, **color-coded wedding event cards** on the itinerary, a dedicated **Weekend Itinerary tab** (page-sized personalization of the cart), and an **Allie matching interstitial** that runs after every sign-in to simulate the AI concierge matching the guest to the wedding.

## What's in here

```
weddingguest-v5/
├── index.html      # the entire guest portal (self-contained, no build step)
├── vercel.json     # cleanUrls + no trailing slash
└── README.md
```

`index.html` is a single static HTML file with embedded CSS and vanilla JS. State persists to `localStorage` so guests can plan a trip across sessions without an account.

## Run locally

```bash
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

Or open `index.html` directly in a browser — it has no external dependencies beyond Google Fonts and a few Unsplash photos.

## Deployment

The repo is configured for Vercel out of the box. Connect on [vercel.com/new](https://vercel.com/new), import this repo, and it deploys as-is — `vercel.json` keeps URLs clean.

## Guest journey

```
  ┌─────────────┐   ┌──────────┐   ┌──────────────────────┐   ┌────────────┐
  │ Invite email│ → │  Sign-in │ → │ Allie's matching     │ → │  Portal    │
  │ (Allie)     │   │  (Sofía) │   │  interstitial (~6s)  │   │ (Stay tab) │
  └─────────────┘   └──────────┘   └──────────────────────┘   └────────────┘
```

Returning users with saved sessions skip the email + matching screens and go straight to the portal.

## Tabs (in nav order)

1. **Stay** — *default landing tab.* Discounted AVA wedding-block (5 room types, every room oceanfront). Social-proof callout up top: *"Most guests arrive 2 days before — March 12 check-in"* with a one-tap pre-fill. Educational panel below: *"Why most guests stay 4 nights"* with a Wed–Sun itinerary arc and thumbnails of the excursions guests typically layer in. Every card explicitly shows the rack-rate discount %.
2. **Home** — Hero countdown to the wedding + the full wedding-weekend timeline as the page anchor, with three Allie-recommended upsell cards spliced in chronologically.
3. **Spa** — The Spa at AVA wedding rates. When two people are in the room, treatments where one person books (Bridal H&M, Wedding Glow Facial, Hot Stones, etc.) show a **For: Sofía | Mateo** segmented pill so the right person is on the booking.
4. **Excursions** — Off-property tours (Riviera Maya golf, Isla Mujeres catamaran, whale-shark snorkel, Tulum ruins, MUSA underwater museum, ATV + zipline). The Sunrise Tee Time also carries the per-person assignment pill.
5. **Schedule** — Broadcast wedding agenda from Aria & Marcus. **Wedding events are color-coded** (Welcome cocktails, Ceremony, Cocktail hour, Reception, After-party, Farewell brunch, Group photo) — magenta wash + magenta left bar + "WEDDING EVENT" chip, distinguishing them from logistics rows like Airport transfers and Pre-ceremony spa hours. The Ceremony gets an extra-heavy treatment with a ✿ icon. Three upsell modules attached: Extend-Stay 10%-off banner at the top, Book-Transportation-with-Allie callout inline, Post-Wedding-Recovery bundle (extra night + 20%-off massage) at the bottom.
6. **Weekend** — *new in v5.* A page-sized personalized itinerary that combines what Aria & Marcus are hosting with what the guest has booked. Hero summary (items count, nights, total on hold, savings with All-In). "All weekend long" section for room/transport/gifts/banked perks. Day-by-day sections (Fri / Sat / Sun) with a compact magenta-dot mini-agenda of hosted events on top and turquoise booking cards from the guest interleaved by recommended start time. Each day with no personal bookings gets a friendly empty card that links into Spa / Excursions / Schedule. Big "Your weekend is wide open" empty state when nothing's booked at all.
7. **Registry** — six on-property "wedding extras" guests can gift in full (Honeymoon Suite upgrade, private oceanfront dinner, couples spa day, sunset catamaran charter, in-suite breakfast week, golden-hour photo session) plus a pooled **Honeymoon Fund** card with a live progress bar and quick-pick contribution chips ($50 / $100 / $250 / $500). Pre-claimed experiences show "Gifted by …" so they can't be double-claimed; the guest's gifts roll into the itinerary drawer as `Wedding gift` lines.

**Profile** *(via avatar in the top bar)* — account info, RSVP status, the refer-a-friend hero, and a compact itinerary recap.

## What's new in v5 (vs v2)

### Allie's matching interstitial (post-login personalization)
A new screen between the sign-in form and the portal that simulates Allie (the AI concierge) matching the guest to the wedding before the spaces reveal. Mirrors a Figma RCD bride-flow but adapted to the guest context. Two staggered Allie chat bubbles with the magenta ✦ diamond avatar — first explains what she's pulling (invite list, RSVP, wedding-block, weekend calendar) with typing-dots animation; second confirms the match (AVA Resort Cancún, Mar 14 2026, filtered to the wedding party's picks). A mood-preview card with three sequential status lines (theme: *Coastal Magenta*, "pulling rooms in the block", "matching Allie's picks"), an AVA-palette swatch strip that fills left-to-right (cream → coral-soft → magenta → deep magenta), and an oceanfront wedding photo. Primary "Explore your weekend portal →" CTA at the end. Choreography is pure CSS `@keyframes` with staggered `animation-delay` (~6s total). Respects `prefers-reduced-motion`.

### Weekend Itinerary tab
A new seventh tab promoting the cart-drawer view into a full page. Combines what Aria & Marcus are hosting (broadcast wedding agenda) with what the guest has booked (room, spa, excursions, transport, gifts, referral perks) — on one chronological page. Hero card with items count, nights, total on hold, savings, plus a primary "Confirm everything" CTA mirrored at the bottom. "All weekend long" section pulls anything without a specific time slot (room block, transport, gifts, banked perks). Per-day sections (Fri/Sat/Sun) carry a compact magenta mini-row agenda of hosted events plus your turquoise booking cards interleaved by recommended start time. Each day with nothing personal gets a friendly empty card. Big "Your weekend is wide open" empty state when nothing's booked.

### Color-coded wedding event cards
On the Schedule timeline, every hosted moment from Aria & Marcus (Welcome cocktails, Ceremony, Cocktail hour, Reception, After-party, Farewell brunch, Group photo) now renders with a soft magenta wash + magenta left bar + a "Wedding event" chip — visually distinct from logistics rows (Airport transfers, optional Pre-ceremony spa hours). The Ceremony continues to stand out further with its existing heavier card + larger title + ✿ glyph.

### Per-person assignment (Spa & Golf)
When attending as a couple, single-person bookings show a **For: Sofía | Mateo** segmented pill on the card. Applies to every spa treatment and the Sunrise Tee Time excursion. The assigned name flows into the cart drawer, the "Added" button label, and the Weekend itinerary card subtitle. Defaults to the guest (Sofía) for spa, the plus-one (Mateo) for golf — both editable inline.

### Stay tab moved to first + social proof + 4-night educational panel
Stay is now the primary landing tab (was Home before). A social-proof callout at the top reads *"Most guests arrive 2 days before — March 12 check-in"* with a one-tap CTA that pre-fills the dates. Below the room cards, a new educational panel — *"Why most guests stay 4 nights"* — walks through a Wed–Sun itinerary arc (Wed: arrive + spa, Thu: excursion, Fri: welcome cocktails, Sat: wedding day, Sun: depart) with excursion thumbnails. Designed to inform a longer room booking before the guest picks.

## What's still in here from v1 + v2

- **AVA visual re-skin** — Cormorant Garamond + Montserrat, magenta primary, coral + turquoise accents, sandy-cream neutrals
- **Invitation email pre-login** — first-touch simulated email from Allie before the sign-in screen
- **Extend-stay, Book-transport, Post-wedding-recovery banners** on the Schedule tab
- **Guest Registry** with six wedding extras + a Honeymoon Fund pooled card
- **Profile screen** with refer-a-friend program — deterministic referral code, shareable link (copy / email / SMS / native share), invite form, friend list with per-friend status. When a friend books, the cart picks up the earned voucher: applies as a `−$245` discount line against the booked transportation, or surfaces as a `$0 · ready to apply` perk if transport isn't booked yet. Bar pill flips to "★ voucher earned" once unlocked.
- **Floating itinerary drawer** collects everything (room, add-ons, registry gifts, transportation, recovery, earned vouchers) with a confirm-everything CTA

## Demo defaults

The login screen pre-fills with **Sofía Vargas** / **sofia@vargas.co** (a bridesmaid from Aria's existing guest list) so the prototype is one click from a fully populated experience. State seeds:

- **Attending as a couple** with plus-one **Mateo Vargas** — so the spa/golf per-person assignment pills are immediately visible
- One **pending invite** (Camila Reyes) and one **booked friend** (Marcus Pham) on the referral program — so the voucher-earned state is visible on first load
- All other booking state empty so the full "Your weekend is wide open" empty state shows on the Weekend tab on first visit

To re-trigger Allie's matching interstitial, click the avatar in the top-right corner → **Sign out** → sign in again.
