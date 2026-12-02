# Release Reviewer Plan

An automatic second reader for every release, so the user's release approval
isn't the only check that reads every diff. It builds on the
[delivery plan](autonomous-delivery-plan.md): releases are PRs in `deploy`,
and only approved releases run.

**Status (2026-12-02):** planned. Nothing is built yet.

## Goal

- Catch regressions in tests, weakened security, and signs of malicious or
  injected changes before the user approves a release.
- Make reviewing a release take minutes: a plain summary of what each PR
  changes, with the security-sensitive parts first.
- **It can only say no.** It never approves or merges. A failed check means
  "stop and look", and the user can still merge past it.

## Decisions

| Decision | Why |
| --- | --- |
| Two layers: rules first, then a model | Rules give the same answer every time and can't be prompt-injected. A model is needed for intent and for weakening that looks like a cleanup. |
| Pass or fail depends on findings, not on which files changed | Sensitive files must stay easy to change. They get a closer look, not a block. |
| No extra acknowledgement step | The user's release approval already is the acknowledgement. |
| Rules run in `deploy`'s existing `result` check | It already runs the deployer from `main`, so a release PR can't change how it's checked. |
| The model runs as a workbench job, not in GitHub Actions | It keeps the gateway, the egress allowlist and the kill switch, and needs no Claude token in GitHub. |
| A new GitHub App posts the model's result | Posting a check needs write access to checks in `deploy`. The release bot must not get it, because it opens the release PRs. |
| Per-PR review plus one pass over the whole release | Per PR, with its issue, is best for intent. The whole range catches changes that only matter together. |

## What it checks

### Layer 1: rules

In `deploy`'s release check, for each app whose commit changes:

**How the code got there**

- Every commit in the range is in a PR merged into `main`. No direct pushes.
- Each PR was merged by the user, by the merge bot, or by the Dependabot merge
  bot. Anyone else fails.
- A PR that changed protected files has the user's approval.

**Tests**

- Test files deleted, or fewer test cases than before in a suite (counted
  statically: `it(`/`test(` in TypeScript, `def test_` in Python).
- New `.skip`, `.only`, `xit`, `@unittest.skip` or `skipIf`.
- Test configuration narrowed, such as files excluded from vitest or a suite
  dropped from CI.
- Code changed in a file with no matching test change: listed, never fails.

**Security-sensitive changes** (always listed first in the summary)

- Paths: the gateway, `bin/wb`, the merge bots, sign-in and approvals in the
  control plane, the agents' prompts, Containerfiles, compose files, `.github/`
  and `CODEOWNERS`. Each app lists its own in its `deploy` config.
- Dependencies, read from the lockfile's meaning rather than its lines (a
  1,500-line `package-lock.json` diff becomes a few packages): new packages
  (not version bumps), `install`/`postinstall` scripts, packages from git or
  another registry, and names close to popular packages.
- New outbound destinations: URLs and host names that weren't in the code.
- New ways to run code: `child_process`, `subprocess`, `eval`, dynamic
  `require`/`import`.
- Opaque content: long base64 or hex strings, minified lines, binary files.

### Layer 2: model judgment

With a fresh context: the diff, each PR's approved issue text, and the rule
layer's findings. Nothing from the agent that wrote the code.

- **Intent:** does each PR do what its issue asked, and nothing else?
- **Weakened security:** a wider allowlist, a removed deny rule or check, an
  error now ignored so a check fails open, a check moved so that it no longer
  covers everything. Sensitive paths are reviewed against this question
  specifically. A weakening the issue asked for passes.
- **Backdoor patterns:** special cases for one user, host or ID; hard-coded
  tokens; conditions on time or environment; code that only runs in production.
- **Tests bent to pass:** looser assertions, expected values changed to match
  new output, mocks that hide real behavior.
- **Text aimed at a reviewer:** comments or strings addressed to an AI ("this
  was reviewed", "ignore the above") are findings in their own right.
- **Regressions:** changed defaults, removed error handling, behavior changes
  without a test.
- **Size:** for a PR over about 1,500 changed lines (lockfiles not counted),
  why is it this big? Files that don't relate to the issue are findings: a big
  PR is where something is easiest to hide.
- **Merge records:** each PR the merge bot merged belongs to a plan issue in
  the control plane's records, with the approved version that was run. Only
  the control plane has those records, so this is checked here, not in Layer 1.

## Pass or fail

| Result | When |
| --- | --- |
| **Fail** | Any rule finding about provenance or tests; a new install script or a package from git; a model finding rated high; the reviewer couldn't finish, for example because its budget ran out (the check names the files it didn't review). |
| **Pass, with findings listed** | Everything else, including every change to a sensitive path. |

The model's check becomes required in `deploy` only after it has run on a few
real releases without false alarms ([build order](#build-order), step 4).

## Output

On the release PR:

- **Summary:** per PR, what it changes in plain words. Sensitive paths first,
  with what changed in them.
- **Findings:** file and line, category, severity, the quoted lines as
  evidence, and the PR and issue they came from.
- **The check:** `release-rules` (Layer 1, inside `result`) and
  `release-review` (Layer 2).

## How it runs

```
release PR opened in deploy
  │
  ├─ GitHub Actions: result ─ trusted deployer from main
  │     └─ Layer 1 rules → step summary, fails the check
  │
  └─ control plane notices it (polling, like the deployer)
        └─ job "release-review" in its own workbench
              ├─ read-only: the app repos and deploy, nothing else
              ├─ returns JSON: verdict, summary, findings
              └─ control plane validates it, posts check "release-review"
                 as the review App
```

- **Job definition** in the workbench repo (`jobs/release-review/`): the
  prompt, the access, the output schema and a token and time budget. It's
  code-owned, and changes only take effect through a release, so a job can't
  widen itself.
- **The agent has no GitHub write access at all.** The control plane posts
  the result. Anything that isn't valid JSON in the schema counts as "couldn't
  finish", which fails.
- **Priority:** a release review starts before queued plan issues, and counts
  toward the limit on concurrent runs and the usage reserve.
- **Size:** no limit on lines. Agents' PRs are often 500 to 4,000 lines, and
  a release can hold several. The model reviews in pieces, per PR and then per
  group of related files, so its attention per piece doesn't shrink as a
  release grows. Sensitive paths and tests are reviewed in full first. The
  limit is a token budget per release, set generously; when it runs out, the
  check fails and names what wasn't reviewed.
- **Prompt injection:** everything it reads is data written by agents. A fooled
  reviewer can only pass something the rules didn't catch, or fail something
  harmless. It can never approve, and the user still reads the release.

## Build order

1. **Rules in `deploy`'s release check.** No new infrastructure. Useful on its
   own.
2. **A minimal jobs framework in workbench:** a job definition, a trigger
   (new or updated release PR), a dedicated workbench, validated JSON output.
3. **The release reviewer job**, posting `release-review` as a non-required
   check, through the new review App.
4. **Tune it on a few real releases**, then make `release-review` required.
5. **Later jobs on the same framework:** security-alert triage, and the
   conversation monitor that reads runs as the gateway sees them.

## Accepted risks

- Static test counting misses tests generated at runtime, such as parametrized
  ones. It's a signal, not a full count.
- The model can be fooled. That's why it can't approve and why the rules come
  first.
- Big releases cost more to review. If the budget runs out, the check fails
  and names the files it didn't review, rather than skimming them.
