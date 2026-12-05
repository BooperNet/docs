# Workbench: Agent Session Platform Plan

## Goal

Run AI agent work across several repositories with as much autonomy as is
safe. Agents should be able to do almost anything inside their own workspace
on their own. The places where their actions leave that workspace (network,
credentials, merges, deployments) are controlled, approved by the user, and
recorded.

This is an experiment in managing AI workflows securely. Its success measure
is how much an agent can do unattended without the user giving up control of
anything that matters.

The [autonomous delivery plan](autonomous-delivery-plan.md) covers what comes
next: automatic merges, release approval, public repositories, issues without
plans, and issues that cover several repositories. This document describes how
things work until those changes are built.

## Concepts

- **Workbench**: an isolated environment where an agent works: its own
  networks, egress gateway, volumes, repositories with per-repo permissions,
  network allowlist, and credentials. A workbench is **headless** (runs
  `claude -p`, one fresh container per run) or **interactive** (a Remote
  Control session), and it is either **linked to a plan** or **standalone**.
- **Control plane** ("Workbench" in the UI for now): the one trusted service
  that creates and manages workbenches. It holds the credentials, enforces
  network policy, handles agent requests, shows pull requests for approval,
  and schedules work from plans.
- **Egress gateway**: the workbench's only way out to the network. It enforces
  the allowlist and adds credentials to outgoing requests.
- **Plan**: a GitHub parent issue with sub-issues and a GitHub Project, plus a
  setup (repositories, permissions, credentials, hosts) stored in the control
  plane.
- **Access rules**: the network rules and stored credentials that workbenches
  draw from.

## Design principles

1. **Freedom inside, control at the edges.** Inside a workbench the agent can
   install, build, test, commit, and run anything. Network access,
   credentials, merges, and deployments are the controlled boundaries.
2. **Agents ask; the user decides.** An agent that is missing access requests
   it from the control plane instead of failing or working around it. The user
   approves or denies, and the decision is recorded.
3. **Agents never hold raw secrets where avoidable.** Credentials are added to
   requests by the egress gateway on approved hosts. A workbench holds only
   worthless placeholders.
4. **Each workbench gets only what its task needs.** Separate containers,
   networks, tokens, and allowlists for each workbench. Nothing is shared
   between workbenches by default.
5. **The control plane is the crown jewel.** It is the only component with
   privileged access. Workbenches have no network path to it; their requests
   reach it through files their gateway writes.
6. **Everything is auditable.** Every request, approval, injected credential
   use, and state change is recorded.

## Architecture

```text
Phone / laptop
  |  claude.ai/code or Claude app (interactive sessions, via Remote Control)
  |  Control plane UI (HTTPS, Cloudflare Access)
  v
Cloudflare Tunnel ──> Control plane (trusted)
                        - workbench lifecycle (Podman API)
                        - secret store, GitHub App key
                        - plans, scheduler, approvals, audit log
                        - agent requests: decisions, resuming runs
                        - login console (interactive Claude login)
                        |
        ┌───────────────┼────────────────┐
        v               v                v
   Workbench A      Workbench B      Workbench C      (internal networks only)
        |               |                |
        └──── Egress gateway (one per workbench: allowlist, credential
                        |     injection, request API / MCP server)
                        |
                        v
     Anthropic, GitHub, package registries, approved hosts
```

- Each workbench is on its own internal Podman network with no route out
  except through the egress gateway. The gateway also serves the request API,
  so a workbench has no network path to the control plane.
- Workbenches are never on `boopernet-tunnel`. Only the control plane UI has a
  Tunnel route, and that route has its own Access application.
- The control plane talks to Podman through its API socket. No workbench ever
  sees that socket.

## Workbenches

Two independent choices:

| | Linked to a plan | Standalone |
| --- | --- | --- |
| **Headless** | The plan's scheduler starts its ready, approved issues here, one fresh container per run. Setup comes from the plan. | You start runs on any open issue in its repositories. Setup is the workbench's own. |
| **Interactive** | A Remote Control session with the plan's setup, for working on the plan's issues by hand. Never used by the scheduler. | A general Remote Control session with its own setup. |

