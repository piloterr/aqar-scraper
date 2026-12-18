<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Aqar Scraper API by Piloterr – scrape Aqar data as JSON" width="100%"></a>
</p>

# Aqar Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Aqar Scraper API** lets you extract public data from Aqar as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Aqar Property API** — Read one Aqar property, with price, place, text, photos, and the advertiser.
- **Aqar Search API** — List Aqar homes and shops in Saudi Arabia, with price, place, size, and a short text.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Aqar Property API](#aqar-property-api) | `/v2/aqar/property` | 100 | Read one Aqar property, with price, place, text, photos, and the advertiser. |
| [Aqar Search API](#aqar-search-api) | `/v2/aqar/search` | 100 | List Aqar homes and shops in Saudi Arabia, with price, place, size, and a short text. |

## Table of contents

- [How it works](#how-it-works)
- [Aqar Property API](#aqar-property-api)
- [Aqar Search API](#aqar-search-api)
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

## Aqar Property API

Read one Aqar property, with price, place, text, photos, and the advertiser.

`GET | POST https://api.piloterr.com/v2/aqar/property` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Aqar property URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/aqar/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://sa.aqar.fm/\u0645\u0633\u062a\u0648\u062f\u0639-\u0644\u0644\u0625\u064a\u062c\u0627\u0631/\u0627\u0644\u0631\u064a\u0627\u0636/\u0634\u0631\u0642-\u0627\u0644\u0631\u064a\u0627\u0636/\u062d\u064a-\u0627\u0644\u0646\u0638\u064a\u0645/\u062d\u064a-\u0627\u0644\u0646\u0638\u064a\u0645-\u0645\u062f\u064a\u0646\u0629-\u0627\u0644\u0631\u064a\u0627\u0636-\u0645\u0646\u0637\u0642\u0629-\u0627\u0644\u0631\u064a\u0627\u0636-7003945",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AqarProperty = {
  id?: string;
  url?: string;
  area?: string;
  name?: string;
  image?: string;
  price?: number;
  views?: number;
  images?: string[];
  area_sqm?: number;
  bedrooms?: unknown;
  category?: string;
  features?: string[];
  location?: string;
  bathrooms?: unknown;
  posted_at?: string;
  attributes?: {
    name?: string;
    value?: string;
  }[];
  description?: string;
  seller_name?: string;
  living_rooms?: unknown;
  price_display?: string;
  updated_label?: string;
  seller_company?: string;
};

const params = new URLSearchParams({
  "query": "https://sa.aqar.fm/\u0645\u0633\u062a\u0648\u062f\u0639-\u0644\u0644\u0625\u064a\u062c\u0627\u0631/\u0627\u0644\u0631\u064a\u0627\u0636/\u0634\u0631\u0642-\u0627\u0644\u0631\u064a\u0627\u0636/\u062d\u064a-\u0627\u0644\u0646\u0638\u064a\u0645/\u062d\u064a-\u0627\u0644\u0646\u0638\u064a\u0645-\u0645\u062f\u064a\u0646\u0629-\u0627\u0644\u0631\u064a\u0627\u0636-\u0645\u0646\u0637\u0642\u0629-\u0627\u0644\u0631\u064a\u0627\u0636-7003945",
});

const response = await fetch(`https://api.piloterr.com/v2/aqar/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AqarProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/aqar/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://sa.aqar.fm/مستودع-للإيجار/الرياض/شرق-الرياض/حي-النظيم/حي-النظيم-مدينة-الرياض-منطقة-الرياض-7003945"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "7003945",
  "url": "https://sa.aqar.fm/مستودع-للإيجار/الرياض/شرق-الرياض/حي-النظيم/حي-النظيم-مدينة-الرياض-منطقة-الرياض-7003945",
  "area": "287 م²",
  "name": "مستودع للإيجار في حي النظيم, مدينة الرياض, منطقة الرياض",
  "image": "https://images.aqar.fm/webp/750x0/props/023881907_1797331365418.jpg",
  "price": 115000,
  "views": 239,
  "images": [
    "https://images.aqar.fm/webp/750x0/props/023881907_1797331365418.jpg",
    "https://images.aqar.fm/webp/750x0/props/023881902_1797331365407.jpg"
  ],
  "area_sqm": 287,
  "bedrooms": null,
  "category": "مستودع للإيجار",
  "features": [
    "توفر الكهرباء"
  ],
  "location": "حي النظيم، شرق الرياض، الرياض",
  "bathrooms": null,
  "posted_at": "2026-12-14",
  "attributes": [
    {
      "name": "عرض الشارع",
      "value": "20 م"
    },
    {
      "name": "عمر العقار",
      "value": "جديد"
    }
  ],
  "description": "مستودع للايجار\nفي شرق الرياض حي النظيم\nالمساحة الأجمالية : 510\nالمساحة الصافية : 287",
  "seller_name": "example",
  "living_rooms": null,
  "price_display": "115,000 ريال / سنوي",
  "updated_label": "منذ دقيقتان",
  "seller_company": "مؤسسة هشام الغيث العقارية"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `area` | string |  |
| `name` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `views` | integer |  |
| `images` | string[] |  |
| `area_sqm` | integer |  |
| `bedrooms` | null |  |
| `category` | string |  |
| `features` | string[] |  |
| `location` | string |  |
| `bathrooms` | null |  |
| `posted_at` | string |  |
| `attributes[]` | object[] |  |
| `attributes[].name` | string |  |
| `attributes[].value` | string |  |
| `description` | string |  |
| `seller_name` | string |  |
| `living_rooms` | null |  |
| `price_display` | string |  |
| `updated_label` | string |  |
| `seller_company` | string |  |

## Aqar Search API

List Aqar homes and shops in Saudi Arabia, with price, place, size, and a short text.

`GET | POST https://api.piloterr.com/v2/aqar/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or an Aqar listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/aqar/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://sa.aqar.fm/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AqarSearch = {
  results?: {
    id?: string;
    url?: string;
    area?: string;
    name?: string;
    image?: string;
    price?: number;
    area_sqm?: number;
    bedrooms?: unknown;
    category?: string;
    location?: string;
    bathrooms?: unknown;
    description?: string;
    living_rooms?: unknown;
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
  "query": "https://sa.aqar.fm/",
});

const response = await fetch(`https://api.piloterr.com/v2/aqar/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AqarSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/aqar/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://sa.aqar.fm/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "7003945",
      "url": "https://sa.aqar.fm/مستودع-للإيجار/الرياض/شرق-الرياض/حي-النظيم/حي-النظيم-مدينة-الرياض-منطقة-الرياض-7003945",
      "area": "287م²",
      "name": "مستودع للإيجار في حي النظيم, مدينة الرياض, منطقة الرياض",
      "image": "https://images.aqar.fm/webp/750x0/props/023881907_1797331365418.jpg",
      "price": 115000,
      "area_sqm": 287,
      "bedrooms": null,
      "category": "مستودع للإيجار",
      "location": "حي النظيم, الرياض",
      "bathrooms": null,
      "description": "مستودع للايجار\nفي شرق الرياض حي النظيم\nالمساحة الأجمالية : 510\nالمساحة الصافية : 287",
      "living_rooms": null,
      "price_display": "115,000 ريال / سنوي"
    }
  ],
  "pagination": {
    "next": "https://sa.aqar.fm/عقارات/2",
    "page": 1,
    "per_page": 20,
    "total_pages": 9190,
    "total_results": 183798
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].area` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].area_sqm` | integer |  |
| `results[].bedrooms` | null |  |
| `results[].category` | string |  |
| `results[].location` | string |  |
| `results[].bathrooms` | null |  |
| `results[].description` | string |  |
| `results[].living_rooms` | null |  |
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
- **One API key, hundreds of sources** — Aqar plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Aqar?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/aqar/property` **100**, `/v2/aqar/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Aqar API return?

Each endpoint returns structured JSON: **Aqar Property** — `id`, `url`, `area`, `name`, `image`, `price`; **Aqar Search** — `results[]`, `results[].id`, `results[].url`, `results[].area`, `results[].name`, `results[].image`.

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

- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
- [AutoTrader.ca Scraper API](https://github.com/piloterr/autotraderca-scraper)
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

<sub>Aqar is a trademark of its respective owner. This repository is not affiliated with or endorsed by Aqar. Examples are released under the MIT license.</sub>
