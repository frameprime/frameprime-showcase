# 実績・検証結果

## January 2, 2027 JST — Independent character-sheet binding

2027年1月2日：確定済みの独立キャラクターシートを、同じログイン所有者の既定（または唯一の）X投稿先の本文・自己リプライ生成に接続しました。口調・絵文字・指定語尾を反映し、絵文字数・固定語尾を品質確認します。他の投稿先には混在させません。短い動画は根拠量に応じた原稿とし、長文のための水増しは行いません。

January 2, 2027 JST: confirmed independent character sheets are now connected to main and self-reply draft generation for the authenticated owner's default (or sole) X destination. Tone, emoji preference and configured endings are applied; emoji count and fixed endings are checked. Other destinations retain their own settings. Draft length follows source evidence rather than padding short videos.

隔離回帰・本番設定と配備ソースの読戻しで独立した3設定の接続を確認。今回の変更後の新規実生成、長尺動画の長文品質および成果学習は今後の実運用で確認します。

Isolated regression and live configuration/source readback confirmed the three separate bindings; no new paid video generation was run for this change. Long-source draft quality and routine-use outcome learning remain under evaluation.

## Personalized X post preparation and correction learning — January 1, 2027 JST

FramePrime v0.1.4 deployed destination-specific X post-copy generation, profile and posting-length settings, separate main/self-reply display and copying, confirmed caption and editorial correction learning, and an evidence-linked improvement path for actual publications and supported observation windows.

Individual operator-run production checks confirmed:
- Short 1080p English + Japanese Dual Captions delivery, account-specific main and self-reply drafts, saving and independent copy controls.
- Two English caption corrections and re-export at 0 additional Credits; subsequent targeted repair of the two identified issues without changing unaffected caption timing.
- Draft-only regeneration tied to an existing delivered Dual Captions video across three configured destinations (five drafts), with 0 additional Credits. This describes the verified production path, not a standalone text service or every current UI surface.

Isolated regression and authenticated role readback confirmed owner/destination separation, selective draft repair and preservation of missing versus measured-zero observations. These are limited operator and isolated checks; new video generation for all destinations, routine user text-edit learning and a complete publication-to-24h/72h-to-next-improvement cycle are not independently verified. No customer-growth results or promised uplift are claimed.

2027年1月1日 JST：X投稿先別の設定・キャラクター・文字量、本文と自己リプライの個別生成・保存・コピー、字幕・原稿修正学習、実公開文と取得できた成果を次回改善につなぐ経路を本番接続。運営者による個別本番検証で短尺1080p英日Dual Captions、英語字幕修正2件と再出力0C、既納品動画の3投稿先計5原稿のみの再生成0Cを確認しました。隔離回帰・認証ロールで所有者分離も確認済みです。全投稿先の新規生成、本人の原稿編集・成果から次回改善までの一周および一般顧客の成果向上は未検証です。

[Growth and post preparation](growth.md).

The production UI also restores stage-specific progress information where measurements are available, exposes failure stage and a diagnostic code with Credit-settlement status, and simplifies the completion screen around review, individual draft copy and publication recording. Home and Library use the destination-specific saved drafts. Missing progress measurements are not fabricated; supported caption export capability is distinct from the removed completion-screen shortcut.

生成中は取得できる工程別進捗・経過時間を表示し、失敗時は工程・エラーコード・Credit精算状態を確認できるようにしました。完成画面は確認・投稿文／自己リプライの個別コピー・投稿後の記録に整理し、Home・Libraryでも投稿先別の保存原稿を表示します。未測定の進捗率・残り時間は作りません。完成画面の字幕書き出しショートカット削除と、対応する字幕ファイルの保存機能は区別します。

## Library playback improvements — January 1, 2027 JST

