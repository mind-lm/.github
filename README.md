# mind-lm `.github`

> **Status:** Approved · **Version:** 1.1 — December 05, 2026
> **Owner:** Engineering · **Traces to:** `mind` repository documentation and organizational public profile requirements
>
> This repository contains organization-wide GitHub content for `mind-lm`.
> It is intentionally small; product implementation and engineering standards
> live in the product repositories.

## Contents

The table below maps the repository contents.

| Path | Purpose |
| --- | --- |
| `profile/README.md` | Public organization profile rendered on `github.com/mind-lm` |

## Editing rules

- Treat the public profile as product/organization communication, not as a
  dumping ground for internal operational detail.
- Keep repository names and ownership claims accurate. In particular,
  `apps/web-admin` is parent-owned inside `mind`, not a standalone `mind-admin`
  repository.
- Do not commit secrets, private infrastructure details, or customer data.
- Product source code does not live here; implementation repositories are
  maintained separately and pinned by the `mind` meta-repo.

## Validation

This repository has no build or test suite. Review Markdown rendering and verify
links/repository claims before merge. After a profile change merges to `main`,
update the `organization` submodule pin in the `mind` meta-repo through the
normal mechanical pin PR.
