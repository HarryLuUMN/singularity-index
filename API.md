# Singularity Index API

[API reference](https://singularity-index.org/api.html) · [Current method](https://singularity-index.org/about.html#method) · [Monthly weights and contributions](https://singularity-index.org/singularity-index-weights.csv)

Send a GET request to a path below under `https://singularity-index.org/api/v1/`. No key required. Responses use JSON by default.

| Request | Result |
| --- | --- |
| [`index?latest=1`](https://singularity-index.org/api/v1/index?latest=1) | Latest monthly index level |
| [`index?from=2020&to=2024-06`](https://singularity-index.org/api/v1/index?from=2020&to=2024-06) | January 2020 through June 2024 |
| [`catalog`](https://singularity-index.org/api/v1/catalog) | Current chart IDs, topics, sections, index groups, units and sources |
| [`series?topic=jobs`](https://singularity-index.org/api/v1/series?topic=jobs) | Jobs and hiring |
| [`series?topic=science`](https://singularity-index.org/api/v1/series?topic=science) | Research and mathematics |
| [`series?id=arxiv_total,gh_global`](https://singularity-index.org/api/v1/series?id=arxiv_total,gh_global) | Two individual series |
| [`series?group=all`](https://singularity-index.org/api/v1/series?group=all) | All 40 index inputs |
| [`series?format=csv`](https://singularity-index.org/api/v1/series?format=csv) | Every public chart in one CSV |

```sh
curl -fL 'https://singularity-index.org/api/v1/series?topic=jobs&from=2020&format=csv' -o jobs.csv
```

Filter `catalog` or `series` by `id` (comma-separated), `topic`, `section` or `group`. Use the exact IDs in the live catalog. Multiple filters must all match. Topics return separate series with their own units. Only charts with a positive `weight` contribute to the index.

For `index` and `series`, `from` and `to` include both endpoints. Use `YYYY` or `YYYY-MM`. Add `latest=1` to get the last reading per series in that range. Any endpoint accepts `format=csv`. Invalid parameters return HTTP 400 and unknown IDs return 404.

## Python

With Python’s built-in `urllib`, identify your app in the `User-Agent` header. Cloudflare can reject the default with [HTTP 403, error 1010](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1010/).

```python
import json
from urllib.request import Request, urlopen

url = "https://singularity-index.org/api/v1/index?latest=1"
request = Request(url, headers={"User-Agent": "IndexReader/1.0"})
with urlopen(request, timeout=20) as response:
    print(json.load(response)["data"][0])
```

## Reading the data

The index returns `data` with monthly levels, active input counts and weights, and percentage change from a year earlier. Chart results contain `series`, each with a `data` array ordered by date. These are the underlying readings before display transformations. The CSV has one row per reading.

Dates use the dashboard’s period keys. Monthly, quarterly and yearly frequencies use `M`, `Q` and `Y`. Calendar quarters and years use their first month. Fiscal quarters marked `fiscal_end` use their last month. A reading can override its series’ unit, frequency or source. Check `status` for estimates, partial readings and earlier comparisons. A value below one in Google Trends is null with status `below 1`.

The API follows the dashboard as sources update. A revision can change earlier values. Save a copy to reproduce a result later.
