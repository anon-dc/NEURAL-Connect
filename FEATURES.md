# NEURAL Connect Admin — features

## Why self-hosted

- One lightweight service is the whole portal: no cloud dependency, no per-seat SaaS fees, no
  third party seeing your sessions.
- Works out of the box with its own certificate, or automates HTTPS for you on a real domain
  (including Cloudflare DNS and free certificate issuance).
- Every account, session, device and audit entry lives in your own data, under your own roof.

## Remote support, two ways

- **Quick support sessions** — generate an invitation link or code, the person opens it in their
  browser (nothing to install), and shares their screen. Email the invitation with one click,
  with an optional calendar entry.
- **Deployed devices** — enroll a computer once (a signed installer, or a silent one-liner for
  Intune/GPO scripts) and it shows up online, ready to connect to anytime, attended or
  unattended, like a permanent agent.

## Screen sharing & remote control

- Full mouse, keyboard and clipboard control, with view-only mode when that's all that's needed.
- Multi-monitor support, adjustable picture quality, and a full-screen or windowed view.
- A dedicated desktop viewer window for technicians, in addition to the in-browser viewer.
- The person being helped always sees a clear on-screen indicator that a session is live, with a
  one-click Stop they control at any time — and can grant view-only even when control was asked
  for.
- Session recording (saved locally by the technician, not the server) and live chat during a
  session.
- Remote Android device screen viewing and control (with the device owner's permission).

## Hands-off administration tools

- **Backstage**: run PowerShell or Command Prompt commands, browse and transfer files, and manage
  power state (restart/shutdown/sign out/lock) — all without a window popping up on the person's
  screen, and all recorded in the audit log.
- **Diagnostics**: inspect running processes, services, installed software and event logs; stop a
  process or control a service remotely.
- **Toolbox**: save frequently used scripts and run them on up to 50 machines at once with two
  clicks.
- **Wake-on-LAN**: wake an offline machine from another online machine on the same network.
- **A branded "System Maintenance" screen**: show a clearly disclosed, countdown-timed overlay
  on a computer during scheduled maintenance work, with your own organization name, message and
  steps — never a silent or unannounced takeover, and the person always has a guaranteed way
  back if something goes wrong.
- Send a message directly to a person's screen, lock their screen, or temporarily hold their
  keyboard and mouse.

## Access control and accountability

- Role-based permissions: Owner, Administrator, Technician, Viewer and Auditor, each with a
  clear, fixed set of abilities.
- Scope a technician's access to specific device groups — machines outside their groups simply
  don't exist for them.
- Per-device "ask first" consent, or fully unattended access — your choice per machine, enforced
  on the person's computer, not just in the UI.
- Time-boxed access grants for visiting technicians or vendors (1, 7 or 30 days).
- Two-factor sign-in (any standard authenticator app) with one-time recovery codes.
- A tamper-evident audit log — every sign-in, connection, command, file action and setting change
  is recorded and hash-chained, so silent edits are detectable, with CSV export for compliance.
- An allow-list of IP ranges for console and API access, with automatic sign-out after idle time.

## Fleet organization

- Group machines automatically into saved views by custom properties (company, location,
  department, or your own labels), operating system or status.
- Up to eight custom properties per device, captured at enrollment and editable any time.
- A details pane per machine: live thumbnail, system info, full activity timeline, messages,
  screenshots and notes.

## Automation and integrations

- Trigger an email or webhook automatically whenever something happens — a connection after
  hours, a failed sign-in, a command run — filtered by event, result and time of day.
- API tokens (scoped by role and device group) for building your own integrations.
- Your own SMTP server for invitations and alert emails — no third-party mail relay required.

## Branding

- Your own name, logo, accent color and installer icon, applied consistently across the console,
  emails, installers and the on-screen session indicators — a genuinely white-labelable support
  tool.
- Multiple built-in themes (dark, light, and more).

## Reporting

- Per-technician activity reports (sign-ins, connections, commands, files, screenshots,
  messages).
- A full machine inventory export, and audit log export, both as CSV.
- A portal health overview: certificate status, two-factor adoption, mail configuration and
  recent sign-in activity at a glance.

## Platform support

- Windows is the primary supported deployed-device platform today, with Android device screen
  viewing and control also supported.
- Browser-based quick support sessions work from any modern browser, on any OS.

## Licensing

- Online license activation ties the portal to your organization; a 30-day free trial is
  available before a license is required.
