# qsys-plugins

Q-SYS plugins that share one log, by user28dayo.

Every plugin here reports what it did — passed a trigger, ignored an input and why,
changed an output — to Log Collector, without any wiring.
When something does not happen as expected, the log tells you what happened, where, and when.

[日本語](README.ja.md)

![Log Collector showing logs from several plugins](plugins/LogCollector/img/screen.png)

## Try it

1. [Install](#install) Log Collector and [Log Sender](plugins/LogSender/README.md), and place both in a design. No wiring is needed.
2. Run it on a Core and wait 10 seconds.
3. Press **Send** on Log Sender. `Hello, Log Collector!` appears in Log Collector.

From there, wire any trigger in your design to Log Sender, or add the other plugins below.

## Why use these plugins

- **Put them at the key points of your logic.** Small utilities here can also be built
  from standard components. Place these plugins where a signal is gated, delayed, or chosen,
  and every decision at those points is logged: which input arrived, what passed,
  what was dropped and why.
- **One log for the whole design.** Each plugin sends structured logs (time, plugin, instance,
  severity, event, message) over Q-SYS Notifications. Log Collector shows them in time order
  and saves them to files on the Core.
- **Your own scripts can join.** The log format is public ([log format](docs/log-format.md)).
  A few lines of Lua send your script's logs to the same place.
  Log Sender is open source, so you can read a working example.
- **Same rules everywhere.** Every plugin has an Instance ID, the same screen layout, and
  documented behavior at the edges (what happens at startup, what happens to input that
  arrives while disabled).
- **Same value, delivered again.** A Q-SYS pin does not pass on a value that is the same as
  before. Outputs that carry events (such as Latest Text Forwarder's) clear and rewrite,
  so the next block sees the event every time, even when the text repeats.

## Plugins

| Plugin | Category | Summary |
|---|---|---|
| [Log Collector](plugins/LogCollector/README.md) | Logging | Collects logs from plugins without wiring, shows them in time order, and saves them to files on the Core |
| [Log Sender](plugins/LogSender/README.md) | Logging | Sends your own messages to Log Collector on a trigger. Open source (MPL-2.0) |
| [Trigger Gate](plugins/TriggerGate/README.md) | Trigger | Passes triggers only while Enable is ON |
| [Trigger Make](plugins/TriggerMake/README.md) | Trigger | One-shot: Output ON for a set time when a trigger arrives |
| [Recurring Trigger Generator](plugins/RecurringTriggerGenerator/README.md) | Trigger | Fires a trigger at a set interval while enabled |
| [Debounce Filter](plugins/DebounceFilter/README.md) | Trigger | Removes chatter from a toggle input |
| [SMPTE Cue Start](plugins/SMPTE_CueStart/README.md) | Timecode | Starts the LTC Generator from the time set for each trigger, with standby, go, pause, and stop |
| [SMPTE Multi Time Trigger](plugins/SMPTE_MultiTimeTrigger/README.md) | Timecode | Fires a trigger once as the LTC time passes each target time |
| [PreShow SMPTE Calculator](plugins/PreShow_SMPTE_Calculator/README.md) | Timecode | Calculates the LTC start time for a pre-show |
| [Value Text Mapper](plugins/ValueTextMapper/README.md) | Text | Outputs the text of the first matching value in a table |
| [Latest Text Forwarder](plugins/LatestTextForwarder/README.md) | Text | Forwards the latest of five text inputs to one output |
| [Layer Controller](plugins/layer_controller/README.md) | UCI | Switches UCI layers like tabs |

Each plugin has its own folder under `plugins/` with a README (pins, properties, screenshots).

## Roadmap

Available now: the logging core, small building blocks, and show timing with timecode.
The plan is to grow toward show control, with every new plugin joining the same log:
playback devices and messaging between Cores.
No dates are set.

## Install

1. Download the `.qplugx` file of the plugin from [Releases](../../releases).
2. Copy it to the Q-SYS Designer plugin folder (usually `Documents\QSC\Q-SYS Designer\Plugins`).
3. Restart Q-SYS Designer. The plugin appears under **Plugins > 28dayoX Public** in the Schematic Library.

Plugins are built for Q-SYS Designer 10.5. Log messages and some status texts are in Japanese.

## Versions

Each release is tagged `<Plugin>-v<Version>` (for example `TriggerGate-v1.0.1`). Changes are listed in each plugin's `CHANGELOG.md`.

## Issues

Bug reports and questions are welcome in [Issues](../../issues). There is no guarantee of a reply, a fix, or a schedule. Do not post site names, IP addresses, or passwords.

## License

Free to use, including in commercial installations. Unmodified copies may be redistributed with the license. No warranty and no promise of support. See [LICENSE](LICENSE). Log Sender is the exception: its source is open under [MPL-2.0](plugins/LogSender/LICENSE).

Author: user28dayo.

Q-SYS is a trademark of QSC, LLC. These plugins are not made, endorsed, or supported by QSC or by the makers of the devices they control.