- **Setup.** A linked workbench uses the plan's setup. Editing the plan's
  setup applies it to every workbench linked to the plan, live for the
  gateway and on the next run or restart for environment variables. A
  standalone workbench has its own setup, edited in its settings.
- **Additions on top of the setup.** Approved agent requests and an issue's
  own additions (for example one extra host for one run) are layered on top
  and keep their own expiry. Changing the plan's setup keeps them.
- **Linking and unlinking.** Linking a standalone workbench to a plan
  replaces its setup with the plan's, after confirmation. Unlinking keeps the
  current setup as the workbench's own.
- **One scheduler target.** A plan has at most one linked headless workbench,
  which the scheduler uses. It can have any number of linked interactive
  workbenches.
- **Starting interactive work on an issue.** An interactive workbench gets
  the issue's approved text as a file in the workspace. Whether a Remote
  Control session can start with a prompt already in it is untested.

| | Headless | Interactive |
| --- | --- | --- |
| Interface | Control plane UI (streamed logs) | Remote Control (claude.ai/code, Claude app) |
| Runs as | `claude -p --output-format stream-json` | `claude remote-control --spawn worktree` |
| Claude auth | Long-lived token from `claude setup-token` | Full claude.ai login (see below) |
| Started by | Scheduler (linked) or user | User |
| Questions and approvals | Run stops in a `blocked` state; resumed with `claude -p --resume` | Answered in the Claude app |

A headless run that needs human judgement should stop and wait rather than
guess. Resuming a headless session interactively through Remote Control
(`--session-id`/`--continue`) is worth testing; see Open questions.

### Claude authentication

- **Headless:** the user creates a `setup-token` once and stores it with
  `wb secret claude`. It can only make model requests. Runs get a placeholder in
  `CLAUDE_CODE_OAUTH_TOKEN`, and the gateway adds the real token
  ([workbench#28](https://github.com/BooperNet/workbench/pull/28)). To do that, it decrypts headless runs' traffic to
  `api.anthropic.com`, but doesn't log or store its content.
- **Interactive:** Remote Control rejects that token and requires a full
  claude.ai login. The control plane provides a **login console**. It isn't a
  terminal: `claude auth login` works without one, so the control plane runs
  only that command in the workbench, shows its link only if it is claude.ai's
  authorize page, and sends back nothing but the code the user pastes.
  Remote Control's first-run prompts are shown as untrusted text and answered
  with a fixed set of keys, never typed text.
- The login lives in the workbench's home volume and survives restarts.
  Whether one login can be shared across workbenches without the refresh
  tokens invalidating each other is untested.

## Credentials and secret injection

Credentials are stored in the control plane's secret store. The value is
entered once, write-only, and never shown again. Each credential has a name,
a default environment variable, a delivery mode, the hosts it is for, the
header it goes in, and a description of what it can do. Workbenches (or a
plan's setup) attach credentials; each attached credential becomes an
environment variable in the workbench, and its name can be changed per
workbench.

- **Injected** (the default): the variable holds a placeholder, for example
  `CLOUDFLARE_API_TOKEN=wb-placeholder-cloudflare-api`. The egress gateway
  decrypts requests to the credential's hosts and swaps the placeholder for
  the real value in the configured header. A placeholder sent anywhere else
  is worthless. The credential's hosts join the workbench's allowlist.
- **Exposed:** the variable holds the real value. Only for clients the gateway
  can't inject into (database URLs, SSH, request signing, certificate
  pinning). Treated as readable by the agent and anything it runs, and shown
  with a warning everywhere it is attached.
- Variable names can't shadow what the workbench sets itself (`GH_TOKEN`,
  proxy and CA variables, `CLAUDE_CODE_OAUTH_TOKEN`).
- Replacing a value doesn't change placeholders, so injected credentials
  rotate without restarts. Detaching an injected credential makes its
  placeholder worthless at once.
- Each workbench trusts its gateway's private CA (`SSL_CERT_FILE`,
  `NODE_EXTRA_CA_CERTS`, `GIT_SSL_CAINFO`).
