# Priceline API

Real-time access to Priceline travel data: hotel search with room-level pricing
and availability, hotel reviews, flight search for one-way and round trips, and
car rental search across hundreds of providers. Clean JSON over a normal REST
API, so there is no scraping, no proxy rotation, and no HTML parsing to maintain.

Built and maintained by [Happy Endpoint](https://happyendpoint.com). Not
affiliated with, endorsed by, or connected to Priceline.

- Subscribe on RapidAPI: https://rapidapi.com/happyendpoint/api/priceline-api-pro
- Product page: https://happyendpoint.com/library/priceline-pro
- Hosted docs: https://happyendpointhq.github.io/priceline-api/
- Postman documentation: https://documenter.getpostman.com/view/56555678/2sBYHaMcBJ
- Postman collection (fork and run): https://www.postman.com/happyendpoints-team/priceline-api

---

## What you get

- Location autocomplete for cities, airports, hotels, and attractions
- Hotel search filtered by dates, occupancy, star rating, amenities, and rate
  options such as free cancellation
- Hotel detail records including photos, policies, and amenities
- Room-level pricing and availability with cancellation policies
- Hotel reviews
- Flight search, one-way and round trip, with cabin class and baggage attributes
- Car rental search by location, date, and time window

---

## Getting started

### 1. Get an API key

Subscribe on RapidAPI. There is a free tier:
https://rapidapi.com/happyendpoint/api/priceline-api-pro

### 2. Find a location ID

Hotel search takes a location ID rather than a city name, so this is the first
call you make.

```bash
curl "https://priceline-api-pro.p.rapidapi.com/auto-complete-location?query=new%20york" \
  -H "x-rapidapi-host: priceline-api-pro.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

### 3. Search hotels

```bash
curl "https://priceline-api-pro.p.rapidapi.com/hotels-search?locationID=3000016152&date_checkin=03-05-2026&date_checkout=03-07-2026&adult_person_count=2&room_count=1&currency=USD&sort_order=HDR" \
  -H "x-rapidapi-host: priceline-api-pro.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

### Python

```python
import os

import requests

HOST = "priceline-api-pro.p.rapidapi.com"
HEADERS = {
    "x-rapidapi-host": HOST,
    "x-rapidapi-key": os.environ["RAPIDAPI_KEY"],
}


def get(path, **params):
    r = requests.get(
        f"https://{HOST}{path}",
        params={k: v for k, v in params.items() if v is not None},
        headers=HEADERS,
        timeout=30,
    )
    r.raise_for_status()
    return r.json()


locations = get("/auto-complete-location", query="new york")

hotels = get(
    "/hotels-search",
    locationID="3000016152",
    date_checkin="03-05-2026",     # MM-DD-YYYY
    date_checkout="03-07-2026",
    adult_person_count=2,
    room_count=1,
    currency="USD",
    sort_order="HDR",
)
```

### JavaScript

```javascript
const HOST = 'priceline-api-pro.p.rapidapi.com';

async function get(path, params = {}) {
  const url = new URL(`https://${HOST}${path}`);
  for (const [k, v] of Object.entries(params)) {
    if (v != null) url.searchParams.set(k, v);
  }

  const res = await fetch(url, {
    headers: {
      'x-rapidapi-host': HOST,
      'x-rapidapi-key': process.env.RAPIDAPI_KEY,
    },
  });
  if (!res.ok) throw new Error(`Priceline API ${res.status}`);
  return res.json();
}

const hotels = await get('/hotels-search', {
  locationID: '3000016152',
  date_checkin: '03-05-2026',
  date_checkout: '03-07-2026',
  adult_person_count: 2,
  currency: 'USD',
});
```

---

## Endpoints

Base URL: `https://priceline-api-pro.p.rapidapi.com`

### Locations

| Endpoint | Returns |
|---|---|
| `GET /auto-complete-location` | Location suggestions. Returns the IDs hotel search needs |
| `GET /advance-auto-complete-location` | Location suggestions with finer control over result types |

### Hotels

| Endpoint | Returns |
|---|---|
| `GET /hotels-search` | Hotels matching dates, occupancy, and filters |
| `GET /hotel-details` | Full record for one hotel |
| `GET /hotel-room-and-price-details` | Room types with prices, rates, and cancellation policies |
| `GET /hotel-reviews-by-hotelid` | Guest reviews for one hotel |

### Flights

| Endpoint | Returns |
|---|---|
| `GET /search-flights` | Flight search, one-way or round trip |
| `GET /round-trip-search-flights` | Round trip search |

### Cars

| Endpoint | Returns |
|---|---|
| `GET /search-rental-car` | Rental cars by pickup and dropoff location and time |

### Service

| Endpoint | Returns |
|---|---|
| `GET /status` | Service health |

---

## Parameter notes

