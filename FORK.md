# filipenevola/noop

Personal fork of [ryanbr/noop](https://github.com/ryanbr/noop) (PolyForm Noncommercial 1.0.0,
personal use only).

- `main` mirrors upstream exactly. Use it as the base for pull requests to upstream.
- `fn` is the default branch: upstream plus this fork's own changes.
- `.github/workflows/fn-sync-upstream.yml` runs daily: fast-forwards `main` to upstream, merges it
  into `fn`, and keeps every upstream workflow disabled here. When it cannot (upstream changed a
  workflow file, or a merge conflict) it opens an issue with the manual fix.
- Prefer sending improvements upstream as PRs from a branch off `main`; keep fork-only changes on
  `fn` small so the merge stays clean.

The self-hosted receiver for NOOP's push protocol lives in a separate repository
(filipenevola/noop-receiver), not here.
