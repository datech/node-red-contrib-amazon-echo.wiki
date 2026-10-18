# Migrating from `node-red-contrib-amazon-echo` to DuloNode

This guide is for users who already have devices and flows configured with `node-red-contrib-amazon-echo` and want to migrate gradually to `node-red-contrib-dulonode`.

The main idea is to **keep existing flow logic where possible** by adding compatibility Function nodes between DuloNode and existing flows. This can reduce rewiring, but it cannot automatically preserve Alexa discovery, registration, device identity, or every device capability.

> **Important:** Back up your flows first. Test with one non-critical device. Do not assume that a device with the same name will keep its Alexa identity, routines, or group membership.

## 1. Understand the input and output differences

The two integrations use different message formats. This is the first thing to understand before changing a flow.

### Legacy Amazon Echo input

The supplied legacy Hub documentation lists inputs such as `nodeid`, `nodename`, `on`, `bri`, `hue`, `sat`, `ct`, `xy`, `rgb`, and `colormode`.

For example, the supplied flow sends this command to `amazon-echo-hub`:

```json
{
  "nodeid": "16a1285ebd6751c1",
  "on": false
}
```

This asks the legacy integration to turn off the device identified by the legacy node ID.

### Legacy Amazon Echo output

The sample output from your existing `amazon-echo-device` node is:

```json
{
  "on": false,
  "bri": 254,
  "percentage": 100,
  "hue": 0,
  "sat": 254,
  "xy": [0.6484272236872118, 0.33085610147277794],
  "ct": 199,
  "rgb": [254, 0, 0],
  "colormode": "ct",
  "meta": {
    "insert": {
      "by": "input",
      "details": {
        "date": "2026-10-18T10:38:49.846Z"
      }
    },
    "input": {
      "on": false
    },
    "changes": {}
  },
  "payload": "off",
  "deviceid": "16a1285ebd6751c1",
  "devicename": "Light"
}
```

Existing flows may read `msg.on`, `msg.bri`, `msg.percentage`, `msg.payload`, or `msg.deviceid`. Those fields are not automatically present in the same places in DuloNode messages.

### DuloNode input

The supplied flow sends this message to `DuloNodeHub`:

```json
{
  "components": {
    "PowerController": {
      "powerState": "OFF"
    }
  },
  "id": "029176dc41b72b32"
}
```

The `id` selects the DuloNode Device node, and `components` describes the requested state.

### DuloNode output

The sample output from your `DuloNodeDevice` node is:

```json
{
  "payload": {
    "name": "Light",
    "type": "light",
    "components": {
      "PowerController": {
        "powerState": "OFF"
      },
      "BrightnessController": {
        "brightness": 50
      },
      "ColorController": {
        "color": {
          "hue": 0,
          "saturation": 0,
          "brightness": 1
        }
      },
      "ColorTemperatureController": {
        "colorTemperatureInKelvin": 4000
      },
      "ColorModeController": {
        "colorMode": "HUE"
      }
    },
    "metadata": {
      "context": {
        "source": "input"
      },
      "previous": {
        "components": {
          "PowerController": {
            "powerState": "OFF"
          },
          "BrightnessController": {
            "brightness": 50
          },
          "ColorController": {
            "color": {
              "hue": 0,
              "saturation": 0,
              "brightness": 1
            }
          },
          "ColorTemperatureController": {
            "colorTemperatureInKelvin": 4000
          },
          "ColorModeController": {
            "colorMode": "HUE"
          }
        }
      }
    }
  },
  "id": "029176dc41b72b32"
}
```

In this message, state is nested under `msg.payload.components`, while the DuloNode device ID is in `msg.id`.

**Do not assume that every field can be copied directly.** For example, the sample legacy brightness is `bri: 254` and `percentage: 100`, while the DuloNode sample reports brightness `50`. These samples do not establish that the values represent the same actual brightness.

## 2. Recommended migration approach

Use two separate compatibility paths:

1. **DuloNode → legacy-shaped output:** translate DuloNode state messages into the legacy field names expected by existing downstream flows.
2. **Legacy-shaped input → DuloNode:** translate existing legacy-style commands into DuloNode Hub input messages.

This can preserve parts of your existing Node-RED logic. It does not replace the Hub, Alexa discovery, device registration, or Alexa-side device management.

Migrate one device at a time. Keep the old path available until the new path has been tested.

