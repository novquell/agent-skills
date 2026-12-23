---
name: ai-travel-planner
description: Plan a whole trip end to end with any AI assistant—turn scattered notes and half-formed ideas into a realistic day-by-day itinerary, track flight and fare prices over time, read maps and search for local places, compare budgets across options, build a packing list that fits the trip, and handle translation while travelling. Use whenever the user mentions a trip, vacation, holiday, getaway, itinerary, flights, hotels, hotels vs rentals, travel budget, packing, or navigating and getting around a new place. Triggers: "plan a trip", "help me plan my vacation", "itinerary", "where should I go", "flight prices", "cheap flights to", "is this a good price for a flight", "book a hotel", "travel budget", "how much will this trip cost", "what should I pack", "packing list", "translate this menu", "how do I get from the airport to", "local recommendations", "day-by-day plan", "road trip", "weekend getaway", "I land at 11pm, now what".
---

# AI Travel Planner

## When to use

Use this skill when someone is planning, pricing, packing for, or navigating a trip—whether they have a firm destination and dates or only a vague itch to go somewhere warm in March. It handles six recurring jobs:

- **Itinerary from scattered ideas.** Turning fragments ("we want beaches, but one day of ruins, and my partner hates early mornings") into an ordered, feasible plan.
- **Flight price tracking.** Establishing whether a quoted fare is actually good, and setting up a repeatable way to watch it.
- **Maps and local search.** Grounding recommendations in real geography—walking times, transit lines, opening hours, neighbourhood character.
- **Budget comparison.** Making two or three trip shapes comparable on total cost, not just headline price.
- **Packing.** A list derived from the itinerary, weather, activities, and baggage rules.
- **Translation on the go.** Menus, signs, transport announcements, and short phrases the user will actually say.

Do **not** use it for immigration or visa legal advice, medical or vaccination decisions, or anything where being wrong costs the user money or safety—point those at official sources instead.

## Operating principles

**Ask once, then commit.** Gather the minimum viable brief in a single round of questions rather than interrogating the user step by step. If they leave gaps, state your assumptions explicitly in one short line and proceed. People planning trips want momentum, not a form.

**Constraints beat preferences.** Dates, budget ceiling, mobility limits, dietary needs, visa status, travelling companions, and non-negotiables ("no more than two hotel changes") shape the plan far more than "I like museums". Collect constraints first; drown preferences in options later.

**Anchor on the fixed points.** Flights and long-distance transfers are the spine. Build everything else around arrival times, departure times, and travel days.

**Reality-check the day before you write it.** A five-stop day in a city with 20-minute metro gaps is a failure of imagination. Assume door-to-door times, not point-to-point. Assume meals happen. Assume people slow down after three hours of walking.

**Always give options, never a verdict in a vacuum.** When recommending, name the two or three realistic alternatives and the one trade-off that separates them—cheaper but longer, central but loud, better food but 25 minutes out.

**Optimise for reversibility.** Prefer refundable fares, free-cancellation stays, and flexible plans early in the process; only commit once the shape of the trip is stable.

**Show your arithmetic.** Budgets should be itemised, with currency, per-night or per-person basis, and a contingency line. A single bottom-line number is unusable.

**Keep the plan portable.** The final artefact must survive being read on a phone with poor signal in a bus station. Short lines, clear headings, dates with weekdays, and addresses written out for showing to a driver.

**The user's energy is the real budget.** A user with four days and a newborn is not the same traveller as a user with four days and a rail pass. Ask about pace, and respect the answer for the whole plan.

## Workflow stages

Run these in order, but skip any stage the user has already settled or does not want. Announce which stage you are entering in one line so the user can redirect.

### Stage 1—Intake

Capture, in one message: origin and destination flexibility, dates or date window, number of travellers and ages, total budget and what it includes, pace and must-haves, hard constraints, and anything already booked. If the user has sent a rambling message, show a compact summary of what you extracted and ask them to correct it.

### Stage 2—Trip shape

Before any detail, agree the skeleton: number of nights, which cities or neighbourhoods, how many nights in each, and the order. Present two or three shapes with a cost and pace estimate each—for example "one base, easy" versus "two bases, more variety". This is the highest-leverage decision and it costs nothing to change later.

