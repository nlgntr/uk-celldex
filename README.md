# uk-celldex

Community-maintained UK mobile cell dataset in [btsearch](https://github.com/btsearch/android) **CellDex (`celldex 1`)** format.

> **Status:** Early bootstrap repository. It starts with a single neutral landmark seed (`SW1A` / Trafalgar Square) so contributors can add verified UK regions over time via Pull Request.

## Downloads

Every push to `main` validates all files under `data/` and publishes merged, deduplicated `.cdx` builds to the rolling **`latest`** GitHub Release:

| File | Operator (PLMN) |
| --- | --- |
| `uk-all.cdx` | All UK networks merged |
| `uk-23410-o2.cdx` | O₂ UK (`23410`) |
| `uk-23415-vodafone.cdx` | Vodafone UK (`23415`) |
| `uk-23420-three.cdx` | Three UK (`23420`) |
| `uk-23430-ee.cdx` | EE (`23430` / `23433`) |

Download them from the **Releases → Latest** tab of this repository.

## Repository Layout

Source files are split by operator PLMN and UK postcode area (1–2 letters) so pull requests stay small and easy to review:

```text
data/
  README.md
  23410/          # O₂ UK
    SW.cdx        # Minimal neutral seed (Trafalgar Square)
  23415/          # Vodafone UK
  23420/          # Three UK
  23430/          # EE (23430 and legacy 23433)
```

## Validate & Merge Locally

Requires [`uv`](https://docs.astral.sh/uv/) (zero manual installation needed):

```bash
# Validate every .cdx file recursively with strict UK band/coordinate/PLMN checks
uvx "cellmapping-tools>=0.2.2" validate --strict-uk --uk-only data/

# Split a combined multi-network btsearch .cdx export into data/<plmn>/<AREA>.cdx
uvx "cellmapping-tools>=0.2.3" split my-export.cdx --output-dir data/ --confirmed-only --uk-only --dry-run

# Build a merged uk-all.cdx locally
uvx "cellmapping-tools>=0.2.2" merge data/ --output dist/uk-all.cdx
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request — in particular:

- **Do not submit CellMapper-scraped data** or unverified bulk dumps.
- Keep labels neutral (road/landmark names only, no personal info).
- Run `validate --strict-uk --uk-only data/` before opening your PR.

## Attribution & License

- Dataset licensed under the **Open Database License (ODbL) v1.0** — see [LICENSE](LICENSE).
- The CellDex (`.cdx`) file format was designed by **[btsearch](https://github.com/btsearch/android)**.
- Optional reverse-geocoded site labels may include [OpenStreetMap](https://www.openstreetmap.org/copyright) data (© OpenStreetMap contributors, ODbL).

## Disclaimer

This is an unofficial community dataset with no affiliation to Telefónica UK / O₂, VMO2, Vodafone, Three, EE, Ofcom, btsearch, CellMapper, or OpenStreetMap.
