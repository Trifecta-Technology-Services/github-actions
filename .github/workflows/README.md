# The shared review workflows, and the traps in them

Claude's code review and security review, as two reusable workflows. Every repository that runs them calls
these files instead of holding a copy. This repository is public, so any caller reaches it, private or public
alike. It was private until 09/12/2026, and that cost two workarounds, both now retired: a public caller had to
hold exact copies ("Public repositories: the copies that are left" below), and repositories under a personal
account had to call a force-pushed copy of this one. Notes below are measured behaviour, with run IDs, not
documentation copied from anywhere.

## The workflows

| File | What it is |
| --- | --- |
| `code-review.yml` | Ordinary code review of a pull request's diff. Repo-specific rules come from the calling repository's `.github/code-review/review-instructions.txt`. |
| `security-review.yml` | Full security audit of a pull request, using the `cloudflare/security-audit-skill` six-phase workflow. Repo-specific rules come from the calling repository's `.github/security-review/scan-instructions.txt`. |

Both are `on: workflow_call` only. Neither runs on a pull request here.

## Calling them

A caller is thin on purpose. Everything that is not particular to one repository belongs here.

```yaml
name: Security Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

concurrency:
  group: security-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  security-review:
    name: Security Review
    permissions:
      contents: read
      pull-requests: read
      issues: read
      checks: read
      actions: read
      id-token: write
    uses: Trifecta-Technology-Services/github-actions/.github/workflows/security-review.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

`code-review.yml` is called the same way, without `actions: read`.

What stays in the calling repository, and only there:

- `.github/security-review/scan-instructions.txt` — what the repository is, who can attack it, what to look
  for, what to leave out.
- `.github/code-review/review-instructions.txt` — what the repository is, which documents hold its rules, what
  to check.
- The triggers, the concurrency group and the calling job's `permissions`, in the caller itself.

What stays here: the audit and the review, their permission rules, the pinned action and skill SHAs, the budget,
and the gates. Changing the review everywhere is one pull request here.

Each calling repository still needs the Claude GitHub App installed and its own `CLAUDE_CODE_OAUTH_TOKEN`
secret. A caller cannot pass a secret it does not have.

## Who calls these

The reviews are called from repositories in this organisation and under the owner's personal account; one
public repository holds copies instead (next section). **The list of them is not kept here on purpose.** It
named every caller until 10/12/2026 and was wrong within days of each edit — repositories move between
accounts and new callers arrive — and since this file became public the list also published the names of
private repositories.

Ask the repositories instead. Code search will not do it: it matches the prose in these files' comments and
truncates. For each account you can read:

```bash
for repo in $(gh repo list <owner> --limit 200 --json nameWithOwner -q '.[].nameWithOwner'); do
  gh api "repos/$repo/contents/.github/workflows" -q '.[].name' 2>/dev/null | while read -r file; do
    gh api "repos/$repo/contents/.github/workflows/$file" -H "Accept: application/vnd.github.raw" 2>/dev/null \
      | grep -q "uses: *Trifecta-Technology-Services/github-actions/" && echo "$repo/$file"
  done
done
```

Until 10/12/2026 the personal-account callers reached a private copy of this repository, force-pushed from here
by a workflow that no longer exists, because an organisation's private repository cannot grant Actions access to
one person's own repositories. Publishing this repository removed the need and all of them were repointed at it.

Repositories owned by the `triwizards` organization call the matching pair in `triwizards/github-actions`. They
had to while this repository was private — a private reusable workflow is only callable within the same account
— and they could call these directly now, which is a separate change.

## Public repositories: the copies that are left

While this repository was private, a public repository could not call these at all (trap 6). It held
**byte-identical copies** of `security-review.yml` and `code-review.yml` in its own `.github/workflows/`
instead, and its two callers were the pair shown above, but with a local path, which a public repository may
call:

```yaml
    uses: ./.github/workflows/security-review.yml
```

Publishing this repository on 09/12/2026 ended the need for any of it, and a public caller may now call these
like anyone else. One public repository still holds copies, because it predates that; converting it to a plain
cross-repo call is a separate change.

Both workflows are still worded so that an exact copy reads as its own, which is why neither names this
repository in its own text. That wording came in for the copies and is deliberate; leave it while any copy
exists.

Until it is converted, a change to either workflow is a pull request here, the same one in
`triwizards/github-actions`, and one on that repository, copying the two files over unchanged. To check that
they are in step, from a checkout of this one:

```bash
copies=<the repository holding copies>   # owner/name
for file in security-review.yml code-review.yml; do
  gh api "repos/$copies/contents/.github/workflows/$file" --jq .content | base64 -d \
    | cmp - ".github/workflows/$file" && echo "$file: in step"
