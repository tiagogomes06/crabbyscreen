<p align="center">
  <a href="https://crabbyscreen.com">
    <img src="assets/banner.png" alt="CrabbyScreen: your iPhone screen, on your PC" width="820">
  </a>
</p>

<h1 align="center">CrabbyScreen</h1>

<p align="center">
  <b>An AirPlay receiver for Windows.</b><br>
  Mirror the whole screen of your iPhone or iPad on your PC, live, with nothing to install on the phone.
</p>

<p align="center">
  <a href="https://crabbyscreen.com"><b>Website</b></a> ·
  <a href="https://crabbyscreen.com/releases/CrabbyScreen-Setup-1.0.1.exe">Download 1.0.1</a> ·
  <a href="https://crabbyscreen.com/buy">Buy · €10 once</a> ·
  <a href="https://crabbyscreen.com/quick-start">Quick start</a> ·
  <a href="https://crabbyscreen.com/support">Support</a>
</p>

<p align="center">
  <img alt="Version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-f5352c?style=flat-square">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b0b0f?style=flat-square">
  <img alt="Written in Rust" src="https://img.shields.io/badge/written%20in-Rust-f5352c?style=flat-square">
  <img alt="€10 once" src="https://img.shields.io/badge/price-%E2%82%AC10%20once-0b0b0f?style=flat-square">
  <img alt="No subscription" src="https://img.shields.io/badge/subscription-none-f5352c?style=flat-square">
</p>

---

## What it does

CrabbyScreen makes your Windows PC show up as an AirPlay screen. Open Control Centre on the iPhone or iPad, tap **Screen Mirroring**, pick your PC, and the screen appears in a window on the desktop.

- **Nothing to install on the phone.** It uses the Screen Mirroring button that is already part of iOS and iPadOS.
- **Stays on your network.** Video and sound travel only between your device and your PC.
- **Pay once.** €10 for a lifetime licence on up to 3 of your PCs. No account, no subscription.
- **Written in Rust.** Each device runs in its own task, so one bad session does not take the app down.

## What works today

- Screen mirroring from an iPhone or iPad, in a window that follows rotation, with sound.
- Music sent to the PC speakers, with title, artist and cover.
- A 4-digit access code, so only people in the room can connect.
- One-click recording to MP4, and a screenshot of the current frame with **Ctrl+S**.
- Full screen (**F11** or double-click) and always on top.
- A network check that explains why the phone cannot see the PC and offers the fix.
- A tray icon, start with Windows, and automatic updates.

Still on the way: sending a single video or photo, and several devices side by side. The full list, with the status of each part, is on the [Features](https://crabbyscreen.com/features) page.

## Screenshots

<p align="center">
  <img src="assets/idle.png" alt="CrabbyScreen waiting for a device, visible on the network" height="430">
  &nbsp;&nbsp;
  <img src="assets/mirroring.png" alt="CrabbyScreen mirroring an iPhone home screen" height="430">
</p>

<p align="center">
  <img src="assets/installer.png" alt="The CrabbyScreen installer" height="430">
  &nbsp;&nbsp;
  <img src="assets/settings.png" alt="CrabbyScreen settings" height="430">
  &nbsp;&nbsp;
  <img src="assets/tray-panel.png" alt="CrabbyScreen menu in the Windows notification area" width="200">
</p>

## How to use it

1. [Download the installer](https://crabbyscreen.com/releases/CrabbyScreen-Setup-1.0.1.exe) on a PC with Windows 10 or 11 (64-bit), run it and activate the app with your [licence key](https://crabbyscreen.com/buy). The installer needs no administrator account.
2. Put the iPhone or iPad on the same Wi-Fi network as the PC.
3. On the device, open **Control Centre → Screen Mirroring** and choose your PC.

The step-by-step guide, with pictures, is on the [Quick start](https://crabbyscreen.com/quick-start) page.

## If the phone cannot find the PC

Most problems come from the network, not from the app:

| Check | What to do |
| --- | --- |
| Network type | In Windows, set the connection to **Private**. Public networks hide the PC. |
| Firewall | Allow CrabbyScreen through Windows Firewall when it asks. |
| Router isolation | Turn off "client isolation" or "AP isolation" on guest networks. |
| Same network | Phone and PC must be on the same Wi-Fi, not one on a guest network. |

More answers on the [Support](https://crabbyscreen.com/support) page.

## Privacy

The app goes online for two things only: to check your licence, and to check whether a new version exists. The version check sends no personal data and nothing that identifies your PC. Nothing you mirror ever leaves your local network. Details in [Terms and privacy](https://crabbyscreen.com/legal).

## Releases

The current version is **1.0.1**.

| File | Size | SHA-256 |
| --- | --- | --- |
| [CrabbyScreen-Setup-1.0.1.exe](https://crabbyscreen.com/releases/CrabbyScreen-Setup-1.0.1.exe) | 29 MB | `e8d46fb9f43c380fb4571bcf3c75b53a01ef2abb93b31edd4b4fa7adb7b831da` |

The app updates itself: it checks for a new version and installs it only if the signature is valid. Every version is listed in the [changelog](CHANGELOG.md).

## Reporting a problem

Found a bug or have an idea? [Open an issue](../../issues/new/choose). For anything about your licence, payment or a refund, write to **support@crabbyscreen.com** instead, so your details stay private.

Please never post your licence key in an issue.

## About this repository

This repository holds the documentation, the changelog and the public issue tracker for CrabbyScreen. The app is sold at [crabbyscreen.com](https://crabbyscreen.com).

---

<sub>AirPlay, iPhone, iPad and Mac are trademarks of Apple Inc. CrabbyScreen is an independent project and is not affiliated with or endorsed by Apple. © Duplo Efeito Limitada.</sub>
