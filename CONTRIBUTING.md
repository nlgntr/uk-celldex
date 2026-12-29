# Contributing to uk-celldex

Thank you for helping build an open, accurate UK CellDex (`celldex 1`) dataset!

## Allowed Data Sources

Every coordinate and cell record you submit must come from one or more of:

- Your own field measurements (e.g. `btsearch`, Android network-info loggers, router logs)
- O₂ UK's public coverage checker via `cellmapping-tools o2-lookup` (exact O₂/TEF CSR pins)
- OpenStreetMap `man_made=mast` / `communication:mobile_phone=yes` nodes (ODbL)
- UK Local Planning Authority prior-approval/planning documents with surveyed site coordinates
- Visually verified physical monopoles/rooftops (e.g. via Street View or in person)

## Prohibited Sources

- **No CellMapper scraping or bulk exports** (violates CellMapper's Terms of Service)
- **No unverified OpenCelliD / BeaconDB centroid dumps** (use verified mast pins instead)
- **No personal, private, or identifying labels** (never label sites with someone's home address, flat number, or private notes)

## Privacy Checklist

Before submitting a PR:

- Use neutral public labels only (street name, junction, landmark, or park).
- Optional public site references in parentheses are encouraged when available — e.g. `"Trafalgar Square (CSR 004870)"` for O₂ (from SpatialBuzz) or `(VF ...)` / `(MBNL ...)` from public planning/VOA records. Plain `"<Street / Landmark>"` labels are completely fine for EE, Vodafone, and Three.
- Avoid submitting a tiny cluster of cells covering only your immediate home street; group updates by UK postcode area (`data/<plmn>/<AREA>.cdx`, e.g. `data/23415/SW.cdx`).
- Configure git with a pseudonymous name and your GitHub noreply email (`<id>+<username>@users.noreply.github.com`) if you want to stay pseudonymous.

## File Format & Naming

Place files under `data/<plmn>/<POSTCODE_AREA>.cdx`:

| PLMN | Operator | Typical NR `gnb=` bits |
| --- | --- | --- |
| `23410` | O₂ UK | `22` |
| `23415` | Vodafone UK | `22` (confirm per vendor/site) |
| `23420` | Three UK | `22` (confirm per vendor/site) |
| `23430` / `23433` | EE | `22` (confirm per vendor/site) |

UK checks enforced automatically by CI (`validate --strict-uk --uk-only`):

- **LTE bands:** `1, 3, 7, 8, 20, 28, 32, 38, 40, 42, 43`
- **NR (5G) bands:** `1, 3, 7, 8, 20, 28, 38, 40, 77, 78`
- **No LTE-anchor ECIs logged as 5G NR:** `nr <gnb>/<sec>` rows whose decoded NCI fits in 28 bits (`<= 2^28 - 1`) and whose `tac=` is a 16-bit LTE TAC (`<= 65535`) fail strict validation — drop them or log genuine 5G SA cells / anonymous `nr - ... nsa` entries instead.

Each file must start with `celldex 1`, declare its `net <plmn> gnb=<bits>` header(s), and have zero skipped/malformed lines.

## Splitting a Combined `btsearch` `.cdx` Export

If you have a single combined multi-network `.cdx` export, use `cellmapping-tools split` to partition it cleanly into `data/<plmn>/<POSTCODE_AREA>.cdx` (it uses Postcodes.io bulk reverse geocoding and idempotently merges with existing files):

```bash
# 1. Preview what would be written (no files touched)
uvx "cellmapping-tools>=0.2.3" split my-export.cdx \
  --output-dir data/ --confirmed-only --uk-only --dry-run

# 2. Write & merge into data/ (optionally exclude areas with --exclude-areas)
uvx "cellmapping-tools>=0.2.3" split my-export.cdx \
  --output-dir data/ --confirmed-only --uk-only

# 3. Validate before opening a PR
uvx "cellmapping-tools>=0.2.5" validate --strict-uk --uk-only data/
```

Pass `--by-plmn-only` for fully offline splitting by operator (`data/<plmn>/all.cdx`).

## Validate Before Opening a PR

```bash
uvx "cellmapping-tools>=0.2.5" validate --strict-uk --uk-only data/
```

For O₂ (`23410`) sites, you can refresh coordinates against SpatialBuzz before submitting:

```bash
uvx "cellmapping-tools>=0.2.2" o2-lookup --update-cdx data/23410/SW.cdx --reverse-geocode
```

CI will automatically run `validate --strict-uk --uk-only data/` on every pull request.