Library playback improvements (January 1, 2027 JST): the Library loads the work list before requesting video media and prioritizes the selected video. If a temporary playback URL expires, the Library can obtain a new URL and restore playback position. In individual operator-run production checks, an existing 4h 29m 59s 1080p video reached its first frame after pressing Play in 2.44 seconds on desktop Chrome, 2.76 seconds at 375 px and 3.05 seconds at 390 px in Chrome responsive mode. A paused seek to 10:00 after natural URL expiry was also confirmed for one existing video at 390 px. These are browser measurements, not physical-phone tests, a general performance guarantee, or video-generation timings. The improvement does not change video quality, generation Credit charges or authentication requirements.

ライブラリの再生改善（2027年1月1日 JST）：作品一覧を動画本体より先に読み込み、選択した動画の再生を優先します。一時的な再生URLの期限が切れた場合は再取得し、再生位置を復元できるようにしました。運営による個別の本番確認では、既存の4時間29分59秒・1080p動画で再生ボタンを押してから最初の映像が表示されるまで、PC Chromeで2.44秒、Chromeのスマホ幅375pxで2.76秒、390pxで3.05秒でした。390pxでは、既存作品1本でURLの自然失効後に一時停止状態から10分地点へのシークも確認しました。スマホ実機での測定、全環境での速度保証、動画生成時間を示すものではありません。画質・生成時のCredit消費条件・認証要件は変更していません。

## 約1時間の英語動画を3種類の字幕で全編納品（2026年12月29日）

同じ59分59秒の英語動画から、発話を英語で追える原語字幕、韓国語で読める翻訳字幕、英語と韓国語を見比べられる二言語字幕の3本を制作しました。3本とも冒頭から最後まで59分59秒のフルHD動画（1920×1080、30fps）として納品しました。

| 字幕モード | 画面に表示する言語 | 受付から納品まで |
| --- | --- | ---: |
| Original Voice | 英語 | 30分59秒 |
| Translated Captions | 韓国語 | 31分26秒 |
| Dual Captions | 英語＋韓国語 | 44分51秒 |

3本とも音声認識から開始しました。別途、同じ素材の認識結果を再利用して英語＋韓国語の二言語版を再生成し、23分55秒で全編を納品しました。

約30分の別素材（29分59秒）でも、原語字幕・英語字幕・英語＋日本語字幕の3本を1080pで納品しました。

運営による本番環境での個別検証です。約1時間の素材は320×240から1080pに拡大して出力しました。記載の時間は実測例で、所要時間や字幕の精度を保証するものではありません。

On December 29, 2026, FramePrime delivered the same 59:59 English video in three 1080p editions. From submission to delivery, English captions took 30:59, Korean captions 31:26, and bilingual English–Korean captions 44:51. A separate bilingual run reused speech recognition results and took 23:55. The source was upscaled from 320×240. These are individual operator tests, with no guarantee of turnaround time or accuracy.

2026年12月27日、FramePrime v0.1.3を本番公開しました。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。対応する完成動画や出力済みの修正版から、字幕の文章と表示時刻を保存できます。動画編集ソフトにはSRT、Web動画にはWebVTT（画面ではVTT）が使えます。Dual Captionsは2言語一括・言語別に対応。再生成や追加のCreditは不要です。無料翻訳Previewは対象外です。

FramePrime v0.1.3 was deployed on December 27, 2026. Administrators manage the shared glossary. Users can add names and technical terms to personal dictionaries and select one for each video. Export caption text and timing from supported finished videos and completed revisions. Use SRT in compatible video editors or WebVTT (shown as VTT) in compatible web players. Dual Captions lets you save both languages together or separately. No regeneration or additional Credits are required. Free translation previews are excluded.

2026年12月15日、FramePrime v0.1.2を本番公開しました。メール認証後の初回利用導線、目的別の同意、無料翻訳Previewと投稿文確認の改善を含みます。同日、運営者による通常認証の短尺MP4実利用で、最新規約・目的別同意、Translated Captions（英語）の生成・納品・再生・ダウンロードと1 Creditの精算を確認しました。失敗した先行試行は0 Credits、投稿文確認は要レビュー表示を確認しました。無料翻訳Previewも同日、運営者による通常認証の本番実利用で、MP4直接アップロード（18.333秒、英語字幕）と対応するX動画URL（11.072秒、日本語字幕）の両方について、翻訳字幕表示・動画再生・各0 Creditsを確認しました。個別の運営者試験であり、全条件や一般利用者の実績を示すものではありません。料金・Credit条件、字幕3モード、標準MP4入力4GB／270分、完成・修正版5GBの上限は維持しています。

