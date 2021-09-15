The `ConfigManager` class contains methods to obtain `Device` objects that correspond to hardware devices present on the system.


## Methods

### `GetAllDevices()`
<code>List<<a href="Device-class">Device</a>> | null</code>

Returns a list of `Device` objects [currently configured in the device tree](https://docs.microsoft.com/en-us/windows/win32/api/cfgmgr32/nf-cfgmgr32-cm_locate_devnodew#cm_locate_devnode_normal) or `null` if none can be found.

### `GetDeviceByInstancePath(string instancePath)`
<code><a href="Device-class">Device</a> | null</code>

Returns a single `Device` object that corresponds to the provided `instancePath` or `null` if it cannot be found.

### `GetDevicesByHardwareId(string hardwareId)`
<code>List<<a href="Device-class">Device</a>> | null</code>

Returns a list of `Device` objects that correspond to the provided `hardwareId` or `null` if none can be found.