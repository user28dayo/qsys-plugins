# Log format (`user28dayo.log.v1`)

How the plugins in this repository send logs, and how your own scripts can send logs to [Log Collector](../plugins/LogCollector/README.md).

[日本語](log-format.ja.md)

## Channel

Q-SYS Notifications, channel `user28dayo.log.v1`. One log = one `Notifications.Publish` with a table.

| Key | Type | Required | Content |
|---|---|---|---|
| `v` | number | yes | Format version. Always `1` |
| `app` | string | yes | Name of the plugin or script (PascalCase) |
| `id` | string | yes | Instance ID, to tell copies apart (for example `ID1`) |
| `ver` | string | yes | Version of the plugin or script |
| `ts` | string | yes | Time the log was written, UTC, to the second: `2026-11-27T00:57:22Z` |
| `t` | number | yes | `Timer.Now()` at the time the log was written |
| `seq` | number | yes | Sequence number per sender, counting from 1 in the order sent |
| `sev` | number | yes | Severity 0 to 7 (RFC 5424: 3 ERR, 4 WARN, 5 NOTICE, 6 INFO, 7 DEBUG) |
| `msgid` | string | yes | Short upper-case word for the kind of event (for example `INIT`, `CONNECT`) |
| `msg` | string | yes | Message text |
| `data` | table | no | Anything else (no fixed content) |

Receivers ignore keys they do not know. Changes that break this form will use a new channel name (`v2`).

## Sending from your script

```lua
local seq = 0
local function sendLog(sev, msgid, msg)
  seq = (seq % 2147483647) + 1
  pcall(Notifications.Publish, "user28dayo.log.v1", {
    v = 1, app = "MyScript", id = "ID1", ver = "1.0.0",
    ts = os.date("!%Y-%m-%dT%H:%M:%SZ"), t = Timer.Now(), seq = seq,
    sev = sev, msgid = msgid, msg = msg,
  })
end

sendLog(6, "INIT", "started")
```

This example shows the form only. For a complete one, see the source of [Log Sender](../plugins/LogSender/LogSender.qplug) (MPL-2.0). The plugins in this repository also do the following, and your script should too:

- **Do not send during the first 10 seconds after start.** Log Collector may not be ready yet. Queue the logs and send them after that.
- **Do not send too fast.** The plugins send at most one log every 0.02 seconds (50 per second) from a queue.
- **Wrap `Publish` in `pcall`.** Publishing from inside another Notifications handler raises an error.
- **Keep `msg` short.** Receivers cut it at 1024 bytes. Replace control characters (CR, LF, tab) with `\r`, `\n`, `\t`.
- **Do not log passwords.**

## How Log Collector checks what it receives

- Values that are not a table, or whose `sev` is not an integer from 0 to 7, are dropped and counted.
- Spaces and control characters in `app`, `id`, and `msgid` are replaced with `_`.
- Senders are not checked: duplicates, impersonation, and gaps in `seq` are not detected (like a syslog server).
