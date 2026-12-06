# github-actions

Shared GitHub Actions workflows for `gouldjames` repositories.

| Workflow | What it is |
| --- | --- |
| [`.github/workflows/code-review.yml`](.github/workflows/code-review.yml) | Claude's code review of a pull request. Reusable (`on: workflow_call`). |
| [`.github/workflows/security-review.yml`](.github/workflows/security-review.yml) | Claude's security audit of a pull request, following `cloudflare/security-audit-skill`. Reusable (`on: workflow_call`). |
| [`.github/workflows/update-build-number.yml`](.github/workflows/update-build-number.yml) | Writes the run number to `build_number.txt` on a push to `main`. Unrelated to the reviews. |

How to call the two review workflows, what stays in the calling repository, which repositories call them, and
the traps measured while getting them to run:
[`.github/workflows/README.md`](.github/workflows/README.md).

This repository is private, so its Actions access must stay set to **"Accessible from repositories owned by the
user gouldjames"** for the callers to resolve it. A **public** caller cannot use a private reusable workflow at
all, whatever that setting says.
