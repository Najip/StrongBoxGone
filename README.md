# StrongBoxGone

Hide StrongBox from the apps you choose — the system keeps it, so Play Integrity stays on `DEVICE`.

StrongBoxGone makes a detector find **no StrongBox** on your phone, but only for the apps you pick. Every other app, and the system, still use the real hardware StrongBox, so device integrity is unaffected.

[简体中文](README.zh-CN.md)

## Install

1. Download the latest `strongboxgone-vX.Y.Z.zip` from [Releases](../../releases/latest).
2. Flash it in your root manager (KernelSU) and let it finish. **No reboot needed.**

## Use

1. Open the module's **WebUI** from your manager.
2. On the **StrongBox** tab, tap **Suggest detectors** (or type app package names) to choose which apps should see no StrongBox.
3. Switch the hide on — the master **Auto** turns on all four checks, or set each one yourself.
4. Tap **Save**. It applies right away.

## Test

1. Install a StrongBox / attestation checker (for example, Duck Detector).
2. Add it to the scope and switch the hide on.
3. Open the checker and run it — it should report **no StrongBox** for that app.
4. Confirm that an app you did **not** add still sees StrongBox, and that Play Integrity keeps `DEVICE`. The hide is per-app; nothing global changed.

If an app misbehaves, switch a check off.

## Requirements

- KernelSU with kernel-module (LKM) support, on a GKI kernel.
- The matching kernel object is picked automatically; the installer warns if your kernel has none in the build.

## License

Copyright (C) 2026 Najip Ali Munajat. Licensed under the GNU General Public License v3.0 (see [LICENSE](LICENSE)).