Worth reading before your first search, because the formats are not uniform
across the API.

**Hotel dates use `MM-DD-YYYY`.** So `date_checkin=03-05-2026` means 5 March
2026. Car rental dates use `YYYY-MM-DD` instead, so do not assume one format
throughout.

**Multi-value filters are comma separated.** For example
`star_ratings=3,3.5,4,4.5,5` or `rate_option=FREE_CANCELLATION,PAY_LATER`.

**Car pickup locations accept coordinates or an airport code.** Either
`pick_up_location=40.758867,-73.984877` or `pick_up_location=JFK` works.

**Hotel search needs a `locationID` from autocomplete**, not a city name.

---

## No-code scrapers on Apify

Prefer a form to code? We publish a Priceline scraper on the Apify Store. Fill in the input, run it once or on a schedule, and export the results as JSON, CSV or Excel. Runs are billed to your own Apify account. For live data inside an app, use this API.

| Actor | What it collects |
|---|---|
| [Priceline Hotels Scraper](https://apify.com/happyendpoint/priceline-hotels-scraper) | Priceline hotel scraper & API: extract real-time hotel prices, room rates, availability, star and guest ratings, amenities, photos and verified reviews for any city and dates. Hotel price monitoring and travel/OTA data. No proxies or location IDs needed. Export CSV, Excel. Booking.com alternative. |

How the actors, this API and our datasets compare: [Priceline scraper guide](https://happyendpoint.com/priceline-scraper?utm_source=github&utm_medium=readme&utm_campaign=priceline-api). All 59 of our actors, for 27 platforms: [happyendpoint-apify-actors](https://github.com/happyendpointhq/happyendpoint-apify-actors).

---

## Using this API from Claude, Cursor, or another MCP client

RapidAPI hosts an MCP server, so you can query this API from an AI assistant
without writing any code:

```json
{
  "mcpServers": {
    "Priceline Travel": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.rapidapi.com",
        "--header",
        "x-api-host: priceline-api-pro.p.rapidapi.com",
        "--header",
        "x-api-key: YOUR_RAPIDAPI_KEY"
      ]
    }
  }
}
```

| Client | Config path |
|---|---|
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| Claude Code | `.mcp.json` in your project root |

---

## What people build with this

- Hotel and flight comparison sites
- Travel booking platforms and metasearch
- Corporate travel dashboards
- Price monitoring and fare alert tools
- Travel affiliate content with live pricing
- Itinerary planners combining hotels, flights, and cars

---

## FAQ

### Does Priceline have an official public API?

Priceline runs partner integrations, but there is no open self-serve API for
general developers. This API is built and maintained by Happy Endpoint and is not
affiliated with Priceline.

### Is there a free tier?

Yes. RapidAPI hosts a free plan with a monthly request quota, enough to prototype
against.

### Why does my hotel search return nothing?

Two usual causes. Hotel dates are `MM-DD-YYYY`, not `YYYY-MM-DD`, and
`locationID` has to come from `/auto-complete-location` rather than being a city
name.

### Can I get room-level prices, not just a nightly rate?

Yes. `/hotel-room-and-price-details` returns individual room types with their
prices, rate options, and cancellation policies.

### Can I filter by free cancellation?

Yes. Pass `rate_option=FREE_CANCELLATION`, optionally combined with `PAY_LATER`
as a comma separated list.

### Do you cover other travel platforms?

VRBO is in the catalogue. See
[happyendpoint.com/library](https://happyendpoint.com/library).

---

## Related repos

- [happyendpoint-apify-actors](https://github.com/happyendpointhq/happyendpoint-apify-actors) - a no-code Priceline hotels scraper on Apify, and 58 more for other platforms
- [noon-api](https://github.com/happyendpointhq/noon-api) - Noon product prices, Buy Box sellers and offers in the Gulf
- [sephora-api](https://github.com/happyendpointhq/sephora-api) - beauty product data
- [ikea-api](https://github.com/happyendpointhq/ikea-api) - IKEA product, category, and store data
- [bayut-api-python-examples](https://github.com/happyendpointhq/bayut-api-python-examples) - runnable Python patterns that transfer to this API
- [bayut-api-postman-collection](https://github.com/happyendpointhq/bayut-api-postman-collection) - our Postman collection format

---

## About Happy Endpoint

[Happy Endpoint](https://happyendpoint.com) builds and maintains real-time data
APIs for property portals, retailers, and marketplaces. All APIs are available on
RapidAPI with a free tier.

- Catalogue: [happyendpoint.com/library](https://happyendpoint.com/library)
- Datasets: [happyendpoint.com/datasets](https://happyendpoint.com/datasets)
- Documentation: [docs.happyendpoint.com](https://docs.happyendpoint.com)
- Contact: hello@happyendpoint.com

## Licence

MIT. See [LICENSE](LICENSE).
