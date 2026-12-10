---
layout: default
title: Kora Server, Resource Machine, and Agent Setup
description: A beginner-friendly guide to installing a Kora Control Room server, connecting a Windows resource machine, configuring AI agents, and publishing an agent chat URL.
---

<nav class="doc-home-link"><a href="{{ '/' | relative_url }}">&larr; Go back Home</a></nav>

# Kora Server, Resource Machine, and Agent Setup

This guide configures Kora across two Windows machines or virtual machines:

```text
Control Room server
  Stores flows, agents, schedules, queues, settings, and audit records
  Runs agent reasoning and the central HTTP API

Resource machine (robot VM)
  Runs KoraRobotService in the background
  Runs KoraUserAgent inside the logged-in Windows session
  Executes browser, desktop, mouse, keyboard, screen, and Excel automation
```

The examples use port `8765`, the default port for the packaged Kora Control Room server.

## Before You Start

You need:

- Two Windows machines that can reach each other over the network.
- Administrator access on both machines.
- The current [Kora Windows installer](installer-output/KoraSetup.exe).
- The private IPv4 address of each machine.
- TCP port `8765` allowed from the resource machine to the Control Room server.
- An approved OpenAI-compatible endpoint, model, and API key if the agent uses AI.

Do not publish robot tokens, AI API keys, agent embed tokens, or other credentials in tickets, screenshots, or public documentation.

## Part 1: Configure the Control Room Server

### 1. Install Kora

1. Sign in to the Control Room server.
2. Run `KoraSetup.exe`.
3. Complete the installer.
4. Open the Kora installation folder. The usual locations are:

```text
C:\Program Files\Kora
```

or:

```text
C:\Users\Administrator\AppData\Local\Programs\Kora
```

5. Start `KoraControlRoom.exe`.

Use `KoraControlRoom.exe` for the central server. It listens on port `8765` and accepts connections from authorized resource machines. The ordinary `Kora.exe` desktop shortcut is intended for local single-machine use.

### 2. Confirm the server is running

On the Control Room server, open PowerShell and run:

```powershell
Invoke-RestMethod "http://127.0.0.1:8765/api/health"
```

Expected result:

```text
status  runner  app   version
------  ------  ---   -------
ok      online  Kora  1.1
```

Do not continue until the local health check succeeds.

### 3. Find the Control Room private IP

