# FramePrime product overview

2027年1月2日：確定済みの独立キャラクターシートを、同じログイン所有者の既定（または唯一の）X投稿先の本文・自己リプライ生成に接続しました。口調・絵文字・指定語尾を反映し、絵文字数・固定語尾を品質確認します。他の投稿先には混在させません。短い動画は根拠量に応じた原稿とし、長文のための水増しは行いません。

January 2, 2027 JST: confirmed independent character sheets are now connected to main and self-reply draft generation for the authenticated owner's default (or sole) X destination. Tone, emoji preference and configured endings are applied; emoji count and fixed endings are checked. Other destinations retain their own settings. Draft length follows source evidence rather than padding short videos.

隔離回帰・本番設定と配備ソースの読戻しで独立した3設定の接続を確認。今回の変更後の新規実生成、長尺動画の長文品質および成果学習は今後の実運用で確認します。

Isolated regression and live configuration/source readback confirmed the three separate bindings; no new paid video generation was run for this change. Long-source draft quality and routine-use outcome learning remain under evaluation.

**FramePrime v0.1.4 · 2027-01-01**

### January 1, 2027 JST — Personalized post preparation and Growth

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation.

X向け投稿文を投稿先ごとの設定・キャラクター・契約区分に合わせて生成し、対応する本文と自己リプライを個別に確認・コピーできます。修正・実公開文・実績を分けて記録し、同一利用者・投稿先の次回改善に活かす経路を本番接続しました。実運用による成果改善は検証中です。

[Growth / 投稿改善の仕様](docs/growth.md) · [Production evidence / 検証結果](docs/track-record.md)

Generation progress and failure diagnostics have been improved, and the completion screen now focuses on individual draft copy and post-publication recording. / 生成進捗・失敗時の診断表示を改善し、完成画面を投稿文の個別コピー・投稿後の記録中心に整理しました。

### Pricing and Library updates

New monthly plans start at JPY 980 and JPY 1,480. Annual billing and larger Credit allowances at unchanged prices for four monthly plans and four one-time packs apply to new purchases after the December 31, 2026 switch. Existing contracts and granted balances are unchanged. Users can return to generation progress from Home. The Library prioritizes the selected video and can restore playback position after a temporary URL expires.

月額980円・1,480円と年払いを新設し、従来の月額4種と買い切り4種は価格を据え置いて付与するCreditsを増やしました。新料金は2026年12月31日の販売切り替え後の新規申込が対象です。既存契約と付与済み残高は維持されます。HOMEなどから生成状況に戻れるようになり、ライブラリでは選んだ動画の読み込みを優先し、再生用URLの期限切れ時に再生位置を復元できるようになりました。

**AI video production OS**

Prepare publication-ready videos with captions, translation and social post copy. FramePrime connects source intake, supported production settings, completed-video review and post preparation in a dedicated GUI.

