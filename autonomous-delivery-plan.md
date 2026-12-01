# Autonomous Delivery Plan

How agents' work gets from an approved issue to production, with as few human
gates as is safe. It builds on the
[platform plan](agent-session-platform-plan.md), which describes what runs
today.

**Status (2026-12-01):** steps 1 and 2 of the [build order](#build-order) are
done, and steps 3, 4 and 6 have started. `hello` runs an approved release, which
the release bot proposed and the user approved. `hello`, `phone-remote` and
`workbench` have CI and all three rulesets. **Auto-merge is on in `hello` only**, and
hasn't been used with a real plan yet. `phone-remote` and the
control plane don't use releases yet. Until a step is done, don't rely on the
controls it adds.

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
| Public repositories, including `docs` (since 2026-12-01) | On the Free plan, GitHub enforces rulesets only on public repositories. The cost is that everything agents post is public. The repositories hold nothing sensitive: the sensitive parts are accounts, stored credentials, Terraform state and the Mac. |
| Releases are approved as PRs in a `deploy` repository | One PR can cover several repositories, GitHub enforces the approval, and it happens outside the control plane. GitHub environments aren't needed for app releases. |
| Shared CI workflows in a public `ci` repository | What matters is who can change them, not who can read them. Public repositories can't call workflows in private ones. |
| No separate dev environment | CI starts each container and checks its health instead. |

## Repositories

| Repository | Visibility | Agents | Merges to `main` |
| --- | --- | --- | --- |
| App repositories (`hello`, `phone-remote`, `workbench`) | Public | Only the issue's repositories | Merge bot, after user review if held |
| [`ci`](https://github.com/BooperNet/ci): shared workflows | Public | No write access | User |
| [`deploy`](https://github.com/BooperNet/deploy): release manifest, deployment config and the deployer | Public, with no secrets or private details | No write access | User; **merging a release PR approves the release** |
| `infra` | Public (as now) | No write access | User, who also approves each Terraform apply |
| `docs` | Public | Only workbenches that have been given access | User |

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

**An App can bypass only the "who can update `main`" ruleset, while the others
still apply.** This was tested in `hello` on 2026-12-01 (see
[below](#tested-in-hello)). The merge bot can work this way.

**Running now:**

- `hello`, `phone-remote` and `workbench` have all three rulesets. In `hello`, the
  merge bot can bypass "who can update `main`", for PRs only, so it and the user
  can merge. In the others, only the user can. They require `ci / result` (`hello`)
  or `result` (the others) from GitHub Actions (app ID 15368). In `workbench`,
  almost all the code is protected, because it contains the limits that agents
  work under.
- `docs` has the integrity ruleset, without checks, and "who can update `main`".
- `ci` has the integrity ruleset, without checks. The agents' App can't access
  it.
- **GitHub itself stops agents from merging in every repository they can
  access.** In `phone-remote`, `workbench` and `docs`, it refused the agents' App
  when it tried to merge its own PR (after CI passed, where there is CI), move
  `main`, write a file on it, merge a branch into it, and fake a check. This was
  tested without the gateway's write rules.
- `deploy` has two rulesets. Nobody can bypass the integrity ruleset, which
  requires its `result` check. "Release approval" requires the user's approval of
  the latest push, and only the user can bypass it, through PRs. "Who can update
  `main`" was removed at the user's request: it made every release need a
  bypass, so using one wasn't a warning sign. **This means that the release bot
  could merge a release once the user has approved it.** It can't change what was
  approved without needing approval again, and merging doesn't deploy anything.
  The agents' App can't access `deploy`.
- **The release bot** (`propose` in `deploy`) has no bypass. It opened its first
  real PR (deploy#3), which the user approved and merged. That needed the bypass
  for the ruleset that has since been removed. **Sessions on the Mac with the
  user's login can still bypass rules**, so GitHub doesn't separate them from
  the user.
- `infra` doesn't have these rulesets.

### CI

- App repositories call workflows in `ci`, pinned to a full commit SHA.
- **A fixed workflow still runs code agents control**, such as tests and package
  scripts. Use GitHub-hosted runners, read-only tokens and no secrets.
- **Code from the PR only runs in containers,** never on the runner itself,
  where it could change what later steps do. Protected files are enforced by the
  code owner ruleset, so there is no separate policy job.
- **CI checks out the PR's exact commit,** not GitHub's merge with the base
  branch. As PRs must include the latest `main`, what's tested is what gets
  merged. Otherwise, a check that passed against another base would still count
  after the PR is pointed at `main`.
- GitHub counts a job skipped by a condition as passing. A final job always
  runs, and fails unless every required job succeeded. Required workflows don't
  use path filters, because a workflow skipped that way stays pending.
- Auto-merge stops if a required check is missing, skipped or unreadable. The
  control plane's current check lookup shows API errors as "No checks" and its
  merge call doesn't specify a commit, so **neither can be used for auto-merge
  as it is**.

- **Swift can't run in a container on macOS runners.** It has its own job, with
  a read-only token and no secrets. A PR could fake that job's result, but not
  the others'.
- **The first run in `workbench` found a weakness in the gateway:** its limit on
  nested JSON was Python's own, so amd64 accepted what arm64 refused. The limit
  is now fixed at 100 levels, and is running in all three gateways
  ([workbench#32](https://github.com/BooperNet/workbench/pull/32)).

### Tested in `hello`

On 2026-12-01, without the gateway's write allowlist and deny rules. The test
used the agents' App, with the same permissions as agents. None of the refused
attempts changed `main`.

| As | Refused by GitHub | Allowed |
| --- | --- | --- |
| **Agents' App** | Merging any PR, also one that passes CI; updating, force-pushing or deleting `main`; writing a file on it; merging a branch into it; "Update branch" on a PR whose head is `main`; fake statuses and check runs; changing a workflow; adding a ruleset | Pushing branches and opening PRs |
| **User (admin)** | Merging a PR that failed or skipped CI, also after posting a fake passing status | Merging a good PR with the same API call as the control panel |
| **Merge bot** (the agents' App, with a temporary bypass of one ruleset, since removed) | Merging a good PR that is behind `main`, one that fails CI, one with protected files that passes CI, or one at the wrong commit; updating `main` directly | Merging a good, up-to-date PR at its tested commit |

**Not tested:** merging from the control panel itself, the user's bypass for
protected files, a PR whose base branch is changed after its checks pass, and
PRs from forks. The merge bot's attempt on a PR that skipped CI doesn't count,
because the PR also had a conflict. Nobody can bypass that rule, and the user's
attempt without a conflict was refused.

### Merge bot tests in `hello`

Before auto-merge was turned on, the deployed code was run on 2026-12-01 with a
separate, temporary plan, real agents, CI and merges. The live bot stayed off. The bot's App could only bypass
"who can update `main`", for PRs only, and only during the test. Pull requests
38 to 40, 44 and 46 were merged automatically. For the first three, the merged
code was compared with the tested commit, and was identical.

| Test | Result |
| --- | --- |
| No bypass | GitHub refused the merges |
| An issue that depends on another | Started by itself after that merge was recorded |
| CI failure and conflicts | Sent back, fixed by the agents, then merged. One PR needed both tries. |
| PR behind `main`, without conflicts | Updated by the bot with a commit signed by GitHub, tested again, then merged |
| An agent closes an issue as completed | The issue that depends on it didn't start |
| Push after the run ended | Not accepted, and needs the user |
| 5 commits waiting for a release | Stopped merging |
| Stopped (the test's version of removing the repository from the config) | Did nothing |

**`Closes #n` closed nothing:** GitHub linked the issues, but didn't close them
when the bot merged. The App has no access to issues, which is probably why. So
finished issues stay open until the user closes them. Giving the App access just
to close them could let agents close any issue with `Closes #n`.

**Not tested:** this bot with a protected file (it reached the release limit
first; GitHub refused that for another App with the same kind of bypass), real
plans and their pages, notifications, several repositories, and a crash during a
merge (only in unit tests).

## Public repositories

Everything agents post to a public repository is public at once: branches, PRs,
issues and comments. Making it private again doesn't undo a leak.

### Required for public repositories that agents can write to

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
   *Met since 2026-12-01:* all the repositories are public. If a repository with
   sensitive data is added, don't put it in the same workbench as a public one.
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
   `phone-remote`, `workbench` or `docs`, scanned just before they went public.
   This covered all branches, tags and PR branches, plus issues, PRs, comments
   and their edit history, reviews, releases and Actions logs. In `infra`, which
   was already public, the only 3 matches were Access AUD tags in Actions logs.
   They identify an application and don't give access. The private key header in
   `workbench`'s tests has no key after it. **Scan any other repository just
   before it goes public.**
6. **Outside content is filtered.** *Running since 2026-12-01* ([workbench#29](https://github.com/BooperNet/workbench/pull/29)): only
   issues and comments by an explicit list of logins are used, and fork PRs
   aren't shown or handled. GitHub's `author_association` can't be used: our App
   sees the repository owner as `CONTRIBUTOR`, like anyone who has had a PR
   merged. Agents can still find outside text themselves.
7. **The user approves making that repository public.** *Approved for all
   repositories on 2026-12-01.*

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

*Set on 2026-12-01 for `hello`, `phone-remote`, `workbench` and `docs`, and read
back from GitHub:* secret scanning and push protection, approval for fork
workflows from all external contributors, read-only Actions tokens that can't
approve PRs, and the first ruleset on `main`. Only collaborators can post until
**2027-06-01, so renew that before then**. The agents' bot can still comment.
Set this limit again after making a repository public, and read it back: right
after the switch, GitHub can accept it without keeping it.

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

**Running since 2026-12-01, for `hello` only:** `hello` runs
commit `f7b56d5cdb93`. A live rollback worked: `hello` went back to its earlier
release ([deploy#4](https://github.com/BooperNet/deploy/pull/4)), and then
forward again ([deploy#5](https://github.com/BooperNet/deploy/pull/5)). The
release bot opened both PRs, and the user approved and merged them. GitHub
recorded the merge of deploy#5 as `pass`, so it needed no bypass. `update.sh` and `up.sh` only start its recorded image
([infra#9](https://github.com/BooperNet/infra/pull/9)). After a restart of the
VM, all 8 containers came back by themselves with the same images in about 21
seconds, including that release.
**`update.sh` still deploys whatever is on `main` for `phone-remote` and the
control plane.** The deployer can't handle them yet, because it checks a new
image without secrets, and they need secrets to start. It's run by hand:
merging a release doesn't deploy it.

Real containers on a separate network were used to test failed health checks,
restoring the earlier release when a new one fails after starting, not retrying
it, commits that aren't on `main`, unpinned base images, moved tags, starting
offline, and going back to an older release. **Not tested:** the changed `up.sh` and full `update.sh` on the live setup, and a
release PR that tries to change its own check.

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

- `infra/ops/update.sh` stops deploying `main`, and `infra/ops/up.sh` starts only
  recorded images, for every app that gets auto-merge. *Done for `hello`.*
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

Each step needs the ones before it. The release gate comes before auto-merge, but
it didn't need to come before going public. The user approves changes to running
gateways, production and the visibility of any new repository.

1. **Gateway write allowlist: done on 2026-12-01**
   ([workbench#26](https://github.com/BooperNet/workbench/pull/26)). It's running in every workbench, and a real run could still open a
   PR. Direct writes to `main` are tested against GitHub in step 4.
2. **Go public: done on 2026-12-01.** Token injection ([workbench#28](https://github.com/BooperNet/workbench/pull/28)), the leak check
   and kill switch ([workbench#27](https://github.com/BooperNet/workbench/pull/27)), and outside content filtering ([workbench#29](https://github.com/BooperNet/workbench/pull/29)) are
   running. The final secret scans were clean, all repositories are public, and
   the first rulesets are on. The kill switch hasn't been tested on a real
   workbench.
3. **Release gate** (started). *Done:* `deploy`, the deployer, `hello`'s first
   release, and its update paths. The release bot's first
   release, the VM restart and a live rollback are also done. *Left:* the tests
   listed under [Releases and the Mac](#releases-and-the-mac). `phone-remote` and the control plane follow in step 6,
   and need support for secrets first. *Done when* `hello` can be released and rolled
   back, and nothing unapproved can be deployed by `update.sh` or a restart.
4. **CI and auto-merge in `hello`** (started). *Done:* `ci`, CI in `hello`, all
   three rulesets, and the [tests above](#tested-in-hello). The merge bot
   is also built, deployed and [tested](#merge-bot-tests-in-hello)
   ([workbench#30](https://github.com/BooperNet/workbench/pull/30)). Auto-merge was
   turned on in `hello` on 2026-12-01, with the user's OK. *Left:* a first real
   plan, including a protected file. *Done when* GitHub refuses each of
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
6. **`phone-remote`, then `workbench`** (started). *Done:* CI, all three rulesets
   and tests of what the agents' App can do. *Left:* releases and auto-merge.
   Repeat the remaining tests in steps 3 and 4 for each one. Most of `workbench`
   should always need the user's review.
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
