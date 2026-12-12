<p align="center">
  <img src="assets/logo.png" width="128" alt="StrongBoxGone logo">
</p>

<h1 align="center">StrongBoxGone</h1>

<p align="center">
  <a href="https://github.com/Najip/StrongBoxGone/releases"><img src="https://img.shields.io/github/v/release/Najip/StrongBoxGone?include_prereleases&label=release" alt="release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Najip/StrongBoxGone" alt="license"></a>
  <img src="https://img.shields.io/badge/root-KernelSU%20%7C%20APatch%20%7C%20Magisk-3d85f8" alt="root">
</p>

<p align="center">Hide StrongBox from the apps you choose — the system keeps it, so Play Integrity stays on <code>DEVICE</code>.</p>

<p align="center"><a href="README.zh-CN.md">简体中文</a></p>

StrongBoxGone makes a detector find **no StrongBox** on your phone, but only for the apps you pick. Every other app, and the system, still use the real hardware StrongBox, so device integrity is unaffected.

<table align="center">
  <tr>
    <td><img src="assets/strongbox.png" width="280" alt="StrongBox tab: armed, four checks live"></td>
    <td><img src="assets/apps.png" width="280" alt="Apps tab: per-app scope"></td>
  </tr>
</table>

## Features

- **Per-app, never global.** Only the apps you add see no StrongBox. Every other app — and the system — keeps the real hardware StrongBox.
- **The four checks a detector cross-references** — PackageManager, VINTF, ServiceManager and keystore2 — are kept consistent for the scoped apps, so the hide isn't given away by one signal disagreeing with another. Turn them all on with **Auto**, or set each by hand.
- **Hot-apply — no Save button.** Flip an app and it takes effect at once: the scope is written, the checks reload, and the app is restarted so the change bites right away.
- **Live status.** Each check shows whether it is actually live, so you can see the hide is working — no guessing.
- **No reboot.** Flash it, open the WebUI, done.
- **Themes and languages.** Light / dark / AMOLED, and English / 中文 / Bahasa Indonesia.

## Why it's safe

- **Nothing system-wide is touched.** The hide is scoped to the app-ids you choose; the StrongBox hardware stays fully available to every other app and to the system.
- **Play Integrity keeps `DEVICE`.** Because the system still uses real StrongBox, your device holds its hardware-backed integrity verdict.
- **Fully reversible.** Remove an app from the scope, or switch a check off, and it sees StrongBox again straight away. Uninstall the module and nothing is left behind.
- **Nothing hidden from you.** The WebUI shows exactly which apps are affected and whether each check is live — there is no silent global state.

## Install

1. Download the latest `strongboxgone-vX.Y.Z.zip` from [Releases](../../releases/latest).
2. Flash it in your root manager (KernelSU) and let it finish. **No reboot needed.**

## Use

1. Open the module's **WebUI** from your manager.
2. On the **StrongBox** tab, tap **Suggest detectors** (or type app package names) to choose which apps should see no StrongBox.
3. Leave the master **Auto** on to run all four checks, or set each one yourself.
4. That's it — **each change applies the moment you toggle it.** There is no Save button; the app you changed is restarted so the hide takes effect right away.

## Test

1. Install a StrongBox / attestation checker (for example, Duck Detector).
2. Add it to the scope — it is hidden the instant you toggle it on.
3. Open the checker and run it — it should report **no StrongBox** for that app.
4. Confirm that an app you did **not** add still sees StrongBox, and that Play Integrity keeps `DEVICE`. The hide is per-app; nothing global changed.

If an app misbehaves, switch a check off.

## Requirements

- KernelSU with kernel-module (LKM) support, on a GKI kernel.
- The matching kernel object is picked automatically; the installer warns if your kernel has none in the build.

## License

Copyright (C) 2026 Najip Ali Munajat. Licensed under the GNU General Public License v3.0 (see [LICENSE](LICENSE)).
