The `Device` class represents a single hardware device.


## Fields

### `instancePath` <sub>string</sub>
Unique system-supplied [instance ID](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/device-instance-ids).

### `hardwareID` <sub>string</sub>
Vendor-defined [hardware ID](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/hardware-ids). Note that unlike `instancePath`, multiple devices can share a single `hardwareID`!

### `friendlyName` <sub>string</sub>
Friendly name.

### `description` <sub>string</sub>
Description.

### `status` <sub>DeviceStatus</sub>
Whether the device is currently enabled or disabled.


## Methods

### `Disable()` <sub>Native.ReturnCode</sub>
Disable the device.

### `Enable()` <sub>Native.ReturnCode</sub>
Enable the device.

### `Restart()` <sub>Native.ReturnCode</sub>
Restart the device.