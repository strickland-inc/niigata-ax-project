# アプリ

業務で使えるアプリの一覧です。アプリ本体は、それぞれ別のリポジトリで公開しています。このフォルダにコードは置きません。

| アプリ | できること | リポジトリ | ライセンス | 状態 |
|---|---|---|---|---|
| 経理アプリ keiri-app | 見積書・請求書の作成、経費の記録、会計帳簿、決算資料の出力 | [strickland-inc/keiri-app](https://github.com/strickland-inc/keiri-app) | MIT | 公開中 |
| LINE の顧客管理アプリ line-cast | LINE 公式アカウントの友だち管理、個別チャット、シナリオ配信、一斉配信、予約、フォーム、計測 | [strickland-inc/line-cast](https://github.com/strickland-inc/line-cast) | MIT | 公開中 |

## keiri-app

見積書・請求書の作成から、経費の記録、会計帳簿、決算の準備までを 1 つにまとめた経理アプリです。データは自分の Google スプレッドシートに保存され、Cloudflare Workers で動きます。

- **何が要るか。** Google のアカウント、Cloudflare のアカウント、Gemini の API キー（AI 機能を使う場合）です。
- **導入の仕方。** [README](https://github.com/strickland-inc/keiri-app#readme) に、Claude Code や Codex に渡せば導入を進めてくれる文章があります。エンジニアでなくても、アカウントの作成とログインだけで進められる作りです。
- **費用。** アプリは無料です。Cloudflare の無料プランでは CPU の上限が足りず、続けて開くと一部の表示が失敗することがあります。有料プラン（月 5 米ドルから）が必要になる場合があります。詳しくは README の「無料プランの制約と料金」を見てください。
- **ライセンス。** MIT です。商用利用も改変もできます。

使ってみた感想や、導入で困ったことは、keiri-app の [Issue](https://github.com/strickland-inc/keiri-app/issues) に書いてください。自治体や事業者での使い方は、このリポジトリの [cases/](../cases/) に事例として載せられます。

## line-cast

LINE 公式アカウントの顧客管理（CRM）と配信のアプリです。友だちの一覧とタグ、個別チャット、シナリオ配信、一斉配信、予約の受付、フォーム、計測を、1 つの管理画面で扱います。友だちのデータは自分の Cloudflare の中にだけ保存され、Cloudflare Workers で動きます。

- **何が要るか。** LINE 公式アカウント、LINE Developers のアカウント、Cloudflare のアカウントです。
- **導入の仕方。** [README](https://github.com/strickland-inc/line-cast#readme) に、Claude Code や Codex に渡せば導入を進めてくれる文章があります。LINE Developers でのチャネルの作成と、Cloudflare へのログインは、自分で行います。
- **費用。** アプリは無料です。小さな公式アカウントなら、Cloudflare の無料プランで動きます。無料プランの定期実行（Cron Triggers）はアカウント全体で 5 本までで、line-cast はそのうち 2 本を使います。友だちが多い、一斉配信を毎日する、といった使い方では、有料プラン（月 5 米ドルから）が必要になる場合があります。LINE の送信料は、LINE 公式アカウントの料金プランに従います。詳しくは README の「費用」を見てください。
- **ライセンス。** MIT です。商用利用も改変もできます。

使ってみた感想や、導入で困ったことは、line-cast の [Issue](https://github.com/strickland-inc/line-cast/issues) に書いてください。自治体や事業者での使い方は、このリポジトリの [cases/](../cases/) に事例として載せられます。

## アプリを足すとき

別のリポジトリでアプリを公開したら、この表に 1 行足します。表には名前、できること、リポジトリの URL、ライセンス、状態を書きます。
