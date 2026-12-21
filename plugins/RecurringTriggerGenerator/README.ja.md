# Recurring Trigger Generator

Enable が ON のあいだ、Interval 秒ごとにトリガーを出し続けます。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Interval は 0.1 秒〜24 時間。
- 動いている途中で Interval を変えると、新しい間隔で数え直します。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Enable | Toggle | 入出力 | ON のあいだだけ繰り返し出します |
| Interval | Knob | 入出力 | 間隔（0.1〜86400 秒、既定 1 秒） |
| Trigger | Trigger | 出力 | Interval 秒ごとに出るトリガー |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- Enable を ON にした瞬間には出しません。最初のトリガーは Interval 秒後です。
- Interval が範囲の外か数値でないときは 1 秒を使います。ピンの値は書き換えません。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
