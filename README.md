<p align="center">
  <a href="https://scrapfly.io/docs/scrape-api/getting-started"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Expedia Scraper for Python. Hotel and flight search." width="100%">
  </picture></a>
</p>

# Expedia Scraper for Python

Use `scrape_flight_search` for a route or `scrape_hotel_search` for accommodation. Each search can run on its own.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/docs/scrape-api/getting-started) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/expedia-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [expedia.py](expedia.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flight_search` | `origin`, `destination`, `departure_date` | `return_date`, `adults`, `cabin_class`, `max_pages` |
| `scrape_hotel_search` | `destination`, `check_in`, `check_out` | `adults`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flight_search '{"origin": "ORIGIN", "destination": "DESTINATION", "departure_date": "DEPARTURE_DATE", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_flight_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "origin": {"type": "string"},
      "destination": {"type": "string"},
      "airline": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "departure_time": {"type": ["string", "null"]},
      "arrival_time": {"type": ["string", "null"]},
      "duration": {"type": ["string", "null"]},
      "stops": {"type": ["string", "null"]},
      "cabin_class": {"type": "string"},
      "captured_at": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_hotel_search</code> · hotel_id, name, url, nightly_price</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "hotel_id": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "nightly_price": {"type": ["string", "null"]},
      "total_price": {"type": ["string", "null"]},
      "star_rating": {"type": ["number", "null"]},
      "review_score": {"type": ["number", "null"]},
      "review_count": {"type": ["integer", "null"]},
      "location": {"type": ["string", "null"]},
      "market_country": {"type": ["string", "null"]},
      "captured_at": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/expedia-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · The [collection license](LICENSE) is NPOSL-3.0. The source [package metadata](pyproject.toml) lists MIT. This example only installs dependencies.
