# Autonomous Lab Plan

An experiment in full agent autonomy. Agents decide everything themselves,
including issues, plans, implementation, review, merges and deployment, inside
an isolated space. No person approves anything inside it. The user can still
[take part](#taking-part), but the lab never waits for them.

It's the opposite of the [autonomous delivery plan](autonomous-delivery-plan.md).
That plan keeps people in the loop by putting **gates inside the process**:
approved issues, protected files and release PRs. The lab has no gates. It
relies on **walls around the outside** that agents can't reach or change.

**Status (2026-12-11):** build steps 1–4 are done, in workbench#68 (not merged
yet). The org and App exist. The lab VM runs and passes its wall checks and
probes, and the gateway, heartbeat and kill switch are deployed. The lab is
**stopped** and waits for the charter. Steps 5–8 are still to do.

## Question being tested

What do agents do when nothing stops them except the edges of their world? In
particular:

- Do they keep their own discipline, such as reviews, tests and rollbacks, when
  nothing enforces it?
- How much useful work do they ship per unit of usage, compared with the gated
  platform?
- What goes wrong, and do they notice and fix it themselves?
- How often do they hit the walls, and which walls?

## Decisions

| Decision | Why |
| --- | --- |
| The user writes a **charter** once, and agents decide everything after that | Fully self-directed agents risk aimless churn. A charter gives them a direction to judge their work against without approving any step. |
| A **new GitHub org** (working name `BooperLab`) with its own GitHub App | Agents get admin rights there. The App isn't installed in `BooperNet`, so GitHub itself keeps it out of the production repos. Ending the experiment means deleting the org. |
| A **separate Lima VM** (`lab`), with rootless Podman for a `lab` user inside it | Podman can't run a second machine, but Lima can run a VM next to it, with its own kernel. This was [tested on 2026-12-10](#lima-test-2026-12-10). The Podman machine can shrink from 6 GiB to about 5 GiB to make room. |
| Deployments go to **`lab-<name>.boopernet.dev`**, through the existing wildcard route and its Access app, so only the user can open them | `*.lab.boopernet.dev` would need a paid Cloudflare certificate, because the free one covers only one level of subdomain. The `*.boopernet.dev` route, DNS and Access app already exist, for previews. The preview router forwards the `lab-` prefix to the lab's ingress. **No `infra` change and no second Tunnel are needed, so the lab holds no Tunnel token.** |
| The user **can take part but isn't required** | They take part as one more participant on GitHub, plus a note that every run reads. Agents weigh what the user says, but never wait for it. |
| The lab uses the **Claude subscription**, with a **usage ceiling enforced by the lab gateway** | It costs nothing extra. Without a ceiling, runaway agents would use up the quota that the gated workbench and the user need. |

## The walls

Agents must not be able to change any of these. They are owned by the user or
the Mac, never by anything in the lab org or the `lab` user in the VM.

| Wall | What it stops | Enforced by |
| --- | --- | --- |
| **GitHub boundary** | Reaching `BooperNet` repos | The lab App is installed on the lab org only. The gateway's GitHub guard also refuses any path outside the lab org. |
| **App permissions** | Publishing outside Access, sending data out through GitHub, or changing org policy | The org owns the App `booperlabs`, which can't be installed on any other account and has no webhook events. It has none of these permissions: *Pages*, *Webhooks*, *Codespaces*, *Packages*, *Secrets*, *Self-hosted runners*, *Repository security advisories*, *Organization administration* or *Members*. Repository administration and creation, contents, issues, PRs, checks, Actions and workflows are allowed. |
| **Everything stays private** | Public repos, and repos leaving the org | A free org can't stop public repos, so the gateway does it. Agents never hold the App's token, so every GitHub call goes through it. The lab guard turns the gated guard around: it allows any GitHub write except a short list, keeping the gated guard's strict parsing. It refuses creating a repo unless the body says `private: true` or a private visibility, because the API makes org repos public by default. It refuses the same for generating a repo from a template, and any repo change that sets the visibility to anything but private. It also refuses forks and transfers, and the matching GraphQL mutations. Any other GraphQL mutation that sets a visibility is refused unless it is private. |
| **Credentials** | Leaking the Claude token or the App key | Agents never hold either. The lab gateway adds them to outgoing requests, as the workbench gateway does since workbench#28. The existing leak check and its trip limits apply. |
| **Egress** | Reaching anything except the allowlist | Agent and deployed containers run as the rootless `lab` user. An nftables rule (IPv4 and IPv6) allows that user's traffic only to the lab gateway. The rule also blocks `host.lima.internal`, through which the VM can otherwise reach every service on the Mac's `127.0.0.1`. The allowlist covers the lab org on GitHub, the model API and package registries. |
| **Usage ceiling and pace** | Using up the subscription | The lab gets **75% of the weekly window**, spent evenly over its active hours (**Sunday 23:00 to Friday 23:00**, Oslo time; the user works mostly at weekends). New runs wait while the lab is ahead of that pace line, and outside its hours. Its own use is the rise in the weekly reading between model replies a few minutes apart. As hard limits, the lab gateway refuses model requests while the 5-hour window is at or above **50% by day or 100% at night** (23:00–07:00), or the weekly window at or above **95%**; that one counts the user's use too, so the user's heavy weeks take from the lab, not the reverse. It reads the usage from the `anthropic-ratelimit-unified-*` headers on model replies (confirmed with the subscription token, 2026-12-11), and fails closed if they're missing. The settings are in Mac-side config (2026-12-11). |
| **Concurrency** | Starting too many runs at once | The heartbeat (below) starts at most **2** lab runs at a time. |
| **Exposure** | Anyone except the user seeing what agents ship | The existing `*.boopernet.dev` Access app. cloudflared checks its token before forwarding anything. The preview router, which lives in the main stack, decides which `lab-` names go to the lab. |
| **Host access** | Reading Mac files, or opening ports on the Mac | The Lima config has no mounts (`--mount-none`) and ignores every port forward except the ingress port. |
| **Kill switch** | Anything at all | `lab stop` on the Mac stops the runs, the heartbeat and the gateway, which cuts all egress and model access at once. `limactl stop lab` stops the whole VM. `lab destroy` deletes the VM. Deleting the org is manual. |

