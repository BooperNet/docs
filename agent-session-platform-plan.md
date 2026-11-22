# Workbench: Agent Session Platform Plan

## Goal

Build a reusable, single-machine environment for asynchronous agent work across
multiple applications. A persistent dev container hosts the orchestrator and
agent runtime. The user manages plans of dependent tasks, and Workbench
schedules ready work against the available Claude Code subscription quota.
For each task, it creates a Git worktree, performs the work, then pushes a
branch and opens a pull request. The user can message the orchestrator and
follow progress from a browser on different devices.

The initial host is a Mac running Podman. The container has one predefined
resource profile and network policy shared by all tasks. The design should be
portable to a dedicated Linux host later.

## Current starting point

- The `hello` repo is a small containerized service used to test the
  Cloudflare Tunnel.
- The `infra` repo manages the `boopernet.dev` Cloudflare zone, Tunnel, DNS
  routes, Cloudflare Access, and the local Podman connector.
- The connector and `hello` service use the shared `boopernet-tunnel` network.
- The Terraform route map creates DNS and Tunnel ingress, but routes are not
  automatically protected by Access. Access must be configured for each
  control-plane hostname before it is exposed.
- The existing Tunnel network provides inbound app routing; it does not
  enforce outbound domain restrictions.

Keep the platform implementation, including its web UI and runtime, in the
`workbench` repo. Continue to manage Cloudflare and host deployment in the
existing `infra` repo, and use this docs repo for design and operating
documentation.

## Proposed architecture

```text
Browser on phone/laptop
        |
        | HTTPS, authenticated by Cloudflare Access
        v
Cloudflare Tunnel on the host
        |
        v
One persistent dev container
  - Web UI and API
  - Orchestrator and agent runtime
  - Plan, task queue, and quota-aware scheduler
  - Durable plan, run, message, usage, and event store
  - Git worktree and PR workflow
        |
        +---- scheduled task A worktree (same container and security boundary)
        +---- scheduled task B worktree (same container and security boundary)
```

The browser UI is the initial user channel. It sends messages through an
authenticated API and receives live updates through server-sent events (SSE).
SQLite is the source of truth, so reconnecting devices can retrieve messages
and events missed while offline.

Plans contain tasks with dependencies, priorities, acceptance criteria, and
status. The scheduler selects dependency-ready tasks and decides when to run
them based on configured usage limits, observed provider usage, and any
reserved quota for interactive work. The UI shows the plan, queue, schedule,
and the source and freshness of quota information.

Each task has a durable conversation, status, usage record, event history, and
its own Git worktree and branch. User messages go to the orchestrator, which
can respond, request approval, or run agent work in the task's worktree. The
agent reports progress, questions, and results through the orchestrator. On
completion, the system pushes the branch and creates a pull request for human
review. Eligible pull requests may be auto-merged by a trusted merge path
after repository protections and required checks pass; the task agent cannot
bypass those gates.

Worktrees prevent checkout and branch collisions, but tasks still share the
container's operating system, processes, credentials, network, and resource
limits. They are workflow isolation, not a security sandbox.

## Security principles and accepted tradeoffs

- Expose only the control-plane UI/API through the Cloudflare Tunnel. Do not
  expose container-management APIs or unrelated host services.
- Add a dedicated Cloudflare Access application and policy for the
  control-plane hostname before adding its Tunnel route. Verify that direct
  access is denied and that the origin cannot be reached around Access.
- Use one reviewed, fixed outbound allowlist for the container. Enforce it
  outside the agent process with a proxy or host-level policy; DNS filtering
  alone is insufficient. Every task inherits the same allowed destinations.
- Keep the container off the host's Podman socket, home directory, SSH agent,
  and unrelated credentials. It should not be able to create privileged
  containers or administer the host.
- Treat all code executed by an agent as able to access the container's
  workspaces, processes, configured network, and any credentials made
  available inside it. Worktrees do not reduce this access.
- Do not put Proton Pass authentication or a broad `pass-cli` session in the
  agent container. Use `pass-cli` from trusted host-side setup for operator
  tasks. If a test secret must be available to agent-run code, use a
  disposable, least-privileged test credential and assume it can be exposed.
