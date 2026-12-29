---
layout: default
---

<nav class="doc-home-link"><a href="{{ '/' | relative_url }}">&larr; Go back Home</a></nav>

## KoraRobotService and KoraUserAgent

Use **Start > Kora Robot Manager** on an installed resource machine. [Set up the connection](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html#part-2-configure-the-resource-machine) or [troubleshoot an offline robot](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html#troubleshooting).

### KoraRobotService

`KoraRobotService` is the background supervisor. It is designed to run without the Control Room UI open.

In **remote mode**, the service sends a machine-specific heartbeat. Control Room owns the schedules and queue. The User Agent claims remote jobs.

In **local mode**, the service has these responsibilities:

- Creates robot runtime tables when needed.
- Sends heartbeats to `robot_resources`.
- Watches due schedules.
- Stores and supervises event trigger definitions.
- Picks up queued background-safe runs.
- Dispatches desktop/browser/UI jobs to a user-session agent.

Use **Install**, then **Start** in Robot Manager. Do not launch the service executable directly. Select **Start when Windows starts** for automatic startup.

### KoraUserAgent

`KoraUserAgent` must run inside a logged-in Windows user session. It executes jobs that need an interactive desktop, browser, mouse, keyboard, monitor, or message box session.

Start it from Manager under the robot Windows account. Enable **Start when I sign in** for automatic startup. The worker is silent and does not open a separate window.

### Monitoring and shutdown

- **Refresh** checks Windows component states. **Run diagnostics** checks server access, the token and recent heartbeats.
- **View logs** switches between Robot Service and User Agent logs.
- After editing settings, save them and restart the running components when no jobs are active.
- **Stop all** requests shutdown. Wait for active work to finish. **Exit Manager** only closes the Manager.

### Event triggers

Event triggers are managed in:

```txt
Control Room > Robots > Event triggers
```

For parameter details and examples, see:

```txt
Documentation/Event Triggers.md
```
