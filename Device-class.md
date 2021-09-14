The `Device` class represents a single hardware device.


## Fields

### `instancePath`
`string`

Unique system-supplied [instance ID](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/device-instance-ids).

### `hardwareId`
`string`

Vendor-defined [hardware ID](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/hardware-ids). Note that unlike `instancePath`, multiple devices can share a single `hardwareID`!

### `friendlyName`
`string`

Friendly name.

### `description`
`string`

Description.

### `status`
[`DeviceStatus`](DeviceStatus-enumeration)

Whether the device is currently disabled or enabled. If the status cannot be determined, it will default to `DeviceStatus.Unknown`.


## Methods

### `Disable()`
[`Native.ReturnCode`](ReturnCode-enumeration)

Disable the device.

### `Enable()`
[`Native.ReturnCode`](ReturnCode-enumeration)

Enable the device.

### `Restart()`
[`Native.ReturnCode`](ReturnCode-enumeration)

Restart the device.