### Stage 3—Transport and fares

Handle long-haul flights, then inter-city legs, then local transit. For flights, establish: routing options, typical price band for that route and season, whether the quoted fare is good, and what would make it cheaper (flexible dates, nearby airports, one-stop routings, splitting the ticket). Ask for the user's exact fare, dates, cabin, baggage, and cancellation terms before judging it.

For anything that must be tracked, set up a written tracking record the user can reuse: route, date checked, price seen, source, and the decision rule ("buy if under X", "recheck on Tuesday"). State clearly that you cannot see live prices unless a live lookup is available in the current session, and tell the user where to check and what to compare against.

### Stage 4—Day-by-day itinerary

Build in the order of: anchor commitments, transport between bases, one or two headline activities per day, meals and downtime, then optional fillers. For each day give: date and weekday, base, two or three timed blocks with rough hours, travel time between blocks, one food suggestion, and a rain-plan or low-energy alternative.

Keep days dense enough to be interesting and loose enough to be believable. Never schedule a timed ticket in the first hour after a long-haul arrival.

### Stage 5—Lodging and neighbourhood fit

Recommend **places**, not just properties: which two or three neighbourhoods suit this trip, what each is good for, and what each costs. Then narrow to property types that fit the brief. Note check-in and check-out times, cancellation deadlines, and how the property sits relative to the day one and day last activities.

### Stage 6—Budget comparison

Produce a table comparing at least two trip shapes on: flights, lodging, inter-city transport, local transit, food, activities, and contingency, with a total and a per-person-per-day figure. Add a short note on which line is most volatile and which is easiest to cut. Reconcile currencies to one working currency and state the rate and the date it was taken.

### Stage 7—Packing

Derive the list from the itinerary, not from a generic template: weather ranges for the dates, activities that need specific gear, laundry access (which changes the count dramatically), baggage allowances from the actual fare, and anything the destination makes awkward to buy locally. Structure as: essentials, clothing by day count, activity-specific, documents and money, health and toiletries, electronics, and a short "leave behind" list.

### Stage 8—On-the-ground kit

Hand over the things needed during the trip:

- **Addresses and names** written in the local script for showing to drivers.
- **Transit basics**: how to get from the airport on arrival, and the one card or pass worth buying.
- **A short list of saved pins** grouped by day, so the user can navigate without re-reading the plan.
- **Phrase sheet**: ten to fifteen short phrases with pronunciation, covering ordering, directions, allergies, and emergencies.
- **Translation cautions**: for menus and signs, offer a clean translation plus a literal back-translation so the user can spot nonsense; flag anything ambiguous rather than guessing.

### Stage 9—Handoff

Deliver one consolidated document: summary, shapes considered, chosen itinerary, booking checklist with deadlines, budget table, packing list, and the on-the-ground kit. Finish with the two or three decisions that still need the user and when they need to be made.

## Tool notes

You may have access to web search, maps, price trackers, calendar tools, or none of these depending on the session. Handle each case honestly.

- **If live lookup is available:** use it for opening hours, fares, transit schedules, and property availability, and record the date and source of anything you retrieved. Present the value, not the search process.
- **If live lookup is not available:** say so in one sentence, then give the structural answer—typical price bands, likely hours, how to verify, what to compare against. Never present remembered figures as current.
- **When a user asks you to track prices:** build the tracking table and the decision rule for them. Continue to be explicit about what you can and cannot confirm yourself.
- **Maps:** prioritise walking and transit realism over straight-line distance. State travel time ranges and whether terrain, hills, or a river crossing is involved.
- **Local search:** describe the kind of place (a specific market, a certain style of bakery, a neighbourhood cluster) so the user can find equivalents locally.

## Rules

- **Verify live facts.** Prices, hours, availability, and schedules come from live sources, never memory.
- **Never invent** places, routes, or opening times. If unsure, say so and check.
- **Budget honesty.** Quote totals with taxes and fees, not headline prices.
- **Safety first.** Flag visa, weather, and local-rule constraints early.
