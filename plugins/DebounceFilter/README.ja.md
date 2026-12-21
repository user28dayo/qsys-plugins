# Debounce Filter

トグルの入力のチャタリングを取り除きます。入力が DelayTime 秒変わらなかったときだけ、出力が入力に合わせて変わります。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Input が変わるたびに待ち時間を最初からやり直します。DelayTime 秒のあいだ変わらなければ、Output を Input の値にします。
- DelayTime が 0 なら、待たずにすぐ反映します。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Input | Toggle | 入出力 | チャタリングを含む入力 |
| Output | Toggle | 入出力 | チャタリングを取り除いた出力 |
| DelayTime | Knob | 入出力 | 値を確定するまでの待ち時間（0〜60 秒、既定 0.5 秒、0 = すぐ） |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- 起動時に Output を Input の値に合わせます。
- DelayTime は Input が変わったときに読みます。すでに待っている分は、待ち始めたときの値のままです。
- DelayTime が範囲の外なら 0.5 秒を使います。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
