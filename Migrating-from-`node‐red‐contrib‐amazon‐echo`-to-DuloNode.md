# Migrating from `node-red-contrib-amazon-echo` to DuloNode

Learn how to migrate from `node-red-contrib-amazon-echo` to `node-red-contrib-dulonode` using example Node-RED flows and Function nodes.

The goal is to keep your existing Node-RED logic working wherever possible, without migrating all devices at once.

> **Important:** Back up your flows first. Test with one non-critical device. Translating messages does not migrate Alexa registration or guarantee that routines and groups will continue working.

## 1. Understand the input differences

The legacy integration accepts messages such as:

```json
{
  "nodeid": "OLD_DEVICE_ID",
  "on": false
}
```

DuloNode uses a different format:

```json
{
  "id": "NEW_DEVICE_ID",
  "components": {
    "PowerController": {
      "powerState": "OFF"
    }
  }
}
```

The legacy command uses `nodeid` and a Boolean `on` value. The DuloNode command uses `id` and a component-specific `powerState` value.

The old and new device IDs are not assumed to match. Configure an explicit mapping for every migrated device.

## 2. Understand the output differences

The legacy integration exposes fields such as:

```json
{
  "on": false,
  "bri": 254,
  "percentage": 100,
  "payload": "off",
  "deviceid": "OLD_DEVICE_ID",
  "devicename": "Light"
}
```

