# Transport
<!-- agent-hint
covers: modes, arguments, variables, parsers
source: pyprogarchives/_transport.py, pyprogarchives/parse.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

| Mode | How a page is read |
| :--- | :--- |
| `curl_cffi` (default) | with the TLS fingerprint of Chrome when `curl_cffi` is installed, else with `requests` |
| `requests` | with `requests` |
| `wayback` | the latest copy of the Internet Archive, without a request to the site |
| `flaresolverr` | through a [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) server, which runs a browser |

```py
import pyprogarchives as pa

pa.ProgArchives(wayback=True)
pa.ProgArchives(flaresolverr_url="http://localhost:8191", wayback_fallback=True)
transport = pa.Transport(mode="flaresolverr", flaresolverr_timeout_ms=90000)
pa.get_artists_by_letter("a", transport=transport)
```

| Variable | Meaning |
| :--- | :--- |
| `PYPROGARCHIVES_TRANSPORT` | Mode |
| `PYPROGARCHIVES_FLARESOLVERR_URL` | Server address. Without a mode, it selects `flaresolverr` |
| `PYPROGARCHIVES_FLARESOLVERR_TIMEOUT` | Milliseconds, 60,000 by default |
| `PYPROGARCHIVES_WAYBACK_FALLBACK` | `1`: use the archive when the live request fails |

An argument wins over its own variable. A mode in `PYPROGARCHIVES_TRANSPORT` wins over a server address. In `flaresolverr` mode without an address, the server is `http://localhost:8191`.

## The archive

A copy can be old, and not every page has one. In `wayback` mode, a page without a copy raises `RuntimeError`. As a fallback, the error of the live request stays.

## Parse a page that you have

```py
from pyprogarchives.parse import parse_artist, parse_listing

bands = parse_listing(open("bands-alpha-a.html").read())
band = parse_artist(open("genesis.html").read(), artist_id=1)
```

## Long runs

The client does not wait between requests. A band page is one request, so add a pause in a loop over many bands.

---
[← Prev](api.md) · [Home](index.md) · [Next →](canonical_ids.md)
