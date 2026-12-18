# 入道雲サーチ（Thunderhead Watch）

いまいる場所から見える空に入道雲が現れたら通知し、どの方角の、どのくらいの高さに見えるかを教えるアプリです。地図を読まなくても、一言の見出しとレーダーで答えます。日本語と英語に対応しています（英語のときのアプリ名は Thunderhead Watch）。

気象庁のデータだけをもとに、**いま見えている雲**を伝えます。「いつ・どこで入道雲ができそう」という予想はしません。

## 画面

<p>
  <img src="docs/readme/home.png" width="200" alt="ホーム: 入道雲の方角と距離をレーダーで表示">
  <img src="docs/readme/finder.png" width="200" alt="方角ガイド: 「右へ35°」と見上げる高さを案内">
  <img src="docs/readme/aligned.png" width="200" alt="向きが合ったとき: 「この方向です」と知らせ、見えたかを答える">
  <img src="docs/readme/settings.png" width="200" alt="設定: 通知、知らせる範囲、通知しない時間">
</p>

- **ホーム**: 見えている入道雲の方角と距離を一言で伝え、レーダーに雲の位置を出します。夜、雲がないとき、通信できないとき、許可がないときも、それぞれ専用の表示があります。
- **方角ガイド**: スマホを向けると「右へ35°」のように案内します。向きが合うと軽く振動します。見上げる高さは、腕を伸ばした「こぶし何個分」で表します（こぶし1つが約10°）。
- **「見えた」「見えなかった」**: 通知のボタンか方角ガイドから、ワンタップで答えられます。答えは記録の画面に残ります。
- **設定**: 通知のオンオフ、知らせる範囲、通知しない時間、見張る場所、データの出典。

<details>
<summary>English screenshots</summary>

<p>
  <img src="docs/readme/en_home.png" width="200" alt="Home">
  <img src="docs/readme/en_finder.png" width="200" alt="Direction guide">
  <img src="docs/readme/en_aligned.png" width="200" alt="Facing the cloud">
  <img src="docs/readme/en_settings.png" width="200" alt="Settings">
</p>

</details>

## 主な機能

- **見えている入道雲の通知**: 見える範囲に入道雲が現れたら通知します。通知のボタンから、その場で「見えた」「見えなかった」を答えられます。
- **方角と高さの案内**: 方角ガイドで、体の向きと見上げる高さを案内します。iPhone は真北、Android は磁北のずれを補正します。精度が低いときは方位の調整画面を出します。
- **見張る場所**: いまいる場所に加えて、家や学校など登録した場所の空も見張れます（無料は1か所、Plus は3か所まで）。
- **全国の入道雲**: ホームの「いちばん近い入道雲」から、全国で見えている雲を近い順に一覧できます。
- **記録**: 「見えた」と答えた雲の日付と時間帯が残ります。
- **ウィジェット（Plus）**: ホーム画面に、見張っている場所の空を出します。
- **Plus**: 見える範囲を30kmから90kmに広げ、見張る場所を3か所にし、ウィジェットを使えます。月額（7日間の無料体験つき）と買い切りがあります。広告は出しません。

### 通知のルール

- 1つの雲につき1回。通知の間隔は30分以上、1日3回まで。
- 空が暗いあいだ（市民薄明の終わりから次のはじまりまで）は鳴らしません。アプリを開いて10分以内の人にも送りません。
- 次の雲は通知しません: 見張る場所で雨が降っている、雲のふちが10kmより近い、一面の曇り、視程より遠い、てっぺんを見上げる角度が8°未満。
- 見える範囲は無料で30km、Plus で90kmです。60kmより遠い雲は「見えるかもしれません」と伝えます。

判定のくわしい説明は [docs/検知のしくみ.md](docs/検知のしくみ.md) にあります。

## データの出典

- 雲の場所: 気象庁ホームページの高解像度降水ナウキャストと雷ナウキャスト
- 雲の背の高さ: 気象庁ホームページのひまわりの赤外画像
- 空のようす（日照、見通せる距離）: 気象庁ホームページのアメダス

どれも、いまの観測から読み取るだけで、予報には使いません。画面では「出典：気象庁」、データの出典ページとストアページでは「出典：気象庁ホームページ（加工して作成）」と表示します。本アプリの表示は、気象庁が発表したものではありません。

## しくみ

