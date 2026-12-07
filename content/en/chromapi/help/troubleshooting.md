---
title: "Troubleshooting & FAQ"
description: "A solution for every problem."
summary: "A solution for every problem."
date: 2026-11-12
lastmod: 2026-11-29
draft: false
weight: 10
toc: true
icon: "first-aid-kit"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Chromapi troubleshooting and FAQ: the most common problems met with the quadruped robot and how to fix each of them, step by step."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

Before reading this page, check what is wrong with Chromapi through **"Settings › Diagnostics"** in the web app, or `chromapi health` over SSH. Each problem is named there, with hints on what to do.

If that is not enough, the **"Settings › Help › Support report"** option (or `chromapi report`) writes a report that you can attach to your message on [Discord](https://discord.gg/SUQTs6QV3M). It contains no password and no network configuration.

## Connection

### The web app does not open

* On first boot, the system takes a few minutes to configure itself. Wait.
* Your device must be **on the same Wi-Fi network** as the robot.
* The address starts with `https://` and ends with `:5000`.
* If there are several robots on the network, use your robot's own name: see [Finding Chromapi on the network]({{< relref "chromapi/getting-started/installation/#finding-chromapi-on-the-network" >}}).
* If it stopped on an error: turn the robot off and on again, or run `sudo systemctl restart chromapi@$USER` over SSH.

### The page shows "Not ready"

chromapid, the program that drives Chromapi, is starting (about ten seconds) or stopped on an error (the ring turns red, it restarts by itself). The Wi-Fi, the update, the report and the power buttons stay available. If it lasts, restart the robot (**"Power › Restart"**) and attach a report (**"Settings › Help › Support report"**) to your message on Discord.

For a program that opens the serial port without the SDK (pyserial alone, another language), stop chromapid over SSH: `sudo systemctl stop chromapid@$USER`; it comes back with `sudo systemctl start chromapid@$USER` or at the next power-up.

### The page shows "A script is driving Chromapi"

A script drives Chromapi (see [SDK installation]({{< relref "chromapi/developing/sdk-installation/#on-the-robot" >}})): the page waits, and the controller belongs to the script. The page's **Rest** button takes Chromapi back and lays it down.

### The robot does not join the Wi-Fi

With no known network for 45 seconds, Chromapi makes its own Wi-Fi, named like the robot: join it, then choose your network in **"Settings › Network"** (see [Chromapi's own Wi-Fi]({{< relref "chromapi/getting-started/installation/#chromapis-own-wi-fi" >}})).

Otherwise, check the network's name and password in the `network-config` file of the SD card: see [Adding Wi-Fi networks manually]({{< relref "chromapi/getting-started/installation/#adding-wi-fi-networks-manually" >}}). The Raspberry Pi 4 joins 2.4 GHz networks. The app joins networks that only ask for a password: an enterprise network, which also asks for a username (WPA2-Enterprise), is set up over SSH with `nmcli`.

### The browser shows a security warning

This is normal: each robot makes its own certificate, which the browser does not know. Choose "Advanced", then "Continue to the site".

### I forgot the access code

Over SSH, run `chromapi access reset`. The next visitor will choose a new code.

### I see the camera but cannot drive Chromapi

Only one device drives at a time. The others see the camera and the robot's state. Check that nobody else is driving the robot and that you have no other windows open.

## Power

### The robot does not turn on

* Check the polarity of both batteries in their holder.
* Charge the robot through the motherboard's USB-C port: after a deep discharge, the protection cuts the batteries off.
* Check the cables of the battery holder (J1) and of the switch (J2).

### The robot lies down and turns off by itself

The battery is empty. Chromapi looks tired below 30%, warns below 10%, then lies down and turns off. Charge it.

### The robot refuses to walk

Below 10% battery, Chromapi no longer starts walking. Charge it.

## Servos

### A servo does not answer

`chromapi health` names the joint and its ID.

* Check the servo's cable and the cable of the previous servo in the leg.
* If the check reports a servo on an unexpected ID, it did not get its own: run **"Set up new servos"** again for this servo.
* Two servos with the same ID both answer wrongly: unplug one and set up the other again.

### The robot is crooked or a leg is offset

The servos are not calibrated, or a leg was taken apart since. Run **"Calibrate the servos"** again, robot on its back on a flat table.

### The robot leans or drifts while walking

Run **"Calibrate the IMU"** again, robot on a level floor, without touching it.

### A servo gets hot

Above 60 °C, the diagnostics report it. Lay the robot down and let it cool. If the same servo gets hot every time, check that the leg moves freely and that nothing is forcing it.

### The servo LEDs blink

The battery is below 10%: the motherboard's status LED and the LEDs of the 12 servos blink together. Charge the robot.

## Motherboard and firmware

### The motherboard does not answer

* Check that the motherboard is on and properly clipped onto the Raspberry Pi.
* On the command line, the commands borrow the serial port from chromapid by themselves. If one of them says it is busy, another program holds it (a script with `backend="hardware"`, for example): stop it.

### The firmware and the SDK do not understand each other

The diagnostics say the firmware is too old or the protocol versions differ. [Update]({{< relref "chromapi/help/update/" >}}) the firmware.

### The firmware update was interrupted

Run **"Flash the firmware"** again, and keep the motherboard on until the end.

## Sound and image

### No sound

* Check the speaker cable (J9).
* `chromapi health` checks that the sound card is recognized.

### No image

Check the camera's ribbon cable: it must be fully inserted and the right way round, on the camera side as on the Raspberry Pi side.

## Controller

### The controller does not pair

The controller must be in pairing mode (its light blinks quickly) **before** you start pairing. If it was already paired with another device, turn off that device's Bluetooth.

## Red LED ring

If the ring turns red, chromapid, the program that drives Chromapi, stopped on an error: it restarts by itself. Otherwise, restart the robot. If it happens again, send a support report on Discord.

## FAQ

### Can I use another Raspberry Pi?

The software is made for the Raspberry Pi 4, 5 and Zero 2 W, but all the tests were made on a Raspberry Pi 4 Model B. Expect a few adjustments for the other models.

### How long does the battery last?

From 1 h 10 of continuous walking at nominal speed to about 2 h if the robot walks slowly or stands, for 3 hours of charging.

### Are the foot microswitches needed?

No, Chromapi v1 does not use them.

### Can I program Chromapi without the robot?

Yes, in [simulation]({{< relref "chromapi/developing/simulation/" >}}).

### Where can I ask a question?

On [Discord](https://discord.gg/SUQTs6QV3M), or by opening an [issue on GitHub](https://github.com/Mowibox/chromapi/issues).
