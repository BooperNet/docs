# iPhone Machine Control Plan

## Goal

Use an iPhone as a touchpad and keyboard for the logged-in user session on the
Mac, through a browser over the existing Cloudflare Tunnel. Host the service
oneself; do not depend on a third-party remote-control relay.

The initial release is for one trusted user and one Mac. It sends pointer,
click, scroll, and text/keyboard input. It does not stream the Mac's display,
control the login window, or provide general remote desktop access.

## Proposed architecture

```text
iPhone Safari
  - touch surface and text/keyboard controls
  - HTTPS page and authenticated WebSocket
        |
        v
Cloudflare Access: control.boopernet.dev
        |
Cloudflare Tunnel
        |
        v
Control service in Podman
  - browser UI and API
  - browser identity and session authorization
  - command relay and agent presence
        ^
        | outbound WSS, authenticated as the Mac agent
        |
Mac menu-bar companion in the logged-in user session
  - Accessibility permission
  - CoreGraphics mouse and keyboard events
```

The Mac companion connects outbound to the control service. This avoids
requiring the Tunnel connector in the Podman machine to initiate a connection
to a host process on macOS, and avoids exposing an input-control listener on
the Mac. The service relays commands only from an authenticated browser
session to the paired agent.

### Recommended implementation

- **Browser and service:** TypeScript. Use a small Vite-built web client and
  Node.js with Fastify and `@fastify/websocket` for the HTTP/WebSocket service.
  Keep the UI framework-free unless its complexity justifies React.
- **Mac agent:** Swift menu-bar app. Use CoreGraphics `CGEvent` APIs for
  pointer and keyboard events, and macOS Keychain for its agent credential.
  Run it in the logged-in user's session, not as a root daemon.
- **Transport:** WebSockets over TLS. Use a versioned, schema-validated
  message format; JSON is sufficient for the initial release.
- **Deployment:** Keep the service in its own repo and container. Join it to
  the existing `boopernet-tunnel` network and add a dedicated Tunnel route in
  `infra`. The container never injects input itself and gets no host
  input-control capabilities. It only relays validated messages. The Mac
  agent, a native app in the user's login session, receives those messages
  over its outbound WebSocket and posts the keyboard and mouse events
  locally with CoreGraphics. That's how events reach the Mac without giving
  the container any access to it.

## Phase 0 decisions (2026-11-28)

- **Platform:** macOS 27 on Apple Silicon. Input only: no screen viewing and
  no login-window control.
- **Browser hostname:** `control.boopernet.dev` with its own Access
  application (GitHub IdP, email allowlist, 12h session). The service also
  verifies the `Cf-Access-Jwt-Assertion` JWT against the team domain
  `boopernet-auth.cloudflareaccess.com` and the application's AUD tag, plus
  an email allowlist, as defense in depth.
- **Agent link: loopback, not a second hostname.** The agent and Podman run
  on the same Mac. The container publishes only its agent endpoint, on
  `127.0.0.1:8765`, and the agent connects out to it. This replaces the
  separate agent hostname and Access service-token policy described below,
  and keeps the local leg independent of the internet. Revisit it if the
  agent and service ever run on different machines.
- **Agent pairing and credential:** the agent generates a random 256-bit
  token and stores it only in the login Keychain. The service receives only
  its SHA-256, as a Podman secret. Re-pairing rotates it. The agent endpoint
  also rejects any request carrying an `Origin` header, so browser pages on
  the Mac can't reach it.
- **Signing:** there's no Xcode on this Mac. The agent is built with SwiftPM,
  bundled by script, and signed with a self-signed *BooperNet Local*
  code-signing identity. The designated requirement (bundle ID +
  certificate) stays the same across rebuilds, so the Accessibility grant
  persists.
- **Permission:** Accessibility (`CGPreflightPostEventAccess` /
  `CGRequestPostEventAccess`) only. Optional launch at login via
  `SMAppService`.
- **Protocol:** versioned by WebSocket subprotocol (`phone-remote.v1`),
  strict JSON schemas on both service and agent, 4 KiB frames, a token-bucket
  rate limit, and keys pressed and released atomically so only mouse
  buttons can be held.