1. Cloud Scheduler が5分ごとに Cloud Functions（`updateNowcastClouds`）を動かします。気象庁へのアクセスは、全利用者の分をまとめて、サーバーが1回だけ行います。アプリから直接は取りに行きません。
2. 強い雨や雷のある塊を雲として見つけ、ひまわりで背の高さを、アメダスで空のようすを求めて、Firestore に保存します。
3. 同じ処理の中で、利用者ごとに通知のルールを当てはめ、条件に合う人にだけ Firebase Cloud Messaging で通知します。
4. アプリは Firestore の雲の一覧を購読して、ホームとレーダーを更新します。位置情報は約1kmに丸めてから保存します。

## プライバシー

- 名前やメールアドレスは使いません。匿名ログインで作ったIDだけで、設定や見張る場所などを管理します。
- 位置情報は約1kmに丸めて保存します。「常に」の許可は、最初の通知のあとに1回だけお願いします。
- 利用状況（開いた画面やエラーの種類など）と不具合の記録を、個人を特定しない形で Firebase Analytics と Crashlytics に送ります。位置情報や入力した文は送りません。
- 設定の「データを削除」で、サーバーに保存した自分の情報をすぐに消せます。

くわしくは [プライバシーポリシー](https://tsuchida-y.github.io/thunder_cloud_app/privacy_policy.html) と [利用規約](https://tsuchida-y.github.io/thunder_cloud_app/terms.html) をご覧ください。

## お問い合わせ

- **開発者**: Tsuchida Yuto
- **メール**: yuto0419tsuchida@gmail.com
- **GitHub Issues**: https://github.com/tsuchida-y/thunder_cloud_app/issues

---

## 開発者向け情報

### 技術スタック

- **アプリ**: Flutter（Dart 3.5 以上）。iOS（ウィジェットは WidgetKit）と Android に対応するコード。言語は `lib/l10n/` の arb（日本語が元、英語）。
- **サーバー**: Firebase（匿名ログイン、Cloud Firestore、Cloud Functions 第2世代・Node.js 22・`asia-northeast1`、Cloud Messaging、App Check、Analytics、Crashlytics）
- **課金**: RevenueCat（権利 `plus`、月額と買い切り）
- **気象データ**: 気象庁（高解像度降水ナウキャスト、雷ナウキャスト、ひまわり、アメダス）

### クイックスタート

```bash
git clone https://github.com/tsuchida-y/thunder_cloud_app.git
cd thunder_cloud_app

flutter pub get
flutter run --dart-define-from-file=config/revenuecat.json   # RevenueCat の公開用キー（公開してよいキー）

flutter analyze && flutter test            # アプリのテスト
cd functions && npm ci && npm test         # サーバーのテスト
```

- リリース用の署名（`android/key.properties`、iOS の証明書）は、リポジトリに入っていません。
- デバッグ版では、起動する画面を指定できます（シミュレータでの画面の確認用）。`--dart-define=START_SCREEN=<名前>`、または Mac の `/tmp/thundercloud_start_screen` に名前を書きます。名前の一覧は `lib/debug/preview_screens.dart` にあります。`FORCE_DAYTIME=true`（夜でも昼として扱う）、`FAKE_HEADING=100`（シミュレータで向きを決める）も使えます。デバッグ版では、利用状況の計測は送りません。

### デプロイ

Cloud Functions は、**関数名を指定して**デプロイします（古い関数を巻き込まないため）。

```bash
firebase deploy --only functions:updateNowcastClouds
```

### 資料

作業の前に、次を読んでください。

- [CLAUDE.md](CLAUDE.md): 守ること（法律と規約）、決まっている仕様、進め方
- [docs/引き継ぎメモ.md](docs/引き継ぎメモ.md): iPhone に入れる、TestFlight に上げる、試しの通知、ログ
- [docs/入道雲サーチ_仕様書.md](docs/入道雲サーチ_仕様書.md)、[docs/入道雲サーチ_決定事項.md](docs/入道雲サーチ_決定事項.md): 目的、画面、機能、決めた理由
- [docs/検知のしくみ.md](docs/検知のしくみ.md): 検知と通知の判定
- [docs/計測プラン.md](docs/計測プラン.md): 利用状況の計測（イベントの一覧、確かめ方）
- [docs/英語対応の方針.md](docs/英語対応の方針.md)、[docs/ストア提出メモ.md](docs/ストア提出メモ.md)、[docs/ストア提出メモ_英語.md](docs/ストア提出メモ_英語.md): 英語対応とストアの文面
- [docs/残りの作業と確認事項.md](docs/残りの作業と確認事項.md): まだ終わっていない作業
