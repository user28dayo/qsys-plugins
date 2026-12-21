# Value Text Mapper

Input を値の対応表と比べ、最初に一致した組の文字を出します。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- Mapping Count で組の数（2〜20）を決めます。
- Input を Match_1、Match_2 … の順に比べ、最初に一致した組の Text_n を Output に出します。どれにも一致しなければ DefaultText を出します。
- Input・DefaultText・Match_n・Text_n のどれかが変わると、Output を更新します。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Mapping Count | integer | 2 | Match_n / Text_n の組の数（2〜20） |
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Input | Text | 入出力 | 比べる値（文字として読みます。空 = まだ分からない） |
| Output | Text | 入出力 | 結果の文字（結果が変わったときだけ変わります） |
| DefaultText（任意） | Text | 入出力 | どれにも一致しないときの文字。空なら `Unknown` |
| Match_1〜Match_n（任意） | Text | 入出力 | 比べる値。空の組は一致しません |
| Text_1〜Text_n（任意） | Text | 入出力 | 同じ番号の Match_n に一致したときの文字 |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## ログ

ログは配線しなくても [Log Collector](../LogCollector/README.ja.md) に届きます。`logout` ピンにも同じ行が出ます。ログの本文は日本語です。

## 注意

- Input が空のときは「まだ分からない」として扱い、Output を変えません。
- 起動時に、空の DefaultText と、空の 1・2 組目に見本の値を入れます。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
