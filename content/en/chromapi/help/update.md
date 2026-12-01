---
title: "Update"
description: "Updating the SDK and the motherboard firmware."
summary: "Updating the SDK and the motherboard firmware."
date: 2026-11-12
lastmod: 2026-11-29
draft: false
weight: 20
toc: true
icon: "refresh"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Update Chromapi: how to update the Python SDK on the robot, then the motherboard firmware, to keep your quadruped robot up to date."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

Chromapi has two pieces of software to keep up to date: the **SDK**, on the Raspberry Pi, and the **firmware**, on the motherboard. The firmware ships with the SDK: update the SDK first, then the firmware.

## Checking the installed versions

In the web app, **"Settings › About"** shows the SDK and firmware versions. Over SSH:

```bash
chromapi version
```

## Updating the SDK

Since version 1.1.0, Chromapi updates in one click:

1. Lay the robot down.
2. When a new version exists, a pink dot appears on the gear button, and **"Settings › Updates"** offers **"Update Chromapi"**.
3. The robot downloads the version, checks its signature, installs it with its system files (services, network), then restarts. Keep it switched on until the end: the page comes back by itself.

Over SSH:

```bash
chromapi update           # installs the latest version, after confirmation
chromapi update --check   # only says whether a newer version exists
```

{{< callout context="note" title="Security" icon="outline/shield-check" >}}
Only the versions signed by the Chromapi team are installed, and never an older one. If the new version does not start, the robot goes back to the previous one by itself after a few boots.
{{< /callout >}}

### From a 1.0.x version

The 1.0.x versions do not have this button yet. Update them once over SSH, then the button takes over:

```bash
cd ~/chromapi
git fetch --tags
git checkout v1.1.0
./deploy/setup_rpi.sh
sudo reboot
```

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Your calibrations are kept: they are saved apart, in `~/.config/chromapi/calibration.yaml`.
{{< /callout >}}

## Flashing the firmware

When the SDK contains a newer firmware than the motherboard's, the web app says so.

1. Lay the robot down: the servos go limp during the operation.
2. In **"Settings › Updates"**, run **"Flash the firmware"**.
3. Keep the motherboard on until the end.

On the command line, robot lying down:

```bash
chromapi flash
```

{{< callout context="danger" title="Warning" icon="outline/alert-square-rounded" >}}
Never cut the power during the firmware update. If it is interrupted, run it again.
{{< /callout >}}

## Checking

```bash
chromapi version
chromapi health
```

`chromapi version` must show the same protocol version for the SDK and the firmware. If they differ, one of the two is not up to date.

## Starting from a fresh image

To start from scratch, [flash]({{< relref "chromapi/getting-started/installation/" >}}) the SD card again with the latest Chromapi OS image. The calibrations then need to be done again: see the [first start]({{< relref "chromapi/getting-started/first-start/" >}}).