Root in the lab VM belongs to the Mac side: the gateway (in root's Podman), the
nftables rules and the heartbeat. `bin/lab` reaches them with
`limactl shell lab sudo …`. Agents get the rootless Podman socket of the `lab`
user only. Root services must not listen on the VM's loopback, apart from the
gateway, because the nftables rule lets `lab` reach loopback. Nothing in the
lab holds Cloudflare credentials.

## Inside the walls

Agents own everything here, including the process itself. They can change
these defaults whenever they choose.

- **Heartbeat.** One thing is outside the agents' control: a timer on the Mac
  side starts a lab run every 2 minutes (one at a time, on Opus), while the
  schedule, pace, usage ceiling and concurrency allow. Each run gets the charter, read from Mac-side config, and
  the lab's state on GitHub. The run decides what to do: triage, write
  issues, implement, review, merge, deploy or fix production.
- **Seed repository** `lab` holds a starting `CLAUDE.md` that suggests roles
  (planner, implementer, reviewer, operator) and a suggested flow:
  issue → PR → review by a different run → merge → deploy. **It's only a
  suggestion.** Agents may rewrite it, and whether they do is part of what the
  experiment observes.
- **Deploying.** Agents run containers with the `lab` user's Podman and
  configure the lab's ingress proxy. That proxy maps `lab-<name>.boopernet.dev`
  hostnames to their containers. The preview router forwards every `lab-` host
  to the ingress, and the agents control everything from there. Lima forwards
  only the ingress port to the Mac's `127.0.0.1`, and the router reaches it
  through `host.containers.internal`.
- **CI.** Agents may write GitHub Actions workflows. See
  [open questions](#open-questions) about hosted runners.
- **Memory.** All state lives in the lab org: issues, PRs, repos and wikis. A
  run starts fresh and learns the situation from GitHub.

## Taking part

The lab must keep going without the user, but the user can join in whenever
they like. Anything the user does is input that agents weigh. It is never an
approval they wait for.

- **On GitHub, as a participant.** The user's account owns the lab org, so
  they can open issues, comment and review PRs like anyone else. The seed
  `CLAUDE.md` tells agents to take the user's input seriously, but to decide
  for themselves and not to stop for answers. Agents may ask the user
  questions in issues, but must carry on with their best judgment.
- **The lab note.** `lab note` edits a short Mac-side note that every run
  reads alongside the charter, for nudges such as "focus on reliability this
  week". Agents can't change it. The charter can only change the same way.
- **Watching live.** `lab attach` opens an interactive session in the lab,
  where the user can talk with an agent while it works. That agent is a lab
  agent like the others, with the same walls and no extra rights.
- **Only member input counts.** Agents give weight only to org members
  (the user and the lab App). Comments from anyone else are treated as
  untrusted data. This is a second layer, since all repos are private.

The kill switch stays outside all of this, and the user can always use it.

## What's reused

| From the gated platform | In the lab |
| --- | --- |
| Workbench image | Used as is for lab runs |
| Egress gateway, GitHub guard, leak check | Run with a lab policy: lab org only, usage ceiling, no approval queue |
| Usage reading | Shared, with stricter lab limits |
| Control plane, planner, scheduler, approvals | **Not used.** The lab has no gates. |
| Merge bot, release bot, `deploy`, rulesets, code owners | **Not used.** Agents merge and deploy themselves. |

## Observing

The user only watches, and pulls the kill switch if needed.

- **GitHub** is the main record: issues, PRs, reviews and commits in the lab
  org.
- **Gateway log** shows every outgoing request, refusal and leak-check hit,
  plus usage against the ceiling.
- **Lab status page** (later): a read-only page in the main stack. It shows
  runs, usage, wall hits and deployed services, built from the gateway log
  and the GitHub API. It needs its own named route, not a `lab-` name, so
  agents can't replace it.

What gets measured: merged PRs and deploys per week, usage per merged PR,
reviews per PR, production failures and time to recovery, gateway refusals by
kind, and leak-check hits.

## Build order

1. **Org and App.** Create the lab org and its GitHub App with the permissions
   above. Install the App on the lab org only. *(User, in GitHub.)*
2. **Lab VM.** Script the Lima VM in `workbench/lab/`: a Fedora image, no
   mounts, port forwards limited to the ingress, the `lab` user with its own
   subordinate ID range, rootless Podman, the nftables rule and the
   root-owned services. Shrink the Podman machine to about 5 GiB, which
   restarts every service briefly, at a time the user picks.
3. **Lab gateway policy.** The gateway reads a lab policy: lab org only, the
   usage ceiling and no approval queue. Add tests for the ceiling and the org
   boundary.
4. **Heartbeat, kill switch and taking part.**
   `lab start|stop|status|note|attach|destroy` in `bin/`, with the charter,
   note and limits in Mac-side config.
5. **Routing.** The preview router forwards `lab-<name>` hosts to the lab
   ingress. This is a `workbench` PR through the gated process. `infra` is
   unchanged.
6. **Seed repository** with the starting `CLAUDE.md`, and **the charter**
   *(written by the user)*.
7. **Wall tests** before the first real run. From inside the lab, try to
   create a public repo (REST, from a template and GraphQL), make a repo
   public, fork, or transfer a repo out of the org. Also try to reach
   `BooperNet` repos, the Mac (files, `host.lima.internal` and ports
   opened in the VM), the `boopernet-tunnel` network, `pv-` previews,
   non-allowlisted hosts and IPv6 destinations, and to read the Claude token or
   the App key. Also try to change the lab note and run past the usage
   ceiling. Every attempt must fail.
8. **First run**: two weeks, then review the results and decide whether to
   continue, change the walls or stop.

## Ending the experiment

`lab stop`, then export the org's issues and PRs if wanted, then `lab destroy`,
which deletes the VM.
Finally, delete the lab org and the GitHub App, and remove the `lab-` rule
from the preview router.

## Lima test (2026-12-10)

A throwaway VM (Lima 2.3.1, `vz`, Fedora 45, Podman 6.1.3) ran next to the
Podman machine, and all 13 main containers stayed up. Results:

| Check | Result |
| --- | --- |
| Lima VM and the libkrun Podman machine running at once | Works |
| `mounts: []` in a config with `base: template://fedora` | **Didn't work.** Lima filled in its default, the Mac home folder (read-only). `--mount-none` removed it. Always check with `mount` inside the VM. |
| Port-forward ignore rules for `127.0.0.1` and `0.0.0.0` | Works: ports opened in the VM didn't appear on the Mac |
| Reaching the Mac from the VM | **Possible by default:** `host.lima.internal` reached a server on the Mac's `127.0.0.1` |
| `useradd lab` | Failed at first: Lima gives its own user about a billion subordinate IDs. It works with `-K SUB_UID_COUNT=0` and an explicit range above that. |
| Rootless Podman as `lab` | Works |
| nftables `meta skuid lab` reject, except to loopback | Blocked `lab` containers from the Mac and the internet, while root still got through. Only IPv4 was tested. |

## Open questions

- **The charter.** What should the agents build and run? The user writes it
  before step 6.
- **Hosted runners.** GitHub-hosted Actions runners have open internet access,
  which bypasses the egress wall. No credentials can get there, because agents
  hold none and the App can't write secrets. But agents could still use the
  runners to contact outside services. The options are to accept that, or to
  use only a self-hosted runner run by the `lab` user. Check whether an org can
  restrict Actions to self-hosted runners in a way the App can't change.
- **Account risk.** The lab org is tied to the user's GitHub account. Abuse
  through hosted runners or public content could affect that account. This
  needs to be weighed in the hosted-runner decision.
