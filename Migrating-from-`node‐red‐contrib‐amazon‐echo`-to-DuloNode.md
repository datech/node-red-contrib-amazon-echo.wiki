# Migrating from `node-red-contrib-amazon-echo` to `node-red-contrib-dulonode`

This guide uses a small comparison flow to show how the two integrations receive commands and report device state. It is intended as a first step toward gradual migration: run both paths side by side, inspect the messages, then update downstream nodes one device at a time.

## 1. Import the comparison flow

Copy the JSON below and import it into Node-RED using **Menu → Import**.

The flow contains two independent paths:

- **Amazon Echo** uses `amazon-echo-hub` and `amazon-echo-device`.
- **DuloNode** uses `DuloNodeHub` and `DuloNodeDevice`.

Each path has an Inject node that sends a power-off command and a Debug node that shows the resulting message. The flow does not include a `global-config` object.

```json
[
    {
        "id": "f400000000000001",
        "type": "inject",
        "z": "f400000000000000",
        "name": "Power Off Lights",
        "props": [
            {
                "p": "payload"
            }
        ],
        "payload": "{\"components\":{\"PowerController\":{\"powerState\":\"OFF\"}},\"id\":\"029176dc41b72b32\"}",
        "payloadType": "json",
        "x": 180,
        "y": 200,
        "wires": [
            [
                "f400000000000002"
            ]
        ]
    },
    {
        "id": "f400000000000002",
        "type": "DuloNodeHub",
        "z": "f400000000000000",
        "name": "DuloNode Hub",
        "x": 400,
        "y": 200,
        "wires": [
            [
                "f400000000000003"
            ]
        ]
    },
    {
        "id": "f400000000000003",
        "type": "DuloNodeDevice",
        "z": "f400000000000000",
        "name": "Light",
        "deviceType": "light",
        "deviceId": "029176dc41b72b32",
        "x": 620,
        "y": 200,
        "wires": [
            [
                "f400000000000004"
            ]
        ]
    },
    {
        "id": "f400000000000004",
        "type": "debug",
        "z": "f400000000000000",
        "name": "DuloNode",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 830,
        "y": 200,
        "wires": []
    },
    {
        "id": "96e1b246eb92cb9b",
        "type": "amazon-echo-hub",
        "z": "f400000000000000",
        "port": "80",
        "processinput": "2",
        "discovery": true,
        "name": "Amazon Echo Hub",
        "x": 400,
        "y": 360,
        "wires": [
            [
                "16a1285ebd6751c1"
            ]
        ]
    },
    {
        "id": "f400000000000005",
        "type": "inject",
        "z": "f400000000000000",
        "name": "Power Off Lights",
        "props": [
            {
                "p": "payload"
            }
        ],
        "payload": "{\"nodeid\":\"16a1285ebd6751c1\",\"on\":false}",
        "payloadType": "json",
        "x": 180,
        "y": 360,
        "wires": [
            [
                "96e1b246eb92cb9b"
            ]
        ]
    },
    {
        "id": "16a1285ebd6751c1",
        "type": "amazon-echo-device",
        "z": "f400000000000000",
        "name": "Light",
        "topic": "",
        "x": 620,
        "y": 360,
        "wires": [
            [
                "f400000000000006"
            ]
        ]
    },
    {
        "id": "f400000000000006",
        "type": "debug",
        "z": "f400000000000000",
        "name": "Amazon Echo",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "x": 830,
        "y": 360,
        "wires": []
    },
    {
        "id": "f400000000000000",
        "type": "tab",
        "label": "Amazon Echo vs DuloNode",
        "disabled": false,
        "info": ""
    }
]
```

> **Before deploying:** this is a comparison example, not a complete production migration. Check the node configuration and device IDs in your Node-RED installation. The two paths are independent; they do not synchronize state or control a shared physical light.

## 2. Compare the input messages

Click each **Power Off Lights** Inject node and inspect its configured JSON payload.

### Legacy `node-red-contrib-amazon-echo`

```json
{
  "nodeid": "16a1285ebd6751c1",
  "on": false
}
```

The legacy input identifies the target with `nodeid` and uses `on: false` for the power-off command.

### DuloNode `node-red-contrib-dulonode`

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

DuloNode identifies the target with `id` and expresses the command through the Alexa Smart Home component structure. For power control, `PowerController.powerState` is set to `"OFF"`.

The two payloads represent a similar intent, but they are **not interchangeable**. Existing flows that construct legacy input messages need to be updated to produce DuloNode's expected structure.

## 3. Compare the output messages

Deploy the flow, click each Inject node, and open the Debug sidebar. Select the complete message (`msg`) so you can inspect all fields.

### Legacy output shape

The legacy device node reports state through top-level message properties. A sample message may look like this:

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

The important compatibility points are:

- `msg.on` is a boolean.
- `msg.payload` is the string `"on"` or `"off"`.
- `msg.deviceid` identifies the legacy device.
- Other state values, such as brightness and color, are available as top-level fields when present.

### DuloNode output shape

DuloNode reports device state under `msg.payload`, with component-based state:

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
    },
    "id": "029176dc41b72b32"
  }
}
```

The important compatibility points are:

- Power state is at `msg.payload.components.PowerController.powerState`, with values such as `"ON"` and `"OFF"`.
- The DuloNode device ID is at `msg.payload.id`.
- Brightness and color values are nested in their respective components.
- `msg.payload` is an object, not the legacy `"on"`/`"off"` string.

The sample messages show the structure; component values and optional metadata can vary depending on the device and the message being processed.

## 4. What to change in an existing flow

Start by identifying nodes that read or write legacy fields. Common examples include:

| Legacy field | DuloNode equivalent or consideration |
|---|---|
| Input `msg.payload.nodeid` | Use the DuloNode device `id` expected by the Hub input |
| Input `msg.payload.on` | `msg.payload.components.PowerController.powerState` |
| Output `msg.on` | `msg.payload.components.PowerController.powerState` |
| Output `msg.payload` (`"on"` / `"off"`) | `msg.payload.components.PowerController.powerState` |
| Output `msg.deviceid` | `msg.payload.id` |
| Output `msg.bri` / `msg.percentage` | `msg.payload.components.BrightnessController.brightness` |
| Output top-level color fields (`hue`, `sat`, `xy`, `rgb`, `ct`) | Read the corresponding DuloNode component, such as `ColorController` or `ColorTemperatureController`; check units and value ranges before converting |

These are structural mappings, not a guarantee that every legacy field has an exact one-to-one equivalent. In particular, color representations and temperature units may differ.

## 5. Migrate gradually

1. Import the comparison flow into a test tab or test instance.
2. Compare the Debug output from each integration.
3. Choose one existing device flow to migrate first.
4. Update the nodes that depend on legacy input or output fields.
5. Test power, brightness, color, and temperature separately if the device supports them.
6. Verify Alexa discovery, device identity, and any routines or groups separately before removing the legacy integration.

Do not assume that matching device names—or copying an ID—will preserve Alexa routines or registration. Confirm the behavior in your own Alexa setup before removing the old integration.

## Important note

This workflow demonstrates message-format differences. It does not prove that Alexa discovery, registration, device identity, or all device capabilities have migrated successfully. Keep the legacy path available until the replacement path has been tested end to end.
