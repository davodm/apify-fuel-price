# UK Fuel Price Averages (Petrol & Diesel)

Get the **current UK national average price of unleaded petrol and diesel** as one small, clean JSON record. Prices are in **GBP per litre**, with the upstream "last updated" timestamp. No browser, no proxies, no API key. A typical run finishes in a few seconds.

Use it to feed dashboards, trigger price alerts, track fuel cost in logistics or fleet tools, or give an AI agent a live fuel-price lookup.

## What does this Actor do?

- Reads the UK national average **unleaded petrol** and **diesel** prices from public pages published by [PetrolPrices.co.uk](https://petrolprices.co.uk/uk-fuel-prices-live.php).
- Falls back automatically to the public data feed behind [PetrolPrices.com](https://www.petrolprices.com/latest-fuel-price-data-across-the-uk/) if the primary page fails or changes.
- Converts the source's pence per litre to **pounds per litre**, so values are never ambiguous.
- Caches the result for **1 hour**, so repeated runs are fast and don't hit the source needlessly.
- Writes exactly **one item** to the default dataset. Export it as JSON, CSV, Excel, or read it through the Apify API.

Only the United Kingdom (`uk`) is supported today. The output format already includes `currency` and `volumeUnit`, so more countries can be added without breaking existing integrations.

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `country` | string | yes | Country code. Only `uk` is supported. Case-insensitive (`uk`, `UK`, `Uk`). Default: `uk`. |

Example input:

```json
{ "country": "uk" }
```

## Output

One record per successful run, in the default dataset:

```json
{
  "country": "uk",
  "petrol": 1.475,
  "diesel": 1.793,
  "currency": "GBP",
  "volumeUnit": "litre",
  "lastUpdate": "2026-12-26T15:13:00Z"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `country` | string | Lowercase country code (`uk`). |
| `petrol` | number | National average unleaded price, in the **major unit** of `currency` per `volumeUnit` (pounds per litre, not pence). |
| `diesel` | number | National average diesel price, same unit as `petrol`. |
| `currency` | string | ISO 4217 currency code (`GBP`). |
| `volumeUnit` | string | Volume the price refers to (`litre`). |
| `lastUpdate` | string | ISO 8601 UTC time the source data was last updated. If the source doesn't state one, the fetch time is used. |

The same record is also saved to the key-value store under the key `OUTPUT`.

**Errors:** if the country is unsupported or both sources fail, the dataset gets one item with `error` (`unsupported_country` or `upstream_failed`), `message`, and `country`, and the run is marked as failed.

## How to use it

1. Open the Actor in [Apify Console](https://console.apify.com/) and click **Start**. The default input already works.
2. Open the **Output** tab, or download the dataset in your preferred format.
3. To get fresh prices on a schedule, add a [Schedule](https://docs.apify.com/platform/schedules) (for example hourly or daily). Data changes slowly, so more than once per hour has no benefit because of the cache.

### Call it from code

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("davod/apify-fuel-price").call(run_input={"country": "uk"})
item = client.dataset(run["defaultDatasetId"]).list_items().items[0]
print(item["petrol"], item["diesel"], item["currency"], "per", item["volumeUnit"])
```

Other options: the [Apify API](https://docs.apify.com/api/v2), [integrations](https://docs.apify.com/platform/integrations) (Zapier, Make, n8n, Google Sheets, webhooks), and the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) for AI agents.

## FAQ

**How much does it cost?**
The Actor is lightweight (128 MB, no browser), so each run uses a very small amount of platform usage. It is covered by the free monthly Apify credits.

**Is the price per litre in pounds or pence?**
Pounds. `1.475` means £1.475 per litre (147.5p). The source quotes pence; the Actor converts it.

**How fresh is the data?**
Results are cached for 1 hour. `lastUpdate` shows when the upstream source last refreshed.

**Are these prices for a single station or region?**
No. They are UK-wide national averages, not station-level prices.

**Which countries are supported?**
Only the UK for now. The output includes `currency` and `volumeUnit` so other countries can be added without changing the format.

**Is it legal to use this data?**
The Actor reads publicly available pages. You are responsible for complying with the source websites' terms of use and applicable law. Averages can change or be revised at any time. This Actor is not affiliated with PetrolPrices.co.uk or PetrolPrices.com.

**Something broke or I need another country.**
Open an issue in the Actor's **Issues** tab in Apify Console.

## Local development

Requires Python 3.11+ (Apify SDK 4.x).

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
mkdir -p storage/key_value_stores/default
echo '{ "country": "uk" }' > storage/key_value_stores/default/INPUT.json
python -m src.main          # or: apify run --purge
pytest -v -m "not integration"   # offline tests; drop the marker to include live HTTP tests
```

Results are written to `storage/datasets/default/`.

## License

[MIT](LICENSE)
