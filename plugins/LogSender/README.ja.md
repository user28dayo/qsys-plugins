# Log Sender

トリガーを受けると、好きな文を [Log Collector](../LogCollector/README.ja.md) に送ります。Lua を書く必要はありません。

[English](README.md)

![プラグインの画面](img/screen.png)

## 試し方

1. Log Collector と Log Sender をデザインに置きます。配線は要りません。
2. Core で動かし、10 秒待ちます（起動から 10 秒はログを送りません）。
3. 1 組目の **Send** を押すと、Log Collector に `Hello, Log Collector!` が出ます。

## できること

- 文は 1〜16 組。組ごとにトリガーと重大度があります。
- デザインの中のトリガーを `Trigger` に配線すると、いつ動いたかを残せます。
- 文字の出力を `Message` に配線すると、そのときの値を残せます。
- ソースを公開しています。自分のプラグインからログを送るときの見本に使えます（[ログの形式](../../docs/log-format.ja.md)）。

## 必要なもの

- Q-SYS Designer 10.5
- [Log Collector](../LogCollector/README.ja.md)（ログを見る・保存するため）

## ファイル

| ファイル | 中身 |
|---|---|
| `LogSender-v<版>.qplugx` | 暗号化したプラグイン。[Releases](../../../../releases) にあります |
| [`LogSender.qplug`](LogSender.qplug) | 同じプラグインの、読める Lua のソース |

入れるのはどちらか 1 つにしてください（プラグインの ID が同じです）。

## プロパティ

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| Message Count | integer | 4 | 文の組数（1〜16） |
| Instance ID | string | ID1 | 複数置くときに変えます。ログと表示名に出ます |

## ピン

| 名前 | 型 | 向き | 説明 |
|---|---|---|---|
| Trigger（配列） | Trigger | 入力 | 同じ番号の文を送ります |
| Message（配列・任意） | Text | 入力 | 送る文。空なら送らず、警告のログを出します |
| Severity（配列・任意） | Text | 入力 | DEBUG / INFO / NOTICE / WARN / ERR。空なら INFO |
| logout（任意） | Text | 出力 | この部品のログの行（RFC 5424） |

## 注意

- Message と Severity はトリガーを受けたときに読みます。変えただけでは送りません。
- 起動時に 1 組目の Message が空なら、`Hello, Log Collector!` を入れます。
- Log Collector は、初期値では INFO 以上を画面に出します。DEBUG の文を見るには `DisplayLevel` を DEBUG にします。
- 1024 バイトより長い文は切り詰めます。
- この部品自身のログ（起動・警告）とソースのコメントは日本語です。
- パスワードをログに残さないでください。

## ライセンス

[Mozilla Public License 2.0](LICENSE)。Log Sender だけに適用します。ほかのプラグインは [qsys-plugins Binary License](../../LICENSE) です。作者: user28dayo
