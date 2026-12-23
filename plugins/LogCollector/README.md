# Log Collector

Collects logs from plugins in the same Core without wiring, shows them in one list, and saves them to files on the Core.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- **No wiring.** Every plugin in this repository sends its logs to Log Collector through Q-SYS Notifications. Your own scripts can send logs too ([log format](../../docs/log-format.md)). To send a message without Lua, use [Log Sender](../LogSender/README.md).
- **One list in time order.** Lines are sorted by the time each plugin wrote them, with milliseconds when available.
- **Files on the Core.** Lines are saved under `media/` in RFC 5424 (syslog) form. Two files are used in turn, so the size stays limited.
- **Filter by severity.** Choose the lowest severity for the screen and for the file separately.
- **Built for bursts.** Receiving is kept light; if too many logs arrive at once, the least important old lines are dropped first and counted.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Used in log lines, the display name, and the file name |
| Directory | string | logs | Folder under `media/` (separator `/`) |
| File Name | string | qsys_log | Start of the file name: `<File Name>_<Instance ID>_1.log` and `_2.log` |
| Max File Size (KB) | integer | 2048 | Size of one file (64 to 51200 KB). When it is full, writing moves to the other file |
| File Level | enum | INFO | Lowest severity saved to the file (DEBUG / INFO / NOTICE / WARN / ERR) |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| LogWindow | Text | Output | The list for a UCI (one line per log, newest at the bottom) |
| ClearBtn | Trigger | Input | Clears the list on screen (files are not touched) |
| FileEnable | Toggle | Input/Output | Save to the file or not. ON at every start |
| CurrentFile | Text | Output | The file being written |
| FileStatus | Text | Output | Recording / stopped / write failed / invalid settings |
| Stats | Text | Output | Number of logs received and dropped |
| MaxLines (optional) | Text | Input | Lines kept on screen (integer, 1 or more). Empty: 100 |
| DisplayMode (optional) | Text | Input | FORMATTED or RAW. Empty: FORMATTED |
| UtcOffsetHours (optional) | Text | Input | Time zone for the screen (-12 to 14). Empty: 9 |
| DisplayLevel (optional) | Text | Input | Lowest severity shown (DEBUG / INFO / NOTICE / WARN / ERR). Empty: INFO |
| logout (optional) | Text | Output | Log lines of this plugin itself (RFC 5424) |

## Getting the files

Open **Files** in Core Manager. The files are under `/<Directory>/` (by default `/logs/qsys_log_ID1_1.log` and `_2.log`).

## Lines

File and RAW display:

```
<134>1 2026-11-27T00:57:22.218Z qsys LogCollector ID1 INIT [meta sequenceId="1"] <message>
```

Screen (FORMATTED):

```
[09:57:22.218] [INFO  ] [LogCollector@ID1/INIT] <message>
```

## Notes

- Log messages from the plugins in this repository, and the texts of `FileStatus` and `Stats`, are written in Japanese.
- Logs are not sent during the first 10 seconds after start; they are queued and sent after that.
- When you place two Log Collectors in one Core, give them different Instance IDs so they do not write to the same file.
- Logs stay inside the Core. Sending to an external syslog server is not included.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
