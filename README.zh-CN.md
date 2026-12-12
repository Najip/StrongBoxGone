<p align="center">
  <img src="assets/logo.png" width="128" alt="StrongBoxGone logo">
</p>

<h1 align="center">StrongBoxGone</h1>

<p align="center">
  <a href="https://github.com/Najip/StrongBoxGone/releases"><img src="https://img.shields.io/github/v/release/Najip/StrongBoxGone?include_prereleases&label=release" alt="release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Najip/StrongBoxGone" alt="license"></a>
  <img src="https://img.shields.io/badge/root-KernelSU%20%7C%20APatch%20%7C%20Magisk-3d85f8" alt="root">
</p>

<p align="center">仅对你选择的应用隐藏 StrongBox——系统仍然保留它，所以 Play Integrity 保持 <code>DEVICE</code>。</p>

<p align="center"><a href="README.md">English</a></p>

StrongBoxGone 让检测器在你的手机上找不到 StrongBox，但仅限你挑选的应用。其他所有应用以及系统仍使用真实的硬件 StrongBox，设备完整性不受影响。

<table align="center">
  <tr>
    <td><img src="assets/strongbox.png" width="280" alt="StrongBox 页：已启用，四项检查生效"></td>
    <td><img src="assets/apps.png" width="280" alt="应用页：按应用范围"></td>
  </tr>
</table>

## 功能

- **按应用，绝不全局。** 只有你添加的应用看不到 StrongBox。其他所有应用以及系统，都保留真实的硬件 StrongBox。
- **检测器交叉比对的四项检查**——PackageManager、VINTF、ServiceManager 和 keystore2——会为范围内的应用保持一致，这样隐藏不会因为某一项信号与另一项不符而露馅。用主开关 **Auto** 一次全开，或逐项手动设置。
- **即时生效——没有保存按钮。** 切换某个应用即刻生效：写入范围、重新加载检查，并重启该应用，让更改立即起作用。
- **实时状态。** 每项检查都会显示是否真正生效，让你一眼看到隐藏在工作——无需猜测。
- **无需重启。** 刷入、打开 WebUI，即可使用。
- **主题与语言。** 浅色 / 深色 / AMOLED，以及 English / 中文 / Bahasa Indonesia。

## 为什么安全

- **不做任何全局改动。** 隐藏仅限于你选择的应用 ID；StrongBox 硬件对其他所有应用和系统始终完全可用。
- **Play Integrity 保持 `DEVICE`。** 因为系统仍使用真实的 StrongBox，设备保留硬件支持的完整性判定。
- **完全可逆。** 把应用移出范围，或关掉某项检查，它立刻又能看到 StrongBox。卸载模块后不留痕迹。
- **对你透明。** WebUI 清楚显示哪些应用受影响、每项检查是否生效——没有隐藏的全局状态。

## 安装

1. 从 [Releases](../../releases/latest) 下载最新的 `strongboxgone-vX.Y.Z.zip`。
2. 在你的 Root 管理器（KernelSU）中刷入并等待完成。**无需重启。**

## 使用

1. 从管理器打开模块的 **WebUI**。
2. 在 **StrongBox** 标签页，点击 **Suggest detectors**（或手动输入应用包名）来选择哪些应用看不到 StrongBox。
3. 保持主开关 **Auto** 打开以运行全部四项检查，或你也可以逐项设置。
4. 就这样——**每次切换都即刻生效。** 没有保存按钮；被更改的应用会被重启，让隐藏立即起作用。

## 测试

1. 安装一个 StrongBox / 认证检测器（例如 Duck Detector）。
2. 把它加入范围——一打开开关就立即被隐藏。
3. 打开检测器运行——它应当对该应用报告 **没有 StrongBox**。
4. 确认一个你**没有**加入的应用仍能看到 StrongBox，并且 Play Integrity 保持 `DEVICE`。隐藏是按应用的，没有任何全局改动。

若某个应用异常，关掉对应的检查即可。

## 要求

- 支持内核模块（LKM）的 KernelSU，运行在 GKI 内核上。
- 匹配的内核对象会被自动选用；若你的内核在本次构建中没有对应对象，安装时会提示。

## 许可

GPL-3.0。
