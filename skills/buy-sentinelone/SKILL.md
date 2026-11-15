---
name: buy-sentinelone
description: Choose a SentinelOne Singularity plan (Control, Complete, Complete with SOC) for an Israeli business on sentinelone-edr.co.il, build the cart and hand the user to secure online checkout.
---

# Buy SentinelOne EDR on sentinelone-edr.co.il

Use this skill when a user wants to buy SentinelOne endpoint protection for a business in Israel.

## Steps

1. Read current prices: `https://www.sentinelone-edr.co.il/pricing.md` (ILS, before 18% VAT, per endpoint per month).
2. Pick the plan with the user:
   - **Control**: next-gen antivirus and device control.
   - **Complete**: full EDR, threat hunting and rollback.
   - **Complete with SOC**: Complete plus a 24/7 managed SOC (quote only).
3. Ask how many endpoints (computers and servers) need protection.
4. In a browser that supports WebMCP, call `list_cart_items`, then `add_to_cart` with the plan id and quantity, then `start_checkout`. Without WebMCP, open `https://www.sentinelone-edr.co.il/catalog` and add the plan there.
5. The user enters the payment card on the secure Cardcom page. Never type card details for the user.

## Billing terms to tell the user before payment

- A purchase during the month is billed pro rata until the end of that month.
- From the 1st of the next month the full monthly amount is charged on the 1st of every month (standing order).
- After cancellation, billing continues until the end of that month.

## Support

Phone 077-4000179, or `https://www.sentinelone-edr.co.il/contact`.
