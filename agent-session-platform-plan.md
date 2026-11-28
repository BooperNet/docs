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

## Concepts

- **Workbench**: one isolated container where an agent works. It has a set of
  repositories, a network policy, and a set of credentials. A workbench runs
  either interactive sessions or non-interactive runs.
- **Control plane** (name TBD): the one trusted service that creates and
  manages workbenches. It holds the credentials, enforces network policy,
  handles agent requests, shows pull requests and deployments for approval,
  and schedules work from plans.
- **Egress gateway**: the workbench's only way out to the network. It enforces
  the allowlist and adds credentials to outgoing requests.
- **Plan**: a set of GitHub issues with dependencies, priorities, acceptance
  criteria, and a usage estimate.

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
   privileged access. Workbenches can reach only its narrow request API.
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
                        - request API / MCP server for agents
                        - login console (interactive Claude login)
                        |
        ┌───────────────┼────────────────┐
        v               v                v
   Workbench A      Workbench B      Workbench C      (internal networks only)
        |               |                |
        └──── Egress gateway (per-workbench allowlist + credential injection)
                        |
                        v
     Anthropic, GitHub, package registries, approved hosts
```

- Each workbench is on its own internal Podman network with no route out
  except through the egress gateway, plus a narrow path to the control plane's
  request API.
- Workbenches are never on `boopernet-tunnel`. Only the control plane UI has a
  Tunnel route, and that route has its own Access application.
- The control plane talks to Podman through its API socket. No workbench ever
  sees that socket.

## Session modes

| | Interactive | Non-interactive |
| --- | --- | --- |
| Interface | Remote Control (claude.ai/code, Claude app) | Control plane UI (streamed logs) |
| Runs as | `claude remote-control --spawn worktree` | `claude -p --output-format stream-json` |
| Claude auth | Full claude.ai login (see below) | Long-lived token from `claude setup-token` |
| Started by | User | Scheduler or user |
| Questions and approvals | Answered in the Claude app | Run stops in a `blocked` state; resumed with `claude -p --resume` |

A non-interactive run that needs human judgement should stop and wait rather
than guess. Resuming a headless session interactively through Remote Control
(`--session-id`/`--continue`) is worth testing; see Open questions.

### Claude authentication

- **Non-interactive:** the control plane creates a `setup-token` once and
  provides it to each non-interactive workbench as `CLAUDE_CODE_OAUTH_TOKEN`.
  The token can only make model requests. Treat it as readable by the agent.
- **Interactive:** Remote Control rejects that token and requires a full
  claude.ai login. The control plane provides a **login console**: a browser
  terminal (for example xterm.js over a WebSocket) attached through the
  Podman exec API to `claude auth login` in the workbench. The user opens the
  login URL on their phone and pastes the code back. The console runs only the
  login command and the first-run Remote Control prompts, never a general
  shell.
- The login lives in the workbench's home volume and survives restarts.
  Whether one login can be shared across workbenches without the refresh
  tokens invalidating each other is untested.

## Credentials and secret injection

The egress gateway is an HTTPS proxy that, for approved hosts, decrypts the
request, replaces a placeholder credential with the real one, and re-encrypts
it.

- Each workbench trusts the gateway's private CA (`SSL_CERT_FILE`,
  `NODE_EXTRA_CA_CERTS`, `GIT_SSL_CAINFO`).
- Workbench environment variables hold placeholders, for example
  `GH_TOKEN=wb-placeholder-github`. The gateway swaps the placeholder for the
  real value only in the auth header, and only on hosts bound to that secret.
  A placeholder sent anywhere else is worthless.
- GitHub uses a **GitHub App**. The gateway mints short-lived installation
  tokens limited to the workbench's repositories and permissions, and
  refreshes them. Git over HTTPS and `gh` work unchanged.
- Anthropic traffic (Remote Control and the model API) passes through without
  decryption.
- Every injected request is logged with workbench, host, method, and path.
  Rules can also limit methods or paths per secret (for example, no `DELETE`,
  no repository-settings endpoints).

Limits, which need a fallback:

- Injection stops theft of the raw secret, not misuse. The agent can still do
  anything the credential allows on the approved host, so scopes must stay
  narrow.
- It only works for credentials sent in HTTP headers. SSH, database
  protocols, request signing (for example AWS SigV4), and clients that pin
  certificates need either a gateway-side implementation or a secret file in
  the workbench, which is then treated as exposed.
- Secret files are written by the control plane directly into the workbench
  (for example a tmpfs file), never returned through an MCP tool. Tool results
  end up in the session transcript, which Remote Control stores at Anthropic.

Initial implementation: mitmproxy with an addon for allowlist and injection,
configured by the control plane. Replace it with a purpose-built proxy if
needed.

## Network policy

- Default deny. Each workbench has an allowlist of domains. A base set is
  shared (Anthropic endpoints, GitHub, the package registries the workbench
  uses), plus per-workbench additions.
- Enforcement is at the network layer: the internal network has no route out,
  so ignoring the proxy settings doesn't help. Test for leaks through direct
  IP, DNS, and non-HTTP protocols.
- The gateway filters by domain. URL paths are only filtered on hosts where it
  decrypts traffic.
- Allowlist changes take effect without restarting the workbench.

## Agent requests

The control plane serves an MCP server to each workbench, authenticated with a
token per workbench. Tools:

- `request_egress(domain, reason)`
- `request_secret(name, scope, reason)`
- `request_repo(repo, permission, reason)`
- `report_status(state, summary)`

Requests appear in the control plane, with push notifications to the user, and
are approved, denied, or approved with changes (for example a narrower scope or
an expiry). The approval screen shows the exact domain, secret, and scope. The
agent's `reason` is shown as untrusted text, because code in a repository can
influence what the agent writes. Interactive sessions wait for the answer.
Non-interactive runs stop in the `blocked` state and are resumed after the
decision.

## Plans and scheduling

- Plans are GitHub issues. Sub-issues and "blocked by" links express
  dependencies, and a GitHub Project holds priority and status. GitHub is the
  source of truth; the control plane reads and updates it.
- Each issue has acceptance criteria and a usage estimate. The scheduler only
  starts an issue whose dependencies are closed.
- **Quota applies only to scheduled work.** Before starting a run, the
  scheduler checks the current usage reading and the plan's estimate, keeps a
  reserve for interactive work, and defers if the remainder isn't enough.
- After each run it records the actual usage reported by
  `claude -p --output-format json` against the estimate, so later estimates
  improve.
- If no reliable usage reading is available, it uses a conservative
  configured budget and shows that the number is an estimate.

## Pull requests and deployments

- Workbenches push branches and open PRs as the GitHub App. They can't merge,
  change repository settings, or touch workflows.
- The control plane lists open PRs across managed repositories with checks and
  diffs. The user approves through GitHub OAuth as themselves, so approvals
  come from the user's identity, never the bot's.
- Deployments use GitHub environments with required reviewers. The control
  plane shows pending deployments and approves them through the GitHub API.
- Updates arrive by GitHub webhook (a Tunnel path that skips Access and checks
  GitHub's signature instead) or by polling.
- Repository rules on `main`: require a PR, the user's approval, and passing
  checks, with no bypass.

## Trust zones and accepted risks

| Zone | Holds | Reachable from |
| --- | --- | --- |
| Control plane | Podman socket, GitHub App key, secret store, user's GitHub OAuth session, audit log | User through Access; workbenches only to the request API |
| Egress gateway | Real credentials at injection time, CA key | Workbenches (proxy port only) |
| Workbench | Code, placeholders, Claude auth, any approved secret files | Nothing inbound |

Accepted for now:

- The Podman socket gives the control plane control of the whole Podman VM,
  including `cloudflared`. The control plane must not run agent-written code.
- Claude auth inside a workbench is readable by its agent.
- Repositories with CI that uses secrets on PRs (for example `infra`) stay out
  of scope until PR workflows are shown to be safe from agent-written changes.
- The host is a Mac with a 2 GB Podman machine. More than one or two
  workbenches needs more RAM or the planned Linux host.

## Delivery plan

### Phase 0: Remote Control trial (done)

One hardened container running `claude remote-control --spawn worktree` under
tmux, used from a phone. Confirmed that Remote Control can replace a custom
session UI. Implemented in the `workbench` repo.

### Phase 1: Workbench template and non-interactive runs (built, exit pending)

Built in `workbench` PR #1 (`bin/wb`, `image/`). The exit test needs the
`setup-token` and GitHub credentials.

- A workbench image and compose template that take repos, an allowlist, and
  credentials as parameters.
- Non-interactive runs with `claude -p` and a `setup-token`, started by hand
  from an issue, with logs captured.
- **Exit:** a run started from an issue produces a PR from a fresh workbench.

### Phase 2: Egress gateway and secret injection (built, exit pending)

Built in `workbench` PR #1 (`gateway/`). There is one gateway per workbench,
on the workbench's internal network and its own egress network. Leak tests
pass. Injection, repo scoping and deny rules have been checked with a fake
token. The exit test needs the GitHub App.

- Internal network per workbench, default-deny gateway, allowlist reload.
- TLS interception for bound hosts, placeholder replacement, request logging.
  Anthropic traffic passed through.
- GitHub App with installation tokens limited per workbench, minted by the
  gateway.
- **Exit:** the agent can push and open PRs with no real token in the
  workbench, and leak tests (direct IP, DNS, other protocols) fail.

### Phase 3: Control plane MVP

- Service with Access application, Tunnel route, and in-service Access JWT
  verification (`new-tunnel-service` skill).
- Create, start, stop, and destroy workbenches; choose repos, allowlist, and
  secrets.
- PR list and approval through the user's GitHub OAuth; audit log.
- **Exit:** a workbench can be created from the phone and its PR approved
  there.

### Phase 4: Agent requests

- Request MCP server, approval UI, push notifications, live allowlist and
  secret updates, blocked and resumed non-interactive runs.
- **Exit:** an agent missing a domain requests it, the user approves on the
  phone, and the run continues.

### Phase 5: Plans and scheduling

- Read plans from GitHub issues and projects; dependency-ready queue; usage
  estimates and checks; recorded actual usage.
- **Exit:** a plan with dependent issues runs unattended within its estimate
  and stops when the quota check fails.

### Phase 6: Interactive workbenches and deployments

- Login console; Remote Control workbenches created from the control plane.
- Deployment approvals through GitHub environments.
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
  how fresh is it?
- Which domains do Remote Control and Claude Code actually need? Measure with
  the gateway in log-only mode before enforcing.
- Does mitmproxy handle git, `gh`, npm, and pip with injected credentials
  without breaking? Which tools need extra CA configuration? *So far:* `gh`
  and git (Basic auth via a credential helper) work with a combined CA bundle
  (`SSL_CERT_FILE`, `GIT_SSL_CAINFO`), and Claude Code works with
  `NODE_EXTRA_CA_CERTS`. npm and pip are passed through, not decrypted, so
  they need no CA. All of this is still untested with a real token.
- `contents: write` also allows merging through the API, so the gateway
  blocks merge endpoints and GraphQL mutations, and pushes to `main` (seen in
  `git-receive-pack`). Bodies over 20 MB can't be inspected, so those rules
  fail closed. Repository rules on `main` remain the primary control.
- Podman machine virtiofs serves stale file contents to long-running
  processes, so policy updates are pushed into the gateway with exec rather
  than through a bind-mounted file. The control plane should do the same.
- How should the control plane get secrets from Proton Pass, given that
  `pass-cli` needs an interactive login?
- Can PR workflows in `infra` be changed so that agent-written PRs never get
  secrets (for example, plan only on approved runs)?
- Name for the control plane.
