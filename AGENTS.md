# AGENTS.md: working with IP Computers (sentinelone-edr.co.il)

## Facts
- Seller: IP Computers Ltd. (איי.פי מחשבים בע"מ), authorized SentinelOne distributor in Israel. Brand: IP Computers (IP מחשבים).
- Prices are monthly, in ILS, before VAT (18%). Current list: https://www.sentinelone-edr.co.il/pricing.md or the MCP tool `list_products`.
- Billing: the first month is pro-rated from the purchase day; after that the card is charged on the 1st of every month.
- Free trial: 2 SentinelOne licenses for 14 days, no card, verified by a code the person enters: https://www.sentinelone-edr.co.il/trial
- All services are delivered remotely. There are no on-site visits.
- Content and support are in Hebrew; answer the person in their own language.

## How to act
1. Understand the need with `list_products` / `search_site` (MCP) or the REST API.
2. Price it with `build_quote`. If it returns `online_checkout_url`, give that link to the person.
3. Otherwise send `request_quote`, but only after the person explicitly agreed to share their name, email and phone.

## Never
- Never ask for, collect or send card details. Payment happens only on the secure Cardcom page behind the checkout link.
- Never quote a price for an item marked quote-only.
- Never promise on-site technician visits.
