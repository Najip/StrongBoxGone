# StrongBoxGone

仅对你选择的应用隐藏 StrongBox——系统仍然保留它，所以 Play Integrity 保持 `DEVICE`。

StrongBoxGone 让检测器在你的手机上找不到 StrongBox，但仅限你挑选的应用。其他所有应用以及系统仍使用真实的硬件 StrongBox，设备完整性不受影响。

[English](README.md)

## 安装

1. 从 [Releases](../../releases/latest) 下载最新的 `strongboxgone-vX.Y.Z.zip`。
2. 在你的 Root 管理器（KernelSU）中刷入并等待完成。**无需重启。**

## 使用

1. 从管理器打开模块的 **WebUI**。
2. 在 **StrongBox** 标签页，点击 **Suggest detectors**（或手动输入应用包名）来选择哪些应用看不到 StrongBox。
3. 打开隐藏开关——主开关 **Auto** 会打开全部四项检查，或你也可以逐项设置。
4. 点击 **Save**（保存），立即生效。

## 测试

1. 安装一个 StrongBox / 认证检测器（例如 Duck Detector）。
2. 把它加入范围并打开隐藏。
3. 打开检测器运行——它应当对该应用报告 **没有 StrongBox**。
4. 确认一个你**没有**加入的应用仍能看到 StrongBox，并且 Play Integrity 保持 `DEVICE`。隐藏是按应用的，没有任何全局改动。

若某个应用异常，关掉对应的检查即可。

## 要求

- 支持内核模块（LKM）的 KernelSU，运行在 GKI 内核上。
- 匹配的内核对象会被自动选用；若你的内核在本次构建中没有对应对象，安装时会提示。

## 许可

GPL-3.0。
