# PreShow SMPTE Calculator

本番の何分・何秒・何フレーム前からタイムコードを回すかを入れると、LTC の開始時刻を計算します。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- 分・秒・フレームを入れると、基準の時刻（既定は `01:00:00.00`）から引きます。
  例: 5 分なら `00:55:00.00`。
- 結果は、LTC Generator に渡す数値と、`HH:MM:SS.FF` の文字で出します。
- 入力が変わるたびと、起動したときに 1 回計算します。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| MinIn | Knob | 入力 | 引く分（0〜1439） |
| SecIn | Knob | 入力 | 引く秒（0〜59） |
| FrameIn | Knob | 入力 | 引くフレーム（0〜29） |
| HoursOut | Knob | 出力 | 結果の時 |
| MinutesOut | Knob | 出力 | 結果の分 |
| SecondsOut | Knob | 出力 | 結果の秒 |
| FramesOut | Knob | 出力 | 結果のフレーム |
| ResultTime | Text | 出力 | 結果 `HH:MM:SS.FF` |
| Fps（任意） | Text | 入力 | フレームレート 24 / 25 / 30（空・不正なら 30）。LTC Generator とそろえます |
| BaseHours（任意） | Text | 入力 | 基準の時刻の時 0〜23（空・不正なら 1） |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- 結果は `00:00:00.00` より前にはなりません。もっと前から回したいときは BaseHours を上げます。
- 29.97 fps（ドロップフレーム）には対応していません。
- [SMPTE Cue Start](../SMPTE_CueStart/README.ja.md) と使うときは、`ResultTime` を `StartTime` のどれかに配線し、HoursOut〜FramesOut は配線しません。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
