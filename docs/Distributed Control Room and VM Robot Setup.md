---
layout: default
---

<nav class="doc-home-link"><a href="{{ '/' | relative_url }}">&larr; Go back Home</a></nav>

# Distributed Control Room and VM Robot Setup

This MVP lets Kora run with a central Control Room server and one or more VM robot resources.

For a complete installer-based walkthrough that also covers AI Settings, flow assignment, and published agent chat, see [Kora Server, Resource Machine, and Agent Setup](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html).

## Architecture

```text
Server machine
  Kora Control Room
  SQLite database
  Scheduler, queues, logs, robot jobs
  HTTP API

Robot VM
  KoraRobotService
  KoraUserAgent
  Browser / desktop / mouse / keyboard automation
```

The Control Room owns flows, schedules, queues, robot jobs, and run logs. The VM robot polls the Control Room over HTTP, claims jobs, executes them in the VM user session, then posts status, logs, and output back.

## 1. Configure the Control Room server

Install **Control Room Server** and launch **Kora Control Room Server**. Under **Robots > Setup Helper**, generate and save a robot token for a new deployment. Reuse the existing shared token when adding machines. Restrict access to approved clients on the private network.

## 2. Configure each robot VM

Install **Robot / Resource Machine** for all users in Program Files. Open **Kora Robot Manager** and enter the server base URL, a unique robot name and the shared token. Select **Test connection**, **Validate token**, then **Save settings**. Repeat for every robot. No shared database or manual settings file is required for remote polling.

## 3. Start the VM robot components

Select **Install** for the Robot Service if needed, then **Start all**. Keep the Windows robot account signed in for interactive automation. Run diagnostics and check both heartbeats. If either is offline, use the [connection troubleshooting checklist](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html#troubleshooting).

## 4. Confirm in Control Room

Go to:

```text
Control Room > Robots
```

You should see:

- Robot Service: Online
- User Agent: Online
- VM robot resource listed by name
- Heartbeat updated within 45 seconds

## 5. Run a flow on the VM

Create or select a flow that uses browser, desktop, mouse, keyboard, screen, monitor, or message box activities.

When you click Run or a schedule fires:

1. Control Room creates a queued robot job.
2. VM `KoraUserAgent` claims the job.
3. The flow runs inside the VM desktop session.
4. Logs and output return to Control Room.
5. The Robots page shows job status.

## Notes and MVP limitations

- UI automation requires an active Windows user session on the VM.
- The service can run in the background, but desktop/browser actions must be performed by `KoraUserAgent`.
- Assignment rules under **Control Room > Robots** can route a flow to a named robot or a robot with matching capabilities.
- This MVP sends logs and output variables back to Control Room. File artifact upload, screenshots, and package deployment remain future improvements.
- Use an approved HTTPS endpoint, restricted network access and a dedicated robot Windows account. The current token is shared; coordinate any rotation across all robots.
