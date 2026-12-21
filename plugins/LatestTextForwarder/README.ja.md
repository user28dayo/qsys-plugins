# Latest Text Forwarder

5 つの入力のうち最後に来た文字を 1 つの出力へ送り、トリガーも出します（合流点）。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Input_1〜Input_5 のうち最後に変わったものを Final_Output に出し、そのあと Trigger_Output を出します。
- 前と同じ文字でも、毎回 Final_Output に書きます。
- 同じ瞬間に来た文字も、届いた順に 1 件ずつすべて送ります。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Input_1〜Input_5 | Text | 入力 | 文字の入力 |
| Current_Text | Text | 出力 | 表示用（最新の文字） |
| Final_Output | Text | 出力 | 後段への出力（毎回書きます） |
| Trigger_Output | Trigger | 出力 | 送るたびに出ます |
| AllowEmpty | Toggle | 入力 | ON なら空の文字も送ります。OFF なら無視します |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- 今と同じ文字のときは、後段に変化として伝わるように、Final_Output をいったん空にし、0.02 秒後に文字を書きます。
- 待ちは 100 件までです。超えたら一番古いものを捨て、警告のログを出します。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
