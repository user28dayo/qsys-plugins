# Layer Controller

UCI のレイヤーをタブのように切り替えます。NavButton[i] を押すと、レイヤー i だけを表示し、そのボタンだけを点灯します。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Layer Count でレイヤーの数（1〜32）を決めます。
- `LayerVisibility[i]` を、UCI の各レイヤーの表示につなぎます。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Layer Count | integer | 4 | レイヤーの数（1〜32） |
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| NavButton（配列） | Trigger | 入力 | タブのボタン。押した番号のレイヤーを表示します |
| LayerVisibility（配列） | LED | 出力 | レイヤーの表示（選んだ番号だけ ON） |
| DefaultLayer（任意） | Text | 入力 | 起動時に表示するレイヤー（1〜Layer Count）。空なら 1 |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- DefaultLayer は起動時にだけ読みます。動いている途中で変えても切り替わりません。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
