# Log Collector

同じ Core の中の部品が出したログを、配線なしで集めて 1 つの一覧に出し、Core の中のファイルに残します。

[English](README.md)

![プラグインの画面](img/screen.png)

## できること

- **配線が要りません。** このリポジトリのプラグインは、すべて Q-SYS の Notifications でログを Log Collector に送ります。自分で書いたスクリプトからも送れます（[ログの形式](../../docs/log-format.ja.md)）。Lua を書かずに送るには [Log Sender](../LogSender/README.ja.md) を使います。
- **時刻の順に 1 つの一覧で見られます。** 各部品がログを書いた時刻の順に並べます。取れるときはミリ秒も付けます。
- **Core の中のファイルに残します。** `media/` の下に RFC 5424（syslog）の形で保存します。2 つのファイルを交互に使うので、大きさは一定の範囲に収まります。
- **重大度で絞れます。** 画面に出すものとファイルに残すものの下限を、別々に選べます。
- **一度にたくさん来ても止まりにくい作りです。** 受け取りの処理を軽くしてあり、あふれたときは重要度の低い古いものから捨て、その件数を出します。

## 必要なもの

- Q-SYS Designer 10.5

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Instance ID | string | ID1 | 複数置くときに変えます。ログの行・表示名・ファイル名に出ます |
| Directory | string | logs | `media/` の下のフォルダ（区切りは `/`） |
| File Name | string | qsys_log | ファイル名の頭（`<File Name>_<Instance ID>_1.log` と `_2.log`） |
| Max File Size (KB) | integer | 2048 | 1 ファイルの大きさ（64〜51200 KB）。いっぱいになったら、もう片方のファイルに切り替えます |
| File Level | enum | INFO | ファイルに残す重大度の下限（DEBUG / INFO / NOTICE / WARN / ERR） |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| LogWindow | Text | 出力 | UCI 用の一覧（1 件 1 行、新しいものが下） |
| ClearBtn | Trigger | 入力 | 画面の一覧を消します（ファイルはそのまま） |
| FileEnable | Toggle | 入出力 | ファイルに残すかどうか。起動のたびに ON から始まります |
| CurrentFile | Text | 出力 | いま書いているファイル |
| FileStatus | Text | 出力 | 記録中 / 停止中 / 書き込み失敗 / 設定が不正 |
| Stats | Text | 出力 | 受けた件数と捨てた件数 |
| MaxLines（任意） | Text | 入力 | 画面に残す行数（1 以上の整数）。空なら 100 |
| DisplayMode（任意） | Text | 入力 | FORMATTED か RAW。空なら FORMATTED |
| UtcOffsetHours（任意） | Text | 入力 | 画面の時刻の時差（-12〜14）。空なら 9 |
| DisplayLevel（任意） | Text | 入力 | 画面に出す重大度の下限（DEBUG / INFO / NOTICE / WARN / ERR）。空なら INFO |
| logout（任意） | Text | 出力 | この部品自身のログの行（RFC 5424） |

## ファイルの取り出し方

Core Manager の **Files** を開きます。`/<Directory>/` の下にあります（既定では `/logs/qsys_log_ID1_1.log` と `_2.log`）。

## 行の形

ファイルと RAW の表示:

```
<134>1 2026-11-27T00:57:22.218Z qsys LogCollector ID1 INIT [meta sequenceId="1"] <本文>
```

画面（FORMATTED）:

```
[09:57:22.218] [INFO  ] [LogCollector@ID1/INIT] <本文>
```

## 注意

- このリポジトリのプラグインのログの本文と、`FileStatus`・`Stats` の文字は日本語です。
- 起動から 10 秒のあいだはログを送りません。ためておき、そのあとで送ります。
- 1 台の Core に Log Collector を 2 つ置くときは、同じファイルに書かないように Instance ID を変えてください。
- ログは Core の中に残します。外の syslog サーバーへ送る機能はありません。

## ライセンス

[LICENSE](../../LICENSE) を見てください。作者: user28dayo
