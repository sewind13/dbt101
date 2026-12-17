# dbt101

Notes and a starter project from working through nordquant's *Complete dbt Bootcamp: Zero to Hero* course, using dbt Core on a Snowflake trial account.

Status: learning sandbox — last commit 2026-02-19. Snowflake and dbt setup are done; the `airbnb` project still holds only the two example models from `dbt init`.

## What's inside

- `document/001_snowflake_registration.md` — Snowflake trial signup and the course's setup helper
- `document/002_setup_dbt.md` — install with uv, `dbt init --skip-profile-setup`, `dbt debug`
- `airbnb/` — the dbt project (profile `airbnb`, example models materialized as views)
- Course resources (SQL for loading the Airbnb data from S3, `EXAMPLE-profiles.yml`) are not copied here; get them from the course's companion repo `nordquant/complete-dbt-bootcamp-zero-to-hero` on GitHub
- `pyproject.toml` / `uv.lock` — the course's pinned stack: dbt-core 1.11, dbt-snowflake, dbt-autofix, dagster-dbt, dagster-webserver
- `.devcontainer/` — the course's dev container (Python 3.13 + uv)

## Quick start

```bash
uv sync
source .venv/bin/activate
dbt --version

cd airbnb
# put your own profiles.yml here (start from the course's EXAMPLE-profiles.yml)
dbt debug
dbt run && dbt test
```

`airbnb/profiles.yml` holds your Snowflake account and private key. It is listed in `.gitignore`; keep it out of git.

## Related repos

- mcp101 — its README wires a local dbt project into VS Code and Continue through `dbt-mcp`
