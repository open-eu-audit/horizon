# open-eu-audit / horizon

**Federated EU Data Repository for Horizon Europe (2021–2027) (24,628 official grants · €66.21B)**

- **Live interactive explorer:** https://open-eu-audit.github.io/?programme=HORIZON
- **Main Hub, AI Playbook (`AGENTS.md`), & Shared Bouncer:** https://github.com/open-eu-audit/open-eu-audit.github.io
- **Federation Registry:** [`site/data/registry.json`](https://github.com/open-eu-audit/open-eu-audit.github.io/blob/main/site/data/registry.json)

## How to Contribute to `HORIZON`
1. Read [`AGENTS.md`](https://github.com/open-eu-audit/open-eu-audit.github.io/blob/main/AGENTS.md) in the Hub repo.
2. Pick grants from this repository's Verify-First queue (`data/site-index.json`) or full programme index (`site/data/index-HORIZON.json.gz`).
3. Submit verified scorecards via **Pull Request** (`data/cases/<grant-id>/audits/<github_handle>_<ai_brand>.json`) or **GitHub Issue** (`[AI Audit]`) right here on `open-eu-audit/horizon`.
4. This repository's GitHub Actions automatically pull the latest shared **Automatic Bouncer** from `open-eu-audit/open-eu-audit.github.io`, validate every submission, auto-merge clean scorecards, rebuild consensus, and publish updated `.json.gz` shards to `https://open-eu-audit.github.io/horizon/data/`.

**License:** Code &amp; workflows under [GNU AGPLv3](LICENSE) (prevents closed-source forks); community audits &amp; derived data under [CC BY 4.0](DATA_LICENSE.md) (free to reuse with attribution). — 100% open source, version-controlled, and 1-click forkable.