- Use a narrowly scoped GitHub App or equivalent for branch pushes and PR
  creation, with no merge-bypass or repository-administration permissions.
  Prefer keeping its credential outside the agent process and exposing only a
  constrained publishing operation. If the credential is accessible inside
  the container, assume any task can read or exfiltrate it.
- Keep merge authority outside the task agent. Auto-merge may be enabled only
  for repositories with required checks and branch protections configured;
  merge only when all required checks and any configured review gates pass.
  Never let the agent bypass these rules or change repository protections.
- Never put credentials in prompts, images, source control, Terraform state,
  or retained logs. Redact secrets from logs and review PRs according to the
  repository's merge policy.
- Schedule within the Claude Code subscription's documented limits. Use
  supported usage signals when available; do not scrape undocumented endpoints
  or use multiple sessions/accounts to bypass limits. If remaining quota or
  reset timing is unknown, the scheduler must use a conservative configured
  budget or pause for user input rather than claim precise availability.
- Persist an auditable record of user commands, approvals, task actions, and
  results.

This design is intended initially for one trusted user and known repositories.
It accepts a larger blast radius than one-container-per-task isolation in
exchange for simpler startup and operations. Do not run untrusted
third-party code or provide production credentials in this environment.

## Delivery plan

### Phase 0: Decisions and threat model

- Choose the orchestrator/agent runtime and define its tool interface.
- Confirm Podman as the initial runtime and document how the Mac's Podman
  machine is managed.
- Define the user identity and device access policy for Cloudflare Access.
- Decide which repositories the container may clone or modify and classify
  what source code, logs, and test data may leave the machine.
- Select the fixed outbound allowlist and define the permitted GitHub
  operations and test credentials.
- Verify the supported Claude Code subscription authentication, automation
  terms, usage signals, five-hour window behavior, and weekly limit/reset
  behavior.
- Define how much quota to reserve for interactive requests and what the
  scheduler should do when quota data is stale or unavailable.
- Decide whether tasks run serially for the MVP; worktrees alone do not make
  concurrent execution safe.

**Exit criteria:** documented trust boundary, accepted shared-container risks,
runtime assumptions, fixed allowlist, and credential policy. No production
credentials are in scope. The quota input source, safety reserve, and
pause/defer behavior are also defined.

### Phase 1: Persistent dev container and local control plane

- Create the `workbench` repo and a pinned dev-container image with a non-root
  user and one explicit resource profile.
- Add a minimal control-plane service and browser UI with plans, task status,
  one conversation per task, and message history.
- Store plans, tasks, messages, state transitions, quota observations, and
  events durably in SQLite.
- Add an authenticated API for sending user messages and retrieving history.
- Stream live updates with SSE; ensure reconnects recover persisted events.
- Keep the agent runtime and control plane in the same container, but avoid
  mounting host credentials or the container-runtime socket.

**Exit criteria:** a user can start a task, send follow-up messages
asynchronously, disconnect, and later see the complete conversation and
status.

### Phase 2: Plan management, quota-aware scheduling, and task execution

- Represent plans as tasks with dependencies, priority, acceptance criteria,
  estimates, and user-visible status. Let the orchestrator propose plan
  changes, with user approval for material changes.
- Add a queue that runs only dependency-ready tasks and starts with one active
  task at a time.
- Track Claude Code usage per task and across both the rolling five-hour and
  weekly windows. Record the source, timestamp, and confidence of each usage
  observation.
- Schedule against configurable safety caps below the subscription limits,
  with an optional reserve for interactive tasks. Defer queued work when
  observed or estimated usage reaches a cap, and resume when the next
  eligible window is available.
- Show quota estimates and their freshness in the UI. Make pause, resume,
  reprioritize, and run-next controls explicit; do not silently discard work
  when quota data is uncertain.
- Create a clean Git worktree and branch for each task from a selected
  repository and base commit.
- Define task states, cancellation, timeouts, cleanup, and recovery after
  container restart.
