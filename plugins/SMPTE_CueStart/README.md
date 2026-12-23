# SMPTE Cue Start

Starts the LTC Generator from the time set for each trigger, with standby, go, pause, and stop.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Cue Count sets the number of cues (1 to 32). Each cue has its own start time.
- **Start now**: `TriggerIn[i]` starts the generator from `StartTime[i]`, also while it is already running.
- **Standby, then go**: `StandbyIn[i]` sets the time and holds. `GoIn` starts it.
- **Pause and stop**: after `PauseIn`, `GoIn` continues from the paused time. After `StopIn`, `GoIn` starts from the top of the last cue.

## Requirements

- Q-SYS Designer 10.5
- An LTC Generator component in the design

## Wiring

| This plugin | LTC Generator |
|---|---|
| HoursOut / MinutesOut / SecondsOut / FramesOut | Hours In 1 / Minutes In 1 / Seconds In 1 / Frames In 1 |
| StartOut / StopOut / PauseOut | Start / Stop / Pause |

Operate the generator only from this plugin. It tracks the state from the commands it sent, so operating the generator directly makes the two disagree.

Example with PreShow SMPTE Calculator and SMPTE Multi Time Trigger:

![Wiring example](img/wiring.png)

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Cue Count | integer | 4 | Number of cues (1 to 32) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| TriggerIn (array) | Trigger | Input | Starts at once from the StartTime of the same number |
| StandbyIn (array) | Trigger | Input | Sets the StartTime of the same number and holds |
| GoIn | Trigger | Input | Runs from standby, pause, or stop |
| PauseIn | Trigger | Input | Pauses while running |
| StopIn | Trigger | Input | Stops. The next GoIn starts from the top of the last cue |
| StartTime (array) | Text | Input | Start time of each cue, `HH:MM:SS.FF`. Triggers of an empty cue are ignored |
| Fps (optional) | Text | Input | Frame rate 24 / 25 / 30 (30 when empty or invalid). Match the LTC Generator |
| HoursOut | Knob | Output | Hours |
| MinutesOut | Knob | Output | Minutes |
| SecondsOut | Knob | Output | Seconds |
| FramesOut | Knob | Output | Frames |
| StartOut | Trigger | Output | Start |
| StopOut | Trigger | Output | Stop |
| PauseOut | Trigger | Output | Pause |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- `TriggerIn` sends Stop, the time, and Start with 0.05 s between them, so Start goes out about 0.1 s after the trigger.
- A trigger with an empty or invalid StartTime is ignored. If the generator is running, it keeps running.
- Changing StartTime does not affect the running timecode. It is used from the next trigger.
- `GoIn` is ignored while running, and before any cue has been set.
- Nothing is sent to the generator at startup.
- Drop-frame frame numbers are not checked.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
