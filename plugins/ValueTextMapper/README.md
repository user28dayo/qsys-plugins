# Value Text Mapper

Compares Input with a table of values and outputs the text of the first match.

[日本語](README.ja.md)

![Plugin screen](img/screen.png)

## Features

- Mapping Count sets the number of pairs (2 to 20).
- Input is compared with Match_1, Match_2, ... in order. The Text_n of the first match goes to Output. With no match, DefaultText goes to Output.
- Changing any of Input, DefaultText, Match_n, or Text_n updates Output.

## Requirements

- Q-SYS Designer 10.5

## Properties

| Name | Type | Default | Description |
|---|---|---|---|
| Mapping Count | integer | 2 | Number of Match_n / Text_n pairs (2 to 20) |
| Instance ID | string | ID1 | Change it when you place more than one. Shown in logs and in the display name |

## Pins

| Name | Type | Direction | Description |
|---|---|---|---|
| Input | Text | Input/Output | Value to compare (read as text; empty = not known yet) |
| Output | Text | Input/Output | Resulting text (changes only when the result changes) |
| DefaultText (optional) | Text | Input/Output | Text when nothing matches. Empty: `Unknown` |
| Match_1 to Match_n (optional) | Text | Input/Output | Values to compare. An empty pair never matches |
| Text_1 to Text_n (optional) | Text | Input/Output | Text for the Match_n of the same number |
| logout (optional) | Text | Output | Log lines of this plugin (RFC 5424) |

## Logs

Logs reach [Log Collector](../LogCollector/README.md) without wiring. The `logout` pin carries the same lines. Log messages are written in Japanese.

## Notes

- An empty Input is treated as "not known yet": Output is left as it is.
- At start, empty DefaultText and empty first two pairs are filled with sample values.

## License

See [LICENSE](../../LICENSE). Author: user28dayo.
