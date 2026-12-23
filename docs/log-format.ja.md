# ログの形式（`user28dayo.log.v1`）

このリポジトリのプラグインがログを送る形と、自分のスクリプトから [Log Collector](../plugins/LogCollector/README.ja.md) へログを送る方法です。

[English](log-format.md)

## チャンネル

Q-SYS の Notifications、チャンネル名 `user28dayo.log.v1`。ログ 1 件を、表（table）1 つの `Notifications.Publish` で送ります。

| キー | 型 | 必須 | 内容 |
|---|---|---|---|
| `v` | number | ○ | 形式の版。いつも `1` |
| `app` | string | ○ | プラグインやスクリプトの名前（PascalCase） |
| `id` | string | ○ | 複数置いたときに見分ける Instance ID（例 `ID1`） |
| `ver` | string | ○ | プラグインやスクリプトの版 |
| `ts` | string | ○ | ログを書いた時刻。UTC・秒まで（`2026-11-27T00:57:22Z`） |
| `t` | number | ○ | ログを書いたときの `Timer.Now()` |
| `seq` | number | ○ | 送り手ごとの連番。送った順に 1 から数えます |
| `sev` | number | ○ | 重大度 0〜7（RFC 5424。3 ERR、4 WARN、5 NOTICE、6 INFO、7 DEBUG） |
| `msgid` | string | ○ | 出来事の種類を表す大文字の短い語（例 `INIT`、`CONNECT`） |
| `msg` | string | ○ | 本文 |
| `data` | table | | そのほか（中身の決まりはありません） |

受ける側は、知らないキーを無視します。この形を壊す変更をするときは、チャンネル名を変えます（`v2`）。

## 自分のスクリプトから送る

```lua
local seq = 0
local function sendLog(sev, msgid, msg)
  seq = (seq % 2147483647) + 1
  pcall(Notifications.Publish, "user28dayo.log.v1", {
    v = 1, app = "MyScript", id = "ID1", ver = "1.0.0",
    ts = os.date("!%Y-%m-%dT%H:%M:%SZ"), t = Timer.Now(), seq = seq,
    sev = sev, msgid = msgid, msg = msg,
  })
end

sendLog(6, "INIT", "started")
```

この例は形を示すだけのものです。全体の見本は [Log Sender](../plugins/LogSender/LogSender.qplug) のソース（MPL-2.0）を見てください。このリポジトリのプラグインは、ほかに次のことをしています。自分のスクリプトでも同じようにしてください。

- **起動から 10 秒は送らない。** Log Collector の準備ができていないことがあります。ためておき、そのあとで送ります。
- **速く送りすぎない。** プラグインは待ちから 0.02 秒に 1 件まで（1 秒に 50 件）送ります。
- **`Publish` を `pcall` で包む。** ほかの Notifications の受け取りの処理の中から送ると、エラーになります。
- **`msg` は短く。** 受ける側は 1024 バイトで切ります。制御文字（CR・LF・タブ）は `\r`・`\n`・`\t` に置き換えます。
- **パスワードをログに出さない。**

## Log Collector が受け取ったものを確かめる方法

- 表でないもの、`sev` が 0〜7 の整数でないものは、捨てて数えます。
- `app`・`id`・`msgid` の空白と制御文字は `_` に置き換えます。
- 送り手は確かめません。重複・なりすまし・`seq` の抜けは見つけません（syslog サーバーと同じです）。
