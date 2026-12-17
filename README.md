# Swiggy Campus Occasions

**Team Fooddiee** · Keshav Raj and Vansh Malik, Delhi Technological University · Swiggy Food for Thought 2.0

This is a clickable prototype of the product in our deck. **Swiggy Campus Occasions** is one place for college organisers to discover, compare and book catering for campus events. **Personal Wrapped: Campus Edition** gives every student a personal food story they can share.

**Pitch deck:** [docs/Team-Fooddiee-Swiggy-Food-for-Thought-2.0.pdf](docs/Team-Fooddiee-Swiggy-Food-for-Thought-2.0.pdf)

> Concept prototype. All data is illustrative demo data. Nothing connects to Swiggy systems, and no real payments, orders or account actions happen.

## Run it

You don't need to build or install anything. Open `index.html` in Chrome, Edge or Safari.

You can also serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Keep `assets/swiggy-logo.png` next to `index.html`, otherwise the logo won't show.

## Demo in 2 minutes

1. **Concept**: the deck's story in order. It covers the growth frontier, why college matters, the problem, the product, Wrapped, the revenue engine and the pilot.
2. **Student → Campus Occasions → Create event**: Hackathon 2026, 120 attendees, ₹150 per head.
3. **Explore Packages**: compare two packages, open a digital quote and pay the 30% advance (demo).
4. **Restaurant → Event Bookings**: view the booking as the restaurant that received it. Click *Confirm → Start preparing → Dispatch → Mark delivered*.
5. **Student → Campus Occasions**: the tracker shows each step the restaurant took.
6. **Student → Campus Wrapped**: swipe through the cards, then share to WhatsApp or copy the caption for an Instagram Story.
7. **Swiggy Ops → Campus Occasions**: try the unit economics calculator. 100 attendees × ₹200 at a 6% take rate gives ₹1,200.

Use **Reset** in the top bar to restore the original data.

## What's in the prototype

### Core, from the deck

| Area | Student organiser | Restaurant partner | Swiggy Ops |
|---|---|---|---|
| **Campus Occasions** | Create event, explore packages within the per-head budget, compare side by side, digital quote, advance booking, event tracking | Event bookings with headcount, time and venue days ahead; 7-day meal plan; create and edit bulk packages; update status | Bookings, GOV, illustrative commission, unit economics calculator, revenue model |
| **Personal Wrapped: Campus Edition** | Midnight Explorer, flavour profile, peak hour, campus gems, comfort order, personality rule, WhatsApp and Instagram sharing | — | Viral share rate in Pilot Metrics |
| **Pilot Metrics** | — | — | Event bookings, gross order value, contribution margin (shown as not measured), organiser retention, viral share rate |

### Extensions, beyond the deck

- **Campus Pods**: hot, chilled and shelf lockers on campus. Students scan, pay and pick up, 24×7. The idea came from the BigBasket storage units we saw at the Masters' Union campus.
- **Food Exchange & Campus Drops**: students pledge a dish, a price and a time slot. Once enough students pledge, the order becomes a Campus Drop.
- **Mega Basket**: friends pool one order with an invite code and split the fee.
- **Honest best sellers**: restaurants see organic orders and ad-driven orders separately.
- **FairPlay**: a fair return meter. Only verified misuse counts, and every case can be appealed.
- **Campus Pulse feed**: anonymous counts of what each time slot orders. Groups under 10 students are hidden.

## How it's built

- A single `index.html` written in vanilla JavaScript, with no framework and no build step.
- Icons come from [Lucide](https://lucide.dev), loaded from unpkg. The font is Plus Jakarta Sans from Google Fonts.
- One shared store for all roles, saved in `localStorage` under the key `campus-pulse-demo-v3`.
- Main objects: `events`, `pkgs`, `demands`, `offers`, `orders`, `pods`, `incidents`, `appeals`, `audit`.
- Every insight, label and flag comes from a fixed rule, and the rule is shown next to it.

## What's simulated

- Payments, advances, QR codes, Pod door unlocks and refunds are simulated. Nothing is charged.
- The 6% take rate, the 30% advance, volume discounts (5% at 100+ people, 8% at 250+) and the Growth and Pro tier prices are assumptions to test. They are not Swiggy pricing.
- The market figures on the Concept page are the ones cited in our deck: Q2 FY27 exchange filings, Swiggy Q2 FY27 reports and industry research CY2025–26.
- Contribution margin is not calculated, because it needs real cost data.
