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
  `infra`. Do not add host input-control capabilities to the service
  container.

## Security and privacy requirements

- Create a dedicated browser hostname and Cloudflare Access application,
  restricted to the intended user. A Tunnel route alone does not provide
  Access protection.
- Use a separate hostname or otherwise clearly separate Access policy for
  the Mac agent's service-authenticated WebSocket. Store its credential only
  in Keychain; never ship it to the browser.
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
