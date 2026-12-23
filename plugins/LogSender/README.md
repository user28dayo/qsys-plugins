# Log Sender

Sends your own messages to [Log Collector](../LogCollector/README.md) when a trigger arrives. No Lua needed.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Try it

1. Place Log Collector and Log Sender in a design. No wiring is needed.
2. Run it on a Core and wait 10 seconds (logs are held for the first 10 seconds after start).
3. Press the first **Send** button. `Hello, Log Collector!` appears in Log Collector.

## Features

- 1 to 16 messages, each with its own trigger and severity.
- Wire any trigger in your design to `Trigger` to record when it fired.
- Wire a text output to `Message` to record its value at that moment.
- The source is open. Use it as an example of how to send logs from your own plugin ([log format](../../docs/log-format.md)).

## Requirements

- Q-SYS Designer 10.5
- [Log Collector](../LogCollector/README.md), to see and save the logs

## Files

| File | Content |
|---|---|
| `LogSender-v<version>.qplugx` | Encrypted plugin, in [Releases](../../../../releases) |
| [`LogSender.qplug`](LogSender.qplug) | The same plugin as readable Lua source |

Install only one of them. Both have the same plugin ID.

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Message Count | integer | 4 | Number of messages (1 to 16) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Trigger (array) | Trigger | Input | Sends the message with the same number |
| Message (array, optional) | Text | Input | Text to send. If it is empty, nothing is sent and a warning is logged |
| Severity (array, optional) | Text | Input | DEBUG / INFO / NOTICE / WARN / ERR. Empty: INFO |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Notes

- Message and Severity are read when the trigger arrives. Changing them does not send anything.
- If the first Message is empty at start, `Hello, Log Collector!` is filled in.
- Log Collector shows INFO and above by default. To see DEBUG messages, set its `DisplayLevel` to DEBUG.
- Messages longer than 1024 bytes are cut.
- The plugin's own log lines (start, warnings) and the comments in the source are written in Japanese.
- Do not log passwords.

## License

[Mozilla Public License 2.0](LICENSE). This applies to Log Sender only; the other plugins use the [qsys-plugins Binary License](../../LICENSE). Author: user28dayo.
