# Trigger Gate

Passes triggers only while Enable is ON.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Trigger Count sets the number of channels (1 to 32). `TriggerIn[i]` goes to `TriggerOut[i]`.
- Triggers that arrive while Enable is OFF are dropped. They are not sent later when Enable turns ON.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Trigger Count | integer | 4 | Number of channels (1 to 32) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Enable | Toggle | Input | Triggers pass only while ON |
| TriggerIn (array) | Trigger | Input | Input triggers |
| TriggerOut (array) | Trigger | Output | Triggers that passed (same number as TriggerIn) |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- Enable keeps its last value over a restart.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