The supplied DuloNode example has a different structure:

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
      }
    }
  },
  "id": "NEW_DEVICE_ID"
}
```

Existing flows may expect fields such as `msg.on` or `msg.deviceid`, while DuloNode reports state in `msg.payload.components` and identifies the device using `msg.id`.

**Important:** The values above are examples, not a guarantee that the two integrations report equivalent state. In the supplied debug messages, legacy brightness was `bri: 254` and `percentage: 100`, while DuloNode reported brightness `50`. Validate actual device state before translating brightness or color values.

## 3. What the example flow demonstrates

The importable flow below is a small workshop with three purposes:

1. Show a legacy-style power command.
2. Convert that command into a DuloNode-style power command.
3. Convert a sample DuloNode state message into a partial legacy-shaped object for downstream flow logic.

It uses Inject and Debug nodes for safe inspection. It does **not** control a real device, perform Alexa discovery, or change device registration.

## 4. Import the example flow

1. Copy the complete JSON from the code block below.
2. In Node-RED, open the menu and select **Import**.
3. Paste the JSON into the import dialog.
4. Import it into a new flow.
5. Open the **DuloNode Migration Workshop** tab.
6. Deploy the flow.
7. Click the Inject nodes and inspect the Debug sidebar.

If Node-RED reports that a node type is missing, install the relevant package or remove the unused node from this test flow. This workshop is intended to demonstrate message translation, not to require connecting to a live Hub.

### Importable Node-RED flow

Copy everything inside this JSON block, including the opening `[` and closing `]`.

```json
[
  {
    "id": "dulo_migration_tab",
    "type": "tab",
    "label": "DuloNode Migration Workshop",
    "disabled": false,
    "info": "Educational example: compare legacy Amazon Echo and DuloNode message shapes. Test with Debug nodes first. This does not migrate Alexa registration."
  },
  {
    "id": "migration_comment",
    "type": "comment",
    "z": "dulo_migration_tab",
    "name": "READ FIRST \u2014 test only",
    "info": "Import into a test tab. Configure the DuloNode IDs and Hub before connecting to real devices. The legacy and DuloNode outputs are shown for comparison; this flow does not guarantee Alexa identity or routine continuity.",
    "x": 260,
    "y": 40,
    "wires": []
  },
  {
    "id": "legacy_inject",
    "type": "inject",
    "z": "dulo_migration_tab",
    "name": "Example: legacy OFF command",
    "props": [
      {
        "p": "payload"
      }
    ],
    "repeat": "",
    "crontab": "",
    "once": false,
    "onceDelay": 0.1,
    "topic": "",
    "payload": "{\"nodeid\":\"LEGACY_DEVICE_ID\",\"on\":false}",
    "payloadType": "json",
    "x": 190,
    "y": 120,
    "wires": [
      [
        "legacy_debug"
      ]
    ]
  },
  {
    "id": "legacy_debug",
    "type": "debug",
    "z": "dulo_migration_tab",
    "name": "1 \u2014 legacy-style input",
    "active": true,
    "tosidebar": true,
    "console": false,
    "tostatus": false,
    "complete": "true",
    "targetType": "full",
    "statusVal": "",
    "statusType": "auto",
    "x": 470,
    "y": 120,
    "wires": []
  },
  {
    "id": "legacy_to_dulo_change",
    "type": "change",
    "z": "dulo_migration_tab",
    "name": "Set mapped DuloNode ID",
    "rules": [
      {
        "t": "set",
        "p": "dulonodeId",
        "pt": "msg",
        "to": "029176dc41b72b32",
        "tot": "str"
      }
    ],
    "action": "",
    "property": "",
    "from": "",
    "to": "",
    "reg": false,
    "x": 220,
    "y": 190,
    "wires": [
      [
        "legacy_to_dulo_function"
      ]
    ]
  },
  {
    "id": "legacy_to_dulo_function",
    "type": "function",
    "z": "dulo_migration_tab",
    "name": "2 \u2014 translate legacy command",
    "func": "const legacy = msg.payload;\n\nif (!legacy || typeof legacy !== \"object\") {\n    node.error(\"Expected a legacy command object in msg.payload\", msg);\n    return null;\n}\nif (typeof legacy.on !== \"boolean\") {\n    node.error(\"This example supports Boolean power commands only\", msg);\n    return null;\n}\nif (typeof legacy.nodeid !== \"string\" || !legacy.nodeid) {\n    node.error(\"Missing legacy nodeid\", msg);\n    return null;\n}\nif (typeof msg.dulonodeId !== \"string\" || !msg.dulonodeId) {\n    node.error(\"Configure msg.dulonodeId with the DuloNode Device ID\", msg);\n    return null;\n}\nmsg.payload = {\n    id: msg.dulonodeId,\n    components: {\n        PowerController: {\n            powerState: legacy.on ? \"ON\" : \"OFF\"\n        }\n    }\n};\nreturn msg;",
    "outputs": 1,
    "timeout": 0,
    "noerr": 0,
    "initialize": "",
    "finalize": "",
    "libs": [],
    "x": 510,
    "y": 190,
    "wires": [
      [
        "translated_debug"
      ]
    ]
  },
  {
    "id": "translated_debug",
    "type": "debug",
    "z": "dulo_migration_tab",
    "name": "3 \u2014 DuloNode Hub input format",
    "active": true,
    "tosidebar": true,
    "console": false,
    "tostatus": false,
    "complete": "true",
    "targetType": "full",
    "statusVal": "",
    "statusType": "auto",
    "x": 820,
    "y": 190,
    "wires": []
  },
  {
    "id": "029176dc41b72b32",
    "type": "inject",
    "z": "dulo_migration_tab",
    "name": "Example: DuloNode output message",
    "props": [
      {
        "p": "payload"
      },
      {
        "p": "id"
      }
    ],
    "repeat": "",
    "crontab": "",
    "once": false,
    "onceDelay": 0.1,
    "topic": "",
    "payload": "{\"name\":\"Light\",\"type\":\"light\",\"components\":{\"PowerController\":{\"powerState\":\"OFF\"},\"BrightnessController\":{\"brightness\":50},\"ColorTemperatureController\":{\"colorTemperatureInKelvin\":4000}},\"metadata\":{\"context\":{\"source\":\"input\"}}}",
    "payloadType": "json",
    "x": 200,
    "y": 300,
    "wires": [
      [
        "dulo_to_legacy_function"
      ]
    ]
  },
  {
    "id": "dulo_to_legacy_function",
    "type": "function",
    "z": "dulo_migration_tab",
    "name": "4 \u2014 create legacy-shaped payload",
    "func": "// Educational compatibility example. Input is shaped like the supplied DuloNode output.\n// Output is placed in msg.payload as a legacy-shaped object; this is NOT the exact\n// top-level msg shape emitted by amazon-echo-device. Adjust to match downstream flows.\nconst p = msg.payload;\nif (!p || typeof p !== \"object\" || !p.components) {\n    node.error(\"Expected DuloNode state in msg.payload.components\", msg);\n    return null;\n}\nconst c = p.components;\nconst legacy = { devicename: p.name };\nif (typeof msg.legacyDeviceId === \"string\" && msg.legacyDeviceId) {\n    legacy.deviceid = msg.legacyDeviceId;\n}\nif (c.PowerController && [\"ON\", \"OFF\"].includes(c.PowerController.powerState)) {\n    legacy.on = c.PowerController.powerState === \"ON\";\n    legacy.payload = legacy.on ? \"on\" : \"off\";\n}\nif (c.BrightnessController && typeof c.BrightnessController.brightness === \"number\") {\n    legacy.percentage = c.BrightnessController.brightness;\n}\nmsg.payload = legacy;\nreturn msg;",
    "outputs": 1,
    "timeout": 0,
    "noerr": 0,
    "initialize": "",
    "finalize": "",
    "libs": [],
    "x": 520,
    "y": 300,
    "wires": [
      [
        "compat_output_debug"
      ]
    ]
  },
  {
    "id": "compat_output_debug",
    "type": "debug",
    "z": "dulo_migration_tab",
    "name": "5 \u2014 legacy-shaped compatibility output",
    "active": true,
    "tosidebar": true,
    "console": false,
    "tostatus": false,
    "complete": "true",
    "targetType": "full",
    "statusVal": "",
    "statusType": "auto",
    "x": 850,
    "y": 300,
    "wires": []
  },
  {
    "id": "manual_instructions",
    "type": "comment",
    "z": "dulo_migration_tab",
    "name": "How to use this workshop",
    "info": "1. Deploy and click the Inject nodes.\\n2. Inspect each Debug message.\\n3. Change the legacy command's nodeid and the Change node's DuloNode ID for your test device.\\n4. The first branch only demonstrates translation; it is NOT wired to a live Hub.\\n5. The second branch uses a sample DuloNode output shape and demonstrates a partial legacy-shaped payload.\\n6. Do not connect to production until you validate real messages, state feedback, device mapping, and duplicate-command prevention.",
    "x": 350,
    "y": 390,
    "wires": []
  },
  {
    "id": "global_config_migration",
    "type": "global-config",
    "env": [],
    "modules": {
      "node-red-contrib-dulonode": "1.0.14",
      "node-red-contrib-amazon-echo": "0.1.19"
    }
  }
]
```

## 5. Read the flow

### Branch A: legacy command to DuloNode command

The first Inject node sends a legacy-style command:

```json
{
  "nodeid": "LEGACY_DEVICE_ID",
  "on": false
}
```

A Change node sets `msg.dulonodeId` to the mapped DuloNode Device ID. The Function node then creates this payload:

```json
{
  "id": "029176dc41b72b32",
  "components": {
    "PowerController": {
      "powerState": "OFF"
    }
  }
}
```

The result goes to a Debug node. In this workshop it is **not connected to a live DuloNode Hub**, so you can inspect the translation safely.

To try another device, change both the legacy ID in the Inject payload and the DuloNode ID in the Change node.

### Branch B: DuloNode output to legacy-shaped payload

The second branch uses a sample DuloNode state message. A Function node reads its `components` and creates a simpler object containing fields such as `devicename`, `deviceid` (if you configure it), `on`, `payload`, and `percentage`.

This is a **partial compatibility object**, not an exact reproduction of the legacy `amazon-echo-device` output. In particular, the example does not generate `bri`, color fields, or legacy `meta` values.

There is also a message-shape difference to keep in mind: the example places the translated object in `msg.payload`. Some legacy flows expect fields such as `msg.on` at the top level. If your flow expects that shape, adapt the Function node and test it with Debug nodes before reconnecting existing logic.

## 6. Migrate one device at a time

1. Export and back up the existing flow.
2. Record the old device ID, device name, capabilities, and connected flow logic.
3. Add and configure a DuloNode Device using the existing DuloNode Hub.
4. Record the new DuloNode ID and create an explicit mapping.
5. Test the command translation with Inject and Debug nodes.
6. Connect the new path to the real device logic only after verifying the message format.
7. Test physical-device state and control.
8. Test Alexa control and existing routines or groups.
9. Switch the device's live routing only after the tests pass.
10. Repeat for the next device.

Keep the legacy integration available for devices that have not yet migrated.

## 7. Limitations and safety

The Function nodes demonstrate message translation only. They do not automatically:

- Preserve Alexa device identity or routine references.
- Register or unregister devices with Alexa.
- Convert every brightness, color, or color-temperature value.
- Determine whether every message is a command or a state report.
- Prevent all feedback loops in an existing flow.
- Guarantee that existing flows will work unchanged.

Keep command routing separate from state reporting. Do not send every DuloNode output back into the Hub as a new command, and do not let both old and new paths control the same physical device unless duplicate-command prevention is in place.

## 8. Testing checklist

Before switching a real device, verify:

- [ ] The existing Node-RED flow is backed up.
- [ ] The legacy-to-DuloNode ID mapping is correct.
- [ ] The translated power command has the expected structure.
- [ ] The physical device responds correctly.
- [ ] State reports reflect the actual device state.
- [ ] Commands are not duplicated.
- [ ] State updates do not create a feedback loop.
- [ ] Brightness and color have been tested if used.
- [ ] Alexa can control the new device.
- [ ] Existing routines and groups have been tested.

## 9. Troubleshooting

### The downstream flow does not receive the expected fields

Inspect the full message in a Debug node. The legacy integration may provide top-level fields such as `msg.on`; the example compatibility function puts fields inside `msg.payload`. Adapt the Function output to match what your downstream nodes expect.

### The device ID is wrong

Check the explicit mapping between the old `nodeid` / `deviceid` and the new DuloNode `id`. Do not assume the IDs are identical.

### Brightness or color changes unexpectedly

Do not copy `bri`, `hue`, `sat`, `xy`, `rgb`, or `ct` directly into DuloNode components without validating their units, ranges, and supported capabilities. Add conversions one capability at a time.

### Commands run twice

Check whether both legacy and DuloNode paths reach the same physical device. Also check whether a state output is fed back as a command. Disable the adapter path until routing is unambiguous.

### Alexa shows duplicate devices or routines stop working

Matching names do not prove that Alexa considers the devices identical. Verify the behavior for your installed versions before deleting old nodes or removing devices in the Alexa app.

## 10. Rollback

If the migrated device fails:

1. Stop the new adapter path for that device.
2. Restore the previous command and state routes from your backup.
3. Re-enable the legacy path if it was disabled.
4. Test the physical device and Alexa control.
5. Check the Alexa app for duplicate or stale device entries.
6. Repair routines or groups if necessary.

Restoring a Node-RED flow does not necessarily restore Alexa's device registration. Treat Node-RED configuration and Alexa registration as separate operations.

## Next step

Once the power-only example works with a real test device, extend the adapter to brightness, color, and color temperature using verified message formats and conversion rules. Validate each capability separately before using the adapter with production devices.
