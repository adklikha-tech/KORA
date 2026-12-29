---
layout: default
title: Kora Server, Resource Machine, and Agent Setup
description: A beginner-friendly guide to installing a Kora Control Room server, connecting a Windows resource machine, configuring AI agents, and publishing an agent chat URL.
---

<nav class="doc-home-link"><a href="{{ '/' | relative_url }}">&larr; Go back Home</a></nav>

# Kora Server, Resource Machine, and Agent Setup

This guide configures Kora on one Windows Control Room server and one or more Windows resource machines. Start with one robot, then repeat Part 2 for each additional machine.

[Set up Robot Manager](#part-2-configure-the-resource-machine) | [Troubleshoot a connection](#troubleshooting)

The roles are:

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
2. Run **KoraSetup.exe** and choose **Control Room Server**. Choose **Full installation** if this machine also needs Studio and the robot components.
3. Finish installation and open **Start > Kora Control Room Server** (`KoraControlRoom.exe`).

For upgrades, use the same current installer on the server and all robots. See [Installation, upgrades and logs](#installation-upgrades-and-logs) before replacing a running installation.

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

Record the private address, for example `192.168.10.20`. Use the current address from your environment rather than copying the example.

Closing Kora or restarting Windows does not normally change the VM's primary private IP. Replacing or recreating the VM may change it.

### 4. Allow network access

These are **network settings for your administrator**, not PowerShell commands. Allow the following connection in the Windows Firewall and the cloud or data-center network controls:

```text
Protocol: TCP
Port: 8765
Source: resource machine private IP
Destination: Control Room private IP
```

Restrict the source to approved resource machines. The default HTTP connection is unencrypted. Use a trusted private test network or an approved HTTPS endpoint. Do not expose port `8765` to the entire internet.

### 5. Configure AI Settings

Skip this step for workflows that do not use AI. In Kora:

1. Open **Control Room > AI Settings**.
2. Select the provider.
3. Enter the endpoint URL, API key, and model.
4. Test the connection.
5. Save the settings.

The AI API key remains on the Control Room server. Do not copy it to the resource machine.

### 6. Generate the robot token

If a token already exists, reuse the securely stored value. Replacing it affects all connected robots. For a new deployment:

1. Open **Control Room > Robots**.
2. Find **Setup Helper > Robot API token**.
3. Select **Generate token**.
4. Store the generated value securely.
5. Select **Save token**.

Kora copies the newly generated value when browser clipboard access is available. The token field clears after it is saved. Every authorized resource machine must use the same saved token unless a future deployment uses machine-specific credentials.

## Part 2: Configure the Resource Machine

### 7. Install Robot Manager

1. Sign in to the resource VM with the Windows account that will run automation.
2. Run the same **KoraSetup.exe**. Choose **Install for all users**, approve the administrator prompt, and use the default **Program Files** folder.
3. Select **Robot / Resource Machine**. **Full installation** also includes the robot components.
4. Open **Start > Kora Robot Manager**. No Python installation, PowerShell startup script, or manual `robot.env` editing is needed.

### 8. Enter the connection details

| Robot Manager field | What to enter |
| --- | --- |
| Control Room URL | The server's base address, for example `http://192.168.10.20:8765`. Use your server's actual private address. Do not append `/api/health` or an agent link. |
| Robot name | A unique, stable name, such as `Finance-Robot-01`. Use this same name in assignment rules. A blank name defaults to `KoraUserAgent-<computer-name>`. |
| API token | Paste the **robot token** saved in step 6, not the AI provider key, license key, or agent embed token. |

**Do not leave the URL blank for a remote robot.** Saving a blank URL switches to local execution and clears the stored server token. Changing servers requires entering a token again.

### 9. Verify and save

1. Select **Test connection**. Look for a TCP port and latency, then **Control Room API: Healthy**. This check does not validate the token.
2. Select **Validate token**. Expect **API token: Valid**. This checks authentication without claiming a job. Heartbeats may still be offline before startup.
3. Select **Save settings** and approve the Windows prompt if shown. Wait for the saved confirmation. The Manager protects the token on this machine. Configure each VM separately; do not copy a protected settings file between machines.

If a check fails, go to [Troubleshooting](#troubleshooting). A successful connection check alone does not mean the robot is ready.

### 10. Install and start the service

1. In **Robot components**, find **Kora Robot Service**.
2. If it says **Not installed**, select **Install** and approve the Windows prompt. Skip this if already installed.
3. Enable **Start when Windows starts** if desired. Installing the service and starting it are separate operations.

### 11. Start the interactive worker

1. In **Kora User Agent**, enable **Start when I sign in** under the account that will run UI automation.
2. Select **Start all**. Both components should show **Running**. The User Agent does not open a separate window.
3. Keep the robot account signed in with a usable desktop. Starting the Windows service does not sign a user in.

After saving changes to an already running robot, wait for jobs to finish, then use **Restart** on each running component. **Start all** does not reload settings in an already running process.

### 12. Verify the correct machine

1. In Robot Manager, select **Run diagnostics**. Check **Service heartbeat: Online**, **Agent heartbeat: Online**, and **Windows session: Active**.
2. On the server, open **Control Room > Robots > Refresh**. Look for `KoraRobotService-<computer-name>` and the named User Agent. Check their latest heartbeats, not just the summary cards.
3. Repeat steps 7 through 12 for each additional resource machine with a different robot name.

**Running** is a Windows status. **Online** means Control Room received a recent heartbeat. Allow up to 45 seconds for an old heartbeat to expire. The Manager refreshes local status every 5 seconds and saved remote diagnostics every 15 seconds when there are no pending edits.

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
4. Assign the named resource, such as `Finance-Robot-01`.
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
http://192.168.10.20:8765/api/embed/GENERATED-EMBED-TOKEN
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

1. Start **Kora Control Room Server** on the server and keep it running.
2. Sign in to the robot account. Open **Kora Robot Manager** from Start or double-click its tray icon.
3. Check both components. Use **Start all** if needed, then **Run diagnostics**. Verify both heartbeats before running a job.

Closing the Manager window hides it in the tray when available. **Exit Manager** closes the Manager, not the workers. Use **Stop all** only after active work has finished. The User Agent can stay in **Stopping** while finishing a job.

## Troubleshooting

Start on the **resource VM**. Select **Test connection** separately from **Validate token**. Note the last successful row, then follow the matching section. A later automatic check may also display a message.

### "Check the server address, firewall and TLS settings"

The TCP connection opened, but an HTTP request failed or timed out. This is not proof of a blocked port or an invalid token.

1. Check the URL scheme. The packaged server uses **HTTP** on port **8765** by default. Use **HTTPS** only with a configured TLS endpoint and the correct hostname and port. Do not bypass certificate checks.
2. If **Control Room API** is not healthy, run the local and remote checks below. Robot Manager uses a five-second HTTP timeout. If the 15-second test works only after a long delay, check whether Control Room is still starting or the server is overloaded.
3. If **Control Room API** is healthy but **Validate token** fails, the health request succeeded. Check that the server was updated and any reverse proxy forwards `GET /api/robots/diagnostics` and the robot token header. Do not put the token in a URL or screenshot.

### Check the server locally

On the **Control Room server**, open PowerShell. Run these two commands:

```powershell
Invoke-RestMethod "http://127.0.0.1:8765/api/health" -TimeoutSec 15
Get-NetTCPConnection -LocalPort 8765 -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

- **No listener / unable to connect:** start **Kora Control Room Server**, not the Studio shortcut. Check the installed role if `KoraControlRoom.exe` is missing. Wait for startup and retry locally before changing network rules.
- **Only 127.0.0.1:** remote VMs cannot reach a loopback-only listener. Check the server launch mode. The default packaged server normally shows `0.0.0.0`. Do not enter that address in Robot Manager.
- **Listener present but no healthy Kora response:** check the owning process ID in **Task Manager > Details**. Verify it belongs to Kora and that the server responds before testing from another VM.

### Check the connection from the resource VM

Run this in PowerShell on the **robot**, not on the server. Enter the actual server private IP or DNS name when prompted, without the protocol or port. These commands test the default private HTTP deployment.

```powershell
$server = Read-Host "Control Room private IP or hostname"
Test-NetConnection -ComputerName $server -Port 8765
Invoke-RestMethod "http://${server}:8765/api/health" -TimeoutSec 15
```

| Result | What to do next |
| --- | --- |
| `TcpTestSucceeded : False` or `WinError 10060` | Confirm the server IP and local checks. Verify Windows Firewall on the server and ask the network admin to check the VM security groups, routes and network ACLs. Testing the server from itself does not prove the robot can reach it. |
| `PingSucceeded : False` but TCP succeeds | ICMP ping is not required. Continue to the API health check. |
| TCP succeeds but health fails | Verify HTTP versus HTTPS, the port owner and any proxy. Compare the same health request on both machines. |
| Health returns `ok`, `online`, `Kora` | Return to Robot Manager and select **Validate token**. Health alone does not test authentication. |

**Message for your administrator** (send as text, not a PowerShell command):

> Please allow TCP 8765 from the robot VM's private IP or security group to the Control Room VM's private IP. Please check both the network rules and Windows Firewall. No public access is needed.

### Authentication and offline robots

| Symptom | Next step |
| --- | --- |
| `getaddrinfo failed` or cannot resolve hostname | Replace `CONTROL-ROOM-SERVER` or another placeholder with the real private IP or DNS hostname. Save and restart both components. |
| Invalid token (401) | Re-enter the saved robot token. Validate, save and restart. Do not rotate a shared token just to troubleshoot one machine. |
| Set a token in Control Room first (409) | Generate and save a robot token on the server, then configure each authorized robot. |
| Update Control Room (404) | Install the matching server build and restart the server. Check proxy routing if already updated. |
| Components running, heartbeats offline | Check that the URL is not blank, settings were saved and both components restarted. Check **View logs**. Verify the server and robot versions and the exact machine and agent names. |
| Service online, agent offline | Sign in as the robot user. Start the User Agent from Manager. Verify the desktop session and check the User Agent log. |
| Agent online but job stays queued | Check the target robot name, assignment rules and required capabilities. Confirm the intended user session is available. |
| Chat works only on the server | Replace the loopback host in the embed link as described in step 16. Never use an embed link as the Robot Manager URL. |

### Installation, upgrades and logs

- **Before upgrading:** let jobs finish, select **Stop all** on the robot, confirm both components stop, and select **Exit Manager**. Close the server during its maintenance window. Update the server first, then each robot using the same installer. Recheck settings and heartbeats.
- **Missing Manager or executable:** confirm the installation role and folder. Older per-user installs may be under `%LOCALAPPDATA%\Programs\Kora`. For the service, install for all users under Program Files. If Manager reports **Different installation**, have an administrator check the service executable path in Windows Services before reinstalling.
- **Error 1063 / StartServiceCtrlDispatcher:** do not double-click `KoraRobotService.exe`. Use **Install** and **Start** in Robot Manager.
- **No User Agent window or multiple processes:** the worker runs silently. Check Manager before starting another copy. For legacy copies, finish jobs and close old workers before upgrading.
- **Missing `_internal\pypdfium2_raw\version.json`:** reinstall the complete current package in the intended folder. Do not copy individual EXEs from another installation.
- **Settings overridden:** Windows robot environment variables can take precedence. Ask the administrator to review old overrides before saving again.
- **Logs:** use **View logs > Robot Service** or **User Agent**. File locations include the installation folder's `logs` directory and `%LOCALAPPDATA%\Kora\logs` for the account running the component. Share only redacted errors, the time, which machine failed, and the last successful diagnostic. Never share the settings file or credentials.

## Related Guides

- [Installation Guide](06%20-%20Installation%20Guide.html)
- [Agentic AI and Kora Agents](21%20-%20Agents.html)
- [Agent Infrastructure](22%20-%20Agent%20Infrastructure.html)
- [Distributed Control Room and VM Robot Setup](Distributed%20Control%20Room%20and%20VM%20Robot%20Setup.html)
- [Robot Service and User Agent](Robot%20Service%20and%20User%20Agent.html)
