# FAQ

2027年1月2日：確定済みの独立キャラクターシートを、同じログイン所有者の既定（または唯一の）X投稿先の本文・自己リプライ生成に接続しました。口調・絵文字・指定語尾を反映し、絵文字数・固定語尾を品質確認します。他の投稿先には混在させません。短い動画は根拠量に応じた原稿とし、長文のための水増しは行いません。

January 2, 2027 JST: confirmed independent character sheets are now connected to main and self-reply draft generation for the authenticated owner's default (or sole) X destination. Tone, emoji preference and configured endings are applied; emoji count and fixed endings are checked. Other destinations retain their own settings. Draft length follows source evidence rather than padding short videos.

隔離回帰・本番設定と配備ソースの読戻しで独立した3設定の接続を確認。今回の変更後の新規実生成、長尺動画の長文品質および成果学習は今後の実運用で確認します。

Isolated regression and live configuration/source readback confirmed the three separate bindings; no new paid video generation was run for this change. Long-source draft quality and routine-use outcome learning remain under evaluation.

## v0.1.4｜投稿先別の投稿文・成長学習 / Personalized post copy and Growth

**X投稿文は投稿先ごとに変えられますか？** はい。対応するX投稿先のキャラクターや文体などの設定、無料／長文投稿可能の契約区分をもとに準備します。契約区分は利用者が選択し、投稿先ごとに記憶します。Xの契約を自動取得するものではありません。対応する本文・自己リプライは個別にコピーできます。自動投稿は行いません。

**修正や成果を次回に活かせますか？** 修正・成果を次回改善へつなぐ投稿先別の経路を本番接続済み。実運用での成果改善は検証中。 字幕修正・原稿編集と、実公開文・取得できた結果を区別します。十分な同条件データがなければ判断を保留します。

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation. [More about Growth](growth.md).

## v0.1.4｜新料金の対象は？

