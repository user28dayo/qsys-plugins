# Recurring Trigger Generator

Fires a trigger every Interval seconds while Enable is ON.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Interval from 0.1 s to 24 hours.
- Changing Interval while running restarts the count with the new interval.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Enable | Toggle | Input/Output | Fires repeatedly only while ON |
| Interval | Knob | Input/Output | Interval (0.1 to 86400 s, default 1 s) |
| Trigger | Trigger | Output | Fires every Interval seconds |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- Turning Enable ON does not fire at once. The first trigger comes after Interval seconds.
- If Interval is out of range or not a number, 1 s is used. The pin is not rewritten.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