Run:

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
Where-Object {
    $_.IPAddress -notlike "127.*" -and
    $_.IPAddress -notlike "169.254.*"
} |
Select-Object InterfaceAlias, IPAddress
```

Record the private address, for example `172.31.46.152`. Use the current address from your environment rather than copying the example.

Closing Kora or restarting Windows does not normally change the VM's primary private IP. Replacing or recreating the VM may change it.

### 4. Allow network access

Allow the following connection in the Windows Firewall and the cloud or data-center network controls:

```text
Protocol: TCP
Port: 8765
Source: resource machine private IP
Destination: Control Room private IP
```

Restrict the source to approved resource machines. Do not expose port `8765` to the entire internet.

### 5. Configure AI Settings

In Kora:

1. Open **Control Room > AI Settings**.
2. Select the provider.
3. Enter the endpoint URL, API key, and model.
4. Test the connection.
5. Save the settings.

The AI API key remains on the Control Room server. Do not copy it to the resource machine.

### 6. Generate the robot token

1. Open **Control Room > Robots**.
2. Find **Setup Helper > Robot API token**.
3. Select **Generate token**.
4. Store the generated value securely.
5. Select **Save token**.

Kora copies the newly generated value when browser clipboard access is available. The token field clears after it is saved. Every authorized resource machine must use the same saved token unless a future deployment uses machine-specific credentials.

## Part 2: Configure the Resource Machine

### 7. Install Kora

1. Sign in to the Windows account that will run automation.
2. Run the same `KoraSetup.exe`.
3. Select **Start Kora User Agent when this Windows user signs in**.
4. Complete the installation.

The Robot Service can run without a desktop window. The User Agent must run inside the logged-in Windows session for interactive UI automation.

### 8. Configure `robot.env`

Open `robot.env` from the Kora installation folder and enter:

```text
KORA_CONTROL_ROOM_URL=http://CONTROL-ROOM-PRIVATE-IP:8765
KORA_ROBOT_TOKEN=PASTE-THE-SAVED-ROBOT-TOKEN
KORA_ROBOT_NAME=PH-Robot
```

Example only:

```text
KORA_CONTROL_ROOM_URL=http://172.31.46.152:8765
KORA_ROBOT_TOKEN=your-private-generated-token
KORA_ROBOT_NAME=PH-Robot
```

Do not include angle brackets around the values. Save the file beside `KoraRobotService.exe` and `KoraUserAgent.exe`.

### 9. Test the network

From the resource machine, run:

```powershell
Test-NetConnection CONTROL-ROOM-PRIVATE-IP -Port 8765
```

The required result is:

```text
TcpTestSucceeded : True
```

Then test the Control Room API:

```powershell
Invoke-RestMethod "http://CONTROL-ROOM-PRIVATE-IP:8765/api/health"
```

If the TCP test fails, correct the IP address, start `KoraControlRoom.exe`, and ask the network administrator to verify the firewall, security group, route, and network ACL.

### 10. Install the Robot Service

From the Kora installation folder, run:

```text
install_robot_service.bat
```

Approve the Administrator prompt. This installs `KoraRobotService` as an automatic Windows service and starts it.

Do not double-click `KoraRobotService.exe` directly. A Windows service executable started interactively reports that it could not connect to the service controller.

### 11. Start the User Agent

Run:

```text
KoraUserAgent.exe
```

The User Agent is silent and does not open a normal window. Confirm that `KoraUserAgent.exe` appears under **Task Manager > Details**. Start only one copy.

The log is stored under:

```text
Kora installation folder\logs\user-agent.log
```

### 12. Confirm the resource is online

On the Control Room server:

1. Open **Control Room > Robots**.
2. Select **Refresh**.
3. Wait up to 45 seconds.

Confirm that:

```text
Robot Service: Online
User Agent: Online
Resource name: PH-Robot
```

## Part 3: Create and Route an Agent

### 13. Build the agent

1. Open **Control Room > Agents**.
2. Create a new agent or open an existing agent in Agent Builder.
3. Configure its name, instructions, model options, knowledge, guardrails, and approvals.
4. Select only the flows the agent is allowed to use.
5. Save the agent.
6. Publish the agent.

The agent reasons on the Control Room server. Its approved flows provide the deterministic automation boundary.

### 14. Assign automation flows to the resource machine

Published agent chat does not ask end users to choose a robot. Configure routing centrally:

1. Open **Control Room > Robots**.
2. Find **Assignment Rules**.
3. Add a rule for a flow used by the agent.
4. Assign the named resource, such as `PH-Robot`.
5. Enable and save the rule.
6. Repeat for each agent flow that must run on that resource.

When the agent calls an assigned flow, Control Room queues the job, the selected User Agent claims it, and the result returns to the agent conversation and audit records.

## Part 4: Publish the Agent Chat URL

### 15. Publish the agent slug

In Agent Builder:

1. Open **Publish & Embed locally**.
2. Enter a simple slug, such as `purchase-request-agent`.
3. Enable the deployment.
4. Leave **Allowed origins** blank when testing the standalone page directly. Add explicit web origins when embedding the widget in an approved intranet site.
5. Select **Publish embed**.
6. Select **Open** to test the page on the Control Room server.

Kora protects the endpoint with the generated embed token. Treat the complete URL as a credential.

### 16. Use the URL from another machine

The desktop application may generate an address beginning with:

```text
http://127.0.0.1:8765/api/embed/GENERATED-EMBED-TOKEN
```

`127.0.0.1` always means the machine opening the URL. Replace only that host with the Control Room private IP:

```text
http://CONTROL-ROOM-PRIVATE-IP:8765/api/embed/GENERATED-EMBED-TOKEN
```

Example structure:

```text
http://172.31.46.152:8765/api/embed/GENERATED-EMBED-TOKEN
```

Do not change the token after `/embed/`. Open the modified URL in Edge or Chrome on the resource machine or another authorized workstation. The full Kora desktop application does not need to be open on that workstation.

For production access, place Control Room behind an approved HTTPS hostname, authentication layer, and rate limits rather than exposing the raw HTTP service publicly.

## Part 5: End-to-End Test

1. Confirm the local Control Room health endpoint returns `ok`.
2. Confirm the resource machine can reach TCP port `8765`.
3. Confirm Robot Service and User Agent are online.
4. Open the published agent URL from the resource machine.
5. Send a question that does not require automation.
6. Send a request that invokes an approved test flow.
7. Approve the action if the agent requires approval.
8. Confirm the job runs on the assigned resource.
9. Review **Runs & Logs** and **Agent Activity** in Control Room.

## Daily Startup Checklist

On the Control Room server:

1. Start `KoraControlRoom.exe`.
2. Confirm `http://127.0.0.1:8765/api/health` returns `ok`.

On the resource machine:

1. Sign in to the configured Windows robot account.
2. Confirm `KoraRobotService` is running in Windows Services.
3. Confirm one `KoraUserAgent.exe` process is running.
4. Confirm both resources are online in Control Room.

Keep the resource machine logged in and available for browser and desktop automation.

## Common Errors

| Error or symptom | Meaning | Action |
| --- | --- | --- |
| `getaddrinfo failed` | The Control Room hostname in `robot.env` is invalid. | Replace a placeholder hostname with the real private IP or approved DNS name. |
| `WinError 10060` | The Control Room host or port is unreachable. | Start Control Room and verify the IP, TCP `8765`, firewall, security group, routes, and ACLs. |
| `401 Invalid robot token` | The token does not match Control Room. | Paste the same saved token into `robot.env`, save it, and restart both robot components. |
| Robot Service online, User Agent offline | The background service connected, but the interactive worker did not. | Start `KoraUserAgent.exe` in the logged-in robot account and inspect `user-agent.log`. |
| Both resources offline | Neither robot component can report to Control Room. | Check `robot.env`, network access, token, processes, and logs. |
| Agent URL works only on Control Room | The URL uses `127.0.0.1`. | Replace `127.0.0.1` with the Control Room private IP or approved hostname. |

## Related Guides

- [Installation Guide](06%20-%20Installation%20Guide.html)
- [Agentic AI and Kora Agents](21%20-%20Agents.html)
- [Agent Infrastructure](22%20-%20Agent%20Infrastructure.html)
- [Distributed Control Room and VM Robot Setup](Distributed%20Control%20Room%20and%20VM%20Robot%20Setup.html)
- [Robot Service and User Agent](Robot%20Service%20and%20User%20Agent.html)
