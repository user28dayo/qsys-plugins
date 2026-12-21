# Trigger Make

Turns Output ON for MakeTime seconds when a trigger arrives (one-shot).

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- MakeTime from 0.1 to 60 seconds.
- Triggers that arrive while Output is ON are ignored. The ON time is not extended.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Trigger | Trigger | Input | Turns Output ON for MakeTime seconds |
| Output | LED | Output | ON for MakeTime seconds |
| MakeTime | Knob | Input/Output | How long Output stays ON (0.1 to 60 s, default 1 s) |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- MakeTime is read when a trigger arrives. A change takes effect from the next trigger.
- Output is OFF at start. If MakeTime is out of range, 1 s is used.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
