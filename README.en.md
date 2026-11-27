# iOS Simulated Location

[简体中文](README.md) · English

Set or clear a simulated location on an iPhone using Developer Mode and the `devicectl` command included with Xcode on a Mac. No jailbreak or third-party location software is required.

The default example location is Apple Park.

## Requirements

- A Mac with the full Xcode installation and an iPhone with Developer Mode enabled.
- Connect the devices with a data cable, complete pairing, and trust the computer.
- Installing Command Line Tools alone may not provide the required tools.
- After applying a location, refresh the location in the target app to verify the result.

## iOS Compatibility

- **Verified to work on iOS 27**.
- **Other iOS versions are expected to work**. Support for every version is not guaranteed. The selected Xcode version must recognize the device and provide the location simulation commands below.

## How It Works

With Developer Mode enabled on the iPhone, use Xcode's `devicectl` on a Mac to set simulated latitude and longitude on the selected device. Then refresh the location in Maps or another app that uses system location services to verify the result. To restore the actual location, shut down or restart the iPhone, or run the command to clear the simulated location.

## Benefits

- No jailbreak or third-party location software required.
- No proxy software to install or run.
- Set and clear the simulated location using Terminal commands.

## Setup

1. Install and open Xcode on the Mac, then follow the prompts to complete the initial setup.
2. Connect the iPhone to the Mac with a data cable, unlock the phone, and trust the computer when prompted.
3. Pair the device in Xcode's Device Hub (Devices and Simulators in older versions), and wait for preparation to finish.
4. On the iPhone, enable **Settings → Privacy & Security → Developer Mode**, then restart and confirm as prompted. If the switch is missing, complete pairing in Xcode first.

See [Apple's documentation](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) for instructions on enabling Developer Mode.

## Usage

Run all commands below in **Terminal on the Mac**.

### 1. List Devices

```sh
xcrun devicectl list devices
```

Find the Identifier for the target iPhone. Replace `YOUR_DEVICE_IDENTIFIER` in the commands below with that identifier.

### 2. Set the Simulated Location to Apple Park

```sh
xcrun devicectl device simulate location coordinate \
  --device "YOUR_DEVICE_IDENTIFIER" \
  --latitude=37.33555555555556 \
  --longitude=-122.00916666666667
```

- `--device` specifies the target iPhone.
- `--latitude` specifies latitude. North is positive, and south is negative.
- `--longitude` specifies longitude. East is positive, and west is negative.

After the command succeeds, tap the current location button in Maps on the iPhone to check whether the location has updated. Apps may cache locations or use other location sources, so they may not all display the same location immediately.

### 3. Restore the Actual Location

**Method 1 — Shut Down or Restart**

Shutting down or restarting the iPhone clears the simulated location.

**Method 2 — Clear It with a Command**

Keep the iPhone connected to the Mac and run the following command in Terminal on the Mac.

```sh
xcrun devicectl device simulate location clear \
  --device "YOUR_DEVICE_IDENTIFIER"
```

After clearing the simulation, reopen Maps, refresh the current location, and wait for the actual location to update.

## Coordinates

The Apple Park example uses 37°20′8″N, 122°0′33″W converted to decimal degrees, giving a latitude of `37.33555555555556` and a longitude of `-122.00916666666667`. To use another location, replace the latitude and longitude in the command. Latitude must be between -90 and 90, and longitude between -180 and 180.

## FAQ and Troubleshooting

### devicectl or the simulate location Subcommand Is Missing

Make sure the full version of Xcode is installed, then select the appropriate version under Xcode → Settings → Locations → Command Line Tools. Use the following help commands to check whether that version supports the feature.

```sh
xcrun devicectl help device simulate location coordinate
xcrun devicectl help device simulate location clear
```

If the subcommand is unavailable, use an Xcode version that supports the feature and is compatible with the device's operating system.

### CoreDeviceError 4016

This error may occur when the development connection is not ready. The error code alone does not establish that location simulation is unsupported. Unlock the iPhone, reconnect the data cable, confirm that the computer is trusted and Developer Mode is enabled, then wait for the device to become ready in Xcode before trying again.

### Will the Simulated Location Stay Active?

Shutting down or restarting the iPhone clears the simulated location. Set it again if you want to continue using it.

**Note:** When switching from Wi-Fi to cellular data or from cellular data back to Wi-Fi, iOS may recalculate your current location and clear the simulated location. Check your current location in Maps after switching networks and reapply the simulated location if needed.

### Does This Change the Mac's Location or IP Address?

No. The command controls the development location simulation on the selected iPhone. It does not change the Mac's location or the network's public IP address.

To change the location on a Mac, see [macOS Simulated Location](https://github.com/FOJGF/macos-simulated-location).

## Usage Notice

The methods provided in this project are intended solely for learning, knowledge sharing, development testing, and location simulation. Please comply with applicable local laws and regulations. Do not use these methods for illegal activities, fraud, or actions that infringe upon the rights of others.

## Support

If you find this project helpful, please consider giving it a ⭐ star. Thanks for your support!

## License

[MIT](LICENSE)
