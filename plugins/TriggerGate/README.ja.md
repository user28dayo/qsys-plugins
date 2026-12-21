# Trigger Gate

Enable が ON のあいだだけ、トリガーを通します。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Trigger Count で系統数（1〜32）を決めます。`TriggerIn[i]` は `TriggerOut[i]` に出ます。
- Enable が OFF のあいだに来たトリガーは捨てます。ON に戻ったあとで出すことはありません。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Trigger Count | integer | 4 | 系統数（1〜32） |
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Enable | Toggle | 入力 | ON のあいだだけトリガーを通します |
| TriggerIn（配列） | Trigger | 入力 | 入力のトリガー |
| TriggerOut（配列） | Trigger | 出力 | 通ったトリガー（同じ番号の TriggerIn に対応） |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- Enable は再起動しても前の値のままです。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
