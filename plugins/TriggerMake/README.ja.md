# Trigger Make

トリガーを受けると、Output を MakeTime 秒だけ ON にします（ワンショット）。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- MakeTime は 0.1〜60 秒。
- Output が ON のあいだに来たトリガーは無視します。ON の長さは延びません。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Trigger | Trigger | 入力 | Output を MakeTime 秒だけ ON にします |
| Output | LED | 出力 | MakeTime 秒だけ ON |
| MakeTime | Knob | 入出力 | ON にしておく長さ（0.1〜60 秒、既定 1 秒） |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- MakeTime はトリガーを受けたときに読みます。変更は次のトリガーから効きます。
- 起動時に Output を OFF にします。MakeTime が範囲の外なら 1 秒を使います。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