## 3. Function node: DuloNode output to legacy-shaped output

This example translates the fields that can be mapped safely from the supplied DuloNode message. It intentionally does not invent `bri`, color values, or metadata. Add those only after validating their ranges and meanings for your installed versions.

### Configure the Function node

1. Add a Function node after a `DuloNodeDevice`.
2. Paste the code below.
3. Set `msg.legacyDeviceId` before the Function node, using a Change node, to the old `amazon-echo-device` node ID.
4. Connect the Function output to a Debug node first.
5. Confirm the resulting message before connecting it to existing flow logic.

```javascript
// DuloNode -> legacy-shaped message adapter.
// This creates a compatibility message for downstream Node-RED logic.
// It does NOT emulate the Amazon Echo Hub or Alexa discovery.

const p = msg.payload;

if (!p || typeof p !== "object" || !p.components) {
    node.warn("Expected a DuloNode state message in msg.payload.components");
    return null;
}

const components = p.components;
const power = components.PowerController;
const brightness = components.BrightnessController;

const legacy = {
    devicename: p.name
};

if (typeof msg.legacyDeviceId === "string" && msg.legacyDeviceId.length > 0) {
    legacy.deviceid = msg.legacyDeviceId;
}

if (power && (power.powerState === "ON" || power.powerState === "OFF")) {
    legacy.on = power.powerState === "ON";
    legacy.payload = legacy.on ? "on" : "off";
}

// DuloNode brightness is shown as a percentage in the supplied example.
// Keep it as percentage; only derive `bri` after validating the desired
// rounding, range, and off-state behavior against the legacy integration.
if (brightness && typeof brightness.brightness === "number") {
    legacy.percentage = brightness.brightness;
}

msg.payload = legacy;
return msg;
```

### Example result

For the supplied DuloNode output, the Function node produces a message shaped like this:

```json
{
  "payload": {
    "devicename": "Light",
    "deviceid": "16a1285ebd6751c1",
    "on": false,
    "payload": "off",
    "percentage": 50
  },
  "id": "029176dc41b72b32"
}
```

**Note:** In the Function above, the translated legacy-shaped object replaces `msg.payload`; other top-level fields, such as the original DuloNode `msg.id`, remain. This example intentionally does not recreate every field in the old output. If your existing flow expects fields at the top level of `msg` rather than inside `msg.payload`, adjust the Function to match that flow's actual expectations. Test before using it in production.

## 4. Function node: legacy-style command to DuloNode input

This example translates a simple power command. It requires an explicit mapping to the DuloNode Device ID.

### Configure the Function node

1. Create a test branch with an Inject node.
2. Set the Inject payload type to JSON and use:

   ```json
   {
     "nodeid": "16a1285ebd6751c1",
     "on": false
   }
   ```

3. Add a Change node before the Function node. Set `msg.dulonodeId` to the ID of the corresponding DuloNode Device, for example `029176dc41b72b32`.
4. Add a Function node and paste the code below.
5. Connect it to the DuloNode Hub input.
6. Test with the physical device before connecting the adapter to live command paths.

```javascript
// Legacy-style power command -> DuloNode Hub input.
// This prototype supports power only.

const legacy = msg.payload;

if (!legacy || typeof legacy !== "object") {
    node.error("Expected a legacy command object in msg.payload", msg);
    return null;
}

if (typeof legacy.on !== "boolean") {
    node.error("This adapter supports only Boolean legacy power commands", msg);
    return null;
}

if (typeof legacy.nodeid !== "string" || legacy.nodeid.length === 0) {
    node.error("Missing legacy nodeid", msg);
    return null;
}

if (typeof msg.dulonodeId !== "string" || msg.dulonodeId.length === 0) {
    node.error("Set msg.dulonodeId to the mapped DuloNode Device ID", msg);
    return null;
}

msg.payload = {
    id: msg.dulonodeId,
    components: {
        PowerController: {
            powerState: legacy.on ? "ON" : "OFF"
        }
    }
};

return msg;
```

The adapter intentionally rejects unknown input rather than guessing. It does not translate brightness, color, or color temperature.

## 5. Mapping multiple devices

For each device, keep a record of the old ID and new ID. Do not assume that names or IDs match.

