# SMPTE Multi Time Trigger

Watches the time from an LTC Reader and fires a trigger once as it passes each target time.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Trigger Count sets the number of target times (1 to 32). `TriggerTime[i]` fires `TriggerOut[i]`.
- Fires even if the exact target frame was not received, as long as the jump is within Max Jump.
- Does not fire when a larger jump (locating) skips over the target. The log says so.
- Rewind to before the target and it fires again on the next pass, for repeated rehearsals.

## Requirements

- Q-SYS Designer 10.5
- An LTC Reader component. Wire its timecode text to `TimeIn`

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Trigger Count | integer | 4 | Number of target times (1 to 32) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| TimeIn | Text | Input | Current time from the LTC Reader, `HH:MM:SS.FF` |
| TriggerTime (array) | Text | Input | Target times, `HH:MM:SS.FF`. Empty ones are ignored |
| MaxJumpSec (optional) | Text | Input | Largest jump, in seconds, still treated as continuous (2 when empty or invalid). Shared by all targets |
| TriggerOut (array) | Trigger | Output | Fires when the target of the same number is passed |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- If the first time received after startup is already past a target, that target does not fire.
- Starting the timecode exactly at a target may not fire it, because the reader may not deliver the first frames. Start a little earlier.
- The jump is the difference in whole seconds; frames are not counted. No frame rate setting is needed.
- Passing midnight (back to `00:00:00.00`) is treated as a jump back, not as continuous time.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
