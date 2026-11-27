# iOS Simulated Location

简体中文 · [English](README.en.md)

通过 iPhone 开发者模式和 Mac 上 Xcode 自带的 `devicectl` 命令，设置或清除 iPhone 的模拟定位。无需越狱，无需安装第三方定位软件。

默认示例为 Apple Park。

## 使用条件

- 一台安装完整 Xcode 的 Mac，以及一台已开启开发者模式的 iPhone。
- 使用数据线连接设备，完成配对并信任电脑。
- 仅安装 Command Line Tools 可能不包含所需工具。
- 应用后请在目标应用中重新获取位置，确认实际效果。

## iOS 版本兼容性

- **iOS 27 已验证可用**。
- **其他 iOS 版本推测可用**。不能保证所有版本都支持；前提是相应 Xcode 能识别设备，并提供下文的模拟定位命令。

## 实现思路

在 iPhone 开启开发者模式后，通过 Mac 上 Xcode 自带的 `devicectl` 向指定设备设置模拟经纬度。设置完成后，在 iPhone 的「地图」等使用系统定位的应用中重新获取位置，确认模拟结果。需要恢复时，可以关机、重启，或执行清除模拟定位的命令。

## 优点

- 无需越狱，无需安装第三方定位软件。
- 无需安装或运行代理软件。
- 通过终端命令即可设置和清除模拟定位。

## 准备工作

1. 在 Mac 上安装并打开 Xcode，按提示完成初次设置。
2. 使用数据线连接 iPhone 与 Mac，解锁手机，按提示信任电脑。
3. 在 Xcode 的 Device Hub（旧版为 Devices and Simulators）中配对设备，等待准备完成。
4. 在 iPhone 的 **设置 → 隐私与安全性 → 开发者模式** 中开启开关，按提示重启并确认启用。如果找不到开关，先完成 Xcode 配对。

开发者模式的启用流程参见 [Apple 官方说明](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)。

## 使用

以下命令均在 **Mac 终端** 执行。

### 1. 查看设备

```sh
xcrun devicectl list devices
```

找到目标 iPhone 的 Identifier。将下方命令中的 `YOUR_DEVICE_IDENTIFIER` 替换为该标识符。

### 2. 设置 Apple Park 模拟定位

```sh
xcrun devicectl device simulate location coordinate \
  --device "YOUR_DEVICE_IDENTIFIER" \
  --latitude=37.33555555555556 \
  --longitude=-122.00916666666667
```

- `--device`：要操作的 iPhone。
- `--latitude`：纬度，北纬为正，南纬为负。
- `--longitude`：经度，东经为正，西经为负。

执行成功后，在 iPhone 地图中点击当前位置按钮，检查位置是否更新。应用可能存在定位缓存或采用其他位置来源，不保证所有应用立即显示相同位置。

### 3. 恢复真实定位

**方法一：关机或重启**

将 iPhone 关机或重启，都会清除模拟定位。

**方法二：使用命令清除**

保持 iPhone 与 Mac 连接，在 Mac 终端执行：

```sh
xcrun devicectl device simulate location clear \
  --device "YOUR_DEVICE_IDENTIFIER"
```

清除后重新打开地图并刷新当前位置，等待真实定位更新。

## 坐标

Apple Park 示例使用 37°20′8″N、122°0′33″W 换算的十进制度数，即纬度 `37.33555555555556`、经度 `-122.00916666666667`。如需设置其他位置，替换命令中的经纬度即可。纬度范围为 -90 至 90，经度范围为 -180 至 180。

## 常见问题与错误处理

### 找不到 devicectl 或 simulate location 子命令

确认已安装完整 Xcode，并在 Xcode 的 Settings → Locations → Command Line Tools 中选择对应版本。使用下列帮助命令检查该版本是否支持：

```sh
xcrun devicectl help device simulate location coordinate
xcrun devicectl help device simulate location clear
```

若没有对应子命令，需要使用支持该功能且兼容设备系统的 Xcode 版本。

### 出现 CoreDeviceError 4016

这类报错可能与开发连接未就绪有关，不能仅凭错误码断定模拟定位不受支持。先解锁 iPhone，重新连接数据线，确认信任电脑和开发者模式已开启，再在 Xcode 中等待设备就绪后重试。

### 会一直保持吗？

关机或重启 iPhone 会清除模拟定位。如需继续使用，请重新设置。

**注意：** 从 Wi-Fi 切换到蜂窝数据，或从蜂窝数据切换回 Wi-Fi 时，iOS 可能会重新计算当前位置，导致模拟定位失效。切换后可在地图中确认当前位置，必要时重新设置模拟定位。

### 会修改 Mac 定位或 IP 地址吗？

不会。命令作用于指定 iPhone 的开发调试模拟定位，不会改变 Mac 本机定位或网络出口 IP。

Mac 修改定位可以访问 [macOS Simulated Location](https://github.com/FOJGF/macos-simulated-location)。

## 使用声明

本项目提供的方法仅供学习交流、开发测试及模拟定位使用。请遵守所在地法律法规，不得用于违法犯罪、欺诈或侵害他人合法权益的活动。

## 支持项目

如果这个项目对你有帮助，欢迎点亮右上角的 ⭐ Star，感谢支持！

## 许可证

[MIT](LICENSE)
