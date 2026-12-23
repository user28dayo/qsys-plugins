# qsys-plugins

ひとつのログを共有する Q-SYS のプラグインです（作者 user28dayo）。

ここにあるどのプラグインも、何をしたか（トリガーを通した、入力を無視した理由、出力を変えた）を、
配線なしで Log Collector に送ります。思ったとおりに動かなかったとき、何が・どこで・いつ起きたかを
ログで確かめられます。

[English](README.md)

![複数のプラグインのログを出している Log Collector](plugins/LogCollector/img/screen.png)

## まず試す

1. Log Collector と [Log Sender](plugins/LogSender/README.ja.md) を[入れて](#入れ方)、両方をデザインに置きます。配線は要りません。
2. Core で動かし、10 秒待ちます。
3. Log Sender の **Send** を押すと、Log Collector に `Hello, Log Collector!` が出ます。

そのあとは、デザインの中のトリガーを Log Sender に配線したり、下のほかのプラグインを足したりしてください。

## このプラグインを使う理由

- **処理の要所に置く。** この中の小さな道具は、標準の部品を組み合わせても作れます。
  信号を止める・遅らせる・選ぶところにこのプラグインを置くと、そこでの判断がすべてログに残ります。
  どの入力が来て、何を通し、何をなぜ捨てたかが分かります。
- **デザイン全体でひとつのログ。** どのプラグインも、時刻・プラグイン・インスタンス・重大度・
  出来事・本文をそろえたログを Q-SYS の Notifications で送ります。Log Collector がそれを時刻の順に
  画面に出し、Core の中のファイルに残します。
- **自分のスクリプトも参加できる。** ログの形式は公開しています（[ログの形式](docs/log-format.ja.md)）。
  数行の Lua で、自分のスクリプトのログも同じ場所に送れます。
  Log Sender はソースを公開しているので、動く見本として読めます。
- **どれも同じ決まり。** Instance ID、画面の並び、境目の動き（起動したとき、無効のあいだに来た入力を
  どうするか）を、すべてのプラグインでそろえて README に書いています。
- **同じ値でも、もう一度届く。** Q-SYS のピンは、前と同じ値を書いても次の部品に届きません。
  出来事を伝える出力（Latest Text Forwarder の出力など）は、空文字をはさんで書き直すので、
  同じ文字が続いても毎回届きます。

## プラグイン

| プラグイン | 分類 | 概要 |
|---|---|---|
| [Log Collector](plugins/LogCollector/README.ja.md) | ログ | 部品のログを配線なしで集め、時刻の順に出し、Core の中のファイルに残す |
| [Log Sender](plugins/LogSender/README.ja.md) | ログ | トリガーで好きな文を Log Collector に送る。ソースも公開（MPL-2.0） |
| [Trigger Gate](plugins/TriggerGate/README.ja.md) | トリガー | Enable が ON のあいだだけトリガーを通す |
| [Trigger Make](plugins/TriggerMake/README.ja.md) | トリガー | トリガーを受けると、決めた時間だけ Output を ON にする（ワンショット） |
| [Recurring Trigger Generator](plugins/RecurringTriggerGenerator/README.ja.md) | トリガー | ON のあいだ、決めた間隔でトリガーを出し続ける |
| [Debounce Filter](plugins/DebounceFilter/README.ja.md) | トリガー | トグルの入力のチャタリングを取り除く |
| [SMPTE Cue Start](plugins/SMPTE_CueStart/README.ja.md) | タイムコード | トリガーごとに決めた時刻から LTC Generator を始める。待機・開始・一時停止・停止もできる |
| [SMPTE Multi Time Trigger](plugins/SMPTE_MultiTimeTrigger/README.ja.md) | タイムコード | LTC の時刻が決めた時刻を通過したときに、それぞれのトリガーを 1 回だけ出す |
| [PreShow SMPTE Calculator](plugins/PreShow_SMPTE_Calculator/README.ja.md) | タイムコード | 本番の何分前から回すかを入れると、LTC の開始時刻を計算する |
| [Value Text Mapper](plugins/ValueTextMapper/README.ja.md) | 文字 | 値の対応表で最初に一致した組の文字を出す |
| [Latest Text Forwarder](plugins/LatestTextForwarder/README.ja.md) | 文字 | 5 つの文字の入力のうち最新のものを 1 つの出力へ送る |
| [Layer Controller](plugins/layer_controller/README.ja.md) | UCI | UCI のレイヤーをタブのように切り替える |

プラグインごとに `plugins/` の下にフォルダがあり、README（ピン・プロパティ・画面）があります。

## これから

今あるのは、ログの中心と小さな部品、タイムコードでのタイミングの部品です。
これからショーコントロールの方向へ広げ、新しいプラグインも同じログに加えていく予定です
（再生機器、Core どうしのやりとり）。時期は決めていません。

## 入れ方

1. [Releases](../../releases) から、プラグインの `.qplugx` をダウンロードします。
2. Q-SYS Designer のプラグインフォルダ（通常は `ドキュメント\QSC\Q-SYS Designer\Plugins`）に置きます。
3. Q-SYS Designer を起動し直します。Schematic Library の **Plugins > 28dayoX Public** に出ます。

Q-SYS Designer 10.5 向けに作っています。ログの本文と一部の状態の文字は日本語です。

## 版

リリースごとに `<プラグイン名>-v<版>` のタグを付けます（例: `TriggerGate-v1.0.1`）。変更点はプラグインごとの `CHANGELOG.md` にあります。

## 不具合の報告・質問

[Issues](../../issues) で受け付けます。返事・修正・その時期は保証しません。現場の名前・IP アドレス・パスワードは書かないでください。

## ライセンス

商用の設備を含め、無償で使えます。改変しない複製は、ライセンスを付けて再配布できます。保証はなく、サポートも約束しません。詳しくは [LICENSE](LICENSE)（参考訳 [LICENSE.ja.md](LICENSE.ja.md)）。Log Sender だけは、ソースを [MPL-2.0](plugins/LogSender/LICENSE) で公開しています。

作者: user28dayo

Q-SYS は QSC, LLC の商標です。これらのプラグインは、QSC や、制御する機器のメーカーが作ったもの・推奨しているもの・サポートしているものではありません。
