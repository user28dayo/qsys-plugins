# Layer Controller

Switches UCI layers like tabs: pressing NavButton[i] shows only layer i and lights only that button.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Layer Count sets the number of layers (1 to 32).
- Connect `LayerVisibility[i]` to the visibility of each layer in the UCI.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Layer Count | integer | 4 | Number of layers (1 to 32) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| NavButton (array) | Trigger | Input | Tab buttons. Shows the layer of the pressed number |
| LayerVisibility (array) | LED | Output | Layer visibility (only the selected number is ON) |
| DefaultLayer (optional) | Text | Input | Layer shown at start (1 to Layer Count). Empty: 1 |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- DefaultLayer is read only at start. Changing it while running does not switch the layer.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