| Device name | Legacy ID | DuloNode ID | Tested |
|---|---|---|---|
| Living room lamp | Fill in | Fill in | No |
| Desk lamp | Fill in | Fill in | No |

For a larger Function-node adapter, you can use an explicit map:

```javascript
const deviceMap = {
    "LEGACY_DEVICE_ID_1": "DULONODE_DEVICE_ID_1",
    "LEGACY_DEVICE_ID_2": "DULONODE_DEVICE_ID_2"
};
```

Only add mappings you have checked. Unknown IDs should be rejected and logged rather than sent to a default device.

## 6. What needs special handling?

| Legacy field or behavior | Migration consideration |
|---|---|
| `on` / `payload` | Can be mapped to DuloNode's power component when the message is a power command or state report of the expected form. |
| `percentage` | May map to DuloNode brightness percentage. Validate the range and actual device behavior. |
| `bri` | Do not copy directly; the legacy scale differs from the percentage shown in the DuloNode example. |
| `hue`, `sat`, `rgb`, `xy` | Need explicit color conversion and capability checks. |
| `ct` | The legacy field is in mireds in the supplied documentation; DuloNode's example uses Kelvin. Convert units and validate supported ranges. |
| `colormode` | Map only after checking the supported values for both integrations. |
| `meta` | Do not fabricate legacy metadata such as Alexa origin or previous values if the information is unavailable. |
| Device registration | Function nodes do not perform Alexa discovery or unregister devices. |

The supplied DuloNode output includes `metadata.context.source`. Use it only according to the documented meaning for your installed version. Do not assume that the example's `"input"` value identifies every possible message origin.

## 7. Avoid loops and duplicate commands

Before connecting compatibility Functions to a live flow:

- Keep command routing separate from state reporting.
- Do not feed every DuloNode output back into the DuloNode Hub as a new command.
- Do not let both old and new command paths control the same physical device simultaneously unless you have explicit duplicate prevention.
- Log and reject unsupported messages.
- Test the flow with Debug nodes before enabling it for normal use.

A payload converter alone cannot determine whether a message should change the physical device or merely report its current state. That decision belongs in the flow design.

## 8. Migrate one device at a time

1. Export and back up your existing flow.
2. Add and configure the DuloNode Device.
3. Add the compatibility Function nodes where appropriate.
4. Test the DuloNode path with Inject nodes.
5. Verify the physical device's state.
6. Test control through Alexa.
7. Test existing routines and groups.
8. Switch that device's live routing only after the tests pass.
9. Keep the old flow available until you understand the legacy device's registration and cleanup behavior.
10. Repeat for the next device.

Running both integrations in the same Node-RED flow does not prove that Alexa will preserve device identity. Matching names do not guarantee that existing routines and groups will refer to the new device.

## 9. Troubleshooting

### Existing flow receives no expected fields

Inspect the full message with a Debug node. The legacy output has fields such as `msg.on`; the DuloNode sample stores component state under `msg.payload.components`. Make sure the compatibility Function produces the exact shape expected by the downstream nodes.

### Device ID is wrong

Check the mapping between the legacy `nodeid` / `deviceid` and the new DuloNode `id`. Never infer that the identifiers are the same.

### Brightness changes unexpectedly

Compare the actual physical brightness with both integrations' reported values. Do not derive legacy `bri` from the DuloNode percentage until you have verified scaling, rounding, and off-state behavior.

### Commands run twice

Check for parallel old and new paths and for state updates being fed back as commands. Temporarily disable the adapter if the routing cannot be isolated.

### Alexa shows two devices or routines stop working

Do not assume that matching display names preserve Alexa identity. Test routines and groups and follow the documented registration cleanup procedure for the installed versions.

## 10. Rollback

If a migrated device fails:

1. Stop the new adapter path for that device.
2. Restore the previous command and state routes from your backup.
3. Re-enable the legacy path if it was disabled.
4. Test the physical device and Alexa control.
5. Check the Alexa app for duplicate or stale device entries.
6. Repair routines or groups if necessary.
7. Keep the DuloNode test path isolated until the cause is understood.

Restoring a Node-RED flow does not necessarily restore Alexa's registration state. Treat those as separate operations.

## Remaining validation

Before using these examples as a universal converter, validate the actual DuloNode output produced by Alexa-originated commands, the supported component schemas, and the lifecycle behavior of both integrations. Extend the adapter one capability at a time, and test each change with a real device.
