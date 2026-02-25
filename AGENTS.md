# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only** repository (an "awesome list" of immunology/VDJ analysis tools). There is no application code, no build system, and no runtime dependencies.

### Repository structure

- `README.md` — The curated list of tools/databases/literature
- `CONTRIBUTING.md` — Contribution guidelines
- `download-from-immuneaccess.md` — Data download instructions
- `LICENSE` — CC0 1.0 Universal

### Lint / CI

The only automated check is a **broken-link validator** defined in `.github/workflows/main.yaml`. It uses the `dkhamsing/awesome_bot` Docker image. To run it locally:

```sh
docker run --rm -v "$(pwd)":/workspace dkhamsing/awesome_bot:latest --allow-redirect /workspace/README.md
```

Docker must be running first (`sudo dockerd` if not already started). The link checker requires network access; some external URLs may produce transient connection errors that are not real broken links.

### Development workflow

Editing this repo only involves modifying Markdown files. There are no tests, builds, or services to run beyond the link checker above.
