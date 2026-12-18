<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Realt.by Scraper API by Piloterr – scrape Realt.by data as JSON" width="100%"></a>
</p>

# Realt.by Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Realt.by Scraper API** lets you extract public data from Realt.by as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Realt.by Property API** — Read one Realt.by apartment, including its price, address, description, photos, and seller.
- **Realt.by Search API** — List Realt.by apartments for sale, with price, rooms, area, and location.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Realt.by Property API](#realtby-property-api) | `/v2/realtby/property` | 100 | Read one Realt.by apartment, including its price, address, description, photos, and seller. |
| [Realt.by Search API](#realtby-search-api) | `/v2/realtby/search` | 100 | List Realt.by apartments for sale, with price, rooms, area, and location. |

## Table of contents

- [How it works](#how-it-works)
- [Realt.by Property API](#realtby-property-api)
- [Realt.by Search API](#realtby-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Realt.by Property API

Read one Realt.by apartment, including its price, address, description, photos, and seller.

`GET | POST https://api.piloterr.com/v2/realtby/property` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Apartment URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/realtby/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://realt.by/sale-flats/object/4283559/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RealtByProperty = {
  id?: string;
  url?: string;
  name?: string;
  floor?: number;
  image?: string;
  metro?: string;
  price?: number;
  rooms?: number;
  images?: string[];
  area_m2?: number;
  storeys?: number;
  currency?: string;
  latitude?: number;
  location?: string;
  listed_at?: string;
  longitude?: number;
  posted_at?: string;
  attributes?: {
    name?: string;
    value?: string;
  }[];
  year_built?: number;
  description?: string;
  seller_name?: string;
  price_per_m2?: unknown;
  seller_phone?: string;
  price_display?: string;
  area_living_m2?: number;
};

const params = new URLSearchParams({
  "query": "https://realt.by/sale-flats/object/4283559/",
});

const response = await fetch(`https://api.piloterr.com/v2/realtby/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RealtByProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/realtby/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://realt.by/sale-flats/object/4283559/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "4283559",
  "url": "https://realt.by/sale-flats/object/4283559/",
  "name": "Продаётся квартира в престижном и тихом квартале прямо у Ботанического сада и Парка Челюскинцев. Это редкая возможность создать интерьер …",
  "floor": 16,
  "image": "https://cdn.realt.by/img/47/d062a12e-e803-11f1-972f-0242ac120002",
  "metro": "Московская",
  "price": 420000,
  "rooms": 1,
  "images": [
    "https://cdn.realt.by/img/47/d062a12e-e803-11f1-972f-0242ac120002"
  ],
  "area_m2": 45.9,
  "storeys": 25,
  "currency": "BYN",
  "latitude": 53.9246,
  "location": "Минск Макаенка ул. 12 Г",
  "listed_at": "2026-11-24",
  "longitude": 27.6251,
  "posted_at": "2026-12-16",
  "attributes": [
    {
      "name": "Состояние",
      "value": "без отделки"
    },
    {
      "name": "Балкон",
      "value": "Лоджия"
    }
  ],
  "year_built": 2021,
  "description": "Продаётся квартира в престижном и тихом квартале прямо у Ботанического сада и Парка Челюскинцев. Это редкая возможность создать интерьер …",
  "seller_name": "example",
  "price_per_m2": null,
  "seller_phone": "375255001717",
  "price_display": "420 000 BYN",
  "area_living_m2": 39.9
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `name` | string |  |
| `floor` | integer |  |
| `image` | string |  |
| `metro` | string |  |
| `price` | integer |  |
| `rooms` | integer |  |
| `images` | string[] |  |
| `area_m2` | number |  |
| `storeys` | integer |  |
| `currency` | string |  |
| `latitude` | number |  |
| `location` | string |  |
| `listed_at` | string |  |
| `longitude` | number |  |
| `posted_at` | string |  |
| `attributes[]` | object[] |  |
| `attributes[].name` | string |  |
| `attributes[].value` | string |  |
| `year_built` | integer |  |
| `description` | string |  |
| `seller_name` | string |  |
| `price_per_m2` | null |  |
| `seller_phone` | string |  |

## Realt.by Search API

List Realt.by apartments for sale, with price, rooms, area, and location.

`GET | POST https://api.piloterr.com/v2/realtby/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a Realt.by listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/realtby/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://realt.by/sale/flats/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RealtBySearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    floor?: number;
    image?: string;
    metro?: unknown;
    price?: number;
    rooms?: number;
    area_m2?: number;
    storeys?: number;
    currency?: string;
    location?: string;
    posted_at?: string;
    seller_name?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://realt.by/sale/flats/",
});

const response = await fetch(`https://api.piloterr.com/v2/realtby/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RealtBySearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/realtby/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://realt.by/sale/flats/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "4180198",
      "url": "https://realt.by/sale-flats/object/4180198/",
      "name": "Квартира 52 м² в ЖК «Вершина»",
      "floor": 1,
      "image": "https://cdn.realt.by/img/55/cc42facc-7ecb-11f1-9598-0242ac120002",
      "metro": null,
      "price": 114400,
      "rooms": 1,
      "area_m2": 52,
      "storeys": 11,
      "currency": "USD",
      "location": "Минск Лосика ул. 47",
      "posted_at": "2026-11-20",
      "seller_name": "example",
      "price_display": "114 400 USD"
    }
  ],
  "pagination": {
    "next": "https://realt.by/sale/flats/?page=2",
    "page": 1,
    "per_page": 360,
    "total_pages": 190,
    "total_results": 6012
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].floor` | integer |  |
| `results[].image` | string |  |
| `results[].metro` | null |  |
| `results[].price` | integer |  |
| `results[].rooms` | integer |  |
| `results[].area_m2` | integer |  |
| `results[].storeys` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].posted_at` | string |  |
| `results[].seller_name` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Property | Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Realt.by plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Realt.by?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/realtby/property` **100**, `/v2/realtby/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Realt.by API return?

Each endpoint returns structured JSON: **Realt.by Property** — `id`, `url`, `name`, `floor`, `image`, `metro`; **Realt.by Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].floor`, `results[].image`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Realt.by is a trademark of its respective owner. This repository is not affiliated with or endorsed by Realt.by. Examples are released under the MIT license.</sub>
