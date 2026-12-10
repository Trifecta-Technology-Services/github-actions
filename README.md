# github-actions

Shared GitHub Actions workflows for Trifecta Technology Services repositories.

| Workflow | What it is |
| --- | --- |
| [`.github/workflows/code-review.yml`](.github/workflows/code-review.yml) | Claude's code review of a pull request. Reusable (`on: workflow_call`). |
| [`.github/workflows/security-review.yml`](.github/workflows/security-review.yml) | Claude's security audit of a pull request, following `cloudflare/security-audit-skill`. Reusable (`on: workflow_call`). |

How to call the two review workflows, what stays in the calling repository, which repositories call them, and
the traps measured while getting them to run:
[`.github/workflows/README.md`](.github/workflows/README.md).

This repository is public, so any repository can call these workflows and no Actions access setting is
involved. It was private until 09/12/2026, and that is why it had to change: a **public** caller cannot use a
private reusable workflow at all, whatever the access setting says, so the reviews in the public
`Trifecta-Technology-Services/trifecta-dev-tools-extension` failed at startup with no jobs, no check runs and no
log until this repository was published.

`.github/workflows/mirror-to-gouldjames.yml` is now redundant: it force-pushes `main` to a private copy at
`gouldjames/github-actions` so that personal repositories could reach these workflows, and they can now call
this repository directly. Retiring it, and the copy, is a separate change.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The workflows may be used, changed and redistributed under those terms, by anyone, including commercially. The
Trifecta name is not part of that: section 6 grants no trademark rights, so a copy carries its own name.
