# github-actions

Shared GitHub Actions workflows: Claude's code review and security audit of a pull request, as reusable
workflows any repository can call.

| Workflow | What it is |
| --- | --- |
| [`.github/workflows/code-review.yml`](.github/workflows/code-review.yml) | Claude's code review of a pull request. Reusable (`on: workflow_call`). |
| [`.github/workflows/security-review.yml`](.github/workflows/security-review.yml) | Claude's security audit of a pull request, following `cloudflare/security-audit-skill`. Reusable (`on: workflow_call`). |

How to call them, what a caller has to provide, and the traps in getting them to run — including why a caller
pins `@main` rather than a SHA, and why a review that never ran can still leave a green check:
[`.github/workflows/README.md`](.github/workflows/README.md).

A caller needs the Claude GitHub App installed on it and its own `CLAUDE_CODE_OAUTH_TOKEN` secret.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The workflows may be used, changed and redistributed under those terms, by anyone, including commercially. The
Trifecta name is not part of that: section 6 grants no trademark rights, so a copy carries its own name.
