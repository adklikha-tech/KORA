---
layout: default
---

<nav class="doc-home-link"><a href="{{ '/' | relative_url }}">&larr; Go back Home</a></nav>

# Installation Guide

## Windows installer

Download [KoraSetup.exe](installer-output/KoraSetup.exe). Choose the role that matches this machine:

| Setup option | Use it for |
| --- | --- |
| Kora Studio | Design and run flows on a local desktop. |
| Control Room Server | Host the central API, schedules, queues and jobs. |
| Robot / Resource Machine | Connect a Windows worker using Kora Robot Manager. |
| Full installation | Install Studio, the server and robot components together. |

For a robot, choose **Install for all users** and keep the default Program Files location. Open **Kora Robot Manager** from the Start menu. The packaged installer does not require a separate Python environment.

[Server and Robot Manager walkthrough](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html) | [Troubleshooting](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html#troubleshooting)

## Developer setup from source

The commands below are for a source checkout, not a packaged installation.

1. Install Python dependencies:

```bat
install.bat
```

2. Start the desktop app:

```bat
run_desktop.bat
```

3. Build and run workflows from the desktop shell.

## Browser Dashboard

Start the FastAPI dashboard:

```bat
run.bat
```

Then open:

```text
http://127.0.0.1:8765
```

## Direct Server Startup

```bat
python -m uvicorn app.main:app --host 127.0.0.1 --port 8765
```

## Desktop Build

```bat
build_desktop.bat
```

Packaged output:

```text
dist\Kora\Kora.exe
```

## Installer Build

```bat
build_installer.bat
```

Installer output:

```text
installer-output\KoraSetup.exe
```

## OCR Setup

OCR activities prefer the bundled Tesseract folder:

```text
tesseract/
  tesseract.exe
  tessdata/
    eng.traineddata
```

See:

[How to Setup OCR Tesseract](How%20to%20Setup%20OCR%20Tesseract.html)

## Robot Runtime

For installed robots, use **Kora Robot Manager** to save the connection, validate the token, install the service and start both components. See:

- [Kora Server, Resource Machine, and Agent Setup](23%20-%20Kora%20Server,%20Resource%20Machine,%20and%20Agent%20Setup.html)
- [Robot Service and User Agent](Robot%20Service%20and%20User%20Agent.html)
- [Distributed Control Room and VM Robot Setup](Distributed%20Control%20Room%20and%20VM%20Robot%20Setup.html)

## Optional Shared Database Drivers

SQLite works automatically and needs no additional database setup. PostgreSQL support uses a PostgreSQL connection URL. Microsoft SQL Server requires **Microsoft ODBC Driver 18 for SQL Server** on every Windows machine that connects directly to the database.

After installation, configure and test the shared database under **Control Room > Database**, save the selection, and restart Kora.

See:

[Database Settings](Database%20Settings.html)