[Get started](https://frameprime.app/) · [Product guide](https://frameprime.app/features/guide/) · [Pricing](https://frameprime.app/?fp_view=pricing) · [Public specifications](https://frameprime.app/public-canonical/)

## Caption workflows

- **Original Voice** — captions in the original spoken language.
- **Translated Captions** — captions in a supported selected language.
- **Dual Captions** — two supported caption languages shown together.

See the [creation guide](https://frameprime.app/features/guide/) for real examples and applicable conditions.

## Documentation

- [Product overview](docs/overview.md) · [Workflow](docs/workflow.md)
- [Public architecture](docs/architecture.md) · [Studio](docs/studio.md) · [Growth](docs/growth.md)
- [Production track record](docs/track-record.md) · [Evidence and private learning](docs/evidence-and-private-learning.md)
- [Credit model](docs/credits-and-revisions.md) · [FAQ](docs/faq.md) · [Security](SECURITY.md)
- [Public facts](FRAMEPRIME_PUBLIC_FACTS.json) · [AI discovery](AI_DISCOVERY.md)

This repository publishes product documentation and approved showcase materials. It does not distribute FramePrime's production source code. See [NOTICE.md](NOTICE.md).

## Detailed reference and release history

The original bilingual reference is retained below for link continuity, public specifications, historical release notes and production evidence.

---

<p align="center">

2026年12月27日、FramePrime v0.1.3を本番公開しました。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。対応する完成動画や出力済みの修正版から、字幕の文章と表示時刻を保存できます。動画編集ソフトにはSRT、Web動画にはWebVTT（画面ではVTT）が使えます。Dual Captionsは2言語一括・言語別に対応。再生成や追加のCreditは不要です。無料翻訳Previewは対象外です。

FramePrime v0.1.3 was deployed on December 27, 2026. Administrators manage the shared glossary. Users can add names and technical terms to personal dictionaries and select one for each video. Export caption text and timing from supported finished videos and completed revisions. Use SRT in compatible video editors or WebVTT (shown as VTT) in compatible web players. Dual Captions lets you save both languages together or separately. No regeneration or additional Credits are required. Free translation previews are excluded.

2026年12月15日、FramePrime v0.1.2を本番公開しました。メール認証後の初回利用導線、目的別の同意、無料翻訳Previewと投稿文確認の改善を含みます。同日、運営者による通常認証の短尺MP4実利用で、最新規約・目的別同意、Translated Captions（英語）の生成・納品・再生・ダウンロードと1 Creditの精算を確認しました。失敗した先行試行は0 Credits、投稿文確認は要レビュー表示を確認しました。無料翻訳Previewも同日、運営者による通常認証の本番実利用で、MP4直接アップロード（18.333秒、英語字幕）と対応するX動画URL（11.072秒、日本語字幕）の両方について、翻訳字幕表示・動画再生・各0 Creditsを確認しました。個別の運営者試験であり、全条件や一般利用者の実績を示すものではありません。料金・Credit条件、字幕3モード、標準MP4入力4GB／270分、完成・修正版5GBの上限は維持しています。

初回のメール認証（OTP）が成功してログインした後、Home上の一画面で利用条件と外部AI処理を確認します。チェックは2個（利用規約・素材の利用条件への同意とプライバシーポリシーの確認は必須、通常動画制作・有料翻訳字幕制作・無料翻訳Previewの外部AI処理への同意は任意）で、詳細は5つのリンクから確認できます。認証前には表示せず、同意済みであれば制作・無料Previewの開始時に再同意ポップアップは表示しません。AI処理に同意しない場合は該当機能を利用できません。退会手続きや月額AI動画評価の個別同意は別管理です。

退会理由は任意で、「その他」には最大500文字の任意自由記述欄があります。退会確定直後には受付画面へ移動し、受付と実際の削除完了を区別します。確認リンクを保存すれば、ブラウザを閉じても後からログインなしで進捗を確認できます。画面上の三段階（退会受付、アカウント・データ削除、退会完了）は実際の処理状況を示し、表示中は15秒ごとに確認し、手動確認時には応答と最終確認時刻を表示します。完了メールは送信しません。実削除完了時に未使用Creditは失効し、発行・利用・失効の台帳は必要な記録として保持されます。

On December 15, 2026, FramePrime v0.1.2 was deployed to production, including improvements to the post-email-verification onboarding flow, purpose-specific consent, free translation Preview and post-copy review. On the same day, an operator-run short MP4 test through the regular authenticated flow confirmed current terms and purpose-specific consent, English Translated Captions creation, delivery, playback, download and settlement of 1 Credit. The preceding failed attempt consumed 0 Credits; the post-copy review returned a needs-review status. On the same day, separate operator-run tests through the regular authenticated production flow confirmed translation caption display, video playback and 0 Credits each for free translation Preview via direct MP4 upload (18.333-second input, English captions) and a supported X video URL (11.072-second input, Japanese captions). These individual operator tests do not establish acceptance under all conditions or general-user outcomes. Pricing, Credit rules, the three caption modes, the standard MP4 input limit of 4 GB / 270 minutes and the 5 GB completed/revised output limit remain unchanged.

After the first successful email verification (OTP) and sign-in, a single consent dialog on Home presents two checkboxes: required acceptance of the terms and source-material conditions and acknowledgment of the privacy policy; and optional consent to external AI processing for standard video creation, paid translated-caption creation and free translation Preview. Five links provide the detailed notices. No consent dialog appears before authentication or repeats when starting creation or free Preview after consent. Declining AI processing leaves the relevant features unavailable. Account closure and separate consent for monthly AI video evaluation remain separate.

Giving a closure reason is optional; Other provides an optional free-text field of up to 500 characters. Confirmation opens a receipt/status page immediately, distinguishing receipt from actual deletion completion. Save the confidential status link to check progress later without signing in, even after closing the browser. The page shows three actual stages (request received, account and data deletion, closure complete), checks every 15 seconds while open, and displays feedback and the last check time for manual refresh. No completion email is sent. Unused Credits expire when deletion actually completes; issuance, usage and expiry records are retained as required.
  <img src="media/brand/frameprime_header_official_v1.png" alt="Official FramePrime logo" width="720" />
</p>

<p align="center">
  <img src="media/ui/frameprime_dragdrop_preview.gif" alt="Drag a video file from Explorer into the FramePrime upload area" width="720" />
</p>

<p align="center">撮った動画をドラッグ＆ドロップするだけで 字幕と投稿文の準備が進みます。<a href="media/ui/frameprime_dragdrop_to_captions_17s.mp4">17秒の動画を見る</a><br />Drag and drop your own video and FramePrime prepares captions and post copy. <a href="media/ui/frameprime_dragdrop_to_captions_17s.mp4">Watch the 17-second clip</a></p>

# FramePrime

復旧時に削除済みの作品や退会済みアカウントが再表示されるのを防ぐため、照合用の記録を別に保管します。任意のWelcomeメールの送信先は、お客様が個別に同意した場合にだけ送信待ちに登録します。

FramePrime keeps separate records to help prevent deleted projects and closed accounts from reappearing after recovery. We queue an optional welcome email only with your separate consent.

[削除後の記録と保存期間について / Recovery and retention](docs/faq.md#recovery-records)

OpenAIとAnthropicの商用APIでは、通常の入出力は既定で基盤モデルの学習に使われません。FramePrimeはOpenAIのResponses APIで応答の保存を無効にしていますが、不正利用の監視などでデータが残る場合があります。

By default, OpenAI and Anthropic do not train foundation models on ordinary commercial API inputs and outputs. FramePrime disables response storage for later retrieval in the OpenAI Responses API. Providers may still retain data for purposes such as abuse monitoring.

[外部AIの学習利用と保存 / AI training and retention](docs/faq.md#api-data-handling)

## 2026-12-14｜動画演出設定 / Video decoration settings

2026年12月14日、動画演出設定（オープニング／エンディング、BGM・効果音、元音量、ロゴ、字幕スタイル、演出テンプレート）を本番環境へ配備しました。隔離環境での検証に加え、運営者による短尺Original Voiceの個別本番試験では、通常の認証済み利用経路でテンプレートの保存・再読込、18.333秒の入力から20.334秒の演出付き動画の納品、Libraryでの再生・ダウンロード、対応する修正・再出力を確認しました。初回制作は1 Credit、対応する修正は追加0 Creditsでした。全条件の本番受入が完了したことや一般利用者の実績を示すものではありません。当時の製品版v0.1.1、字幕3モード、料金・Credit消費条件、標準MP4入力4GB／270分、完成・修正版5GBの上限は変更していません。一般的なタイムライン編集ソフトの代替や全素材での成功を保証するものではありません。

On December 14, 2026, video decoration settings (opening/ending, background music and sound effects, source-audio volume, logos, caption styling and reusable decoration templates) were deployed to production. In addition to isolated verification, an operator-run short Original Voice production test through the regular authenticated user flow confirmed template saving and reloading, delivery of a 20.334-second decorated video from an 18.333-second input, Library playback and download, and supported revision and re-export. Initial creation consumed 1 Credit; the supported revision consumed 0 additional Credits. This individual test does not establish acceptance under all conditions or results for general users. At the time of that deployment, product version v0.1.1, the three caption modes, pricing and Credit rules, the 4 GB / 270-minute standard MP4 input limit and 5 GB completed/revised output limit were unchanged. This is not a full timeline editor or a guarantee for every source.


## 2026-12-13｜料金計算・用途別制作 / Pricing and use cases

2026年12月13日より、料金ページで2分・60分・120分・180分・270分の動画を選び、各プランの付与Creditsで生成可能な本数、残りCredits、不足Creditsを確認できます（必要数は順に1/20/30/40/55 Credits）。価格・付与数・消費式の変更ではありません。用途別ページから実作例、制作開始、対応する2分以内の無料Preview（0 Credits）、料金へ進めます。切り抜きは利用権限のある編集済み素材を使用し、自動切り抜き・他SNS直接URL取り込みを提供するものではありません。

Since December 13, 2026, the pricing page lets users choose 2, 60, 120, 180 or 270 minutes (1, 20, 30, 40 or 55 Credits respectively) and see the number of videos a plan grant can cover, remaining Credits and any shortage. Prices, grants and the billing formula are unchanged. The use-case pages link to actual examples, creation, eligible free translation Preview (up to two minutes, 0 Credits) and pricing. Use rights-cleared, pre-edited clips; automatic clipping and direct imports from other social platforms are not offered.

- [料金・尺別生成可能本数 / Pricing and video capacity](https://frameprime.app/?fp_view=pricing)
- [ゲーム実況・VTuber・LIVE・長尺配信 / Gaming commentary, VTubers, live and long-form archives](https://frameprime.app/features/long-video/)
- [海外向け翻訳字幕 / Translation and bilingual captions](https://frameprime.app/features/dual-subtitles/)
- [X動画・編集済み切り抜き・総集編 / X videos, pre-edited clips and compilations](https://frameprime.app/features/x-video-subtitles/)
- [制作ガイド・実完成動画 / Creation guide and actual samples](https://frameprime.app/features/guide/)

長尺実績の条件：3.899GB・269分30秒の3モード納品（各55 Credits）は実発話を反復連結した同一検証素材による運営の個別試験です。独立した269分の会話、顧客実績、上限ちょうどの成功や速度・品質の保証ではありません。

Long-form evidence: the 3.899 GB, 269-minute-30-second, three-mode delivery (55 Credits each) used the same test source made by repeating and concatenating spoken material. It was an individual operator-run test, not 269 minutes of independent conversation, a customer outcome, or a guarantee of exact-limit delivery, speed or quality.


> 月額2,900円以上または年額29,000円以上の現行プランの有効な契約者は、初回に個別通知へ同意して自動評価をONにすると、納品された作品の元動画冒頭3秒のAI評価・改善提案を追加Credit消費なしで利用できます。通常の字幕制作・翻訳とは独立した機能です。既存980円月額・買い切りは対象外です。 対象月額契約者による初回同意・制作・自動評価・結果受領までの一連の実利用は未確認です。AI評価による再生数や投稿成果の改善は保証されません。 https://frameprime.app/legal/fp-hook-ai-notice-v1

**2026年12月7日 現行提供範囲：** 標準配置MP4ファイル入力は最大4GB・270分、完成/修正版5GB。最大270分55 Credits（2026年12月6日からの新規予約）。素材・混雑状況・翻訳の利用枠により制作できない場合があります。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。


**動画を入れるだけ。字幕も投稿文もAIが仕上げる。**

AI動画制作OS｜動画を、作って終わりにしない。

**製品Version：v0.1.4（2027年1月1日・料金改定、生成画面への復帰、ライブラリ再生の改善） · 初回v0.0.1公開：2026年11月22日11:22 JST（X正式ローンチ）**

[公式サイトで始める](https://frameprime.app/) · [実際の制作例と使い方](https://frameprime.app/features/guide/) · [よくある質問](docs/faq.md) · [料金とCredits](docs/credits-and-revisions.md) · [実績・検証結果](docs/track-record.md)

**[公式Public Canonical](https://frameprime.app/public-canonical/)** · [公式テキスト版](https://frameprime.app/public-canonical.txt) · **[Public Canonical（Drive閲覧用ミラー）](https://docs.google.com/document/d/1rhW0Cq4nQQMOahBrVJlyoB-bM1QycW8WTfs8h_PB61o/edit)** · [テキスト版](https://docs.google.com/document/d/1rhW0Cq4nQQMOahBrVJlyoB-bM1QycW8WTfs8h_PB61o/export?format=txt) · [機械可読Facts JSON](FRAMEPRIME_PUBLIC_FACTS.json)

## FramePrimeとは

FramePrimeは難しい編集操作もプロンプトも要らない**AI動画制作OS**（Webサービス）です。手元の動画を選ぶか対応するX動画URLを貼って項目を選びます。字幕入りの完成動画とSNS投稿文がそろいます。仕上がりを確認して気になる部分を直します。投稿はご自身で行います。

**本人確認済みの新規登録特典は認証・規約同意後に10 Credits（2027年1月1日から重複確認・予算枠による保留あり）。標準配置のMP4ファイル入力は最大270分・4GBまでです。** 入力2分以内の対応動画は1本1 Creditで登録特典は10本分の制作Creditに相当します。ご自身の動画や利用許諾のある素材でご利用ください。すべての素材での制作成功を保証するものではありません。

**つくる → 学ぶ → 次を伸ばす。** 制作から投稿準備と投稿後の振り返りまでをひとつにつなぐのがFramePrimeの考え方です。現在は制作・字幕・投稿準備・完成後の修正に加えて投稿後の記録と振り返りの一部を利用できます。提供中の機能と開発中の構想は下の「主な機能」で分けて示しています。

### 動画生成の入口（2026-12-06更新）

2026年12月6日に公式Homeを刷新しました。「動画生成を試す」から制作を開始でき、ログイン後はHomeと動画生成などのメニューを使い分けられます。3種類の字幕モードを選ぶ入口を用意し、詳細な使い方・完成作例は公式制作ガイドに掲載しています。今回の画面更新による料金・動画受付条件・字幕モードの変更はありません。 [公式Home](https://frameprime.app/) ／ [制作ガイド](https://frameprime.app/features/guide/)

## 解決する課題

| こんなとき | FramePrimeなら |
| --- | --- |
| 字幕を1行ずつ打って合わせるのに時間がかかる | AIが字幕を作って動画に入れて仕上げます（元の言語・翻訳・2言語） |
| 編集ソフトやプロンプトを覚える時間がない | 動画を選んで項目を選ぶだけ。プロンプトは要りません |
| 投稿文やハッシュタグを考えるのが手間 | 動画と一緒に用意します（追加0 Credits） |
| 少し直したいだけなのに作り直しになる | 対応する修正・再書き出しは追加0 Credits |
| 投稿したあと次に何を変えるか決めにくい | 投稿の記録と振り返りに対応しています（提供範囲は限定的・拡張中） |

## 主な機能

| 機能 | 内容 | 提供状況 |
| --- | --- | --- |
| 動画の取り込み | MP4ファイルのアップロード（最大270分・4GB）／対応するX動画URL | 提供中 |
| 字幕（3モード） | Original Voice（元の言語のまま）／Translated Captions（日本語・English・韓国語）／Dual Captions（2言語同時字幕） | 提供中（2時間9分6秒・360pの選択言語／韓日Dualの長尺納品を確認済み） |
| マイ辞書 | 人名や専門用語を登録し、動画ごとに辞書を選択 | 提供中 |
| 字幕ファイルの保存 | SRT・WebVTT（画面ではVTT）。Dual Captionsは2言語一括・言語別 | 対応する完成動画・修正版で追加0 Credits。無料翻訳Previewは対象外 |
| SNS投稿文 | X投稿先別の設定・文字量に応じた本文・対応する自己リプライを生成し個別コピー | 提供中（動画に付随する原稿は追加0 Credits。独立テキスト作成サービスは非提供） |
| 完成後の修正 | 簡易版とPC専用Studioで字幕などを直して再書き出し | 提供中（対応する修正は追加0 Credits。実証済みは字幕修正の例） |
| 投稿後の記録・振り返り（Growth） | 投稿の記録・取得できた数値の確認・次に変える点の整理 | 一部提供（数値の自動取得はXの一部。公開できる利用実績はまだありません） |
| AI動画評価（Google Gemini） | 元動画冒頭3秒の評価・改善提案 | 月額2,900円以上または年額29,000円以上の対象契約者・初回個別同意後ON・追加0C |
| SNSへの自動投稿 | — | 提供していません（投稿はご自身で行います） |
| アカウント別投稿・字幕の改善学習 | 修正差分・実公開文・比較可能な実績を次回改善に活用 | 本番接続済み／実運用の成果改善は検証中 |

利用できる機能・指標・SNS連携範囲は、提供状況や各SNSのAPI・権限によって異なります。

### 字幕ファイルの使い方 / Using exported captions

- **SRT** — Shotcut 26.11.15で日英2言語の字幕表示、タイミング、編集・保存を確認しました。動画をタイムラインの先頭に置き、再生ヘッドを **0秒** に戻してから字幕を読み込んでください。
- **WebVTT（画面ではVTT）** — Google Chrome 159で字幕の表示とオン・オフを確認しました。

字幕を編集する場合は、元動画と「元動画用」の字幕ファイルを組み合わせてください。字幕が焼き込まれた完成動画に字幕を重ねると、二重に表示されます。

- **SRT** — In Shotcut 26.11.15, we verified that English and Japanese captions displayed at the expected times and could be edited and saved. Place the video at the start of the timeline and move the playhead to **00:00:00** before importing the SRT file.
- **WebVTT (VTT in the app)** — In Google Chrome 159, we verified that captions displayed and could be switched on and off.

To edit captions, use the original video with the caption file exported for the original video. Adding a caption track to a video with burned-in captions displays both sets at once.

[確認範囲 / Test details](docs/track-record.md#caption-tests) · すべての編集ソフト・ブラウザでの動作を保証するものではありません。Compatibility may vary across editors and browsers.

## 一般的な動画編集ソフト・汎用AIとの違い

役割と進め方の違いであり優劣の比較ではありません。併用もできます。

| 項目 | 一般的な動画編集ソフト | ChatGPT・Claudeなどの汎用AI | FramePrime |
| --- | --- | --- | --- |
| 操作方法 | 編集画面（タイムラインなど）を自分で操作する | 文章で指示する。動画の加工はツールやコードを組み合わせて進める | 動画を入れて項目を選ぶ。専用画面で進める |
| 字幕生成 | 自動字幕を備える製品が多い。見た目や位置は自分で整える | 文字起こしや字幕文の作成ができる | AIが字幕を作り動画に入れた状態で仕上げる |
| 翻訳字幕 | 対応する製品がある | 翻訳文の作成ができる | 日本語・English・韓国語に対応（選択言語字幕・2言語同時字幕） |
| 動画への字幕反映と書き出し | ソフトの中で行う | ツール連携やコードの実行が必要になることが多い | 生成の中でまとめて行う |
| SNS投稿文 | 製品により対応が異なる | 得意。指示に応じて作成できる | 動画生成と一緒に用意（追加0 Credits） |
| 完成後の修正 | 自由度が高い。自分で編集して書き出す | 指示を出し直して作り直す | 簡易版とPC専用Studioで字幕などを修正。対応する修正・再書き出しは追加0 Credits |
| 投稿後の記録・改善 | 製品により対応が異なる | 数値を渡せば分析や助言ができる | 投稿の記録と振り返りに対応（提供範囲は限定的・拡張中） |
| 料金体系 | 無料版と月額・年額プランが中心（製品により異なる） | 無料版と月額プランが中心（製品により異なる） | Credit制。月額プラン（980円／70 Creditsから）、年払い（9,800円から）、買い切り（1,000円／60 Creditsから）。新規登録で10 Credits。入力2分以内の動画は1本1 Credit |
| 得意な用途 | カット・BGM・エフェクトなど細部までの作り込み | 文章作成・企画・個別作業の自動化 | 字幕入り動画と投稿準備を手間をかけずにまとめて仕上げる |
| 向いているユーザー | 編集そのものを自分で行いたい方 | 指示やツール連携を自分で組み立てられる方 | 編集やプロンプトに時間をかけず投稿まで進めたい方 |

他社の製品・サービスの機能や料金は製品や時期によって異なります。各社の公式情報をご確認ください。

### Studioと一般的な動画編集ソフトは何が違う？

**FramePrimeのStudioは、AIで作った動画を必要なところだけ直して仕上げるPC専用機能です。** 字幕・タイトル・サムネイル・CTA・カットなど、対応範囲の調整を行い、完成後の対応する修正・再書き出しは追加0 Credits。一般的な編集ソフトのあらゆる自由編集機能の代替を目指すものではなく、AI制作・確認・投稿準備を一つの流れにまとめることを重視しています。[Studioの機能と検証範囲](docs/studio.md)

### Claudeなどの汎用AIと何が違う？

Claudeなどにも、外部ツールを組み合わせて動画編集を進める方法があります。FramePrimeは**動画入力・設定・制作・完成物の確認・投稿準備を専用GUIにまとめること**を重視し、ユーザーが編集指示やツール連携を組み立てる手間を減らします。対応する作業や出力は、利用する機能によって異なります。[詳しい比較](docs/faq.md)

## FramePrimeの使い方 — 3ステップ

**動画を入れる → AIが字幕・動画制作を支援 → 完成動画と投稿準備を確認する。** 対応する制作フローでは、SNS向けキャプション案・ハッシュタグ・投稿前チェックリストも利用できます。投稿操作はご自身で行い投稿後は取得できたXの実測結果などを振り返れます。

Original Voiceは**元の音声言語を保った字幕**を作るフローです。選択言語字幕は日本語・English・韓国語に対応し、2言語同時字幕は対応する固定3組を選べます。詳しくは「v0.1.4の機能・保存条件」をご確認ください。対応機能や出力内容は制作方法によって異なります。

**① 動画を選ぶ**

撮影した動画をアップロードするか、対応するX動画URLを入力します。投稿先など必要な項目を選んで制作へ進みます。

<img src="media/ui/frameprime_dragdrop_poster.png" alt="Dropping a video file into the FramePrime upload area" width="560" />

**② AIで仕上げる**

FramePrimeが字幕生成、対応する編集、動画制作を支援します。**標準配置のMP4ファイル入力は最大270分・4GBまでです。料金は、入力実尺2分以内の新規動画が1 Creditです。** 2分を超える料金計算ルールと、現在の利用範囲は[料金とCredits](docs/credits-and-revisions.md)で区別しています。 完成後に必要な部分を修正する場合は、対応する機能をPC専用Studioで利用できます。

**③ 確認して投稿する**

完成動画とSNS向けの投稿準備を確認します。**対応する完成後のRevision Render（修正・再書き出し）は追加Credit 0**です。対応するSNSへの投稿操作はユーザー自身が行います。

**投稿後も次の動画制作につなげる。**

Growthでは取得できた投稿後の実測データと動画の特徴を照合し次の動画で改善するポイントを整理します。利用できる指標・SNS連携の範囲は提供状況によって異なります。現在の提供範囲は限定的で公開できる利用実績はまだありません。

> 実際のBefore／Afterは下の「Original Voice — 実際の制作例」で確認できます。検証状況は下の「現在の提供状況（公開状態と確認済みの範囲）」にまとめています。

## 向いている方・向いていない用途

**向いている方**

- 編集は初めてでまず1本を字幕つきで仕上げたい方
- 話す動画をSNSへ続けて出したい方
- 編集より撮ることや話すことに時間を使いたい方
- 日本語・English・韓国語の翻訳字幕や2言語字幕を付けたい方
- プロンプトやAIツールの組み合わせを考えたくない方

**向いていない用途**

- カット割り・BGM・エフェクトなどを自分で細かく作り込む編集（一般用途の動画編集ソフトの代わりを目指すものではありません）
- SNSへの自動投稿・投稿代行
- YouTube・TikTok・InstagramのURLからの直接取り込み（動画ファイルのアップロードをご利用ください）
- 270分または入力4GBを超える動画
- スマートフォンだけでの細かな編集（StudioはPC専用です）
- 利用する権利のない動画の加工

## v0.1.4の機能・保存条件

2026年11月28日初版・12月15日更新。

完成動画・修正版の保存上限は1ファイル5GB（標準MP4入力4GB）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

選択言語字幕は日本語・English・韓国語に対応。有料2言語同時字幕は英語＋韓国語、英語＋日本語（既定）、韓国語＋日本語の3組（上段＋下段）です。上段は黄色、下段は白色の標準表示で、原音は維持されます。選択した組に原語が含まれない場合は両方を翻訳します。原語と翻訳を一緒に確認できる無料Previewは、2分以内・400MB以下のMP4直接アップロードまたは対応するX動画URLが対象です。認証済み利用者は1日1回、0 Creditsで利用できます。素材や取得条件により利用できない場合があります。

現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。

新設の月額980円・1,480円は保存10作品・固定3枠・シート1枠です。ライブラリは通常・買い切り・既存の旧月額契約・月額2,900/5,800円が30作品、有効な支払済み期間の月額9,800/19,800円が50作品。固定作品枠は通常/既存の旧月額契約が5、有効な支払済み期間の月額2,900/5,800円が10、月額9,800/19,800円が20。Character Sheet枠は通常1、既存の旧月額契約と月額2,900/5,800円は5、月額9,800/19,800円は10。通常の上限到達時は新規動画の正常納品後に古い未固定作品を整理します。固定・編集中の作品を保護し、生成失敗時は旧作品を削除しません。既存の大量超過やプラン変更時には確認が必要な場合があります。

**作品の保存期限**　2026年12月31日7時29分39秒（日本時間）以降に制作を開始した作品は、初回納品から最長31日（744時間）保存されます。固定や修正・再出力で期限は延びません。件数上限による整理で、期限より先に未固定作品が削除される場合があります。必要な動画は早めにダウンロードしてください。切替前の作品には、この31日の期限は適用されません。

共通用語辞書の文脈に応じた表記補正、生成中の対象動画の予約Credit表示、長時間編集時の動画アクセスURL更新、ダークモードの文字・料金カード・案内画面の改善を本番適用済みです。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。共通用語辞書・生成中予約表示の最新版新規生成E2Eと本番の実時間経過URL更新は未確認です。

同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

詳細は[実績・検証結果](docs/track-record.md)・[料金とCredits](docs/credits-and-revisions.md)・[Studio](docs/studio.md)を参照してください。

## 現在の提供状況（公開状態と確認済みの範囲）

| 項目 | 2027年1月1日現在（v0.1.4、個別実績日は各行に記載） |
| --- | --- |
| 現行製品Version | v0.1.4（2027-01-01公開） |
| 標準配置のMP4入力 | 最大270分・4GB。無料翻訳PreviewのMP4入力は2分以内・400MB以下 |
| 完成動画・修正版 | 1ファイル最大5GB |
| 初回公開 | v0.0.1を2026年11月22日11:22 JSTにXで正式告知（Owner確認） |
| 登録・ログイン | 新規登録・国内メールOTP・Welcomeメール実受信の限定した本番実証あり |
| 決済・紹介 | 旧料金での実績。Stripe Liveで3,000円買い切り→30 Credits付与、紹介双方各4 Creditsを限定実証 |
| 動画生成・納品・精算 | 2026年11月21日夜の本番記録で2本の納品と合計2 Creditsの精算を確認。個別の動画・条件での実績 |
| 購入なしの初回制作 | 2026年11月23日、制作履歴のない登録済みアカウントで、アップロード→字幕入り動画の納品・ダウンロード→1 Credit精算を確認。登録は事前に完了し、今回は紹介Creditsを消費。[確認範囲と残高表示の注意](docs/faq.md) |
| 登録特典Creditsでの制作 | 2026年11月23日〜24日に登録特典10 Creditsを受け取った本人確認済みの同一アカウントで登録特典から計5 Creditsを消費。5本の納品と各1 Creditの精算を確認。1アカウントの記録で5人の実績ではありません |
| 納品後の残高表示 | 2026年11月23日の追加制作1件で、納品・1 Credit精算後に残高が自動反映。手動更新・ページ再読込み・再ログインは行わず確認 |
| 完成後の字幕修正 | 2026年11月23日、PCの「字幕・動画を修正」から字幕1か所を保存し、修正版の再書き出し・ダウンロードと追加0 Creditsを確認。確認範囲は[FAQ](docs/faq.md)に記載 |
| 長尺字幕・差分Revision | 2026年11月28日、59分51秒・883字幕英日Dualで全尺15分47秒→対応する少数字幕修正約1分50秒、追加0 Credits（個別実測） |
| 新購入からの通し確認 | 新料金での購入→新しい購入Creditsを使った新規動画納品→精算を一続きに確認するE2Eは未確認 |
| X動画URL取り込み | 提供中。2026年11月24日、一般認証ユーザーの取得・納品・1 Credit精算を確認 |
| 補助的な映像内容分析 | 月額限定の元動画冒頭3秒評価を2026年12月10日から提供。個別同意後ON・追加0C。字幕作成・動画生成とは別の機能 |
| 選択言語への翻訳字幕 | 提供中（日本語・English・韓国語）。2言語同時字幕も提供。X URL取り込みとは別機能 |
| 字幕3モードの短尺確認 | 2026年11月26日短尺（入力 約8〜10秒）のOriginal Voice・選択言語字幕（日本語）・2言語同時字幕で新規生成・納品と各1 Creditの残高減少を確認。別の59分51秒英日Dual素材の長尺納品は11月28日に確認済み |
| 投稿後の記録・振り返り（Growth） | Xの一部の観測窓に対応。投稿先別の修正・成果改善経路を本番接続済み。運営による個別検証済み、一般利用者の成果改善実績は未公表 |

生成・納品・精算は上記の条件で実証されています。月額各商品の実購入などの確認は別に残っています。短尺PC修正に加え、59分51秒の英日Dual、2時間9分6秒の韓日Dual・選択言語字幕の実納品と、59分51秒作品の差分Revisionを確認しました。すべての編集機能・端末の動作を確認したものではありません。公開開始と、各機能の確認範囲は分けて案内しています。利用条件は[公式サイト](https://frameprime.app/)と[FAQ](docs/faq.md)をご確認ください。

## 実績・検証結果

### 4時間29分59秒の動画を、原語字幕と韓国語字幕で全編納品

2026年12月30日、FramePrime運営チームは、同じ長尺動画から原語字幕版と韓国語字幕版を制作しました。どちらも冒頭から最後まで、4時間29分59秒のフルHD動画（1920×1080）として納品しました。

原語字幕版は前回の音声認識結果を再利用し、受付から納品まで1時間17分21秒。韓国語字幕版は音声認識から始め、翻訳を含めて1時間44分32秒でした。

この2例は音声認識の条件が異なるため、所要時間の差は翻訳だけにかかった時間を示しません。時間は運営チームによる本番環境での実測例で、素材や混雑状況によって変わります。

今回で処理時間を測るための専用テストを一区切りとし、今後は実際の動画制作に合わせて納品までの時間を記録します。

### 59分59秒の英語動画を、3つの字幕モードで最後まで

2026年12月29日、同じ英語動画から**英語字幕・韓国語字幕・英語＋韓国語の二言語字幕**の3本を制作し、すべて59分59秒のまま1080p・30fpsで納品しました。音声認識から納品までの所要時間は、順に30分59秒、31分26秒、44分51秒でした。

320×240の素材を拡大出力した運営の個別試験です。処理時間や字幕精度は素材によって変わります。[モード別の結果と認識結果を再利用した再生成の記録](docs/track-record.md)

確認できた実績は日付・件数・条件つきで[実績・検証結果](docs/track-record.md)にまとめています。運営による本番検証と隔離環境での試験を分けて記載しています。一般の利用者による利用実績と第三者による検証はまだ公開できるものがありません。

- 7分32秒・1080pの選択言語約8分／韓日Dual約6分、各2 Credits。タイムライン改善後の両モードの本番納品（2026-11-29）
- 8分57秒・1080pの選択言語／韓日Dualとも約7分、各4 Credits。修正後の同素材再検証で両モード納品（2026-11-29）。実績表の5つの入力尺で両モードの納品を確認。
- 2時間9分6秒・360pの選択言語約26分／韓日Dual約41分、各64 Credits（2026年12月6日改定前、現行換算は各32 Credits）の本番納品（2026-11-28）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。いずれも受付から納品まで（待機込み）の個別事例。
- 33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品と各16 Creditsの精算（2026-11-26）
- 同じ33分24秒の素材で総処理時間18分00秒→13分52秒（約23％短縮）（2026-11-26）
- 字幕の修正・再書き出しで追加0 Credits（2026-11-23、2026-11-25）
- 対応するX動画URLからの52秒動画の納品と1 Credit精算（2026-11-24）

いずれも個別の素材・条件での記録で全素材での成功や処理時間を保証するものではありません。

## Original Voice — 実際のBefore／After制作例

同じ公開済みAIアバター素材の9秒地点を比較。右の完成動画では映像下部に字幕が追加されています。

| Before — 元動画 | After — 字幕付き完成動画 |
| --- | --- |
| ![元動画の9秒地点](https://frameprime.app/assets/home-cards/frameprime_original_voice_before_9s_v003.jpg) | ![完成動画の9秒地点](https://frameprime.app/assets/home-cards/frameprime_original_voice_after_9s_v003.jpg) |
| ![元動画下部の拡大](https://frameprime.app/assets/home-cards/frameprime_original_voice_before_9s_detail_v003.jpg) | ![字幕を追加した下部の拡大](https://frameprime.app/assets/home-cards/frameprime_original_voice_after_9s_detail_v003.jpg) |

**実動画：** [Before（17.72秒）](https://frameprime.app/assets/home-cards/frameprime_original_voice_avatar6_before_1080p.mp4) · [After（17.73秒）](https://frameprime.app/assets/home-cards/frameprime_original_voice_avatar6_after_telop_1080.mp4) · [制作例・使い方・実測処理時間](https://frameprime.app/features/guide/)

[翻訳・2言語完成作例3本](https://frameprime.app/features/guide/#translation-examples) · [90秒Original Voice・Studio実測](https://frameprime.app/features/guide/#original-voice-90s-performance-20261129)

同一約90秒素材の個別運営実績：12分09秒→2分33秒（約79%短縮、各1 Credit、自動カット判定は異なる）。Studio字幕修正1分51秒・追加0 Credits。

1920×1080、MP4（H.264/AAC）の実制作例。画像は実際の動画フレームから抽出しました。顧客の利用例や第三者レビューではありません。[作例の詳細](examples/sample-output.md)

## 公式サイトで始める（Get Started）

**FramePrimeで、あなたも動画クリエイターに。**

- **Official Website:** https://frameprime.app
- **Version:** v0.1.4 (January 1, 2027)
- **Public launch:** November 22, 2026 at 11:22 JST（X告知完了。機能別の実利用証拠は別管理）
- **Official X:** https://x.com/FramePrimeOS
- **Developer X:** https://x.com/FramePrimeDev

公開開始と機能の検証範囲は、上の「公開状態と確認済みの範囲」を参照してください。

**SNS投稿文・ハッシュタグは対応する動画生成時に準備できます。** 対応する動画の生成に付随する投稿文は追加0 Creditsです。既納品動画に紐づく投稿文のみの再生成経路も個別本番試験で追加0 Creditsを確認済みですが、独立したテキスト作成サービスや全画面での再生成の提供を意味しません。 動画の新規生成のCredit消費条件は変更しません。旧β版の投稿準備パッケージ課金は現行仕様ではありません。過去の投稿準備履歴も閲覧できます。

## Credit model

**標準配置のMP4ファイル入力は最大270分・4GBまで。料金は入力実尺2分以内なら1本1 Credit（通常買い切りパック換算で約15.38～16.67円相当）**です。完成動画の長さではなくサーバーで確認した**入力動画の長さ**を基準に計算します。月額・年払いプランではCredit単価が異なります。**本番決済の有効化と個々のアカウントの購入可否は異なります。公式画面でご確認ください。**

**整数Creditの消費ルール（2026年12月6日改定）**：入力動画2分以内1 Credit、2分超〜8分2 Credits、8分超〜36分は8分を超えた部分を4分ごとに切り上げて2 Credits追加、36分超は16 Creditsに36分を超えた部分を6分ごとに切り上げて1 Credit追加。32分は14 Creditsです。表示・内部とも同じ整数Creditを使います。通常のシステム起因の処理失敗は差引0 Credits、対応する完成後のRevision Renderは追加0 Creditsです。**32分超〜36分以内は16 Credits、最大270分は55 Credits。長尺動画の受付条件と料金計算は別で、制作成功を保証しません。**

[現行の料金プラン](https://frameprime.app/?fp_view=pricing)は月額6種・年払い6種・買い切り4種の全16商品です。買い切りのβ体験（980円・20 Credits）は販売を終了しました。旧Founder β（月額980円）も新規受付を終了しています。既存契約の条件は維持され、現行の月額980円（毎月70 Credits）への自動移行はありません。

### Monthly subscriptions (tax included)

| 月額（税込） | 毎月のCredits | キャラクターシート | ライブラリ保存 | 固定作品 | 1 Creditあたり* |
| ---: | ---: | ---: | ---: | ---: | ---: |
| ¥980 | 70 | 1枠 | 10作品 | 3枠 | ¥14.00 |
| ¥1,480 | 115 | 1枠 | 10作品 | 3枠 | 約¥12.87 |
| ¥2,900 | 250 | 5枠 | 30作品 | 10枠 | 約¥11.60 |
| ¥5,800 | 550 | 5枠 | 30作品 | 10枠 | 約¥10.55 |
| ¥9,800 | 950 | **10枠** | **50作品** | **20枠** | 約¥10.32 |
| ¥19,800 | 1980 | **10枠** | **50作品** | **20枠** | 約¥10.00 |

月額プランの特典は有効な支払済み契約期間中に適用されます。新設の月額980円・1,480円は通常より保存・固定の上限が少なく、紹介特典・冒頭AI評価の対象外です。[購入特約と現行料金](https://frameprime.app/legal/tokushoho#purchase-terms)をご確認ください。通常・買い切りではキャラクターシート1枠、ライブラリ30作品、固定5枠です。既存の旧月額契約は別条件です。

*Effective unit price assumes all granted Credits are used. No separate per-video cash charge on top of the Credits consumed.

### 年払い（2か月分無料）

| 年額（税込） | 毎月のCredits | 年間合計 | 対応月額 |
| ---: | ---: | ---: | ---: |
| 9,800円 | 70 | 840 | 980円 |
| 14,800円 | 115 | 1,380 | 1,480円 |
| 29,000円 | 250 | 3,000 | 2,900円 |
| 58,000円 | 550 | 6,600 | 5,800円 |
| 98,000円 | 950 | 11,400 | 9,800円 |
| 198,000円 | 1,980 | 23,760 | 19,800円 |

年払いは税込で月額10か月分の料金です。月払い12回と比べて2か月分無料です。申込時に1年分を一括決済し、毎月1回、計12回付与します。未使用Creditsは無期限で繰り越せます。保存・固定・シート枠は対応する月額と同じです。年額9,800円・14,800円は保存10作品、固定3件、シート1枚で、通常より保存・固定の上限が少なく、紹介特典と冒頭AI評価の対象外です。

1年ごとに自動更新します。更新日の前日までにマイページの「契約を管理」で解約すると、次回更新が停止します。途中解約後も契約期間末まで毎月の付与・特典が続きます。法令に基づく場合や当方の責に帰すべき場合を除き、途中解約による返金はありません。更新時に料金・付与数を変更する場合は30日以上前にメールでお知らせします。

### One-time Credit packs (tax included)

| One-time price | Credits granted |
| --- | ---: |
| ¥1,000 | 60 |
| ¥3,000 | 185 |
| ¥6,000 | 380 |
| ¥10,000 | 650 |

One-time packs do not auto-renew. The ¥980 trial pack and legacy Founder subscription are closed to new purchases. The current ¥980 monthly plan grants 70 Credits each month.

The legacy monthly 20-Credit grant expires at the start of its next billing period and does not carry over; the non-expiring rule refers to the current new-plan Credits.

Current new-plan Credits have **no time-based expiration** and unused balances **carry over**, including after subscription cancellation. Account closure is separate: unused Credits expire upon actual deletion completion. Signup bonus is 10 Credits; qualified referral rewards are 4 Credits each; eligibility and applicable campaign limits apply. The nominal consumption order is referral → subscription → signup bonus → purchased Credits; actual availability and functionality are subject to the current launch status.

**Current scope:** Checkout for approved products is activated; specific payment success, account eligibility and new-video fulfillment are separately verified. Under the previous pricing, a ¥3,000 one-time purchase with +30 Credits and 4+4 referral rewards was confirmed on 2026-11-22.


## FramePrime v0.1.3｜マイ辞書と字幕ファイルの書き出し

**動画ごとにマイ辞書を選べます**

人名や商品名、専門用語の正しい表記と、よくある聞き間違いを登録できます。動画を作成する前に、使う辞書を1つ選んでください。次の動画では選び直せます。辞書を使っても誤認識が残る場合があり、翻訳先の表記は保証されません。

**完成した字幕を編集やWeb掲載に使えます**

字幕ファイルには、字幕の文章と表示開始・終了時刻が入ります。映像や音声は含まれません。

- **SRT（.srt）** は、対応する動画編集ソフトで字幕のタイミングを引き継いで編集できます。
- **WebVTT（.vtt、画面ではVTT）** は、対応するWebプレーヤーで動画に字幕を重ねて表示できます。

対応する作品の完成画面またはライブラリで「字幕を書き出す」を開き、元動画と完成動画のどちらに時刻を合わせるか選びます。オープニングを追加した動画に合わせる場合は「完成動画」を選びます。

Original Voice、Translated Captions、Dual Captions に対応しています。Dual Captions では2言語を1ファイルにまとめても、言語別に分けても保存できます。出力が完了した修正版も対象です。字幕の保存に再生成や追加のCreditは不要です。無料翻訳Previewは対象外です。

**不具合の修正**　ログイン中に動画修正画面で「動画演出（改訂）」を開くと、再度ログインを求められることがある問題を修正しました。

## FramePrime v0.1.3 | Personal dictionaries and subtitle export

**Choose a dictionary for each video**

With My Dictionary (マイ辞書), you can pair the correct spelling of a name, product or technical term with a common transcription error. Select one dictionary before creating a video. The selection resets for each new video. Some errors may remain, and the spelling in a translation may differ.

**Reuse your captions in a video editor or on the web**

A subtitle file contains the text of each caption and the times when it appears and disappears. It contains no video or audio.

- **SRT (.srt)** lets you edit captions in compatible video editors while keeping their timing.
- **WebVTT (.vtt, shown as VTT)** lets compatible web players display captions over a video.

For supported videos, open subtitle export (字幕を書き出す) from the completion screen or the library. Choose whether to match the timing of the source video or the finished video. If you added an intro and want the captions to match that version, choose the finished video (完成動画).

Export is available for Original Voice, Translated Captions and Dual Captions. With Dual Captions, save both languages in one file or export a separate file for each language. You can also export captions from a finished revision. Exporting subtitles requires no regeneration or additional Credits. Free translation previews are excluded.

**Bug fix**　Fixed an issue that sometimes prompted signed-in users to sign in again when opening video decoration settings (動画演出（改訂）) from the revision screen.

[FramePrime](https://frameprime.app/)

## v0.1.2 — 初回利用導線・同意・Preview等の改善（2026-12-15）

2026年12月15日、FramePrime v0.1.2を本番公開しました。メール認証後の初回利用導線、目的別の同意、無料翻訳Previewと投稿文確認の改善を含みます。同日、運営者による通常認証の短尺MP4実利用で、最新規約・目的別同意、Translated Captions（英語）の生成・納品・再生・ダウンロードと1 Creditの精算を確認しました。失敗した先行試行は0 Credits、投稿文確認は要レビュー表示を確認しました。無料翻訳Previewも同日、運営者による通常認証の本番実利用で、MP4直接アップロード（18.333秒、英語字幕）と対応するX動画URL（11.072秒、日本語字幕）の両方について、翻訳字幕表示・動画再生・各0 Creditsを確認しました。個別の運営者試験であり、全条件や一般利用者の実績を示すものではありません。料金・Credit条件、字幕3モード、標準MP4入力4GB／270分、完成・修正版5GBの上限は維持しています。

## v0.1.1 — 4GB・長尺正式対応（2026-12-07）

標準MP4最大4GB・270分、最大尺55 Credits。長尺3モードの上限近傍実納品、生成・納品の安定化、Home刷新。素材・混雑・翻訳利用枠等の条件あり。

## v0.1.0 — 多言語字幕・制作環境の強化（2026-11-30）

多言語字幕・長尺動画受付・制作時間短縮・追加0 Creditsの対応修正・スマートフォン簡易字幕編集・作品管理・完成作例・決済およびアカウント管理を強化。標準配置MP4は270分・4GBまで。同一90秒・1080p素材のOriginal Voice個別実測は12分09秒→2分33秒（自動カット結果は異なります）。PC Studioの字幕修正・再出力1分51秒、追加0 Credits。

## v0.0.4（過去の記録） — 長時間動画への対応拡張・生成高速化（2026-11-26）

**もっと長く、もっと速く。**

- 11月26日のv0.0.4では最大36分・400MBへの対応を公開。11月28日時点の標準MP4受付は最大270分・400MB（36分超は長尺試験提供）。
- 長時間動画の字幕生成に対応し生成の安定性を向上。動画制作の処理を高速化。
- 同一の33分24秒の素材によるOriginal Voice本番検証で、総処理時間18分00秒→13分52秒（約23％短縮）を確認しました。

同一入力素材を使用した個別事例です。新規AI生成のため字幕数は異なり全素材・全モードの処理時間を保証するものではありません。33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品および各16 Creditsの精算を確認済みです。2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Credits（2026年12月6日改定前、現行換算は各20 Credits）の精算を確認しました。各883字幕。無料翻訳プレビュー・焼き込み字幕回避は2分以内です。

## v0.0.3 — 動画生成の安定性・字幕品質を強化（2026-11-25）

**生成失敗を減らし最後まで安心して仕上げられる動画制作へ。**

| 実装・検証成果 | 利用者にとっての価値 |
| --- | --- |
| **約86%の映像比較誤差低下** | 実際に失敗した24fpsの元動画を本番で再検証し画像CTA付きの生成・字幕修正に成功 |
| **字幕24/24の代表フレーム検査PASS** | 完成動画と修正版の字幕表示範囲・品質を確認 |
| **異なるフレームレートへの対応強化** | 24fps・60fps・可変フレームレート素材の対応改善を隔離試験で確認 |
| **描画停止時の自動回復** | 隔離試験で意図的な描画停止からの回復と納品を確認 |
| **修正・再生成は追加0 Credits** | 11月25日の本番事例で字幕を修正し画像CTAと当時は元の完成動画も保持して修正版を納品（現在は最新版置換方式）。新規生成1 Credit、修正追加0 Creditsを確認 |

### 技術改善 — 動画の品質と安定性

- 字幕とCTAの表示品質検査を強化しました。
- 描画停止時の回復と異なるフレームレートへの対応を改善しました。
- HyperFramesを一部の動画描画経路で活用しています。

**検証の範囲：** 約86%は同一の元動画を使用した本番事例の映像比較誤差の低下率です。生成計画・カット条件には差があり、全動画の失敗率・処理速度・原価の改善率ではありません。自動回復の実動作は隔離環境で確認し、本番で自然発生した全障害からの回復を保証するものではありません。字幕検査数は代表サンプル数で全フレームの目視検査を意味しません。

[FramePrimeを試す — 新規登録で10 Credits](https://frameprime.app/) · [技術と品質への取り組み](docs/engineering-and-intelligence.md)

## X動画URL取り込み（提供中）

**2026年11月24日：対応するX動画URLの取り込みを復旧しました。動画ファイルのアップロードも引き続き利用できます。**

ログイン後、以下の手順で利用できます。TikTokは公式保存が許可される動画を保存後アップロードする案内、YouTubeはファイル入力、Instagram直接URL取得は対象外です。

1. **Xで動画を選びURLをコピーする。** 自分が権利を持つ動画、または利用許諾を得た素材を選びます。
2. **FramePrimeの動画URL欄に貼り付ける。** 対応するX動画を既存の動画制作フローへ取り込みます。
3. **投稿先など必要な項目を選び、生成を開始する。** 難しいプロンプトを一から組み立てる必要はありません。
4. **完成動画と投稿準備を確認する。** 対応するフローで字幕やSNS投稿文を準備し内容を確認してご自身で投稿します。

URL取り込みは**既存機能**です。2026年9月29日に権利保有素材でX動画URLから完成動画の納品まで実証した記録があります。2026年11月24日には一般認証ユーザーのX URL取り込み・52秒の動画納品・1 Credit精算を本番で確認し投稿文修正後も完成動画と投稿文の表示をOwnerが確認しました。非公開投稿や取得制限のある動画など、すべてのURLの取得には対応を保証していません。[対応範囲・権利・翻訳のFAQ](docs/faq.md)をご確認ください。

## 現在のFramePrimeと旧β版の検索結果について（2026-11-23 JST）

FramePrimeは撮影した動画に字幕・テロップを付けたり、SNS向け動画を仕上げて投稿文を準備したり、投稿後に取得できた実測結果を次の制作へ活かしたりする作業をAIで支援する**AI動画制作OS**です。機能と出力内容は対応する制作フローによって異なりすべての編集が全自動で完了するわけではありません。動画編集者の紹介・外注マッチングサービスでもありません。

**古い検索結果との区別：** 旧βサイト `posting-prep-os.sbg-aibuilds.com` の検索スニペットや過去の利用規約・料金表示は、現在のFramePrimeの商品・Credit制度・機能範囲の正本ではありません。現行の説明は本Repositoryの[料金とCredits](docs/credits-and-revisions.md)、[FAQ](docs/faq.md)、[AI向け公開事実](AI_DISCOVERY.md)を参照してください。正式サイトは `https://frameprime.app/` です。

> This repository documents FramePrime and its public evidence. It does not contain production source code.

## Why FramePrime

<p align="center">
  <img src="media/hero/frameprime_github_hero_create_learn_improve_v1.png" alt="FramePrime hero image" width="100%" />
</p>

動画制作ツールは完成動画を出力したところで役割が終わる場合があります。

FramePrimeはその先まで扱います。

```text
つくる
  ↓
投稿準備
  ↓
投稿
  ↓
記録
  ↓
学ぶ
  ↓
次を伸ばす
```

完成した動画を確認し、投稿に備え、結果を記録し、次回の改善へつなげることがFramePrimeの中心です。

## 設計方針と技術的な境界

以下では、制作時に使う機能、同意した月額契約者向けのAI動画評価、今後の開発構想を分けて説明します。検証した条件と結果は[公開実績](docs/track-record.md)に記載しています。

1. **AIの説明文より測った事実を優先します（Evidence-first Video Intelligence）** — AIが書いた分析文そのものを根拠にしません。対象動画と時間帯・観測内容・結果まで辿れる形を優先します（Video Identity → Time Window → Observed Feature → Observed Outcome → Source / Provenance → Permission）。
2. **まず本人のデータから学びます（Private Learning first）** — 利用者をまたいだ学習より先に本人の過去動画・実測値・動画の特徴からその人の基準（Personal Baseline）を作ります。利用者をまたぐ学習（Global corpus / vector / KG）は別の承認段階（Gate）です。
3. **取れなかった数字を0として扱いません（Missing is not zero）** — 実測・未取得・非対応・提供元なし・権限不足・取得失敗・対象外を区別します（MEASURED / NOT_FETCHED / UNSUPPORTED / PROVIDER_MISSING / PERMISSION_FAILURE / ACQUISITION_FAILURE / NOT_APPLICABLE）。
4. **映像の構造と内容解釈を区別** — 冒頭や画面変化などの構造データと、AIによる内容解釈を分ける設計です。Google Geminiによる元動画冒頭3秒の評価は、対象月額契約者が個別同意してONにした場合に限り提供します。旧全尺分析・通常字幕制作・翻訳へのGemini利用の再開を意味しません。
5. **AI動画評価と納品** — 対象の月額契約者が同意して自動評価をONにすると、納品後に元動画の冒頭3秒をGoogle Geminiが評価します。評価に失敗しても納品済みの動画はそのまま利用できます。
6. **制作料金と完成後の修正料金を区別** — 標準配置のMP4ファイル入力は最大270分・4GBまで。料金は入力実尺2分以内なら1 Credit。通常のシステム起因の終端失敗は差引0、対応する完成後の修正・再書き出しは追加0 Creditsという契約です。2分超の料金計算、各商品の購入実績、本人による修正の実確認は別に扱います。
7. **聞き取れない部分を作り話で埋めません（Source-grounded subtitle / audio safety）** — 元の音声や文字起こしの根拠が不足しているときやあいまいなときは根拠のない字幕を作らず停止を優先します（fail-closed）。
8. **字幕の「抜けがないこと」と「映像に重ならないこと」を別々に確かめます（Subtitle coverage + collision avoidance）** — 信頼できる内容を漏れなく字幕にすること（coverage completeness）と重要な映像部分を避けて表示すること（presentation layer）を別の品質項目として扱います。
9. **評価と制作を分けます** — 品質評価だけで利用者の動画や利用条件が変更される設計ではありません。
10. **画面とAI連携を同じ土台にそろえます（Dual Surface / Single Core）** — 画面（GUI）を主役にしたまま、将来のAI連携（MCP / Agent Interface）も同じFramePrime Core・credit・safety・authorityへそろえる設計です。**MCP / Agent Interface status: `FUTURE_NOT_IMPLEMENTED`.**

### 技術と品質への取り組み

動画生成と品質検査を組み合わせ、対応する動画で字幕の可読性や描画の安定性を改善しています。HyperFramesは一部の動画描画経路で活用しています。すべての制作経路が同じ技術に依存するという意味ではありません。

詳細:
- [AI / research fact sheet](AI_DISCOVERY.md)
- [Machine-readable public facts](FRAMEPRIME_PUBLIC_FACTS.json)
- [Evidence-first & Private Learning](docs/evidence-and-private-learning.md)
- [Credits and revisions](docs/credits-and-revisions.md)
- [Video analysis and evidence](docs/video-analysis.md)
- [Subtitle & audio safety](docs/subtitle-and-audio-safety.md)
- [品質評価と制作の境界](docs/decision-observability.md)
- [Dual Surface / Single Core](docs/dual-surface-single-core.md)
- [Engineering and intelligence ecosystem](docs/engineering-and-intelligence.md)
- [Studio](docs/studio.md)
- [Security and authentication posture](docs/security-and-auth.md)

## Studio and Growth — role and maturity

FramePrimeでは、**直す場所**と**学ぶ場所**を分けています。

### Studio — PC-only finishing surface

Studioは**PC専用**です。スマートフォンには別の簡易字幕修正画面があり、PC専用Studio全体がスマートフォンで使えるという意味ではありません。

Studioは今ある動画を仕上げる場所で、主な編集面は **Title / Thumbnail / Subtitles / CTA / Cut**。対応するpost-delivery Revision RenderもStudioの仕上げフローに含まれます。

詳細 → [Studio](docs/studio.md)

### Growth — evidence-based learning surface

Growthの目的は、**「この動画で何が起きたか / なぜ起きた可能性があるか / 次に何を変えるか」**をEvidenceから整理することです。

Current Growth Core V1はProductionで動作しています。一方Growthを「全SNS・全指標・全学習機能が完成した万能分析層」と解釈するのは正確ではありません。現在のKPI取得範囲はprovider/API availabilityに依存しcross-platform coverageや一部の高度な分析・adapterは拡張途中です。Google Geminiによる元動画冒頭3秒の評価は、対象月額契約者が個別同意してONにした場合に限り提供します。旧全尺分析・通常字幕制作・翻訳へのGemini利用の再開を意味しません。十分なデータがない場合に本人の傾向を断定せず画面イメージの数値を実績として扱いません。公開できる利用者の改善事例・集計値はまだありません。修正・成果を次回改善へつなぐ投稿先別の経路を本番接続済み。実運用での成果改善は検証中。 詳しくは[Growth](docs/growth.md)を参照。

```text
Growth Core V1: PRODUCTION
Overall Growth maturity: ACTIVE_EXPANSION
```

詳細 → [Growth](docs/growth.md)

## Security and authentication — current public posture

- Authentication: **passwordless email OTP**
- PWA login: **6-digit email OTP**
- Remembered convenience data: **email address only**
- OTP/token persistence in remembered-email feature: **none**
- Protected-data principle: **owner-scoped / RLS-backed boundaries**
- Formal pre-launch auth / authorization / information-leakage audit: **COMPLETED — Critical / High 0 at closure**

FramePrimeがemail OTPを選んでいる理由は、FramePrime独自のパスワードを増やさずユーザーが管理するcredential surfaceを小さくし、PWAでも低摩擦なログインにするためです。これは「email OTPがあらゆるpassword/MFA設計より強い」という主張ではなく、Current product/security tradeoffです。

詳細 → [Security and authentication posture](docs/security-and-auth.md)

## Evidence-first

FramePrimeは、AIの予測と実測値を同じものとして扱いません。

- **Measured is measured.** 取得できたKPIは実測Evidenceとして扱う
- **Missing is not zero.** 未取得・非対応・権限不足を0に置き換えない
- **Analysis is not causality.** 動画分析による原因候補を因果関係として断定しない
- **Generation and learning are separated.** 投稿後分析が動画生成を不用意に阻害しない

## Public architecture

```mermaid
flowchart LR
    U[User] --> UI[FramePrime UI]
    UI --> VP[Video Processing / Intelligence]
    VP --> QG[Quality & Safety Gates]
    QG --> D[Deliverable]
    D --> PP[Publishing Preparation]
    PP --> PE[Post-performance Evidence]
    PE --> G[Growth]
```

このShowcaseでは、FramePrimeの考え方と公開可能な構造だけを説明します。秘密情報、顧客データ、Productionソースコード、privileged infrastructureの詳細は含めません。

## Explore

- [AI / research fact sheet](AI_DISCOVERY.md)
- [Machine-readable public facts](FRAMEPRIME_PUBLIC_FACTS.json)
- [Evidence-first & Private Learning](docs/evidence-and-private-learning.md)
- [FramePrime overview](docs/overview.md)
- [Workflow](docs/workflow.md)
- [Public architecture](docs/architecture.md)
- [Growth](docs/growth.md)
- [Credits and revisions](docs/credits-and-revisions.md)
- [Video analysis and evidence](docs/video-analysis.md)
- [Engineering and intelligence ecosystem](docs/engineering-and-intelligence.md)
- [Safety and quality](docs/safety-and-quality.md)
- [FAQ](docs/faq.md)
- [実績・検証結果](docs/track-record.md)
- [Approved output policy](examples/sample-output.md)
- [Media inventory and scan note](media/README.md)
- [Security policy](SECURITY.md)
- [Repository notice](NOTICE.md)

## Repository scope

This repository is for product documentation and technical showcase materials. Production source code, credentials, customer data, private logs, internal prompts, and detailed recovery procedures are intentionally excluded.

## Publication scope

The public release of this documentation is built from an audited snapshot containing only files intended for public distribution. Internal review artifacts, non-public control files, credentials, customer data, private logs, and privileged implementation details are excluded from the public release history.

## 2026-12-02 短尺3モードの本番実績

2026年12月1日〜2日の短尺3モード本番確認：運営が作成した同一60秒・640×360の英語ナレーションMP4を、認証済みの通常PC Web画面から標準字幕配置・投稿先未定で制作しました。受付から完成動画の納品まで、Original Voiceは106.52秒、選択言語字幕（日本語）は30.60秒、2言語同時字幕（韓国語＋日本語）は27.59秒でした。各1 Credit。全3本の納品・ダウンロード・ライブラリ保存・精算と日本語投稿文を確認しました。運営による1素材の個別実績であり、一般利用者全体の平均・成功率・第三者評価・所要時間保証ではありません。

標準配置の短尺翻訳動画では、生成済み字幕の再利用により重複処理を削減し、元の情報を保つ範囲で字幕と投稿文の言語品質を改善しました。一部の一時的な処理障害に対する自動再試行・成功済み工程の再利用も本番に反映しています。障害からの再開・納品は隔離環境で確認したもので、本番で自然に発生した障害からの回復実績は未確認です。全素材での成功、完全な翻訳精度、すべての障害からの回復を保証するものではありません。
