# Aromatheca

[![Publish Docs](https://github.com/HigumaSoft/aromatheca/actions/workflows/publish-docs.yml/badge.svg)](https://github.com/HigumaSoft/aromatheca/actions/workflows/publish-docs.yml)

Aromatheca is an open, tech-friendly fragrance data platform: a structured database of fragrances, brands, notes, perfumers and community ratings, exposed through a public API and an MCP connector for AI agents, alongside a web application for discovery. The project is currently in development — see the relaunch note below.

**Links**

- [Project site](https://higumasoft.github.io/aromatheca/)
- [Public API reference](https://higumasoft.github.io/aromatheca/api/)

> **September 2026 — relaunch in progress.** The project is being rebuilt documentation-first. The application code repos ([api-core](https://github.com/HigumaSoft/aromatheca-api-core), [web](https://github.com/HigumaSoft/aromatheca-web)) are archived history and no longer submodules; their future is decided as part of the relaunch.

## Repository structure

```
aromatheca/
  docs/                 # Submodule -> aromatheca-docs (private): specs, plans, decisions, conventions
  pages/                # GitHub Pages: project site + API reference (Scalar)
  docker-compose.yml    # Local data services only: PostgreSQL + MinIO
  .env.example          # Environment template for the data services
  AGENTS.md, CLAUDE.md  # Load hive's rules for AI agents
  .github/workflows/    # publish-docs.yml — deploys pages/ + public API spec
  hive/, nectar/        # Local only, gitignored: the hive clone and the drafts workspace
```

## Local data services

```bash
git clone --recurse-submodules git@github.com:HigumaSoft/aromatheca.git   # docs/ needs private-repo access
cd aromatheca
cp .env.example .env            # set POSTGRES_PASSWORD
docker compose up -d            # postgres :5432, minio :9000 (console :9001)
docker compose down             # add -v to drop volumes
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_PORT` | `aromatheca` / `aromatheca_user` / — / `5432` | PostgreSQL |
| `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` / `MINIO_PORT` / `MINIO_CONSOLE_PORT` | `minioadmin` / `minioadmin` / `9000` / `9001` | MinIO (S3-compatible local store, bucket `aromatheca-assets`) |

## GitHub Pages

`pages/` is deployed by [`publish-docs.yml`](.github/workflows/publish-docs.yml) on every push to `master` that touches `pages/` or `docs/api/`. The workflow checks out the private `docs` submodule with a deploy key and copies `docs/api/public-api.yaml` next to `pages/api/index.html`.

## Updating the docs pointer

```bash
git submodule update --remote --merge docs
git add docs
git commit -m "chore: bump docs to $(git -C docs rev-parse --short HEAD)"
```

## How we work

Aromatheca is run by [hive](https://github.com/HigumaSoft/hive), Higuma Soft's office of AI agents, with the owner deciding. The project's own decisions and conventions are in the private docs repo. Drafts live in the local, gitignored `nectar/` workspace and never reach GitHub.

<!-- hive:start -->
## Start here

To work on this project, read this repo, then `hive/README.md`. People start from the project's page in the org Confluence space.
<!-- hive:end -->
