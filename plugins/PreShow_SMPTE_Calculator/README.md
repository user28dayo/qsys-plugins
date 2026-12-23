# PreShow SMPTE Calculator

Calculates the LTC start time for a pre-show: how long before the show start the timecode should begin.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Enter minutes, seconds, and frames. They are subtracted from the base time (`01:00:00.00` by default).
  Example: 5 minutes gives `00:55:00.00`.
- The result comes out as numbers for the LTC Generator and as `HH:MM:SS.FF` text.
- Recalculates whenever an input changes, and once at startup.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| MinIn | Knob | Input | Minutes to subtract (0 to 1439) |
| SecIn | Knob | Input | Seconds to subtract (0 to 59) |
| FrameIn | Knob | Input | Frames to subtract (0 to 29) |
| HoursOut | Knob | Output | Hours of the result |
| MinutesOut | Knob | Output | Minutes of the result |
| SecondsOut | Knob | Output | Seconds of the result |
| FramesOut | Knob | Output | Frames of the result |
| ResultTime | Text | Output | Result, `HH:MM:SS.FF` |
| Fps (optional) | Text | Input | Frame rate 24 / 25 / 30 (30 when empty or invalid). Match the LTC Generator |
| BaseHours (optional) | Text | Input | Hour of the base time, 0 to 23 (1 when empty or invalid) |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- The result never goes below `00:00:00.00`. Raise BaseHours if you need a longer pre-show.
- 29.97 fps drop-frame is not supported.
- With [SMPTE Cue Start](../SMPTE_CueStart/README.md), wire `ResultTime` to one of its `StartTime` pins, and leave HoursOut to FramesOut unwired.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
