# SMPTE Cue Start

トリガーごとに決めた時刻から LTC Generator を始めます。待機・開始・一時停止・停止もできます。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Cue Count でキューの数（1〜32）を決めます。開始時刻はキューごとに持ちます。
- **すぐ始める**: `TriggerIn[i]` を受けると `StartTime[i]` から始めます。走っている途中でも切り替えます。
- **待機してから始める**: `StandbyIn[i]` で時刻をセットして止めておき、`GoIn` で始めます。
- **一時停止と停止**: `PauseIn` のあとの `GoIn` は止めた時刻の続きから、`StopIn` のあとの `GoIn` は最後のキューの頭から走ります。

## 必要なもの

- Q-SYS Designer 10.5
- デザインに置いた LTC Generator

## 配線

| この部品 | LTC Generator |
|---|---|
| HoursOut / MinutesOut / SecondsOut / FramesOut | Hours In 1 / Minutes In 1 / Seconds In 1 / Frames In 1 |
| StartOut / StopOut / PauseOut | Start / Stop / Pause |

LTC Generator は、この部品からだけ操作してください。この部品は自分が送った操作から状態を決めるので、直接操作すると実際の状態とずれます。

PreShow SMPTE Calculator と SMPTE Multi Time Trigger も使う例:

![配線の例](img/wiring.png)

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Cue Count | integer | 4 | キューの数（1〜32） |
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| TriggerIn（配列） | Trigger | 入力 | 同じ番号の StartTime からすぐ始めます |
| StandbyIn（配列） | Trigger | 入力 | 同じ番号の StartTime をセットして待機します |
| GoIn | Trigger | 入力 | 待機中・一時停止中・停止中から走らせます |
| PauseIn | Trigger | 入力 | 走行中なら一時停止します |
| StopIn | Trigger | 入力 | 停止します。次の GoIn は最後のキューの頭から走ります |
| StartTime（配列） | Text | 入力 | キューごとの開始時刻 `HH:MM:SS.FF`。空のキューのトリガーは無視します |
| Fps（任意） | Text | 入力 | フレームレート 24 / 25 / 30（空・不正なら 30）。LTC Generator とそろえます |
| HoursOut | Knob | 出力 | 時 |
| MinutesOut | Knob | 出力 | 分 |
| SecondsOut | Knob | 出力 | 秒 |
| FramesOut | Knob | 出力 | フレーム |
| StartOut | Trigger | 出力 | 開始 |
| StopOut | Trigger | 出力 | 停止 |
| PauseOut | Trigger | 出力 | 一時停止 |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- `TriggerIn` では、停止・時刻・開始を 0.05 秒ずつあけて送ります。開始が出るのはトリガーの約 0.1 秒後です。
- StartTime が空か不正なキューのトリガーは無視します。走っている途中なら、そのまま走り続けます。
- StartTime を書き換えても、走っているタイムコードは変わりません。次のトリガーから使います。
- `GoIn` は、走行中と、まだキューを一度もセットしていないときは無視します。
- 起動しただけでは、LTC Generator に何も送りません。
- ドロップフレームで存在しないフレーム番号は調べません。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
