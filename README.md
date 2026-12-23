# pyprogarchives
<!-- agent-hint
covers: what the package does, install, one example, links
source: pyprogarchives/__init__.py, pyprogarchives/artists.py, pyproject.toml
generated: no
verify: python ../.github/scripts/check_examples.py
see: docs/index.md
-->

pyprogarchives reads [Prog Archives](https://www.progarchives.com), a catalogue of progressive rock bands. It gives the band list from A to Z and for `0` (digits and symbols), a search by name, and the page of a band with its biography and rated albums.

## Install

Python 3.11 or later. The package is not on PyPI.

```bash
git clone https://github.com/LeMetadatarr/pyprogarchives
cd pyprogarchives
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow ".[stealth]"
```

The extra `stealth` adds `curl_cffi`. The site is behind Cloudflare, which refuses many requests without it.

## Use

This code sends requests to Prog Archives.

```py
import pyprogarchives as pa

band = pa.search_artists("genesis")[0]
for album in pa.fetch_artist(band.artist_id).albums:
    print(album.year, album.avg_rating, album.title)
```

## Without the network

A transport of your own gives the page. This page is made up.

```python
import pyprogarchives as pa

PAGE = ('<div class="grid-container">'
        '<div class="grid-item"><a href="artist.asp?id=7">MADE UP BAND, THE</a></div>'
        '<div class="grid-item">Symphonic Prog</div>'
        '<div class="grid-item">Portugal</div></div>')


class MadeUp(pa.Transport):
    def get_html(self, path, **params):
        return PAGE


band = pa.get_artists_by_letter("m", transport=MadeUp())[0]
print(band.display_name, "/", band.genre, "/", band.country)
print(band.to_external_ids_dict()["progarchives_url"])
```

```text
THE MADE UP BAND / Symphonic Prog / Portugal
https://www.progarchives.com/artist.asp?id=7
```

## Documentation

| Page | Content |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Quickstart](docs/quickstart.md) | Browse, search, fetch |
| [Reference](docs/api.md) | Functions and models |
| [Transport](docs/advanced.md) | Modes, errors, parsers |
| [Ids](docs/canonical_ids.md) | Ids for other systems |
| [Dataset](docs/dataset.md) | Rows and JSON Lines |

[`examples/`](examples/) has numbered scripts.

## Terms

You are responsible for the terms of Prog Archives.

## Licence

Apache-2.0.
