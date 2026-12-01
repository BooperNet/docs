# Autonomous Delivery Plan

How agents' work gets from an approved issue to production, with as few human
gates as is safe. It builds on the
[platform plan](agent-session-platform-plan.md), which describes what runs
today.

**Status (2026-12-01):** step 1 of the [build order](#build-order) is done, and
step 2 is in progress. The rest is planned. Until a step is done, don't rely on
the controls it adds. No repository's visibility has changed.

## Goal

Dependent issues build on each other without waiting for the user. Today, each
one waits for the user to merge the one before it, so the scheduler keeps
stopping.

- **The user approves each issue before work starts and each release before it
  goes live.** In between, only exceptions need the user.
- **`main` means "passed CI", not "trusted".** Only approved releases run in
  production or on the Mac.
- **Issues are the unit of work.** One issue can cover several repositories.
  Plans are optional.

## Decisions

| Decision | Why |
| --- | --- |
| Auto-merge to an untrusted `main`, not to a branch per plan | Plan branches would need a matching branch in every repository, and a plan for every small task. |
| Public app repositories (planning assumption) | On the Free plan, GitHub enforces rulesets only on public repositories. The cost is that everything agents post is public. Private repositories on GitHub Team would also get rulesets. |
| Releases are approved as PRs in a `deploy` repository | One PR can cover several repositories, GitHub enforces the approval, and it happens outside the control plane. GitHub environments aren't needed for app releases. |
| Shared CI workflows in a public `ci` repository | What matters is who can change them, not who can read them. Public repositories can't call workflows in private ones. |
| No separate dev environment | CI starts each container and checks its health instead. |

## Repositories

| Repository | Visibility | Agents | Merges to `main` |
| --- | --- | --- | --- |
| App repositories (`hello`, `phone-remote`, `workbench`) | Public | Only the issue's repositories | Merge bot, after user review if held |
| `ci` (new): shared workflows | Public | No write access | User |
| `deploy` (new): release manifests and deployment config | Public, with no secrets or private details | No write access | User; **merging a release PR approves the release** |
| `infra` | Public (as now) | No write access | User, who also approves each Terraform apply |
| `docs` | Private for now | Not in workbenches with public repositories | User |

Don't install the agents' GitHub App, which the control plane also uses, on
`ci`, `deploy` or `infra`. Keeping it off `deploy` means the user's login
through the control plane can't approve releases.

## Process and gates

| # | Step | Gate | Enforced by |
| --- | --- | --- | --- |
| 1 | **Draft** an issue with its repositories and "blocked by" links. The user, an agent or the planner can write it. | None | – |
| 2 | **Approve and queue** that exact version, including its repositories and dependencies. Edits by anyone else need approval again. | **User** | Control plane |
| 3 | **Start** when its dependencies have merged, there is enough usage budget, and neither the issue nor its trust group is paused. | Automated | Control plane |
| 4 | **Build** in a workbench limited to the issue's repositories, and open at most one PR per repository. | Automated; **user** for access requests and questions | Workbench and gateway |
| 5 | **Test** the PRs with the latest `main`, including container health, and multi-repo changes together. Failures and conflicts go back to the agent, at most twice. | Automated; **user** if still stuck | GitHub requires the checks; the control plane handles retries |
| 6 | **Hold** PRs that change protected files (below). | Automated if none; **user** if held | GitHub code owner rules |
| 7 | **Merge** the exact tested commits. Only PRs from approved runs, never from forks. Multi-repo changes merge in the declared order. | Automated; **user** if it stops partway | GitHub rulesets; the merge bot checks the run |
| 8 | **Continue** with dependent issues once every expected merge is recorded. They don't wait for a release. | Automated | Control plane |
| 9 | **Propose a release**: a PR in `deploy` with the exact app commits and deployment config, without incomplete change sets. A GitHub check confirms each commit is on its repository's `main` and links to the changes. | Automated | The control plane leaves out incomplete change sets; GitHub requires the check |
| 10 | **Approve and merge the release PR**, directly in GitHub. A new push needs approval again, and later merges to app repositories aren't included. | **User** | GitHub rulesets on `deploy` |
| 11 | **Build, test and deploy** that release. If health checks fail, restore the previous images and config, **but not data**. | Automated; **user** for data recovery | Mac deployer |

**Protected files:** package manifests and lockfiles, CI and test config, agent
instructions (`CLAUDE.md`, `.claude/`), `CODEOWNERS`, Containerfiles,
authentication, and in `workbench` the gateway and `bin/wb`. Held PRs also
block the issues that depend on them.

**Trust groups:** repositories that share workbenches or build on each other's
`main`. Assume one bad merge can reach everything the group's workbenches can.
A group pauses when its `main` fails CI, a multi-repo merge stops partway, or
about five merges are waiting for release. The last limit keeps release reviews
small. The user can also pause everything at any time.

**Completion** comes from the control plane's own record of the approved issue,
its PRs and the merged commits. It never comes from `Closes #n` or a closed
issue, because agents write PR text and can close issues.

## GitHub rules

Rulesets on the same branch apply together. Each app repository gets three for
`main`:

| Ruleset | Rules | Can bypass |
| --- | --- | --- |
| Integrity | PRs, named checks from GitHub Actions, up to date with `main`, no force pushes or deletion | **Nobody** |
| Protected files | Code owner review | User, for PRs only (nobody can approve their own PR) |
| Who can update `main` | Restrict updates | User and merge bot, for PRs only |

- **Separate identities.** The agents, the merge bot and the release bot use
  different GitHub Apps. Agents can't access the bots' keys. No bot has
  Administration permission, and agents also have no Workflows permission. The
  merge bot can only write to app repositories. The release bot can only write
  to `deploy`, where it can open PRs but not merge them.
- **`deploy`** requires the release check and the user's approval of the latest
  push, and only the user can update `main`. As nobody can approve their own
  PR, the user can bypass the approval for their own config PRs. Put that
  bypass in a separate ruleset, so nobody can bypass the required check, and
  don't use it for release bot PRs.
- **Admins can change the rules.** This includes any `gh` or Claude Code session
  on the Mac that uses the user's login. Don't run unapproved code there.

Whether a GitHub App can bypass only the "who can update `main`" ruleset while
the others still apply is **not yet confirmed**. Test it in `hello` before
relying on it.

### CI

- App repositories call workflows in `ci`, pinned to a full commit SHA.
- **A fixed workflow still runs code agents control**, such as tests and package
  scripts. Use GitHub-hosted runners, read-only tokens and no secrets.
- Policy checks run in their own job, which never runs code from the PR.
- GitHub counts a job skipped by a condition as passing. A final job always
  runs, and fails unless every required job succeeded. Required workflows don't
  use path filters, because a workflow skipped that way stays pending.
- Auto-merge stops if a required check is missing, skipped or unreadable. The
  control plane's current check lookup shows API errors as "No checks" and its
  merge call doesn't specify a commit, so **neither can be used for auto-merge
  as it is**.

## Public repositories

Everything agents post to a public repository is public at once: branches, PRs,
issues and comments. Making it private again doesn't undo a leak.

### Required before any repository agents can write to goes public

1. **Headless agents can't read the Claude token.** *Running since 2026-12-01*
   ([workbench#28](https://github.com/BooperNet/workbench/pull/28)), also in the control plane: runs get a placeholder, and the gateway
   adds the real token. A real run in `hello` opened a PR this way.

   Earlier runs could read the token, but **nothing suggests it leaked**. A text
   search of every workbench's volumes, and the saved run and gateway logs,
   found no copies. It couldn't find encoded ones. Replacing the token is
   optional.

   Interactive agents can still read their claude.ai login. **The user accepts
   this risk**, because the user takes part in those sessions. They can still act
   between the user's replies. The leak check and kill switch below apply to
   them too, but can't stop every leak.
2. **The workbench can't leak other private data.** It has no private
   repositories, no *exposed* credentials, and no *injected* credentials that
   can read private data.
   *To do for `hello`:* `planner-agent` can access `hello` and the private
   `docs` and `workbench`. Separate them first. `test` can only access `hello`.
3. **The gateway's write allowlist is running** in every workbench. *Running in
   all three since 2026-12-01* ([workbench#26](https://github.com/BooperNet/workbench/pull/26)).
4. **The leak check and kill switch are running** in every workbench (see
   [below](#leak-check-and-kill-switch)), and the control plane matches.
   *Running since 2026-12-01* ([workbench#27](https://github.com/BooperNet/workbench/pull/27)). The kill switch was tested in temporary
   containers, but not on a real workbench.
5. **The repository has been checked for secrets**: full Git history (all
   branches and tags) with a dedicated scanner, plus issues, PRs, comments and
   Actions logs. Rotate any real secret found; deleting it isn't enough.

   *Checked on 2026-12-01:* gitleaks 8.30.1 found nothing in `hello`,
   `phone-remote` or `workbench`. This covered all branches, tags and PR
   branches, plus issues, PRs, comments, reviews, releases and Actions logs
   (`workbench` has none). The private key header in `workbench`'s tests has no
   key after it. **Scan each repository again just before it goes public**,
   because it will have changed.
6. **Outside content is filtered.** *In an open PR* ([workbench#29](https://github.com/BooperNet/workbench/pull/29)), *not running yet:*
   only issues and comments by an explicit list of logins are used, and fork PRs
   aren't shown or handled. GitHub's `author_association` can't be used: our App
   sees the repository owner as `CONTRIBUTOR`, like anyone who has had a PR
   merged. Agents can still find outside text themselves. Until this is running,
   manual issue runs include comments from anyone.
7. **The user approves making that repository public.**

### Leak check and kill switch

- **Leak check:** the gateway blocks requests to the GitHub hosts it decrypts if
  their URL, headers (except `Authorization`) or text seem to contain a
  credential. This covers issues, PRs and comments before they're posted. It
  mainly catches accidents. **It can't see files or commit messages in a push**,
  secrets that are split or encoded, or other hosts.
- **Kill switch:** within an hour, 3 requests blocked by the leak check, or 20
  other refused GitHub requests, lock the workbench. The gateway refuses
  everything, cuts open connections and stays locked after a restart. The control
  plane stops the containers and notifies the user, if notifications are on.
  Only `wb unlock` on the Mac removes the lock.
- **If a real credential was blocked, rotate it**, as it may also have been sent
  somewhere the check can't see.

Someone who can influence an agent could lock its workbench on purpose. That
stops its work, but doesn't expose anything.

### Once public

- Turn on secret scanning and push protection. These can cover pushes, which the
  leak check can't read, but don't rely on them to catch everything. GitHub's
  docs list several Anthropic key types, but don't say whether they include
  `setup-token` tokens. They also don't list issues or comments among the places
  push protection covers. Custom patterns need Team or Enterprise with Secret
  Protection, so they aren't used.
- Limit interactions to collaborators, and renew that before it expires (at most
  six months). Check that the bots can still work. Agents may still find outside
  text on GitHub, so it remains a prompt-injection risk.
- Require approval for fork workflows from all external contributors. Never use
  `pull_request_target` or self-hosted runners.
- Merged security fixes are public before they're live, so release them
  quickly. The user makes sensitive fixes outside the automatic process.

## Releases and the Mac

A **release manifest** lists the exact commit of each app repository and the
deployment config. The **deployer** on the Mac:

- only uses releases merged into `deploy`, and needs no GitHub login to read
  public repositories
- uses the Compose files, mounts and secret names from `deploy`, never from an
  app repository
- builds without secrets or CI caches, using lockfiles and base images pinned by
  digest
- tests the images, records their IDs, and deploys those exact images; restarts
  use the recorded images too
- is updated by hand, from an approved commit

**Before auto-merge is turned on:**

- `infra/ops/update.sh` stops deploying `main`, which it does today, and
  `infra/ops/up.sh` starts only recorded images.
- `wb`, ops scripts, Mac app builds and local checkouts use approved commits.
  Code, `CLAUDE.md`, hooks, editor tasks and package scripts from an unapproved
  commit could affect the Mac, so review those commits as a diff or in a
  workbench.

Mac app, `cloudflared` and VM updates stay manual. A new base image needs a new
release. Back up data, such as the control plane's `plans.json`, before a
release that could change it.

### Control plane and gateway

These use the same release PRs. Approval happens in GitHub, so the control plane
can't hide changes from the review or approve its own update. Keep a manual way
to recover on the Mac.

**This doesn't contain a compromised control plane.** With the Podman socket, it
can replace containers without a release. The VM can also access `/Users`, so it
may be able to change files on the Mac, including the deployer. Containing it
would need a small, separate service with only specific workbench actions, and
far less file sharing with the VM. Until then, the control plane stays highly
trusted.

## Multi-repo issues

The PRs for one issue form a **change set**.

- **Test** the exact combination of PR commits, with `main` for the other
  repositories. If any of those commits changes, test again. *Open:* how one
  combined test reports a required check on every PR, tied to the exact commits
  it tested.
- **Merge** in the declared order. GitHub can't merge several repositories at
  once, so every step must be backward compatible: add the new API, move its
  users over, then remove the old one. If merging stops partway, the trust group
  pauses until the change set is finished or reverted.
- **Release** only complete change sets. Services still restart one at a time,
  so they must work across both versions.

## Issues without plans

A simple task needs an issue, its repositories, and **Approve & queue**. It
doesn't need a parent issue, a Project or a manual estimate. It gets the trust
group's default setup, priority P1 and a cautious token budget. The setup stays
in the control plane and is never read from the issue. "Blocked by" links work
without a plan. Larger projects can use a plan and the planner to draft and
group issues.

Approved versions, usage limits and protection against running an issue twice
still apply to every issue. So does the user's approval of issues that agents
create.

## Build order

Each step needs the ones before it. The user approves changes to running
gateways, repository visibility and production.

1. **Gateway write allowlist: done on 2026-12-01**
   ([workbench#26](https://github.com/BooperNet/workbench/pull/26)). It's running in every workbench, and a real run could still open a
   PR. Direct writes to `main` are tested against GitHub in step 4.
2. **Prepare for public repositories** (in progress). *Done:* token injection,
   the leak check and kill switch, and the first secret scans. *Left:* deploy
   outside content filtering ([workbench#29](https://github.com/BooperNet/workbench/pull/29)), and separate `hello` from private
   repositories in `planner-agent`. *Done when* all the technical requirements
   above are met for `hello`.
3. **Release gate:** `deploy`, the release bot, the deployer, and replacements
   for the unsafe update paths. *Done when* `hello` can be released and rolled
   back, and nothing unapproved can be deployed by `update.sh` or a restart.
   Until `hello` is public, the deployer needs read-only access to it.
4. **CI and auto-merge in `hello`:** `ci`, the rulesets and the merge bot. The
   user approves making `hello` public first. *Done when* GitHub refuses each of
   these in tests run without the gateway in the way: direct API writes, merges
   with the agents' App, skipped, missing or faked checks, unapproved changes to
   protected files, and merge bot PRs that fail checks. The merge bot must also
   refuse fork PRs, PRs without an approved run, and commits pushed after
   testing. A valid PR from an approved run must merge. Only then is auto-merge
   turned on.
5. **Schedule issues without plans**, using recorded merges. *Done when* a chain
   of three dependent issues in `hello` finishes without the user, including a
   CI failure and a conflict. A misleading `Closes #n` must not unblock
   anything.
6. **`phone-remote`, then `workbench`.** For each one, meet the requirements,
   get approval to make it public, and repeat the tests in steps 3 and 4.
   Expect more held PRs in `workbench`.
7. **Multi-repo change sets**, once the open question above is answered and two
   repositories need them. Issue and release formats use lists of repositories
   from the start.

## Accepted risks

- **A subtle bad change can pass CI and the user's review.** Small releases,
  limited access and rollback reduce the damage.
- **Agents can misuse their access before a release.** The release gate protects
  production and the Mac, not what workbenches can reach.
- **Rejecting a release doesn't clean up `main`.** Fix or revert the bad change
  and anything built on it. Then recreate the affected workbenches with fresh
  volumes, and rotate any credentials that may have been exposed.
- **Agents can push to each other's `wb/*` branches** in repositories they can
  write to. The merge bot only merges the exact commit that was tested.
- **Public leaks can't be undone.** Limiting what workbenches can read is the
  main protection. The leak check mainly catches accidents.
- **Interactive agents can read their claude.ai login**, also when they have
  public repositories. The user accepted this on 2026-12-01.
- **The gateway can read headless runs' Claude traffic**, because it adds the
  token. It doesn't log or store the content. Agents can still use up Claude
  quota.
- **A compromised control plane can bypass the release process** (see above).