2026年12月31日の販売切り替え以降の新規申込が対象です。既存契約と付与済みの残高は変わりません。[料金を確認する](https://frameprime.app/?fp_view=pricing)

## v0.1.3｜マイ辞書と字幕の保存

**動画ごとに違う辞書を使えますか？**

はい。動画を作成する前にマイ辞書を1つ選んでください。次の動画では選択がリセットされます。辞書を使っても誤認識が残る場合があり、翻訳先の表記は保証されません。

**字幕だけを保存できますか？**

対応する完成動画や出力済みの修正版から、字幕の文章と表示時刻を保存できます。動画編集ソフトにはSRT、Web動画にはWebVTT（画面ではVTT）が使えます。Dual Captionsは2言語一括・言語別に対応。再生成や追加のCreditは不要です。無料翻訳Previewは対象外です。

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


**2026年12月7日 現行提供範囲：** 標準配置MP4ファイル入力は最大4GB・270分、完成/修正版5GB。最大270分55 Credits（2026年12月6日からの新規予約）。素材・混雑状況・翻訳の利用枠により制作できない場合があります。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。


**現行製品Version：v0.1.4（2027-01-01）。** 動画生成は最大270分・4GBまで（標準配置のMP4ファイル入力）。同一の33分24秒の素材によるOriginal Voice本番検証で、総処理時間18分00秒→13分52秒（約23％短縮）を確認しました。同一入力素材を使用した個別事例です。新規AI生成のため字幕数は異なり、全素材・全モードの処理時間を保証するものではありません。33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品および各16 Creditsの精算を確認済みです。2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。無料翻訳プレビュー・焼き込み字幕回避は2分以内です。

**v0.0.3の改善：** 動画生成の安定性、字幕の品質検査、描画停止時の回復、異なるFPSの素材への対応を改善しました。同一元動画の本番検証で映像比較誤差約86%低下、画像CTA付き生成と字幕修正・追加0 Creditsを確認（生成条件差あり。全体の失敗率や速度の改善率ではありません）。v0.0.2のStudio・Credit改善とv0.0.1初回公開は履歴として保持します。翻訳字幕の機能案内は本アップデートと分けて扱います。

**現在の利用案内：新規登録特典10 Credits／標準配置のMP4ファイル入力は最大270分・4GBまで。** FramePrimeは、動画の取り込みからAI編集・字幕・SNS投稿文の準備までを専用画面で進められるWebサービス（AI動画制作OS）です。

## 現行OSの更新（2026-11-28）

完成動画・修正版の保存上限は1ファイル5GB（標準MP4入力4GB）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

7分32秒・1080pから2時間9分6秒・360pまで、選択言語字幕・2言語同時字幕の個別本番納品を確認しています。 詳しい所要時間・消費Credits・未確認範囲は[実績・検証結果](track-record.md)をご参照ください。

選択言語字幕は日本語・English・韓国語に対応。有料2言語同時字幕は英語＋韓国語、英語＋日本語（既定）、韓国語＋日本語の3組（上段＋下段）です。上段は黄色、下段は白色の標準表示で、原音は維持されます。選択した組に原語が含まれない場合は両方を翻訳します。原語と翻訳を一緒に確認できる無料Previewは、2分以内・400MB以下のMP4直接アップロードまたは対応するX動画URLが対象です。認証済み利用者は1日1回、0 Creditsで利用できます。素材や取得条件により利用できない場合があります。

2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。

同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。

現行の月額980円・1,480円は保存10作品・固定3枠・シート1枠です。年払いの各枠は対応する月額プランと同じです。ライブラリは通常・買い切り・既存の旧月額契約・月額2,900/5,800円が30作品、有効な支払済み期間の月額9,800/19,800円が50作品。固定作品枠は通常/既存の旧月額契約が5、有効な支払済み期間の月額2,900/5,800円が10、月額9,800/19,800円が20。Character Sheet枠は通常1、既存の旧月額契約と月額2,900/5,800円は5、月額9,800/19,800円は10。通常の上限到達時は新規動画の正常納品後に古い未固定作品を整理します。固定・編集中の作品を保護し、生成失敗時は旧作品を削除しません。既存の大量超過やプラン変更時には確認が必要な場合があります。

**作品の保存期限**　2026年12月31日7時29分39秒（日本時間）以降に制作を開始した作品は、初回納品から最長31日（744時間）保存されます。固定や修正・再出力で期限は延びません。件数上限による整理で、期限より先に未固定作品が削除される場合があります。必要な動画は早めにダウンロードしてください。切替前の作品には、この31日の期限は適用されません。

共通用語辞書の文脈に応じた表記補正、生成中の対象動画の予約Credit表示、長時間編集時の動画アクセスURL更新、ダークモードの文字・料金カード・案内画面の改善を本番適用済みです。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。共通用語辞書・生成中予約表示の最新版新規生成E2Eと本番の実時間経過URL更新は未確認です。

個別の自社本番検証であり、一般顧客・第三者による利用実績や全素材の成功率ではありません。

## はじめての方へ — よくある11の質問

### 1. FramePrimeとは何ですか？

動画を入れると字幕入りの完成動画とSNS投稿文がそろうAI動画制作OS（Webサービス）です。難しい編集操作もプロンプトも要りません。手元の動画か対応するX動画URLから始めます。仕上がりを確認してご自身でSNSへ投稿します。

### 2. CapCutやVrewとは何が違いますか？

使いみちが違います。CapCutやVrewは自分の手で細かく作り込める動画編集ソフトです。自動字幕などのAI機能も備えています。FramePrimeでは動画を入れたあとの字幕づくりと投稿準備をAIがまとめて進めます。作り込みたい一本は編集ソフトで。早く出したい一本はFramePrimeで。使い分けや併用ができます。他社製品の機能や料金は各社の公式情報をご確認ください。[比較表](../README.md#一般的な動画編集ソフト汎用aiとの違い)

### 3. ChatGPTやClaudeを直接使う場合とは何が違いますか？

進め方が違います。ChatGPTやClaudeなどの汎用AIは字幕文や投稿文を書くのが得意です。ツールやコードを組み合わせれば動画の加工もできます。FramePrimeは取り込み・生成・確認・対応する修正・投稿準備までを1つの専用画面にまとめています。指示文やツールの組み合わせを自分で考える必要がありません。優劣ではなく任せ方の違いです。

### 4. 動画編集の知識やプロンプトは必要ですか？

要りません。動画を選び字幕モードと投稿先を選んで生成を始めるだけです。仕上がりの確認はご自身で行い直したいところは簡易版かPC専用Studioで直せます。

### 5. どのようなユーザーに向いていますか？

- 編集は初めてでまず1本を字幕つきで仕上げたい方
- 話す動画をSNSへ続けて出したい方
- 編集より撮ることや話すことに時間を使いたい方
- 日本語・English・韓国語の翻訳字幕や2言語字幕を付けたい方
- プロンプトやAIツールの組み合わせを考えたくない方

### 6. どのような用途には向いていませんか？

- カット割り・BGM・エフェクトなどを自分で細かく作り込む編集（一般用途の動画編集ソフトの代わりを目指すものではありません）
- SNSへの自動投稿・投稿代行
- YouTube・TikTok・InstagramのURLからの直接取り込み（動画ファイルのアップロードをご利用ください）
- 270分または入力4GBを超える動画
- スマートフォンだけでの細かな編集（StudioはPC専用です）
- 利用する権利のない動画の加工

### 7. 無料でどこまで利用できますか？

本人確認済みの新規登録で10 Creditsを受け取れます。入力2分以内の動画は1本1 Creditなので10本分です。完成後の対応する修正・再書き出しと動画と一緒に作るSNS投稿文は追加0 Credits。翻訳字幕は2分まで無料プレビュー（0 Credit）で確かめられます。新規登録特典・現行新プランのCreditに有効期限はありません。既存の旧月額契約は別です。登録にはメール認証が必要です。すべての素材での制作成功を保証するものではありません。

### 8. 完成動画の修正に追加料金は必要ですか？

対応する修正・再書き出しは追加0 Creditsです。Creditを使うのは新しく動画を生成するときだけです。2026年11月23日に字幕1か所を修正して再書き出しとダウンロードを行い追加消費0を本番で確認しています（字幕修正の例です。すべての編集種類・端末を確認したものではありません）。

### 9. SNSへの自動投稿はできますか？

できません。FramePrimeが用意するのは投稿用の動画と文章までで投稿はご自身の手で行います。SNSのログイン情報をお預かりすることもありません。

### 10. 投稿後の改善機能とは何ですか？

投稿した結果を記録して振り返り次の動画で変える点を整理する機能（Growth）です。いま使える範囲は限られています。

- **提供中：** 投稿の記録と取得できた数値の確認。数値の自動取得はXの一部（対応する期間）に限られます。取得できなかった数値を0として扱うことはありません。
- **契約プランのAI動画評価：** 月額2,900円以上または年額29,000円以上の現行プランの有効な契約者は、初回に個別通知へ同意して自動評価をONにすると、納品された作品の元動画冒頭3秒のAI評価・改善提案を追加Credit消費なしで利用できます。通常の字幕制作・翻訳とは独立した機能です。既存980円月額・買い切り・単発β体験は対象外です。 対象月額契約者による初回同意・制作・自動評価・結果受領までの一連の実利用は未確認です。AI評価による再生数や投稿成果の改善は保証されません。 https://frameprime.app/legal/fp-hook-ai-notice-v1
- **開発中：** 修正した内容や投稿結果を学び次の制作へ反映する仕組み。提供時期は未定です。

公開できる利用者の改善実績はまだありません。再生数などの成果を保証する機能ではありません。確認できた実績と未確認の項目は[実績・検証結果](track-record.md)にまとめています。

### 初回ログイン時の確認

初回のメール認証（OTP）が成功してログインした後、Home上の一画面で利用条件と外部AI処理を確認します。チェックは2個（利用規約・素材の利用条件への同意とプライバシーポリシーの確認は必須、通常動画制作・有料翻訳字幕制作・無料翻訳Previewの外部AI処理への同意は任意）で、詳細は5つのリンクから確認できます。認証前には表示せず、同意済みであれば制作・無料Previewの開始時に再同意ポップアップは表示しません。AI処理に同意しない場合は該当機能を利用できません。退会手続きや月額AI動画評価の個別同意は別管理です。

After the first successful email verification (OTP) and sign-in, a single consent dialog on Home presents two checkboxes: required acceptance of the terms and source-material conditions and acknowledgment of the privacy policy; and optional consent to external AI processing for standard video creation, paid translated-caption creation and free translation Preview. Five links provide the detailed notices. No consent dialog appears before authentication or repeats when starting creation or free Preview after consent. Declining AI processing leaves the relevant features unavailable. Account closure and separate consent for monthly AI video evaluation remain separate.

### 11. 退会時・データ削除の確認

退会前に必要な動画を保存してください。月額契約中の方は、先に[月額プランを解約](#cancel-monthly-plan)してください。解約だけでアカウントが削除されることはありません。ログイン後、マイページの「サポート」で注意事項と残Creditを確認し、消去に同意して「アカウントを削除する」を押すと消去処理が始まります。退会理由の回答は任意です。ログイン時のメール認証は従来どおりで、退会専用の追加認証コードは不要です。消去完了まで時間がかかる場合があります。退会後は残Creditを利用できず、自己都合退会時の未使用Creditは原則返金されません。必要な金融・法務記録の保全、外部サービス・バックアップの取り扱いは別条件です。詳細は[公式制作ガイドの退会案内](https://frameprime.app/features/guide/)と利用規約等をご確認ください。

退会理由は任意で、「その他」には最大500文字の任意自由記述欄があります。退会確定直後には受付画面へ移動し、受付と実際の削除完了を区別します。確認リンクを保存すれば、ブラウザを閉じても後からログインなしで進捗を確認できます。画面上の三段階（退会受付、アカウント・データ削除、退会完了）は実際の処理状況を示し、表示中は15秒ごとに確認し、手動確認時には応答と最終確認時刻を表示します。完了メールは送信しません。実削除完了時に未使用Creditは失効し、発行・利用・失効の台帳は必要な記録として保持されます。

Giving a closure reason is optional; Other provides an optional free-text field of up to 500 characters. Confirmation opens a receipt/status page immediately, distinguishing receipt from actual deletion completion. Save the confidential status link to check progress later without signing in, even after closing the browser. The page shows three actual stages (request received, account and data deletion, closure complete), checks every 15 seconds while open, and displays feedback and the last check time for manual refresh. No completion email is sent. Unused Credits expire when deletion actually completes; issuance, usage and expiry records are retained as required.

2026年11月30日、運営管理下の検証用アカウントを対象に、本番環境で認証アカウント・セッション・制作データ・保存ファイルの削除と、対象外アカウントの保持を確認しました。一般利用者本人による退会申請から削除までの通し実績や、外部事業者・バックアップを含む完全消去の実証ではありません。

2026年12月15日には運営者が専用テスト口座で通常の本人認証・登録特典10C・セルフサービス退会から自然な削除完了までを本番確認し、認証口座とセッションの消去、未使用10Cの失効と台帳保持を読戻しました。初回Home同意・退会受付・確認画面の更新表示も、別の運営者テストで確認済みです。これらは個別の運営者試験であり、第三者顧客全体の実績や外部事業者・バックアップを含む完全消去の実証ではありません。

On December 15, 2026, an operator-run production test through regular authentication and self-service closure confirmed the signup grant of 10 Credits, actual timed deletion completion, removal of the authentication account and sessions, expiration of all 10 unused Credits and retention of the Credit ledger. A separate operator test confirmed the initial Home consent, closure receipt and status refresh UI. These individual tests are not third-party customer outcomes or proof of erasure across external providers and backups.

<a id="recovery-records"></a>
### 作品を削除したり退会したりすると、何が残りますか？

削除した作品や退会済みのアカウントが、古いバックアップから再び表示されるのを防ぐため、復旧時に照合する記録を別に保管します。この記録には照合用のハッシュ値を使い、動画本体やメールアドレスは含めません。

退会や識別子の切離しに関する照合記録は、古いデータを復元できるコピーがすべて失効し、保全の必要がなく、照合が済んだ時点で消去対象とします。条件を満たさない間は、引き続き保管の必要性を見直します。ライブラリの動画や会計・法務記録には、それぞれの保存条件が適用されます。

退会時には、保全などが必要な場合を除き、対象のX動画取得記録と紹介履歴のない未使用コードからアカウントとの紐付けを外します。必要な原価記録とコードの再利用を防ぐ情報は残します。Xの取得結果が未確定で、受付期限から60日を超え、素材や制作処理との関連がない記録は、保全や精算などの条件を確認して整理します。

### Welcomeメールは登録すると届きますか？

ログインや登録だけで、任意のWelcomeメールの送信待ちにアドレスを登録することはありません。お客様が個別に同意した場合にだけ登録します。ログイン用の認証メールは別に扱います。

### What records remain after project deletion or account closure?

To help keep deleted projects and closed accounts from reappearing when an older backup is restored, FramePrime keeps a separate set of hashes for recovery checks. These records contain no videos or email addresses.

A record of account closure or identifier removal becomes eligible for deletion once all copies that could bring the old data back have expired, no hold applies and verification is complete. Until then, we review whether it is still needed. Library videos and required financial and legal records have their own retention rules.

When an account closes, we unlink eligible X video import records and unused referral codes with no associated claims from that account, subject to holds and other exceptions. We retain necessary cost records and information to prevent code reuse. Unresolved X imports may be cleared more than 60 days after their submission deadline if no media or production job is linked and checks for holds, settlement and other restrictions pass.

### Does signing up trigger a welcome email?

Signing in or creating an account does not queue a welcome email. We add your address to the welcome email queue only if you opt in separately. Sign-in verification emails are handled independently.

[プライバシーポリシー / Privacy policy](https://frameprime.app/legal/privacy)

<a id="api-data-handling"></a>
### 制作に使ったデータはAIの学習に使われますか？ いつ消えますか？

FramePrimeが動画制作に使うOpenAIとAnthropicの商用APIでは、通常の入力と出力は既定で基盤モデルの学習に使われません。FramePrimeはOpenAIへの任意のデータ共有を無効にしています。OpenAIは一部の利用者について、不正利用を防ぐためにデータを安全性分類器の学習や評価に使う場合があります。Anthropicに明示的に送ったフィードバックには、学習利用を含む別の条件が適用されます。

FramePrimeは通常制作と翻訳で、OpenAIのResponses APIの応答を後から呼び出せる形で保存しないよう指定しています。不正利用の監視ログやAnthropicのAPI入出力には、それぞれの保持条件が適用されます。安全対策や法令対応で保存が長引く場合があり、すべてのデータが処理直後に消えるわけではありません。

### Do AI providers train on my data? When is it deleted?

FramePrime uses commercial APIs from OpenAI and Anthropic for video production. By default, neither provider trains foundation models on ordinary API inputs or outputs. FramePrime has disabled optional data sharing with OpenAI. For some customers, OpenAI may use API content to train safety classifiers and evaluate safeguards against abuse. Feedback explicitly submitted to Anthropic is subject to separate terms and may be used for training.

For video production and translation, FramePrime configures the OpenAI Responses API to avoid saving responses for later retrieval. Separate retention rules apply to abuse monitoring logs and to Anthropic API inputs and outputs. Safety or legal requirements can extend retention, so some data may remain after processing.

[国外提供について / International transfers](https://frameprime.app/legal/foreign-transfer) · [プライバシーポリシー / Privacy policy](https://frameprime.app/legal/privacy) · [確認範囲 / Scope of review](track-record.md#api-data-review)

## Xで見つけた動画をURLから取り込めますか？

**はい。対応するX動画URL取り込みは2026年11月24日に復旧し、ログイン済みユーザーが利用できます。** 権利保有素材で52秒の動画納品と1 Credit精算を本番確認し、投稿文修正後の完成動画と投稿文表示もOwnerが確認しました。動画ファイルのアップロードも利用できます。取り込みには投稿先選択などの操作が必要で、すべての投稿URLを必ず取得できるわけではありません。**ご自身が権利を持つ動画や利用許諾のある素材を使用してください。** Xの動画が公開されているだけでは、翻案・再配布の許可にはなりません。

## どの動画URLでも使えますか？

対応するX動画URLが対象です。非公開投稿、削除済み投稿、取得制限のある動画などは取得を保証できません。YouTube・TikTokの直接URL取得は現在対象外です。動画ファイルのアップロードをご利用ください。Instagram URL取り込みは非対応です。第三者の動画は、公開されているだけで編集・転載・再配布を自由に行えるものではありません。

## URLを貼り付けるだけで完成しますか？

対応するX動画URLを入力できますが、URL入力後にも投稿先など必要な項目を選び、生成を開始して完成物を確認する操作が必要です。URLコピーだけで全工程が完了するサービスではありません。手元の動画ファイルからも始められます。

## Studioは一般的な動画編集ソフトとどう違いますか？

Studioは、AIで制作・納品した動画の必要な部分をPCで仕上げる画面です。字幕・タイトル・サムネイル・CTA・カットなどの対応範囲を調整し、完成後の対応する修正・再書き出しは追加0 Creditsです。Premiere ProやCapCut等の全機能を置き換えるものではなく、AIによる制作から修正、SNS投稿準備までをつなげることを重視します。実際に確認できた修正経路は2026年11月23日の字幕1か所の修正・再書き出し・ダウンロードです。[Studioの詳細](studio.md)

## Claudeなどで動画編集できるのに、FramePrimeを使う理由は？

汎用AIにも、外部ツールやコードを組み合わせて動画編集を進める方法があります。FramePrimeは、**動画入力・設定・字幕や編集・完成物の確認・投稿準備を専用GUIにまとめること**を重視し、編集指示や複数ツールの連携をユーザーが組み立てる手間を減らす設計です。対応する作業・出力の範囲で比較してください。Claudeの外部ツール連携は[Anthropic公式ドキュメント](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)でも説明されています。

## 海外動画を日本語字幕付きで視聴できますか？

**選択言語字幕・2言語同時字幕を提供しています。** 翻訳先は日本語・English・韓国語です。Original Voiceは元の音声言語を保って字幕を作ります。X動画URL取り込みと翻訳は別機能で、翻訳する場合は対応する字幕モードを選択します。

## FramePrimeは動画生成AIそのものですか？

FramePrimeは、動画の取り込みからAI編集・字幕・SNS投稿文の準備までを専用画面で進められるWebサービス（AI動画制作OS）です。単一の生成モデルの名称ではありません。現在の制作入口は動画アップロードまたは対応するX動画URLです。字幕・Title・Thumbnail・CTA・Cutなどの対応する編集範囲を案内しています。X動画URL取り込みは2026年11月24日に復旧しました。

## 実際の字幕あり・字幕なし動画を比較できますか？

はい。[Original VoiceのBefore／After画像](../media/ui/frameprime_original_voice_avatar6_before_after_20261122.png)で、同じ約18秒の字幕なし元動画と、FramePrimeで字幕を追加した完成動画を比較できます。実際の動画プレイヤーは[公式サイト](https://frameprime.app/)にあります。SNSへ投稿する操作は利用者本人が行います。

## 動画を入れると何ができあがりますか？

対応する制作フローでは、AIによる字幕や編集の支援を受け、完成動画を確認できます。投稿に備えてキャプション案・ハッシュタグ・投稿前チェックリストも確認できます。完成内容は使用する機能や動画素材によって異なり、すべての機能が自動で適用されるとは限りません。公開状態と確認済みの範囲は、このFAQの「現在どこまで利用・検証されていますか？」を参照してください。

## 手持ち動画に字幕・テロップを入れられますか？

対応する制作フローで、アップロードした動画へのAI字幕・テロップづくりを支援します。**Original Voiceは元の音声言語に沿った字幕を生成し、翻訳はしません。** 日本語音声の字幕づくりと、外国語音声を日本語へ翻訳する機能は別です。完成内容を確認し、対応する修正はPC専用Studioで行えます。

## 動画編集者を探したり外注したりする代わりになりますか？

SNS用の動画制作にかかる作業を減らしたい場合、AIソフトウェアの選択肢として検討できます。ただしFramePrimeは**人間の動画編集者を紹介・手配・マッチングするサービスではありません**。高度な手作業の編集や、納品責任まで含めた人的な外注を置き換えると保証するものでもありません。

## 検索結果に出る古いFramePrime βサイトの料金やCreditは現在も正しいですか？

いいえ。旧βサイト `posting-prep-os.sbg-aibuilds.com` について検索エンジンが保持している旧料金・登録特典・有効期限・「投稿準備パッケージ単位」のCredit説明は**現在の正式仕様ではありません**。現行の公式URLは https://frameprime.app/ です。最新の整数Credit料金・登録特典・期限・消費条件は[Credits and revisions](credits-and-revisions.md)とこのFAQの下段を参照してください。FramePrime v0.0.1は**2026年11月22日11:22 JSTにXで正式ローンチ告知済み**です。ただし全動画フロー・全条件での納品保証は意味しません。


## 現在どこまで利用・検証されていますか？

FramePrime v0.0.1は2026年11月22日11:22 JSTにXで正式ローンチしたとOwnerが確認しています。新規登録・国内メールOTP・Welcomeメール実受信、Stripe Liveの3,000円買い切りによる30 Credits付与、紹介双方各4 Creditsの本番実証があります。**2026年11月21日夜の本番記録では、動画2本の納品と合計2 Creditsの精算も確認されています。** いずれも個別の素材・アカウント・条件での実績です。

**2026年11月23日、制作履歴のない登録済みアカウントで、購入なしの初回動画制作→字幕入り動画の納品・ダウンロード→1 Credit精算を本番確認しました。** 登録はこの制作確認より前に完了しており、消費したのは紹介Creditsです。同じ操作回での新規登録からの通し確認、登録特典Creditsの消費確認、新しい購入Creditsを使う確認とは区別します。

**2026年11月23日〜24日には登録特典10 Creditsを受け取った本人確認済みの同一アカウントで登録特典から計5 Creditsを消費し5本の納品と各1 Creditの精算を確認しました。** 1アカウントの記録で5人の実績ではありません。同じ操作回での新規登録からの通し確認や、全素材での成功率を示すものではありません。

上記の初回制作を確認した時点では、完成直後の残高が自動更新されず、マイページの**「残高・履歴を更新」**で台帳との一致を確認しました。その後、残高表示の修正を反映し、**同日の追加制作1件では、納品・1 Credit精算後の残高が、手動更新・ページ再読込み・再ログインなしで自動反映されることを確認しました。**

同日、PCの**「字幕・動画を修正」**から字幕1か所を保存し、修正版の再書き出し・ダウンロードと**追加0 Credits**を確認しました。この11月23日の検証では元の納品動画が保持されました。現在は上記の最新版置換方式です。これらは個別の素材・条件での実績で、全素材の字幕品質・制作成功や、すべての編集機能・端末での動作を保証しません。

**新料金での購入→新しい購入Creditsを使った新規動画納品→精算を一続きに確認するE2Eは未確認です。** 上記の個別動画の納品・精算実績とは区別します。月額各商品の実購入も別に残っています。X URL取得は2026年11月24日に復旧し、一般ユーザーで納品・1 Credit精算を本番確認しました。利用条件は公式サイトをご確認ください。翻訳字幕の対応範囲は公式画面で案内し、Google Geminiによる元動画冒頭3秒の評価は、対象月額契約者が個別同意してONにした場合に限り提供します。旧全尺分析・通常字幕制作・翻訳へのGemini利用の再開を意味しません。

## 投稿まで全部自動化されますか？

現在、SNSへの自動投稿・投稿代行は提供していません。FramePrimeで投稿用の動画や文章を準備し、SNSへの実際の投稿操作は利用者本人が行います。

## Growthの数値はAIの予測ですか？

実測KPIと動画分析は分離して扱います。取得できたKPIは実測Evidenceとして扱い、動画分析による原因候補・改善候補と混同しません。

## 取得できなかったKPIは0になりますか？

原則として0へ置換しません。未取得、非対応、権限不足などを区別することを重視します。


## 現在、何分までの動画を案内していますか？

**標準配置のMP4ファイル入力は最大270分・4GBまでです。** 33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品および各16 Creditsの精算を確認済みです。2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。無料翻訳プレビュー・焼き込み字幕回避は2分以内です。最新の利用条件は公式画面でご確認ください。

## SNS投稿文やハッシュタグを作るとCreditsを消費しますか？

**動画生成時に付随するSNS投稿文・ハッシュタグの準備は追加0 Creditsです。** 投稿文を作成する・しないによって動画制作の消費Creditsは変わりません。入力動画2分以内の新規動画制作は1 Creditです。**既納品動画に紐づく原稿のみの再生成経路は個別本番試験で追加0 Creditsを確認済み。独立したテキスト作成サービスではありません。** 旧β版の「投稿準備パッケージ単位で1 Credit」は現行仕様ではありません。過去の投稿準備履歴は閲覧できます。

## 動画1本に何Creditsかかりますか？（Original Voice）

**標準配置のMP4ファイル入力は最大270分・4GBまでです。料金は入力実尺2分以内なら1 Creditです。** 料金契約上の計算は、2分超〜8分なら2 Credits、8分超〜12分なら4 Credits。8分超〜36分は8分を超えた部分を4分ごとに切り上げて2 Credits追加、36分超は16 Creditsに36分を超えた部分を6分ごとに切り上げて1 Credit追加（32分=14 Credits、36分=16 Credits、最大270分=55 Credits）。**完成後の動画尺ではなく、入力動画の実際の長さ**が基準です。現行の買い切りでは1 Creditあたり約15.38〜16.67円です。表示・内部台帳とも整数Creditに統一します。**この料金体系は2026年12月6日から新規予約に適用されます。** 長尺の数字は料金の計算例であり、その長さの動画を制作・納品できることの保証ではありません。 通常のsystem terminal failureはreservationが解放され、net 0 user creditsです。

## Creditの購入方式は？

### 2026年12月31日以降の新規購入

2026年12月31日の販売切替以降の新規申込は、月額6種・年払い6種・買い切り4種です。すべて税込。既存契約と付与済み残高は維持されます。[公式料金](https://frameprime.app/?fp_view=pricing)・[購入条件](https://frameprime.app/legal/tokushoho#purchase-terms)

| 月額 | 年払い | 毎月付与 | 年間合計 |
| --- | --- | --- | --- |
| 980円 | 9,800円 | 70C | 840C |
| 1,480円 | 14,800円 | 115C | 1,380C |
| 2,900円 | 29,000円 | 250C | 3,000C |
| 5,800円 | 58,000円 | 550C | 6,600C |
| 9,800円 | 98,000円 | 950C | 11,400C |
| 19,800円 | 198,000円 | 1,980C | 23,760C |

| 買い切り | 付与数 |
| --- | --- |
| 1,000円 | 60C |
| 3,000円 | 185C |
| 6,000円 | 380C |
| 10,000円 | 650C |

年払いは月額10か月分を一括決済し、毎月1回、計12回に分けてCreditsを付与します。毎年自動更新され、更新日前日までに「契約を管理」で次回の更新を停止できます。買い切りは購入時に一括付与し、自動更新はありません。

- 新規登録特典は本人確認・規約同意後に10 Credits。2027年1月1日からは重複確認や予算枠により付与が保留される場合があります。
- 紹介特典は条件を満たす初回購入で双方に各4 Credits。月額2,900円以上、年額29,000円以上、買い切り3,000円以上が対象です。
- 現行商品の未使用Creditsは期限なしで繰り越せます。買い切りβ体験（980円・20 Credits）は販売終了。旧Founder β（月額980円）は新規受付終了。既存の旧契約は1請求期間に20 Creditsを付与し、次回請求期間開始時に失効します。現行の月額980円は毎月70 Creditsです。

[料金と修正条件の詳細](credits-and-revisions.md)。2026年11月22日に確認した3,000円で30 Creditsの購入実績は当時の条件です。

<a id="cancel-monthly-plan"></a>

## 月額プランはどこで解約できますか？

ログイン後、マイページの「クレジット / プラン」を開き、「契約を管理」から手続きできます。次回更新日の前日までに解約すると、次の更新から請求されません。解約後も期間の終わりまで特典を使えます。付与済みの Credit は有効期限なしで残ります。原則として日割りの返金はありません（法令に定めがある場合や、運営者の責任による場合を除く）。既存の旧月額契約（980円／月）の Credit は別条件です。月額の解約だけでは、アカウントは削除されません。

## How do I cancel a monthly plan?

Sign in, open "クレジット / プラン" (Credits / Plan) in My Page, then select "契約を管理" (Manage subscription). Cancel by the day before your next renewal date to avoid the next charge. Plan benefits continue until the end of the current period, and Credits already granted do not expire. Partial-period refunds are generally not available, except where required by law or where the operator is responsible. Credits under the legacy JPY 980/month contract follow separate terms. Canceling a plan does not delete your account.

## 完成後の修正でもcreditを消費しますか？

対応する完成後の修正・再書き出し（Revision Render）は**追加0 Creditsという料金契約**です。新規生成とは区別します。あらゆる編集や新規再生成を無制限に無料とする意味ではありません。2026年11月23日には、認証済み利用者がPCの「字幕・動画を修正」から字幕1か所を保存し、修正版を再書き出し・ダウンロードして、追加Credit消費0を確認しました。これは字幕修正1例の実績で、すべての編集種類・端末を検証したものではありません。

## Geminiが動画そのものを作っていますか？

Geminiの役割は、希望する利用者に納品後の評価と改善案を返すことです。通常の字幕作成や翻訳には使いません。評価結果によって納品済みの動画が書き換わることもありません。

## 3秒HookはGeminiが決めていますか？

完成動画の画面変化などは、映像の構造をもとに測ります。Geminiは納品後に元動画の冒頭を評価するため、完成動画の構成や字幕を決めることはありません。

## Geminiでは何を分析しますか？

評価の対象は、正常に納品された作品の**元動画の冒頭3秒**です。月額2,900円以上または年額29,000円以上の現行プランのいずれかを契約中の方が、[AI動画評価の個別追加通知](https://frameprime.app/legal/fp-hook-ai-notice-v1)に同意して自動評価をONにすると、追加のCredit消費なしで利用できます。旧月額980円プラン、買い切り、単発のβ体験は対象外です。

動画全編の分析は提供していません。対象の契約者が同意から評価結果の受け取りまでを完了した実例は未確認です。評価や提案による再生数の増加は保証されません。

## FramePrimeではどのような動画制作技術を利用していますか？

動画の生成と字幕・描画品質の検査を組み合わせています。HyperFramesは一部の動画描画経路で活用しています。すべての制作機能が同じ外部技術に依存するという意味ではありません。

## FramePrimeのEvidence-firstとは何ですか？

AIが書いた説明文そのものを事実の正本にせず、動画identity、時間範囲、観測Feature、観測KPI、source/provenanceへ戻れるEvidenceを優先する考え方です。

## Private Learningとは何ですか？

Global cross-user learningより先に、本人の過去動画・本人の実測KPI・本人の構造EvidenceからPersonal Baselineを作る方向です。Global corpus / vector / KG / cross-user learningは別Gateです。

## 字幕は単に生成するだけですか？

いいえ。FramePrimeは**coverage completeness**と**collision avoidance**を別の品質問題として扱います。また、source audio/transcriptの根拠が不足・曖昧な場合は、unsupported subtitleを創作で埋めるよりfail-closedを優先します。

## 品質評価だけで動画が変更されることはありますか？

品質評価と動画制作は別の役割です。評価結果だけで利用者の動画や利用条件が変更される設計ではありません。

## MCPでFramePrimeを使えますか？

現時点ではProduction機能ではありません。Canonical architecture directionは **Dual Surface / Single Core** で、将来のMCP / Agent InterfaceもGUIと同じFramePrime Core、credit semantics、safety、ownership rulesへ収束させる方針です。

## Studioはスマホでも使えますか？

現在のStudioは **PC専用** です。スマートフォンでは別の簡易字幕修正画面を利用できます。PC専用Studio全体をスマートフォンで使えるという意味ではありません。

## Studioでは何ができますか？

Studioは今ある動画を仕上げるSurfaceです。現在の主な編集面は **Title / Thumbnail / Subtitles / CTA / Cut** で、対応するRevision Renderも含みます。一般目的のNLEを目指しているわけではありません。

## Growthは何のためにありますか？

Growthは、投稿後の実測KPI、動画側の構造Evidence、本人の過去投稿との比較から、**何が起きたか / なぜ起きた可能性があるか / 次に何を変えるか**を整理するためのSurfaceです。

## Growthは完成済みですか？

**Growth Core V1はProductionです。ただし全体はACTIVE_EXPANSIONです。** Xのexact-window KPI等のCurrent機能は動作していますが全SNS・全指標・全adapterが完成しているわけではありません。provider/API availabilityに依存しcross-platform coverageは拡張途中です。月額限定の冒頭3秒評価は投稿成果の保証ではなく、比較できるデータが少ない場合は本人の傾向を断定しません。画面イメージの数値は利用者の成果実績ではありません。公開できる利用者の改善事例・集計値はまだありません。修正・成果を次回改善へつなぐ投稿先別の経路を本番接続済み。実運用での成果改善は検証中。 [詳細](growth.md)

## FramePrimeのログイン方式は？

Currentは **passwordless email OTP** です。PWA / Home Screenでは6桁email OTPを使用します。PC browserでは既存のemail verification compatibilityも維持しています。

## なぜFramePrime独自のパスワードを使わないのですか？

Current design rationaleは、FramePrime独自のpassword credentialを増やさず、ユーザーが管理するcredential surfaceを小さくし、PWAでも低摩擦にログインできるようにするためです。これはemail OTPが全てのpassword/MFA設計より強いという意味ではありません。

## remembered emailにOTPやtokenも保存されますか？

いいえ。Remembered Email機能は最後に使ったemail addressを利便性のために保持しますが、**OTPとauth tokenはその機能ではpersistしません**。

## セキュリティ監査は完了していますか？

2026年10月12日に、対象を認証・認可・情報漏洩に限定した正式な事前監査は完了し、closure時点のCritical／Highは0件でした。ただし、これはSecurity Certificationではなく、後続のProduction変更・正式ローンチE2Eの成立を意味しません。

## Productionソースコードは公開されていますか？

いいえ。このRepositoryはDocumentation Showcaseです。Production source、internal prompt、credential、private infrastructure等は対象外です。

## 多言語字幕やNative appはありますか？

選択言語字幕・2言語同時字幕は現行のWeb制作画面で提供しています。Native appは将来の検討対象です。

## セキュリティ問題を見つけた場合は？

公開Issueに詳細を書かず、[SECURITY.md](../SECURITY.md)の連絡方法を利用してください。

## 制作例・操作手順・対応範囲

[公式の制作ガイド](https://frameprime.app/features/guide/)では、公開済み動画のBefore/After、実フレームの字幕部分拡大、使い方、確認済み形式と本番処理時間の個別計測例を確認できます。標準配置のMP4ファイル入力は最大270分・4GBまで。33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品および各16 Creditsの精算を確認済みです。2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。全形式や処理時間を保証するものではありません。

買い切りは1,000円／60 Creditsから（税込、自動更新なし）。入力2分以内の新規制作は1 Credit、対応する修正・再書き出しは追加0 Creditsです。動画制作での外部AIへの送信・保存・提供先の公表する学習利用の扱いは[外国にある第三者への個人データの提供について](https://frameprime.app/legal/foreign-transfer)、個人情報の取り扱いは[プライバシーポリシー](https://frameprime.app/legal/privacy)を参照してください。
