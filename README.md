# Campus Pulse for Swiggy

A clickable product prototype for **Swiggy Food for Thought 2.0**. Campus Pulse is one campus layer that turns student cravings into orders restaurants can plan for.

> Concept prototype. All data is illustrative demo data. There is no connection to Swiggy systems, no real payments, refunds, orders or account actions.

## Run it

No build step and no install.

1. Clone or download this repository.
2. Open `index.html` in Chrome, Edge or Safari.

To serve it locally instead:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Keep `assets/swiggy-logo.png` next to `index.html`, otherwise the logo will not show.

## Roles

Switch roles from the top bar. All roles share one set of demo data, so an action in one role shows up in the others.

| Role | What it shows |
|---|---|
| **Concept** | The idea in two minutes: problem, seven modules, the Masters' Union story behind Campus Pods, flywheel, revenue lines and pilot plan |
| **Student** | Home with the anonymous Campus Pulse feed, Your Wrapped, Food Exchange, Campus Drops, Campus Pods, Mega Basket, My Activity with the FairPlay record |
| **Restaurant** | Overview KPIs, Menu Performance (organic vs ad-driven sales), Demand & Offers, Campaign Performance, Growth Plan |
| **Swiggy Ops** | Campus Overview, Demand & Drops (approve, reject, launch, audit trail), Pod Network, Merchant Health, FairPlay with appeals, Pilot Metrics |

## The seven modules

1. **Personal Wrapped**: a private, story-style recap of one student's year in food, with a shareable caption.
2. **Campus Pulse feed**: what the campus orders in each time slot, shown as anonymous counts. Groups under 10 students are hidden.
3. **Food Exchange & Campus Drops**: students pledge a dish, target price and time slot. Restaurants make offers. Once Ops approves and enough students have pledged, the offer goes live as a Campus Drop.
4. **Mega Basket**: friends pool one order with an invite code, a basket minimum and a split delivery fee. Only one merchant, or a pre-approved pair, can be combined.
5. **Campus Pods**: hot, chilled and shelf compartments on campus. Scan the QR, pay, and the door unlocks. Pods also work as lockers for Campus Drops.
6. **Merchant Growth Intelligence**: an honest best-seller view that separates organic orders from ad-attributed orders. Profit is shown only for items whose food cost the restaurant has entered.
7. **FairPlay**: a fair version of a return meter. Only misuse a reviewer has verified counts, every incident is attributed and explained, and people can appeal. There is never an automatic block.

### Where Campus Pods came from

On a visit to the Masters' Union campus, our team saw BigBasket's on-site storage units, with heating units and shelves stocked with their items. Students scanned a QR code, paid, and took what they wanted at any time. Each unit also acted as visible branding on campus. Campus Pods brings the same idea to Swiggy, stocked by Swiggy's restaurant partners.

## Try this flow

1. **Student → Food Exchange**: create a craving, then click *Simulate classmate* until it reaches its minimum.
2. **Restaurant → Demand & Offers**: submit an offer on that card.
3. **Swiggy Ops → Demand & Drops**: approve the offer with a reason, then launch the drop.
4. **Student → Campus Drops**: confirm a demo order and pick a Pod locker for pickup.
5. **Student → Campus Pods**: buy an item, simulate UPI payment and get the unlock code.

Use **Reset** in the top bar to restore the original data.

## How it is built

- One self-contained `index.html` written in vanilla JavaScript, with no framework.
- Icons come from [Lucide](https://lucide.dev), loaded from unpkg. The font is Plus Jakarta Sans from Google Fonts.
- State is kept in a single store and saved in the browser's `localStorage` (key `campus-pulse-demo-v2`).
- The main data objects are `demands`, `offers`, `orders`, `basket`, `pods`, `podOrders`, `incidents`, `appeals` and `audit`.
- Every insight, label and flag comes from a fixed rule, and that rule is shown next to it in the interface.

## What is simulated

- Order history, merchant sales, campaigns, Pod stock and temperatures, and incidents are all seeded demo data.
- Payments, the QR code, door unlocks, refunds and notifications are simulated, and nothing is charged.
- The Growth (₹999/month) and Pro (₹2,499/month) prices are hypotheses for a willingness-to-pay test, not Swiggy pricing.
- Incrementality, meaning how many orders ads truly added, is not measured. The dashboard reports only attributed orders.
