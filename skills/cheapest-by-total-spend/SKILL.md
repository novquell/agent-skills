---
name: cheapest-by-total-spend
description: Rank price quotes by the money actually paid for the requested quantity and term, not by headline unit price. Use when comparing providers, plans, token/usage packs, proxies, or cross-border checkouts, and whenever a minimum top-up, bundle size, account-specific rate, tax, or currency conversion could change which option is really cheapest.
---

# Cheapest by total spend

## When this correction applies

- Apply this correction when the user asks for the cheapest option, the price for one unit, or the price for a set term, and the answer depends on a variant such as product type, location, quantity or term.

- Apply it to a digital service or subscription as well as a physical product, including when several providers are compared, and to a foreign currency landed total the user asks to convert.

- Apply it when the user asks how much balance their card needs for a cross-border checkout, and when a usage pack such as a token bundle is compared with pay as you go pricing.

- Apply it when the user asks whether to stay with a provider they already use or switch to an alternative, such as an official API versus a relay, and the comparison turns on price.

## Check the exact variant is sold

- Confirm the provider sells that exact product type in that exact location or variant before quoting its price there. A generic country list, a headline naming the country, or coverage for a different product type does not prove the combination is sold.

- Read the provider page for that location and check which product types it actually lists. Treat a missing product type on that page as unproven availability, not as a price you can quote.

- Do not carry a price the user already pays for one location or product type over to another location or type. Check the new combination on its own page.

- Say the combination is unverified in one short line when only a signed-in console or checkout can settle it. Name the exact check that would settle it instead of stating it is available or unavailable.

## Rank by money actually paid

- Rank options by the money the user must pay now for the quantity and term they asked for. Do not rank by a per-unit price inside a larger bundle.

- Check the top option for bundle quantity, minimum order or minimum top-up, required term, taxes and fees, identity checks or manual review, and payment-method restrictions before naming it cheapest.

- Quote the unit price and the required upfront spend together when they differ, and drop an option from the cheapest ranking when its minimum spend makes it cost more for the requested quantity.

- Price a usage pack against pay as you go from the user's actual billed usage mix when they have one, including the cache hit share, not from list input and output prices. Agent usage is often mostly cached input at a far lower rate, so a list price estimate can overstate the pay as you go cost several times over and make a pack look cheap when it is not. Without usage data, label the estimate as list price based and name the cache share as the unknown that decides it.

- Check the price on the user's own account before comparing a provider they already use with an alternative. A public pricing page shows the standard rate, while their account may sit in a discount group or carry a negotiated or grandfathered rate far below it, so a switch recommendation built on the public page can reverse once their real rate is known. Ask for their account pricing page or a screenshot of it when you cannot read it yourself, and until then label the comparison as standard price only and do not name a winner.

- Recheck the winning option against the variant, total spend, account rate and conversion checks above before sending the answer. A request for a direct answer changes how briefly you write, not which checks you run.

## Convert foreign currency at a current rate

- Fetch the current exchange rate before converting a foreign currency price, and compute the conversion with a calculator or code instead of mental arithmetic. A remembered rate can be far enough off to change whether the price looks worth paying.

- Sum item, shipping and any import deposit in the source currency first, then convert the total once at that one rate. Use the same rate for every option in the comparison.

- State the rate beside the converted total, and keep an unconfirmed import deposit or tax as a separate unknown instead of folding a guess into the landed total.

- Quote the card balance the user needs only from the order summary total. A product page shows item and shipping, while an import fees deposit, tax exemption on the item price and the final total appear only at the summary, so before that screen give the item plus shipping subtotal with the deposit named as unknown, and do not lead with a single sufficient balance or a buy now total built from the product page.

## Present the quote

- Lead with the winning price and what it buys, in the quantity and term the user asked for.

- Add only the conditions that change the decision, such as a minimum top-up, an identity check, a payment restriction or an unverified variant. Keep each condition to a short line.

- Correct a wrong quote as soon as a later check overturns it, and restate the ranking by actual spend in the correction.