- Persist task logs and returned artifacts, with secret redaction.
- On completion, retain the worktree until PR creation and verification finish;
  then clean it up according to a documented retention policy.

**Exit criteria:** the user can maintain a dependency-aware plan; Workbench
runs ready tasks only within configured quota reserves, records usage
observations, and pauses or defers work when limits are near or uncertain.
Each task uses its own branch and worktree, and failures leave no orphaned
processes or ambiguous Git state.

### Phase 3: Remote access from personal devices

- Add a dedicated control-plane hostname and Cloudflare Access application in
  `infra`; do not rely on the existing `hello` Access configuration.
- Route only the control-plane service through the Tunnel.
- Validate the Access identity at the control-plane boundary and ensure the
  service is not reachable through an alternate public origin.
- Test browser access, live updates, reauthentication, and reconnect behavior
  from a phone and another computer.

**Exit criteria:** authorized devices can use the UI remotely; unauthorized
users and direct-origin requests cannot.

### Phase 4: Fixed network policy and GitHub PR publishing

- Enforce and test the container's fixed, default-deny outbound allowlist.
- Confirm the agent cannot bypass the egress policy through direct DNS,
  alternate protocols, or an unintended host route.
- Add branch push and PR creation through a narrowly scoped GitHub App or
  constrained publisher operation.
- Keep merge authority out of the task agent. Optionally enable a trusted
  auto-merge path for repositories with branch protection and required checks;
  it must not merge if a check or required approval is missing or failing.
- Ensure the agent cannot bypass merge rules, change repository settings, or
  access unrelated repositories.
- Test with disposable repositories and synthetic credentials. Do not add
  production secrets.

**Exit criteria:** the agent can reach only approved destinations and create
reviewable PRs only in explicitly authorized repositories. The agent cannot
bypass merge rules or administer the host or repository; eligible PRs may be
auto-merged only after all configured checks and review gates pass.

### Phase 5: Operational hardening

- Add resource limits, health checks, alerts, and structured audit events.
- Define retention and encrypted backup/restore for SQLite data, worktrees,
  and artifacts.
- Handle host sleep, container restart recovery, stale processes, and cleanup.
- Document upgrades, credential rotation, incident response, and recovery.
- Reassess the shared-container model before enabling untrusted repositories,
  valuable secrets, or concurrent high-risk tasks.

**Exit criteria:** interrupted tasks recover predictably, stale processes and
worktrees are handled, and the operator can diagnose and restore the service.

## MVP boundary

The first useful release supports one user, one host, one persistent container,
a browser UI, one orchestrator, dependency-aware plans, and one active task at
a time. The scheduler uses a conservative configurable budget and reserve for
the Claude Code five-hour and weekly limits; it reports whether usage is
provider-reported or estimated and pauses when the information is stale or
uncertain. Tasks use Git worktrees in approved repositories, a fixed egress
allowlist, Cloudflare Access for remote UI access, and local durable state.
The system can push branches and open PRs. Automatic merging is disabled by
default and may be enabled only for repositories with reliable required checks
and branch protections; the task agent cannot bypass those safeguards.

Start with non-sensitive or synthetic test credentials. Keep Proton Pass
access outside the agent container. Do not initially build per-task
containers, multi-tenant accounts, multi-host scheduling, a general-purpose
chat platform, policy-free automatic merging, or high availability. The host
must remain awake and connected while sessions run.

## Open decisions

- Which agent runtime and model/tool API will back the orchestrator?
- Will the persistent dev container run directly under Podman on macOS or on a
  dedicated Linux host?
- Which package registries, source-control hosts, and test endpoints belong
  on the fixed egress allowlist?
- What supported Claude Code usage data can the scheduler rely on, and how
  will it know when the five-hour and weekly windows reset?
- How much quota should be reserved for interactive work, and can the user
  override a scheduled run?
- Which repositories can the GitHub App publish to, and should publishing be
  a separate constrained service?
- What concurrency level, if any, is safe within the shared container?
- What test credentials are genuinely required, and how will they be
  rotated?
- What event, worktree, and artifact retention period is appropriate?
