# IkeGroupProbeResult

accepted: the responder chose an offered group. refused: the responder answered but chose none. no_reply: the responder did not reply. error: the set was not resolved, because of an unusable or unexpected reply or because the packet cap or the scan deadline was reached first; for IKEv2 ML-KEM as the key exchange, also when the responder chose a classical group although ML-KEM was offered first.

## Example Usage

```go
import (
	"github.com/censys/censys-asset-graph-sdk-go/models/components"
)

value := components.IkeGroupProbeResultUnknown

// Open enum: custom values can be created with a direct type cast
custom := components.IkeGroupProbeResult("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `IkeGroupProbeResultUnknown`  |                               |
| `IkeGroupProbeResultAccepted` | accepted                      |
| `IkeGroupProbeResultRefused`  | refused                       |
| `IkeGroupProbeResultNoReply`  | no_reply                      |
| `IkeGroupProbeResultError`    | error                         |