初回のメール認証（OTP）が成功してログインした後、Home上の一画面で利用条件と外部AI処理を確認します。チェックは2個（利用規約・素材の利用条件への同意とプライバシーポリシーの確認は必須、通常動画制作・有料翻訳字幕制作・無料翻訳Previewの外部AI処理への同意は任意）で、詳細は5つのリンクから確認できます。認証前には表示せず、同意済みであれば制作・無料Previewの開始時に再同意ポップアップは表示しません。AI処理に同意しない場合は該当機能を利用できません。退会手続きや月額AI動画評価の個別同意は別管理です。

On December 15, 2026, FramePrime v0.1.2 was deployed to production, including improvements to the post-email-verification onboarding flow, purpose-specific consent, free translation Preview and post-copy review. On the same day, an operator-run short MP4 test through the regular authenticated flow confirmed current terms and purpose-specific consent, English Translated Captions creation, delivery, playback, download and settlement of 1 Credit. The preceding failed attempt consumed 0 Credits; the post-copy review returned a needs-review status. On the same day, separate operator-run tests through the regular authenticated production flow confirmed translation caption display, video playback and 0 Credits each for free translation Preview via direct MP4 upload (18.333-second input, English captions) and a supported X video URL (11.072-second input, Japanese captions). These individual operator tests do not establish acceptance under all conditions or general-user outcomes. Pricing, Credit rules, the three caption modes, the standard MP4 input limit of 4 GB / 270 minutes and the 5 GB completed/revised output limit remain unchanged.

After the first successful email verification (OTP) and sign-in, a single consent dialog on Home presents two checkboxes: required acceptance of the terms and source-material conditions and acknowledgment of the privacy policy; and optional consent to external AI processing for standard video creation, paid translated-caption creation and free translation Preview. Five links provide the detailed notices. No consent dialog appears before authentication or repeats when starting creation or free Preview after consent. Declining AI processing leaves the relevant features unavailable. Account closure and separate consent for monthly AI video evaluation remain separate.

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


FramePrimeで**実際に確認できたこと**を日付・件数・条件つきでまとめます。確認できていないことは「未確認」「未集計」と書きます。

最終更新：2027-01-01 ／ 現行製品Version：v0.1.4

## 読み方

| 区分 | 意味 |
| --- | --- |
| 運営による本番検証 | 運営が本番環境で実際の登録・購入・生成・納品・精算を行って確認したもの（一般ユーザーと同じ権限のアカウントでの確認を含みます） |
| 隔離環境での試験 | 本番と切り離した試験環境で確認したもの。本番での発生や回復を示すものではありません |
| 一般の利用者による利用 | 運営と関係のない利用者による利用の実績 |
| 第三者による検証 | 外部の人・組織による確認やレビュー |

各項目は個別の素材・アカウント・条件での記録です。全素材での成功・処理時間・成果を保証するものではありません。

## 2026-12-06｜Home画面の公開確認