- Interactive workbenches' Anthropic traffic (Remote Control and the model API)
  passes through without decryption, unless a credential is attached for that
  host. Headless runs' model traffic is decrypted to add the Claude token.
- Every injected request is logged with workbench, host, method, and path.

### GitHub

GitHub uses a **GitHub App** and `GH_TOKEN=wb-placeholder-github`. Git over
HTTPS and `gh` work unchanged.

- **Per-repo permissions.** A setup grants each repository its own access to
  code, pull requests and issues (none, read or write), and actions and
  checks (none or read). A token's permissions apply to every repo in it, so
  the gateway mints one short-lived installation token per distinct
  permission set and picks the token by the repository a request targets.
- Git and REST requests name the repository in the path. GraphQL requests
  name it in the body, often only as a node ID; the gateway resolves node IDs
  through the API and caches them, and uses the most restricted token (or
  refuses a mutation) when it can't tell.
- The App's own permissions are the ceiling. It has no Workflows,
  Administration, Secrets or Environments permission.
- The gateway has an allowlist for GitHub writes
  ([workbench#26](https://github.com/BooperNet/workbench/pull/26)): pushes only to `wb/*`, and specific PR and issue changes. It
  refuses any write it can't fully read. The older deny rules still apply on
  top, but missed several ways to change `main`.
- The gateway also blocks GitHub requests that seem to contain a credential.
  Repeated blocked attempts lock the workbench until the user unlocks it on the
  Mac ([workbench#27](https://github.com/BooperNet/workbench/pull/27)).
- All repositories are public. On `main` in every one except `infra`, GitHub
  requires PRs and blocks force pushes and deletion, also for admins. In
  `hello`, `phone-remote` and `workbench`, it also requires CI. In those and
  `docs`, it stops agents from merging. The delivery plan adds the rest.

Limits, which need a fallback:

- Injection stops theft of the raw secret, not misuse. The agent can still do
  anything the credential allows on its hosts, so scopes must stay narrow.
- Exposed credentials can end up in logs and transcripts. Remote Control
  stores interactive transcripts at Anthropic.

Implementation: mitmproxy with an addon for allowlist and injection, one
gateway per workbench, configured by the control plane (see the `workbench`
repo). Replace it with a purpose-built proxy if needed.

## Network policy

- Default deny. Network rules are managed centrally in two tiers:
  - **Base**: allowed for every workbench (Anthropic endpoints, GitHub,
    package registries). Kept to what Claude Code, git and package installs
    need.
  - **Library**: hosts a workbench (or a plan's setup) can switch on.
    Approved requests and hosts added on a workbench land here.
- Renaming or deleting a rule applies to every workbench using it. Moving a
  base rule to the library can keep it switched on for existing workbenches.
- A workbench's allowlist is the base, the library hosts it switched on, the
  hosts of its injected credentials, and request approvals with their expiry.
- Enforcement is at the network layer: the internal network has no route out,
  so ignoring the proxy settings doesn't help. Test for leaks through direct
  IP, DNS, and non-HTTP protocols.
- The gateway filters by domain. URL paths are only filtered on hosts where it
  decrypts traffic.
- Allowlist changes take effect without restarting the workbench.

## Agent requests

Each workbench's gateway serves an MCP server at `http://workbench.internal/mcp`
and answers it itself. It needs no token: each workbench has its own gateway,
so the gateway identifies the workbench. The gateway writes requests to its log
directory, where the control plane reads them. Decisions come back with the
policy. This replaced an MCP server on the control plane, which would have
given agents a network path to the service holding the Podman socket. Tools:

- `request_egress(domain, reason)`
- `request_secret(name, scope, reason)`
- `request_repo(repo, permission, reason)`
- `request_variable(name, suggested_value?, reason)`: a non-secret setting
- `ask_user(question, options, context?)`: a decision, with 2 to 6 ready-made
  answers
- `list_credentials()`: every stored credential (name, description, scope,
  hosts, delivery; never the value), and which are attached here and as what
- `check_requests()`: this run's requests and questions, with the user's
  decisions and answers
- `report_status(state, summary)`

Requests appear in the control plane, with push notifications to the user, and
are approved, denied, or approved with changes. Approvals can only narrow what
was asked (a host within the requested pattern, read instead of write) and
always carry an expiry (this run, a time, or never). The approval screen shows
the exact domain, credential and scope, and for a credential the environment
variable it will create. Wildcards, credentials and repository access have no
one-tap approval. The agent's `reason` is shown as untrusted text, because code
in a repository can influence what the agent writes. Interactive sessions wait
for the answer. Headless runs stop in the `blocked` state and are resumed
once all their requests are decided.

Agents can see which credentials exist so they request the right one by name
instead of guessing. The trade-off is that a compromised agent can also see
which services the user has credentials for. Using one still needs approval.

A setup can also have plain variables: non-secret `NAME=value` pairs that the
agent can read. When an agent asks for one, the user always gives the value.
Names that affect how programs start, load code or find servers are refused,
because an approval can outlive the run that asked.

For a question, the user picks one of the agent's answers or writes their own.
The question and its options are untrusted text, and an answer never gives
access to anything.

Approved access is kept separately from the setup, each with its own expiry.
The gateway enforces time limits itself, even if the control plane is down.
Access for one run applies only while that run is the workbench's current one.
Connections that are already open aren't cut when access ends.

Push notifications use ntfy, off by default, with a random topic shown only in
the control plane. The ntfy server can read the messages, so they contain only
the workbench name and the kind of event.

## Plans and scheduling

### GitHub is the source of truth for the work

| On GitHub | In the control plane |
| --- | --- |
| Plan: a parent issue whose Markdown body describes it, and its sub-issues | The plan's setup (repositories and permissions, credentials, hosts) and its linked workbenches |
| Issue: title and Markdown body, as is | The last **approved version** of each issue |
| Dependencies: "blocked by" links | Runs, sessions, actual usage, estimate history |
| Priority, estimate, status and order: fields on a GitHub Project | Audit log |

- Nothing is parsed out of issue bodies. Acceptance criteria, context and
  notes are whatever the description says.
- Setup is never read from issues, because agents can edit issues.
- The control plane writes to GitHub with the user's OAuth identity, so plans
  and issues it creates are authored by the user.

### Agents edit; the user approves

- Agents can create, edit and comment on issues with the App token. They get
  no Projects permission, so priority, status and order stay the user's.
- The control plane keeps a snapshot of each issue as last approved by the
  user: title, body, dependencies and estimate. Edits by anyone else make the
  issue **changed since approval**; the UI shows a word-level diff of the title
  and the body's Markdown source, plus dependencies and estimate, with who made
  the change. GitHub attributes every agent edit to the App, so the control
  plane matches edits to the workbench and run through the gateway's request
  log.
- The user approves the change, reverts the issue on GitHub to the approved
  version, or edits it further. The user's own edits through the control plane
  are approved as they are saved.
- **Runs use the approved version** as their prompt, never the current text.
  The scheduler doesn't start an issue that is unapproved or changed since
  approval.
- Issues created by agents, or by anyone on GitHub, outside a plan go to an
  **Unplanned** list. The user adds them to a plan (which approves them) or
  closes them as not planned.
- A dependency counts as done only when the user closed it as completed or
  merged its PR with "Closes #n". Closed by an agent, or as not planned,
  doesn't count. Project status isn't used, because GitHub sets it to Done for
  any closed issue. Dependent issues wait for the user's merge: there are no
  stacked branches or automatic merges. *Planned:* automatic merges, tracked in
  the control plane's own records (see the
  [delivery plan](autonomous-delivery-plan.md#process-and-gates)).
- Approving, editing and reverting are refused if the issue changed after the
  user opened it. Text that isn't approved yet is shown as source, with
  invisible characters written out.

### Scheduling

- The queue is ordered by priority, then position in the Project. The
  scheduler starts the first issue that is ready (dependencies done),
  approved and unchanged since approval, in the plan's headless workbench.
- **Quota applies only to scheduled work.** Before starting a run, the
  scheduler checks the current usage reading and the issue's estimate, keeps a
  reserve for interactive work, and defers if the remainder isn't enough.
- After each run it records the actual usage reported by
  `claude -p --output-format json` against the estimate, so later estimates
  improve.
- Readings come from Claude Code's `rate_limit_event`. If the last one is more
  than 10 minutes old when an issue is ready, a tiny, locked-down Claude run
  gets a new one. **Without a usable reading, nothing scheduled starts**; there
  is no fallback budget. Reserves default to 30% of the 5-hour window and 20%
  of the weekly one. The number of tokens per percent is a cautious setting,
  because Claude doesn't report it.
- One scheduled run at a time, across all plans. Each attempt is saved before
  its run starts, and only the user can run an issue again. New plans start
  paused. A plan pauses when a finished run went over its estimate, or a run
  couldn't be started.

## Pull requests and deployments

- Workbenches push branches and open PRs as the GitHub App. They can't merge,
  change repository settings, or touch workflows.
- The user can send a PR back to its agent with a comment; the run's session
  resumes with it.
- The control plane lists open PRs across managed repositories with checks and
  diffs. The user approves through GitHub OAuth as themselves, so approvals
  come from the user's identity, never the bot's.
- Updates arrive by GitHub webhook (a Tunnel path that skips Access and checks
  GitHub's signature instead) or by polling.
- **`hello` only runs approved releases**, which are PRs in
  [`deploy`](https://github.com/BooperNet/deploy), outside the control plane.
  The deployer is run by hand. **The other apps have no approval gate yet:**
  `infra/ops/update.sh` deploys whatever is on their `main`.
- *Planned:* releases for the other apps, and automatic merges enforced by
  rulesets. This replaces the earlier
  idea of approving deployments in the control plane with GitHub environments.
  See the [delivery plan](autonomous-delivery-plan.md).

## Control plane UI

Phone first, with a sidebar layout on desktop. A clickable mockup on mock data
lives in `workbench/control/` (React, Vite); its `src/shared/types.ts` is the
API contract for the Phase 3 server.

- **Inbox**: everything waiting on the user: agent requests, blocked runs,
  issues changed since approval, unplanned issues, and PRs.
- **Workbenches**: list, create (mode, plan link, setup), and each
  workbench's overview, runs and settings (network and credential checklists,
  gateway mode, resources, destroy).
- **Plans**: queue, new plan and plan settings (setup), issue detail with the
  approval diff and run actions, the Unplanned list, and the usage panel.
- **Access**: network rules (base and library) and stored credentials, with
  their usage across workbenches.
- **Activity**: the audit log and egress across workbenches.
- **Login console** for interactive workbenches.

Agent-written text (request reasons, blocked-run questions, issue bodies they
edited) is always shown marked as untrusted. Markdown is rendered without
passing any HTML through, and link targets are shown.

## Trust zones and accepted risks

| Zone | Holds | Reachable from |
| --- | --- | --- |
| Control plane | Podman socket, GitHub App key, secret store, user's GitHub OAuth session, audit log | User through Access; workbenches have no path to it |
| Egress gateway | Real credentials at injection time, CA key | Workbenches (proxy port only, including the request API) |
| Workbench | Code, placeholders, claude.ai login (interactive only), any exposed credentials | Nothing inbound |

Accepted for now:

- The Podman socket gives the control plane control of the whole Podman VM,
  including `cloudflared`. The control plane must not run agent-written code.
- **Interactive agents can read their claude.ai login.** This is accepted, also
  for public repositories, because the user takes part in those sessions.
  Headless agents only get a placeholder.
- **The gateway can read headless runs' Claude traffic**, because it adds the
  token.
- Repositories with CI that uses secrets on PRs (for example `infra`) stay out
  of scope until PR workflows are shown to be safe from agent-written changes.
- The host is a Mac with a 6 GiB Podman machine. A headless run is capped at
  1 GiB and an interactive workbench at 1.5 GiB; more than a few at once
  needs more RAM or the planned Linux host.

## Delivery plan

### Phase 0: Remote Control trial (done)

One hardened container running `claude remote-control --spawn worktree` under
tmux, used from a phone. Confirmed that Remote Control can replace a custom
session UI. Implemented in the `workbench` repo.

### Phase 1: Workbench template and headless runs (done)

Built in `workbench` PR #1 (`bin/wb`, `image/`). Exit passed on 2026-11-28: a
run on `hello#4` in a fresh workbench opened `hello#5` as the App's bot, using
the subscription's `setup-token` (no API key).

- A workbench image and compose template that take repos, an allowlist, and
  credentials as parameters.
- Headless runs with `claude -p` and a `setup-token`, started by hand
  from an issue, with logs captured.
- **Exit:** a run started from an issue produces a PR from a fresh workbench.

### Phase 2: Egress gateway and secret injection (done)

Built in `workbench` PR #1 (`gateway/`). There is one gateway per workbench,
on the workbench's internal network and its own egress network. Exit passed
with the real GitHub App: the push and PR used injected installation tokens,
the 16 leak and policy checks pass, and merging the PR from inside the
workbench (REST, GraphQL, `gh pr merge`) was refused.

- Internal network per workbench, default-deny gateway, allowlist reload.
- TLS interception for bound hosts, placeholder replacement, request logging.
  Anthropic traffic passed through.
- GitHub App with installation tokens limited per workbench, minted by the
  gateway.
- **Exit:** the agent can push and open PRs with no real token in the
  workbench, and leak tests (direct IP, DNS, other protocols) fail.

### Phase 3: Control plane MVP (built, deploy pending)

UI mockup in `workbench` PR #2; server, live UI, gateway and `wb` changes in
`workbench` PR #3; Access application and route in `infra` PR #8. The server
drives `bin/wb` (one implementation of policy and containers) through the
Podman socket and shares `WB_HOME` with it. Checked locally against real
Podman and GitHub; the exit test waits for the deploy (App client secret,
infra apply, AUD secret).

- Service with Access application, Tunnel route, and in-service Access JWT
  verification (`new-tunnel-service` skill).
- Create, start, stop, and destroy standalone headless workbenches; per-repo
  permissions, network rules, and stored credentials as environment
  variables. The gateway gains multiple named credentials and one token per
  permission set.
- PR list and approval through the user's GitHub OAuth; audit log.
- **Exit:** a workbench can be created from the phone and its PR approved
  there.

### Phase 4: Agent requests (built, exit test on the phone pending)

Built in the `workbench` repo (branch `phase-4-agent-requests`). Tested locally
on 2026-11-29 with a real agent: it was denied a host, requested it and stopped
as blocked. After approval through the HTTP API the run resumed by itself and
finished, and its access was removed. The UI and notifications haven't been
tried on a phone yet. Interactive workbenches get the request tools in Phase 6.

- Request MCP server, approval UI, push notifications, live allowlist and
  secret updates, blocked and resumed headless runs.
- **Exit:** an agent missing a domain requests it, the user approves on the
  phone, and the run continues.

### Phase 5: Plans and scheduling (built, phone test pending)

Built in the `workbench` repo (branch `phase-5-plans`). Tested on 2026-11-29 in
`hello` with real agents, GitHub and a Project: a run used the approved text
after the issue was changed on GitHub; the scheduler ran an issue, which opened
a PR, while the issue that depends on it waited; nothing ran again after a
restart; and a ready issue didn't start without enough quota. Unblocking by
closing an issue as completed was tested without agents. Still to do: a
scheduled run after a merge, and trying the UI on a phone.

- Plans as parent issues, sub-issues and Projects; new plan and plan setup;
  linked workbenches; approved versions with change review; Unplanned list;
  dependency-ready queue; usage estimates and checks; recorded actual usage.
- **Exit:** a plan with dependent issues runs unattended, except for the
  user's reviews and merges. It stays within its estimates, and nothing
  scheduled starts when the usage check fails or there is no usable reading.

### Autonomous delivery (started)

This comes before Phase 6. Its steps and exit tests are in the
[delivery plan](autonomous-delivery-plan.md#build-order). These have been running
since 2026-12-01: the gateway's write allowlist ([workbench#26](https://github.com/BooperNet/workbench/pull/26)), the leak check and
kill switch ([workbench#27](https://github.com/BooperNet/workbench/pull/27)), Claude token injection ([workbench#28](https://github.com/BooperNet/workbench/pull/28)) and the filter for
outside content ([workbench#29](https://github.com/BooperNet/workbench/pull/29)). All repositories are public.

### Phase 6: Interactive workbenches (in progress)

- Login console; interactive workbenches, standalone or linked to a plan,
  created from the control plane.
- [workbench#64](https://github.com/BooperNet/workbench/pull/64): standalone
  interactive workbenches from the panel, the login console, and the request
  tools (including previews) in interactive sessions. Linking one to a plan
  comes later.
- **Exit:** an interactive workbench can be created and logged in to entirely
  from the phone.

### Phase 7: Hardening

- Backups of control plane data, retention, health checks and alerts, recovery
  after host sleep and restart, credential rotation, upgrade procedure.

## Open questions and experiments

- Can several workbenches share one claude.ai login, or does refresh token
  rotation log them out of each other? If not, is one login per interactive
  workbench acceptable?
- Can a headless `claude -p` session be resumed under Remote Control?
- What supported usage signal exists for the 5-hour and weekly windows, and
  how fresh is it? *So far:* none is documented. `rate_limit_event` has both
  windows' usage in every run checked, also with Haiku. It only arrives during
  runs.
- Which domains do Remote Control and Claude Code actually need? Measure with
  the gateway in log-only mode before enforcing.
- Does mitmproxy handle git, `gh`, npm, and pip with injected credentials
  without breaking? Which tools need extra CA configuration? *So far:* `gh`
  and git (Basic auth via a credential helper) work with a combined CA bundle
  (`SSL_CERT_FILE`, `GIT_SSL_CAINFO`), and Claude Code works with
  `NODE_EXTRA_CA_CERTS`. npm and pip are passed through, not decrypted, so
  they need no CA. All of this is still untested with a real token.
- Can deny rules keep a token with `contents: write` from changing `main`?
  *Answered:* no. Offline tests found direct REST and GraphQL writes, and
  disguised GraphQL merges, that the rules missed. The allowlist in
  [workbench#26](https://github.com/BooperNet/workbench/pull/26) replaces them
  as the main control in the gateway. Pushes over 20 MB can't be inspected, so
  they are still refused. Rulesets on `main` are still needed as a separate
  layer.
- Podman machine virtiofs serves stale file contents to long-running
  processes, so policy updates are pushed into the gateway with exec rather
  than through a bind-mounted file. The control plane does the same (through
  `wb`).
- Do GitHub's sub-issue and dependency APIs cover creating and editing plans
  with the App and with user OAuth? Does the Projects API support setting the
  order of items? *Answered:* yes to both, tested live. GitHub refuses
  dependency loops. The App needs the organization's Projects permission, and
  tokens with an agent's permissions can't read or change Projects.
- How reliably can GraphQL requests be attributed to a repository (node ID
  resolution), so the right per-repo token is used? *So far:* the gateway uses owner/name variables,
  `repository(...)` literals and node IDs (resolved through the API with each
  group's token, cached), refuses requests that span permission groups, and
  falls back to the first group's token when nothing names a repo. Untested
  with more than one group against GitHub (the App is on one repo).
- Can a Remote Control session be started with a prompt, so an interactive
  workbench opens on an issue?
- Can agent edits to issues always be matched to a workbench and run through
  the gateway log, given GitHub attributes them all to the App? *So far:* no.
  It's a best guess, used only when exactly one workbench fits.
- How should the control plane get secrets from Proton Pass, given that
  `pass-cli` needs an interactive login?
- Can PR workflows in `infra` be changed so that agent-written PRs never get
  secrets (for example, plan only on approved runs)?
- Name for the control plane ("Workbench" in the UI for now).
