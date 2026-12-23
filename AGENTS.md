# AGENTS.md

pyprogarchives reads the band list and band pages of Prog Archives.

| Path | Content |
| :--- | :--- |
| `pyprogarchives/_transport.py` | How a page is read |
| `pyprogarchives/parse.py` | HTML parsers |
| `pyprogarchives/artists.py` | Calls and client |
| `pyprogarchives/types.py` | Models |
| `pyprogarchives/dataset.py` | Rows |
| `tests/fixtures/` | Saved pages |

Setup and tests:

```bash
uv venv
uv pip install --prerelease=allow -e ".[test]"
.venv/bin/pytest -m "not live"
```

Rules:

- Never edit `pyprogarchives/version.py`.
- Test a parser with a saved page, without a request.
