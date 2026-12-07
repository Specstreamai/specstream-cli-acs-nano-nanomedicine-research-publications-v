# ACS Nano Nanomedicine Research Publications v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Medical Specialty Research Publications Directory** (3,500,004 total rows across 86K medical specialty research lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "ACS Nano Nanomedicine Research Publications v2 2026"
```

## Sample Schema

Columns: `title`, `pmid`, `year`, `journal`, `pub_type`, `specialty`, `doi`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/medical-specialty-research-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