公式Homeを刷新し、公開サイトのPC・スマートフォン相当のブラウザで、3つの字幕モード画像、ライト／ダークテーマ、生成入口、FAQ、既存ガイドへの導線を確認しました。ログイン済みメニューは隔離環境での検証です。今回の確認は新規登録・購入・実動画生成・複数動画の同時納品・第三者利用実績ではありません。 [公式Home](https://frameprime.app/) ／ [公式制作ガイド](https://frameprime.app/features/guide/)

## 1. 運営による本番検証

<a id="caption-tests"></a>

### 2026-12-27｜字幕ファイルの利用確認 / Caption file tests

冒頭に1秒のオープニングを追加した修正版MP4（約9分）と、同じ動画の「完成動画用」字幕を使いました。

- **SRT · Shotcut 26.11.15（Windows、30fps）** — 再生ヘッドを0秒に戻して日英2言語のSRTを読み込み、保存したプロジェクト内の全125件で本文・開始時刻・終了時刻がSRTと一致しました。冒頭・中盤・終盤のプレビューで表示を確認しました。日本語字幕1件を編集して別名保存し、変更した本文と、残り124件が変わっていないことを確認しました。
- **WebVTT · Google Chrome 159** — HTML5動画プレーヤーで日英一括・英語のみ・日本語のみの3種類を読み込みました。各125件の本文と時刻がファイルと一致し、冒頭・中盤・終盤で字幕の表示・非表示・再表示を確認しました。

We tested a revised MP4 (about nine minutes long, including a one-second intro) with caption files exported for the finished video.

- **SRT · Shotcut 26.11.15 (Windows, 30 fps)** — We imported the bilingual English–Japanese SRT with the playhead at zero. All 125 cues in the saved project matched the SRT text and start and end times. We checked the preview near the beginning, middle and end. After editing one cue in Japanese and saving a separate project, we verified the edit and confirmed that the other 124 cues were unchanged.
- **WebVTT · Google Chrome 159** — We loaded three tracks in an HTML5 video player, one bilingual, one English and one Japanese. All 125 cues in each track matched the file’s text and timing. We turned captions on, off and back on near the beginning, middle and end.

同期は3地点での目視確認です。全編の原音との照合や、他の編集ソフト・ブラウザでの検証は行っていません。

We spot-checked timing at three points. We did not check every cue against the audio or test other editors or browsers.

### 登録・購入・Credit

| 日付 | 確認したこと | 件数・条件 |
| --- | --- | --- |
| 2026-11-22 | 新規登録・国内メール認証（6桁コード）・Welcomeメールの受信 | 限定した本番確認 |
| 2026-11-22 | Stripe本番での3,000円買い切り購入 → 30 Credits付与、紹介特典 双方各4 Credits | 1件 |
| 2026-11-23〜24 | 登録特典Creditsによる制作・納品・精算 | 同一アカウントで5本・各1 Credit（入力 約16秒×4本・約52秒×1本）。5人の実績ではありません |
| 2026-11-23 | 納品・精算後の残高の自動反映（手動更新・再読込み・再ログインなし） | 1件 |

### 動画の生成・納品

| 日付 | 確認したこと | 件数・条件 | 処理時間 |
| --- | --- | --- | --- |
| 2026-11-21 | 動画の納品とCredit精算 | 2本、合計2 Credits | — |
| 2026-11-23 | 購入なしの初回制作（アップロード → 字幕入り動画の納品・ダウンロード → 精算） | 1本、1 Credit（消費は紹介Credit） | — |
| 2026-11-24 | 対応するX動画URLからの取り込み・納品・精算 | 52秒の動画1本、1 Credit | — |
| 2026-11-25 | 約70秒の縦型素材の新規生成（画像CTAなし） | 1本 | 約1分56秒 |
| 2026-11-25 | 同じ素材の新規生成（画像CTAあり） | 1本 | 約4分48秒 |
| 2026-11-26 | 短尺の3モード（Original Voice／選択言語字幕・日本語／2言語同時字幕）の新規生成・納品 | 各1本（入力 約8〜10秒・640×360）・残高は各1 Credit減少 | 受付から納品まで 約30〜44秒 |
| 2026-11-26 | 長尺・Original Voice | 33分24秒／1280×720／CTAなし／16 Credits | 13分44秒 |
| 2026-11-26 | 長尺・選択言語字幕（日本語） | 同じ33分24秒の素材、16 Credits | 19分19秒 |
| 2026-11-28 | 長尺・選択言語字幕（日本語） | 59分51秒／1280×720／883字幕／28 Credits | 受付→納品22分07秒、実処理19分13秒 |
| 2026-11-28 | 長尺・英日2言語同時字幕 | 同じ59分51秒素材／883字幕／28 Credits | 受付→納品23分10秒、実処理23分02秒 |

### 動画尺別の制作実績（2026年11月29日更新）

運営による個別の本番制作例です。受付から完成動画の納品まで（待機込み）を約1分単位で表示します。各成功例で納品とCredit精算を確認しています。

| 入力動画 | 解像度 | 選択言語・日本語 | 2言語同時字幕 | 1本の消費Credits |
| --- | --- | --- | --- | --- |
| 7分32秒 | 1080p | 約8分・納品済み | 韓日 約6分・納品済み | 2 |
| 8分57秒 | 1080p | 約7分・納品済み | 韓日 約7分・納品済み | 4 |
| 33分24秒 | 720p | 約18分・納品済み | 韓日 約12分・納品済み | 16 |
| 59分51秒 | 720p | 約22分・納品済み | 英日 約23分・納品済み | 28 |
| 2時間9分6秒 | 360p（642×360） | 約26分・納品済み | 韓日 約41分・納品済み | 64 |

7分32秒の素材は11月29日にタイムライン改善後の両モードで納品を確認しました。33分24秒は11月28〜29日、59分51秒・2時間9分6秒は11月28日の個別事例です。Original Voiceでは11月26日に33分24秒・720pを約14分で納品し16 Creditsの精算を確認しています。8分57秒は以前の韓日Dual試行では納品に至りませんでしたが、11月29日に修正後の同素材で選択言語字幕と韓日Dualの両方を再生成し、納品と各4 Creditsの精算を確認しました。

素材・解像度・言語・字幕量・混雑状況によって時間は変わります。異なる素材間で単純な速度比較はできません。平均・成功率・第三者評価・所要時間保証ではありません。最大270分・入力4GB、完成/修正版5GBは設定上限です。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

音声と映像の時間軸、字幕の分割境界、出力フレームにおける字幕表示、対応するカット・CTA併用時の同期を改善しました。個別の本番納品と隔離環境での機能試験を区別し、全素材で字幕欠落やずれが発生しないという保証はしません。

### 完成後の修正・再書き出し

| 日付 | 確認したこと | 追加Credit | 処理時間 |
| --- | --- | --- | --- |
| 2026-11-23 | PCで字幕1か所を修正 → 再書き出し・ダウンロード。元の動画は保持 | 0 | — |
| 2026-11-25 | 約70秒の素材で字幕1か所を修正 → 再書き出し（画像CTAを引き継ぎ） | 0 | 約3分17秒 |
| 2026-11-26 | 短尺の選択言語字幕・2言語同時字幕で字幕を編集 → 修正版を納品。旧仕様で元の納品動画と共存 | 0 | — |
| 2026-11-28 | 59分51秒・883字幕の英日Dual、全尺Revision | 0 | 15分46.9秒 |
| 2026-11-28 | 同一作品・対応する少数字幕修正 | 0 | 3分46.0秒 |
| 2026-11-28 | 同一作品・対応する少数字幕修正（別の変更箇所） | 0 | 1分49.9秒 |

同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。

各Revisionの完了・保存と追加0 Creditsを確認しました。変更字幕の画像サンプルと全字幕の結合・完成ファイル照合に基づく検証で、全尺独立目視ではありません。

### 性能・品質の改善（同じ素材での前後比較）

| 日付 | 比較したこと | 前 | 後 | 条件 |
| --- | --- | --- | --- | --- |
| 2026-11-26 | 総処理時間（長尺・Original Voice） | 18分00秒 | 13分52秒＝約23％短縮 | 同じ33分24秒の素材／CTAなし。字幕数は2回で異なります |
| 2026-11-28 | 選択言語字幕の実処理時間 | 36分18秒 | 19分13秒（約47%短縮） | 同じ59分51秒素材、待機除外 |
| 2026-11-28 | 長尺Revision・対応する少数字幕修正 | 約15分47秒 | 約1分50秒（約88%短縮） | 同一59:51作品、出力受付から納品まで。変更内容・位置差あり |
| 2026-11-25 | 映像比較の誤差（以前に失敗した24fps素材） | — | 約86％低下 | 同じ元動画での本番事例。生成計画・カット条件に差があります |
| 2026-11-25 | 字幕の代表フレーム検査 | — | 24／24 合格 | 代表サンプル数。全フレームの目視ではありません |

### うまくいかなかった記録

| 日付 | 試したこと | 結果 |
| --- | --- | --- |
| 2026-11-26 | 長尺・2言語同時字幕（同じ33分24秒の素材） | 納品に至りませんでした。Creditの消費は0です |

## 2. 隔離環境での試験

| 日付 | 確認したこと | 範囲 |
| --- | --- | --- |
| 2026-11-25 | 24fps・60fps・可変フレームレート素材の描画前の正規化 | 隔離試験で確認（24fpsは本番でも確認） |
| 2026-11-25 | 描画が止まったときの自動回復（意図的な停止から回復して納品） | 隔離試験で確認。本番で自然に起きた停止からの回復実績はありません |

## 3. セキュリティ

| 日付 | 確認したこと | 範囲 |
| --- | --- | --- |
| 2026-10-12 | 認証・認可・情報漏えいに範囲を限定した公開前監査 | 完了時点で重大・高の指摘0件。セキュリティ認証ではありません |

### 退会・アカウント削除の実証範囲

2026年11月30日、運営管理下の検証用アカウントを対象に、本番環境で認証アカウント・セッション・制作データ・保存ファイルの削除と、対象外アカウントの保持を確認しました。一般利用者本人による退会申請から削除までの通し実績や、外部事業者・バックアップを含む完全消去の実証ではありません。

2026年12月15日には運営者が専用テスト口座で通常の本人認証・登録特典10C・セルフサービス退会から自然な削除完了までを本番確認し、認証口座とセッションの消去、未使用10Cの失効と台帳保持を読戻しました。初回Home同意・退会受付・確認画面の更新表示も、別の運営者テストで確認済みです。これらは個別の運営者試験であり、第三者顧客全体の実績や外部事業者・バックアップを含む完全消去の実証ではありません。

On December 15, 2026, an operator-run production test through regular authentication and self-service closure confirmed the signup grant of 10 Credits, actual timed deletion completion, removal of the authentication account and sessions, expiration of all 10 unused Credits and retention of the Credit ledger. A separate operator test confirmed the initial Home consent, closure receipt and status refresh UI. These individual tests are not third-party customer outcomes or proof of erasure across external providers and backups.

必要な金融・法務記録等は保全しています。退会申請の手順と利用条件は[FAQ](faq.md)および[公式制作ガイド](https://frameprime.app/features/guide/)を参照してください。

### 2026-12-18｜削除後の復旧確認 / Recovery checks after deletion

2026年12月18日、運営者が本番の削除記録と別保管した照合値の一致を確認しました。隔離試験では、復旧候補から削除済みの作品と退会者の作品を除外し、残す作品と共有素材を維持できました。本番の日次物理バックアップからの復元や、外部サービスを含むすべてのコピーの消去は未検証です。

また、保存作品を維持したまま、処理が終わって期限を過ぎた一部の署名付き字幕データから本文を除去し、同意撤回時の照合に必要な管理記録を残しました。

On December 18, 2026, the operator matched production deletion records against separately stored hashes. In an isolated test, the recovery process excluded deleted projects and projects belonging to closed accounts while retaining other projects and shared media. Restoring a daily production database backup and erasing every copy held by external providers remain unverified.

We also removed the text from a set of expired signed caption records after processing. Saved projects and the records needed to check consent withdrawals were preserved.

[保存条件 / Retention details](faq.md#recovery-records)

<a id="api-data-review"></a>
### 2026-12-19｜AI事業者の契約と保持設定 / API terms and retention settings

2026年12月19日、運営者は両社の標準契約とデータ処理に関する補足契約（DPA）を、本番で使うAPIの設定と照合しました。個々のデータが事業者側で実際に消去された日時は確認していません。

FramePrimeは通常制作と翻訳で、OpenAIのResponses APIの応答を後から呼び出せる形で保存しないよう指定しています。不正利用の監視ログやAnthropicのAPI入出力には、それぞれの保持条件が適用されます。安全対策や法令対応で保存が長引く場合があり、すべてのデータが処理直後に消えるわけではありません。

On December 19, 2026, the operator compared both providers’ standard commercial terms and data processing addenda (DPAs) with the API settings used in production. The operator did not verify when the providers erased individual records.

For video production and translation, FramePrime configures the OpenAI Responses API to avoid saving responses for later retrieval. Separate retention rules apply to abuse monitoring logs and to Anthropic API inputs and outputs. Safety or legal requirements can extend retention, so some data may remain after processing.

[外部AIの学習利用と保存 / AI training and retention](faq.md#api-data-handling) · [公式資料 / Provider sources](security-and-auth.md)

## 4. 一般の利用者による利用

公開できる集計・事例はまだありません。

## 5. 第三者による検証

ありません。外部レビュー・第三者監査は未実施です。

## 6. まだ確認・集計できていないこと

| 項目 | 状態 |
| --- | --- |
| 新料金での購入 → その購入Creditsを使った新規動画の納品 → 精算（一続き） | 未確認（購入によるCredit付与までは確認済み） |
| 月額各プランの実購入 | 未確認 |
| 長尺Dualの拡張実証 | 59分51秒の英日Dual、33分24秒と2時間9分6秒の韓日Dualは納品済み。11月26日の33:24失敗（Credit消費0）は履歴として保持。8:57韓日Dualの修正後同素材再検証および269分30秒の英日Dualは納品済み・上限値ちょうどの270分は未確認 |
| 長尺動画の修正・再書き出し | 59分51秒・883字幕英日Dualで実証済み。他モード・他素材・270分全尺と全映像独立視聴は未確認 |
| 入力・出力上限付近の実納品 | 入力4GB、出力5GBの設定済み。3.899GB・269分30秒で3モード納品済み。上限値ちょうどは未確認 |
| 共通用語辞書・Credit表示・URL更新 | 本番適用済み。共通用語辞書/生成中予約表示の新規生成E2E・実時間URL更新は未確認 |
| Library保存管理 | 30/50作品の設定済み、通常新規生成成功起点の自動整理と有効高額プラン実契約は未確認 |
| 累計の納品本数・生成成功率・失敗率 | 未集計 |
| 動画の長さ別の処理時間（複数本での集計） | 個別計測は上記。代表性のある平均・分布・成功率の統計は未集計 |
| 投稿後の記録・振り返り（Growth）による改善事例 | 公開できる実績なし |
| 一般の利用者の事例・レビュー | なし |
| 一般利用者本人の退会申請から実削除までの本番通し検証 | 第三者顧客は未確認（運営者の通常認証・セルフサービス退会・実消去・10C失効は個別本番確認済み） |

## 更新履歴

| 版 | 日付 | 内容 |
| --- | --- | --- |
| 当時のOS記載更新（製品版不変） | 2026-11-28 | 最大270分受付・入力400MB・完成5GB、英日Dual実納品・差分Revision高速化の実証 |
| v0.0.4 | 2026-11-26 | 当時の最大36分・400MBへの対応、長尺生成の高速化 |
| v0.1.4 | 2027-01-01 | 12月31日からの新料金・年払い、生成画面への復帰、ライブラリの再生改善。既存契約と付与済み残高は維持。 |
| v0.1.3 | 2026-12-27 | マイ辞書・SRT／WebVTT保存を本番公開。2言語字幕の修正版で一括・言語別保存を確認。PCで改訂時の演出設定を開閉し、未保存の字幕が保持されることを確認。 |
| v0.1.2 | 2026-12-15 | 本番配備、運営者の英語字幕生成・納品・単回1C受入、MP4・対応X URL無料Previewの通常認証本番実翻訳・再生・各0C確認 |
| v0.1.1 | 2026-12-07 | 4GB・270分正式提供、最大尺55 Credits、3モード上限近傍納品、安定化・Home刷新 |
| v0.1.0 | 2026-11-30 | 多言語字幕、長尺試験受付、生成・修正・作品管理・顧客利用環境の強化 |
| v0.0.3 | 2026-11-25 | 動画生成の安定性・字幕の品質検査・描画停止時の回復・異なるフレームレートへの対応 |
| v0.0.2 | 2026-11-24 | Studioの字幕・CTA修正と再出力の導線、追加0 Creditsの表示整理 |
| v0.0.1 | 2026-11-22 | 初回公開（11:22 JST、Xで告知） |

関連：[FAQ](faq.md) ／ [料金とCredits](credits-and-revisions.md) ／ [Growth](growth.md) ／ [公式の制作ガイド](https://frameprime.app/features/guide/)

## 2026-11-29 短尺作例・Original Voice／Studio実測

公式制作ガイド（https://frameprime.app/features/guide/#translation-examples）では、公開用AIアバターの同一17.72秒・1080p素材を使用したOriginal VoiceのBefore/Afterと、選択言語・英語、英日Dual、韓日Dualの実完成MP4を公開しています。新規3本はそれぞれ17.734秒・1920×1080、原音維持、CTA追加なし、各1 Credit。選択言語・英語は約1分14秒、英日Dualは約1分18秒、韓日Dualは約1分27秒で納品しました。運営による個別制作例であり、顧客素材・独立レビュー・一般的な成功率ではありません。

- 選択言語・英語完成動画：https://frameprime.app/assets/guide-examples/frameprime-example-selected-en.mp4
- 英日Dual完成動画：https://frameprime.app/assets/guide-examples/frameprime-example-dual-en-ja.mp4
- 韓日Dual完成動画：https://frameprime.app/assets/guide-examples/frameprime-example-dual-ko-ja.mp4

同一約90秒・1080p素材のOriginal Voice新規制作は約12分09秒から約2分33秒へ短縮（約79%、各1 Credit）。前後で自動カット判定は異なります。元の単純カット条件を継承したStudio字幕本文・表示時刻修正は編集用データ作成から修正版納品まで約1分51秒、追加0 Credits。描画工程の個別比較は約9分02秒から約41秒（約92%短縮、旧計測は音声同期を含み、修正版には字幕修正差分があります）。元入力素材を保持し修正版を納品しました。新規制作と修正の総時間は直接比較しません。個別運営実証であり、平均・全素材の改善率・第三者評価・所要時間保証ではありません。実測詳細：https://frameprime.app/features/guide/#original-voice-90s-performance-20261129

## 2026-12-02 短尺3モードの本番実績

2026年12月1日〜2日の短尺3モード本番確認：運営が作成した同一60秒・640×360の英語ナレーションMP4を、認証済みの通常PC Web画面から標準字幕配置・投稿先未定で制作しました。受付から完成動画の納品まで、Original Voiceは106.52秒、選択言語字幕（日本語）は30.60秒、2言語同時字幕（韓国語＋日本語）は27.59秒でした。各1 Credit。全3本の納品・ダウンロード・ライブラリ保存・精算と日本語投稿文を確認しました。運営による1素材の個別実績であり、一般利用者全体の平均・成功率・第三者評価・所要時間保証ではありません。

標準配置の短尺翻訳動画では、生成済み字幕の再利用により重複処理を削減し、元の情報を保つ範囲で字幕と投稿文の言語品質を改善しました。一部の一時的な処理障害に対する自動再試行・成功済み工程の再利用も本番に反映しています。障害からの再開・納品は隔離環境で確認したもので、本番で自然に発生した障害からの回復実績は未確認です。全素材での成功、完全な翻訳精度、すべての障害からの回復を保証するものではありません。
