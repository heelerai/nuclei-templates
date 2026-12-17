# Heeler fork of nuclei-templates

This is Heeler's mirror of [projectdiscovery/nuclei-templates](https://github.com/projectdiscovery/nuclei-templates).
Heeler's scanner reads its templates from here.

- `main` follows upstream's `main`. The `Heeler upstream sync` workflow merges the latest upstream commit every
  Monday at 06:00 UTC, and can be run by hand from the Actions tab.
- Upstream's `.github` directory is removed on purpose. Workflow code on this public fork runs with Heeler's CI
  credentials, so only Heeler's own workflow may live here.
- Nothing else is edited. The tree on `main` is upstream's tree without `.github`, plus this file and
  `.github/workflows/heeler-upstream-sync.yml`. The sync fails if a commit changes anything else; revert such a change
  on `main` rather than editing templates here. Template fixes go to upstream.
- Consumers pin a commit of this repository, never `main`. A scan uses new templates only when its pin moves.
