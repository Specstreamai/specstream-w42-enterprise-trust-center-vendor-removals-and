# Enterprise Trust Center Vendor Removals and Stack Shifts GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Weekly SaaS Subprocessor and Vendor Churn Directory** (332,575 total rows across weekly SaaS subprocessor vendor additions, removals, and EU DORA intelligence on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=weekly-subprocessor-change-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Enterprise Trust Center Vendor Removals and Stack Shifts GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `company_name`, `domain`, `vendor_name`, `change_signal`, `first_seen`, `last_seen`, `domain_authority`, `country`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/weekly-subprocessor-change-lists
* Browse the complete family catalog: https://specstream.ai/data/weekly-subprocessor-change-lists
* Pricing comparison (BuiltWith Alternative Live Subprocessors 2026): https://specstream.ai/builtwith-alternative-live-subprocessors-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