done
```

Its Dependabot leaves the two copies alone (`exclude-paths` in its `.github/dependabot.yml`), so their pinned
actions change here first, as everyone else's do. Trap 1 applies there unchanged: the pull request that brings
a new copy gets no review of itself.

## Trap 1: a pull request that edits a review workflow cannot exercise it

`claude-code-action` refuses to start when the workflow file driving it differs from the copy on the default
branch. The check is **not** in the action: the action only classifies a 401 from Anthropic's app-token exchange
carrying error code `workflow_not_found_on_default_branch`, then skips. The service decides, from the OIDC claims
the run presents.

Consequences, each measured in one caller while the workflows still lived per-repository:

1. Editing `security.yml` in a pull request meant that pull request's own audit never ran. There was no
   workaround.
2. It applies to a **called reusable workflow** too, not just the calling one, because the service reads the
   `job_workflow_ref` claim — which for a reusable workflow names the callee. Measured in PR #17: caller
   byte-identical to `main`, one word changed in the callee, action refused.
3. So hiding a big workflow behind a thin caller in the *same* repository buys nothing.
4. A **cross-repo** callee is the exception, and it is the useful one, and it is why these files are here.
   Measured in PR #20: a caller pinned to a shared repository's `.github/workflows/...@main` started the
   action normally (`conclusion=success`). Run `47558556583`.

5. The check covers the **caller as well**. Measured in run `47643177329`: the callee at `@main` was
   byte-identical to this repository's default branch — the merge had landed 70 seconds earlier — and the
   caller in the repository under review was the only file that differed from *its* default branch. The action
   was refused all the same: "The workflow file must exist and have identical content to the version on the
   repository's default branch." So a pull request that edits nothing but its own thin caller still gets no
   review of itself. PR #20's green result does not contradict this; it touched no workflow file at all.

So the trap still bites in two places, and both are now small. A pull request **here** that changes
`code-review.yml` or `security-review.yml` leaves every repository unreviewed until it is merged to this
default branch — one repository instead of every caller. And a pull request that edits a caller gets no review of
itself — but a caller is about 50 lines that change almost never, instead of an 850-line audit.

Pin a caller to this repository's **default branch**, `@main`. The probe could not tell whether the service
compares a cross-repo callee against that repository's default branch or skips the check for cross-repo refs
entirely; `@main` is safe either way, because the content at the ref is the default branch's content by
construction. A tag or SHA that lags the default branch is untested and could be refused. This is the one place
where GitHub's usual advice — pin to a SHA — is the wrong advice.

## Trap 2: a skipped action leaves a green check

This is the dangerous one. When the action refuses, it emits a warning and exits **successfully**. The job goes
green having audited nothing. Measured in PR #16, where neither probe file existed on `main`:
`outcome=success conclusion=empty`, job green.

A job whose work was skipped must therefore fail on its own. Both workflows here do that in a gate step, which
errors when `steps.<id>.outputs.conclusion` is empty and says why.

**That gate belongs in these files, never in a caller.** A caller cannot see the action's outputs, and a gate
copied into every caller is the duplication this repository exists to remove — but worse than that, a gate
left out of a caller turns a silent skip into a pass in that repository, with nothing to notice it. Keep every
gate and every allow/deny rule in the workflow that does the work.

Related: `if: ${{ !cancelled() }}` on a reporting step is what lets it run after a failed step and explain the
failure. Without it the step is skipped and the log says nothing useful.

**The same mechanism one level up.** A job skipped by its own `if` also publishes a check, with conclusion
`skipped`, and GitHub treats a skipped required check as satisfied. Measured in run `47510090934` in one
caller: the condition was false, the job reported `steps=0` — it never started — and the check run came out
`conclusion=skipped`. So a condition on a job is not a way to refuse a pull request. It is a way to
let one through quietly.

Both jobs here carry one anyway, for pull requests from forks. A fork's pull request gets none of the calling
repository's secrets, so there is no token to review with, and `allow_fork_prs: "false"` means
claude-code-action would end without running Claude however far the job got. Letting it start spends the whole
setup — checkout, skill, wrappers, waiting for the other checks — and then reaches the gate, which has no fork
case of its own: an empty conclusion makes it blame the default-branch validation, so the red it produces gives
the wrong reason. Skipping the job early trades that for a green that claims nothing. Either way a fork's pull
request is unreviewed, so review one by hand.

Promoted on 06/12/2026, on James's say-so, from the only caller that had
carried the guard. Its caller keeps the triggers and the permissions and no longer needs the condition.

The clause can live here at all because `github.repository` inside a called workflow is the **caller's**
repository, not this one. Measured in run `47643177329`, a run of these workflows from a caller:
`actions/checkout` there passes no `repository:`, so it takes `github.repository`, and the log reads
`Syncing repository: ` and that caller's name. The shared repository appears nowhere in it. Worth stating
because the other answer is not a small bug —
the clause would be false on every pull request in every repository, and every review would skip to a green
check.

## Trap 3: `steps.<id>.outcome` and `outputs.conclusion` answer different questions

- `steps.<id>.outcome` — did the step run at all? `success` even when the action skipped.
- `steps.<id>.outputs.conclusion` — did Claude actually run? Empty when it did not.

The gate needs both, or it reports the wrong reason. A failure in an *earlier* step of the job shows up as a
non-`success` outcome, which is a different message from a validation refusal.

## Trap 4: a called workflow's permissions cannot exceed its caller's

A reusable workflow asking for `id-token: write` gets a `startup_failure` — no jobs, no check runs, no log — if
the calling job does not grant it. That is why every caller declares `permissions` on its calling job, and why
the header of each workflow here lists what it asks for. A caller that grants less is not a red check; it is a
run with nothing in it.

So **a new permission goes into every caller first, and into these files second.** Adding one to a caller alone
is safe: it only widens the cap. Adding one here first takes down every caller that has not granted it, without
a log to say why. Measured on 10/12/2026: PR #13 added `checks: read` to both jobs here and merged while two
callers still granted less, which left both of them unable to start a review until their own pull requests
landed.

## Trap 5: a permission rule may not contain a comma

`--allowedTools` and `--disallowedTools` take "Comma or space-separated list of tool names", as `claude --help`
puts it, and the split happens before the rules are parsed. So a rule like

```
Bash(gh pr view 42 --json title,body,baseRefName)
```

becomes four fragments — `Bash(gh pr view 42 --json title`, `body`, `baseRefName)` — and the rule it was meant
to be never matches anything. Nothing warns you: the command is simply refused at review time, or, worse, a
*deny* rule written that way silently stops denying. Write rules that need no comma. `code-review.yml` asks
the review for `gh pr view <PR>`, which prints the title and the body, rather than a `--json` field list, for
exactly this reason.

Checking a change to either list is mechanical: split the value on commas and make sure every fragment has
balanced parentheses.

## Trap 6: a public repository cannot call a private reusable workflow

GitHub's rule is by the **caller's** visibility: a private caller may call a private or public workflow, a
public caller only a public one. Granting the private repository's Actions access does not change that. So
while this repository was private, a public repository could not use these workflows at all: it had to keep its
own copies, or one of the two repositories had to change visibility.

This is why this repository had to be published. While it was private, the reviews in a public caller failed at
startup with no jobs, no check runs and no log, and another public repository held exact copies instead
("Public repositories: the copies that are left" above). Publishing this one on 09/12/2026 was the way out
taken; those copies are what is left of the other one.

## Check names

A called job's check is named `<the caller's job name> / <the called job's name>`:

- `Security Review / Audit`
- `Claude Code Review / Review`

Those are the contexts to require in branch protection. Neither workflow's own `name:` reaches the check.

## Evidence

| Run | What it showed |
| --- | --- |
| `47548066940`, `47549044588`, `47551591130` | Three clean end-to-end audits. |
| `47556669747` | Baseline: action skipped, job still green. |
| `47557160192` | Validation covers the called reusable workflow. |
| `47558182056` | Unresolvable cross-repo callee is a startup failure: no jobs at all. |
| `47558556583` | A cross-repo callee pinned to the shared repository's `main` passes validation and runs. |
| `47643177329` | The whole shared workflow runs from a consumer, and the validation covers the caller too: callee identical to this default branch, caller edited, action refused, gate red in 29 seconds. |

A background subagent that outlives Claude's turn is killed, which looks like an audit stalling part-way.
`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS: "1"` in the job's env is what stops that. It is set in both workflows.