Implementation: [BooperNet/phone-remote](https://github.com/BooperNet/phone-remote).

## Security and privacy requirements

- Create a dedicated browser hostname and Cloudflare Access application,
  restricted to the intended user. A Tunnel route alone does not provide
  Access protection.
- Use a separate, non-browser channel for the Mac agent. It is now a
  loopback-only endpoint (see Phase 0 decisions) instead of a separate
  Access-protected hostname. Store its credential only in Keychain; never
  ship it to the browser.
- Validate the browser identity and agent identity in the service. Require
  an authenticated browser session for every control session; agent
  authentication alone must never authorize input.
- Pair the agent to this service explicitly. Do not accept commands from
  arbitrary WebSocket clients or allow one browser session to control an
  unpaired agent.
- Validate WebSocket `Origin`, message schema, message size, and rate. Reject
  unknown event types and out-of-range values. Do not expose a generic shell,
  file, process, or URL-opening API.
- Release held mouse buttons and keys on disconnect, timeout, cancellation,
  or malformed session state. Provide a visible stop/disconnect control.
- Request only the macOS permission needed for input control. Keep the agent
  in the user's session and out of the Podman VM. Do not add screen capture
  permission or video streaming to the MVP.
- Avoid recording typed text or raw input events. Log only operational events
  needed for diagnosis, with credentials and user-entered content excluded.

## Delivery plan

### Phase 0: Confirm platform and access design

- Confirm the target is macOS and the initial scope is input only, not screen
  viewing or login-window control.
- Choose the control and agent hostnames and define their separate Cloudflare
  Access policies.
- Decide how the Mac agent is paired and how its service credential is
  provisioned and rotated in Keychain.
- Verify the supported macOS versions, Accessibility permission behavior,
  app signing requirements, and whether the app should launch at user login.
- Confirm the existing Tunnel route and Access configuration can support the
  two hostname policies without weakening the current `hello` protection.

**Exit criteria:** documented hostnames, identity policies, agent
authentication, and macOS permission assumptions.

### Phase 1: Mac input proof of concept

- Build a minimal Swift app that runs in the logged-in session and reports
  whether Accessibility access is granted.
- Implement bounded pointer movement, click, scroll, and a small set of
  keyboard events using CoreGraphics.
- Prompt clearly for permission and show a visible connected/active state.
- Verify behavior on the target Mac, including what happens when permission
  is denied or revoked.

**Exit criteria:** the local app can safely perform the required input events
with explicit permission and releases any held input when stopped.

### Phase 2: Browser UI and control protocol

- Build the touch surface with Pointer Events and basic controls for click,
  right-click, scroll, and text entry.
- Define a versioned WebSocket protocol with validation, size/rate limits,
  disconnect handling, and key/button release semantics.
- Add explicit connect, disconnect, and emergency-stop controls.
- Test iPhone Safari behavior for text input, special keys, orientation
  changes, touch cancellation, and reconnects.

**Exit criteria:** a local browser can control the paired Mac agent without
stuck input, and unsupported iOS key behavior is clearly handled in the UI.

### Phase 3: Relay service and remote access

- Add the TypeScript service to its own repo and container. Implement browser
  session authentication, agent authentication/pairing, and command relay.
- Connect the Mac agent outbound over WSS. Ensure reconnects do not restore
  stale control sessions or held input.
- Add a dedicated route and Cloudflare Access applications/policies in
  `infra`; protect the browser and agent hostnames independently.
- Verify the service is not reachable around Access and that browser
  credentials and the agent credential are never exposed to each other.

**Exit criteria:** the authorized iPhone can control the paired Mac remotely;
unauthorized browser and agent connections are denied.

### Phase 4: Operational hardening

- Add health/status visibility for service, agent, and permission state.
- Test host sleep/wake, network interruption, Access reauthentication, app
  restart, and stale-session cleanup.
- Document install, pairing, credential rotation, permission recovery, and
  emergency disable procedures.
- Review logs to confirm they do not retain typed input or credentials.

**Exit criteria:** interrupted connections recover safely, and the operator
can revoke access or stop control without restarting the host.

## MVP acceptance criteria

- The iPhone can move the pointer, click, scroll, and enter text in the
  active macOS user session.
- The Mac agent requires explicit macOS Accessibility permission and displays
  when it is connected or controlling input.
- Browser access is protected by Cloudflare Access; the agent uses a separate
  credential and cannot be controlled without an authorized browser session.
- Only the control service is routed through the Tunnel. No host input API,
  Podman API, VNC, or screen-sharing port is exposed.
- Disconnect, timeout, or stop releases all pressed keys and buttons.
- Typed content is not retained in logs.

## Out of scope for the first release

- Remote display, screen capture, audio, clipboard synchronization, and file
  transfer.
- Control before a user logs in or while no interactive user session exists.
- Multiple users, multiple Macs, unattended administration, and arbitrary
  command execution.
- Native iOS app; begin with Safari and only add one if browser limitations
  prove unacceptable.
- General-purpose remote desktop tools such as VNC or RustDesk. Revisit those
  only if seeing the Mac's display becomes a requirement.

## Related documentation

- [Agent session platform plan](./agent-session-platform-plan.md)
- Infra repository: Tunnel routes, Cloudflare Access, and Podman connector
  configuration.
