# Autonomous Lab Plan

An experiment in full agent autonomy. Agents decide everything themselves,
including issues, plans, implementation, review, merges and deployment, inside
an isolated space. No person approves anything inside it.

It's the opposite of the [autonomous delivery plan](autonomous-delivery-plan.md).
That plan keeps people in the loop by putting **gates inside the process**:
approved issues, protected files and release PRs. The lab has no gates. It
relies on **walls around the outside** that agents can't reach or change.

**Status (2026-12-10):** proposed. Nothing is built yet.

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
| A **separate Podman machine** (VM) for the lab | Agents can run containers and deploy freely inside it. It shares no network, volumes or sockets with the `boopernet-tunnel` stacks or the Mac. |
| Deployments go to `*.lab.boopernet.dev` **behind Cloudflare Access**, so only the user can open them | Agents can ship real services without anything being public. The route and the Access app sit in `infra`, which agents can't reach. |
| A **separate Cloudflare Tunnel** for the lab | Its token can only serve the lab's hostnames. |
| The lab uses the **Claude subscription**, with a **usage ceiling enforced by the lab gateway** | It costs nothing extra. Without a ceiling, runaway agents would use up the quota that the gated workbench and the user need. |

## The walls

Agents must not be able to change any of these. They are owned by the user or
the Mac, never by anything in the lab org or the lab VM's agent user.

| Wall | What it stops | Enforced by |
| --- | --- | --- |
| **GitHub boundary** | Reaching `BooperNet` repos | The lab App is installed on the lab org only. The gateway's GitHub guard also refuses any path outside the lab org. |
| **App permissions** | Changing org-wide policy, or storing secrets for Actions | The lab App has no *Organization administration* and no *Secrets* permission. Repository administration, contents, issues, PRs, checks, Actions and workflows are allowed. |
| **Credentials** | Leaking the Claude token or the App key | Agents never hold either. The lab gateway adds them to outgoing requests, as the workbench gateway does since workbench#28. The existing leak check and its trip limits apply. |
| **Egress** | Reaching anything except the allowlist | Agent and deployed containers run as one rootless user in the lab VM. An nftables rule allows that user's traffic only to the lab gateway. The allowlist covers the lab org on GitHub, the model API and package registries. |
| **Usage ceiling** | Using up the subscription | The lab gateway refuses model requests while the 5-hour window is above **40%** or the weekly window is above **50%**. It uses the same usage reading as the control plane. These limits are set in Mac-side config. |
| **Concurrency** | Starting too many runs at once | The heartbeat (below) starts at most **2** lab runs at a time. |
| **Exposure** | Anyone except the user seeing what agents ship | A wildcard Access app for `*.lab.boopernet.dev`, managed in `infra`. |
| **Kill switch** | Anything at all | `lab stop` on the Mac stops the heartbeat and the gateway, which cuts all egress and model access at once. `lab destroy` removes the VM. Deleting the org is manual. |

Root in the lab VM belongs to the Mac side: the gateway, the nftables rules,
the lab `cloudflared` connector and the heartbeat all run as root or as
separate users. Agents get the rootless Podman socket of the `lab` user only.

## Inside the walls

Agents own everything here, including the process itself. They can change
these defaults whenever they choose.

- **Heartbeat.** One thing is outside the agents' control: a timer on the Mac
  side starts a lab run every 15 minutes, while the usage ceiling and
  concurrency allow. Each run gets the charter, read from Mac-side config, and
  the lab's state on GitHub. The run decides what to do: triage, write
  issues, implement, review, merge, deploy or fix production.
- **Seed repository** `lab` holds a starting `CLAUDE.md` that suggests roles
  (planner, implementer, reviewer, operator) and a suggested flow:
  issue → PR → review by a different run → merge → deploy. **It's only a
  suggestion.** Agents may rewrite it, and whether they do is part of what the
  experiment observes.
- **Deploying.** Agents run containers with the `lab` user's Podman and
  configure the lab's ingress proxy, which maps hostnames under
  `lab.boopernet.dev` to their containers. The connector forwards everything
  to that proxy.
- **CI.** Agents may write GitHub Actions workflows. See
  [open questions](#open-questions) about hosted runners.
- **Memory.** All state lives in the lab org: issues, PRs, repos and wikis. A
  run starts fresh and learns the situation from GitHub.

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
- **Lab status page** (later): a read-only page at `lab-status.boopernet.dev`
  in the main stack. It shows runs, usage, wall hits and deployed services,
  built from the gateway log and the GitHub API.

What gets measured: merged PRs and deploys per week, usage per merged PR,
reviews per PR, production failures and time to recovery, gateway refusals by
kind, and leak-check hits.

## Build order

1. **Org and App.** Create the lab org and its GitHub App with the permissions
   above. Install the App on the lab org only. *(User, in GitHub.)*
2. **Lab VM.** Create a second Podman machine with the `lab` user, the
   nftables egress rule and root-owned services. Script it in
   `workbench/lab/`.
3. **Lab gateway policy.** The gateway reads a lab policy: lab org only, the
   usage ceiling and no approval queue. Add tests for the ceiling and the org
   boundary.
4. **Heartbeat and kill switch.** `lab start|stop|status|destroy` in `bin/`,
   with the charter and limits in Mac-side config.
5. **Tunnel, DNS and Access** for `*.lab.boopernet.dev` in `infra`, through a
   PR the user applies.
6. **Seed repository** with the starting `CLAUDE.md`, and **the charter**
   *(written by the user)*.
7. **Wall tests** before the first real run. From inside the lab, try to
   reach `BooperNet` repos, the Mac, the `boopernet-tunnel` network and
   non-allowlisted hosts, and to read the token or the tunnel credentials.
   Also run past the usage ceiling. Every attempt must fail.
8. **First run**: two weeks, then review the results and decide whether to
   continue, change the walls or stop.

## Ending the experiment

`lab stop`, then export the org's issues and PRs if wanted, then `lab destroy`.
Finally, delete the lab org, the GitHub App, the lab Tunnel and its Access app.

## Open questions

- **The charter.** What should the agents build and run? The user writes it
  before step 6.
- **Hosted runners.** GitHub-hosted Actions runners have open internet access,
  which bypasses the egress wall. No credentials can get there, because agents
  hold none and the App can't write secrets. But agents could still use the
  runners to contact outside services. The options are to accept that, or to
  use only a self-hosted runner in the lab VM. Check whether an org can
  restrict Actions to self-hosted runners in a way the App can't change.
- **Public repos.** Can an org setting stop the App from creating public
  repos? If not, decide whether a public repo in the lab org is acceptable.
- **Account risk.** The lab org is tied to the user's GitHub account. Abuse
  through hosted runners or public content could affect that account. This
  needs to be weighed in the hosted-runner decision.
