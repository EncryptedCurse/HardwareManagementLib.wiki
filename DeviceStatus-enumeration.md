The `DeviceStatus` enumeration represents the disabled/enabled status of a single hardware device.


## Constants

"[By default, the associated constant values of `enum` members are of type `int`; they start with zero and increase by one following the definition text order.](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)"

Name | Equivalent value
-|-
`Disabled` | 0
`Enabled` | 1
`Unknown` | 2


## Usage

```csharp
using HardwareManagementLib;

namespace ExampleApp {
    public class Example {
        public Example() {
            Device device = ConfigManager.GetDeviceByInstancePath("ROOT\NET\0000");
            if (device != null && device.status == DeviceStatus.Enabled) {
                ...
            }
        }
    }
}
```