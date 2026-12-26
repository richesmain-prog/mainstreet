# MainStreet — Missing Business Map

A single-file retail gap analyzer. Part of the `Main*` family (MainLand = land,
MainLine = underground utilities, **MainStreet = retail**).

Open `index.html` — no build, no dependencies, works offline.
Live: https://richesmain-prog.github.io/mainstreet/

## What it does

Finds businesses a trade area is **missing** by comparing local consumer demand against
the supply already there. **Population drives everything** — change it and every number moves.

```
households = population ÷ people-per-household      (default 2.34)
demand = households × per-household spend in the category × income index
supply = number of existing stores × average store revenue
gap    = demand − supply        # positive = underserved
```

- **income index** = trade-area median household income ÷ US median (1.0 = average).
- Categories ranked by gap, largest first. Positive gap = a missing business.

## The method (decoded from an Instagram reel)

Source reel: *"ChatGPT just simulated an entire city's population…"* — Net Operating
Intelligence (`noi.cre`), Dec 2026. It sells a "free ChatGPT toolkit" behind a
`Comment MAP` funnel — there is no file. The real content is the on-screen method card:

> **DATA SOURCES:** Census · Spending · Businesses
> **CHATGPT PROMPTS:** 1 GATHER · 2 SIMULATE · 3 RANK

This is **retail gap analysis**. No AI "simulating residents" is needed — it is public
data and one subtraction.

### Where the data comes from (live)

| Layer | Source |
|---|---|
| Census (population, households, income) | ACS 5-year via Census Reporter API (keyless) |
| Spending by category | BLS Consumer Expenditure Survey 2023 ($ per household) |
| Existing businesses | OpenStreetMap Overpass API (counts by tag/category) |
| Vacant space | County assessor GIS + a listings site |

## Sample run (built into the page)

S 6th Ave & E 22nd St, Tucson AZ — 2.4 km ring: 17,750 people, 7,581 households,
median income $55,614 (index 0.68).

| Category | Gap $/yr | Verdict |
|---|---:|---|
| Grocery | −93,726,978 | saturated |
| Dining | −50,480,027 | saturated |
| Coffee | −4,333,939 | saturated |
| Gym | −363,313 | at par |
| **Pharmacy** | **+3,956,460** | underrepresented |
| **Hardware** | **+1,739,416** | underrepresented |

The corner is busy and **food-saturated** (5 supermarkets, 59 eating places); the real
gaps are pharmacy and hardware.

## Honesty labels

- **Sourced:** population, households, income (ACS); store counts (OpenStreetMap);
  grocery + dining spend (BLS CEX 2023 — food at home $6,053, food away $3,933 per household).
- **Assumed:** the coffee / gym / pharmacy / hardware spend split and every average-store
  revenue figure (industry benchmark). Gap dollars are **estimates**; the ranking is the
  usable part.

Screen, not a study. Not legal, survey, or investment advice.
