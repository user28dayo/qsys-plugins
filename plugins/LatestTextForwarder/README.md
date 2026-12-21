# Latest Text Forwarder

Forwards the latest text from five inputs to one output and fires a trigger (a merge point).

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Whichever of Input_1 to Input_5 changes last goes to Final_Output, then Trigger_Output fires.
- Final_Output is written every time, even when the text is the same as before.
- Texts that arrive at the same moment are all sent, one by one in the order they arrived.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Input_1 to Input_5 | Text | Input | Text inputs |
| Current_Text | Text | Output | For display (latest text) |
| Final_Output | Text | Output | Output to the next block (written every time) |
| Trigger_Output | Trigger | Output | Fires after each forward |
| AllowEmpty | Toggle | Input | ON: empty texts are forwarded too. OFF: empty texts are ignored |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- When the text is the same as the current one, Final_Output is cleared first and the text is written 0.02 s later, so the next block sees a change.
- Up to 100 texts wait in the queue. Beyond that, the oldest is dropped and a warning is logged.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
