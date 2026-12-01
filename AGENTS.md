# Signalbox Routing — Repository Contract

Signalbox Routing is a portable human/agent reference for traffic routing policy, egress safety, and health semantics (`Mintie`, `Alder`, `Rowan`, and `Hearth` are synthetic subjects).

## Authority Map

- `docs/specification.md` — normative policy, routing precedence, and health semantics.
- `contracts/*.json`, `contracts/catalog.json`, `schemas/*.schema.json` — machine-readable contract definitions and JSON Schemas.
- `README.md`, `README.zh-CN.md`, `docs/current-state.md` — bilingual entry docs and current status.
- `examples/mintie/`, `examples/postcards/` — synthetic scenario fixtures.
- `scripts/validate*.py`, `repository_paths.py` — repository and contract validators.
- `site/` — documentation site sources, compiled into gitignored `build/site/`.

## Non-Negotiable Routing & Health Invariants

1. **Preserve uncertainty:** `UNKNOWN` must never collapse silently into `OFF`, `ABSENT`, or `PASS`.
2. **Strict `DIRECT` allowlist:** `DIRECT` applies to explicit allowlisted targets only and never falls back to a proxy route.
3. **Evaluation precedence:** Private-ingress rules are evaluated before `DIRECT`.
4. **Observation is side-effect free:** Health checks report state only; they never mutate routing tables.
5. **Time & restore invariants:** Maintain `published_at <= evaluated_at <= valid_until`; restore gates require exact-match verification.
6. **Public safety & licensing:** Keep hostnames, credentials, and private environments out of contracts and fixtures. Do not add a `LICENSE` file by habit—Faye decides licensing explicitly.

## Verification & CI

- Local verification uses `.venv/bin/python` (from `requirements-dev.txt`):

```bash
make verify PYTHON=.venv/bin/python
```

- GitHub Actions: `.github/workflows/verify.yml` validates PRs/commits; `.github/workflows/pages.yml` deploys `build/site/` only on `main` merge.
