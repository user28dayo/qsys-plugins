# Debounce Filter

Removes chatter from a toggle input. The output follows the input only after it has stayed the same for DelayTime seconds.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Every change of Input restarts the wait. When Input does not change for DelayTime seconds, Output takes the value of Input.
- DelayTime 0 passes changes at once.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Input | Toggle | Input/Output | Input that may chatter |
| Output | Toggle | Input/Output | Output without chatter |
| DelayTime | Knob | Input/Output | Wait before the value is settled (0 to 60 s, default 0.5 s, 0 = at once) |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- At start, Output is set to the value of Input.
- DelayTime is read when Input changes. A wait already running keeps the value it started with.
- If DelayTime is out of range, 0.5 s is used.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
