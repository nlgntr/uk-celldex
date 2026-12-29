# Dataset Directory (`data/`)

Organise `.cdx` files by operator PLMN and UK postcode area (1–2 letters):

```text
data/
  23410/   # O₂ UK
  23415/   # Vodafone UK
  23420/   # Three UK
  23430/   # EE (23430 and legacy 23433)
```

Example filename: `data/23410/SW.cdx`.

Each file must be a standalone valid `celldex 1` document starting with:

```text
celldex 1
net 23410 gnb=22
```

CI merges all `.cdx` files under `data/`, deduplicates confirmed/unconfirmed cells, and checks for conflicting `gnb=` definitions, non-UK coordinates, and unexpected LTE/NR bands.
