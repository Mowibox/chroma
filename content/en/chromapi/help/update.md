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

Chromapi has two pieces of software to keep up to date: the **SDK**, on the Raspberry Pi, and the **firmware**, on the motherboard. In general, the firmware ships with its matching SDK: update the SDK first, then the firmware.

## Installed versions

{{< tabs "versions" >}}
{{< tab "Web app" >}}

**"Settings › About"** shows the SDK and firmware versions:

<p align="center">
    <img loading="lazy" decoding="async" src="/chroma/images/chromapi/chromapi_first_start3.png" alt="Settings › About" width="380" />
</p>

{{< /tab >}}
{{< tab "Command line" >}}

Over SSH, the command below shows the SDK and firmware versions:

```bash
chromapi version
```

{{< /tab >}}
{{< /tabs >}}

## Updating the SDK

Since version 1.1.0, Chromapi updates in a few clicks from the web app, or with a single command:

{{< tabs "sdk" >}}
{{< tab "Web app" >}}

{{< steps >}}
{{< step >}}
When a new update is available, a pink dot shows it.

<p align="center">
    <img loading="lazy" decoding="async" src="/chroma/images/chromapi/chromapi_update1.png" alt="Settings › Updates: a Chromapi update is available" width="380" />
</p>
{{< /step >}}
{{< step >}}
To update Chromapi, first lay it down, then in **"Settings › Updates"**, press **"Update Chromapi"**.
{{< /step >}}
{{< step >}}
The robot downloads the version, checks its signature, installs it with its system files (services, network), then restarts. Keep it switched on until the end: the page reloads by itself.
{{< /step >}}
{{< /steps >}}

{{< /tab >}}
{{< tab "Command line" >}}

Lay Chromapi down, then over SSH:

```bash
chromapi update           # installs the latest version, after confirmation
chromapi update --check   # only says whether a newer version exists
```

{{< /tab >}}
{{< /tabs >}}

{{< callout context="note" title="Security" icon="outline/shield-check" >}}
Only the versions signed by the Chromapi team (by "team" I mean myself) are installed, and never an older one. If the new version does not start, the robot goes back to the previous one by itself after a few boots.
{{< /callout >}}

### Updating from a version older than 1.1.0

In the web app, the versions before 1.1.0 (1.0.x) do not have the SDK update feature yet. Update them once over SSH, then the button takes over for future updates:

```bash
cd ~/chromapi
git fetch --tags
git checkout v1.1.0
./deploy/setup_rpi.sh
sudo reboot
```

{{< callout context="caution" title="Tip" icon="outline/bulb" >}}
Your Chromapi calibrations are kept across updates: they are saved apart, in `~/.config/chromapi/calibration.yaml`.
{{< /callout >}}

## Flashing the firmware

When the SDK contains a newer firmware than the motherboard's, the web app also shows it with a pink dot. To flash the new firmware:

{{< tabs "firmware" >}}
{{< tab "Web app" >}}

{{< steps >}}
{{< step >}}
Lay Chromapi down: the servos go limp during the operation.
{{< /step >}}
{{< step >}}
In **"Settings › Updates"**, run **"Flash the firmware"**.
{{< /step >}}
{{< step >}}
Keep the motherboard on until the end.
{{< /step >}}
{{< /steps >}}

{{< /tab >}}
{{< tab "Command line" >}}

Lay Chromapi down (the servos go limp during the operation), then over SSH:

```bash
chromapi flash
```

{{< /tab >}}
{{< /tabs >}}

{{< callout context="danger" title="Warning" icon="outline/alert-square-rounded" >}}
Never cut the power during the firmware update. If it is interrupted, run it again.
{{< /callout >}}

## Checking the versions

Check the installed versions with the following commands:

```bash
chromapi version
chromapi health
```

`chromapi version` must show the same protocol version for the SDK and the firmware. If they differ, one of the two is not up to date.

## Starting from a fresh image

To start from scratch, [flash]({{< relref "chromapi/getting-started/installation/" >}}) the SD card again with the latest Chromapi OS image. The calibrations then need to be done again: see the [first start]({{< relref "chromapi/getting-started/first-start/" >}}).
