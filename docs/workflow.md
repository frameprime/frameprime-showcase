# Workflow

## January 1, 2027 JST — X post preparation and feedback

The production UI also restores stage-specific progress information where measurements are available, exposes failure stage and a diagnostic code with Credit-settlement status, and simplifies the completion screen around review, individual draft copy and publication recording. Home and Library use the destination-specific saved drafts. Missing progress measurements are not fabricated; supported caption export capability is distinct from the removed completion-screen shortcut.

生成中は取得できる工程別進捗・経過時間を表示し、失敗時は工程・エラーコード・Credit精算状態を確認できるようにしました。完成画面は確認・投稿文／自己リプライの個別コピー・投稿後の記録に整理し、Home・Libraryでも投稿先別の保存原稿を表示します。未測定の進捗率・残り時間は作りません。完成画面の字幕書き出しショートカット削除と、対応する字幕ファイルの保存機能は区別します。

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation.

Post copy attached to supported video generation costs 0 additional Credits. A draft-only regeneration path for an existing delivered video was also verified in a limited production check at 0 additional Credits; this is not a standalone text-writing service or a claim that regeneration is exposed on every screen.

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


現行の完成後修正はPC専用Studioまたはスマートフォンの簡易字幕修正画面で行います。現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。 詳細は[Studio](studio.md)・[料金とCredits](credits-and-revisions.md)。

FramePrimeの基本フローは次のとおりです。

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

## Homeから制作を始める（2026-12-06更新）

2026年12月6日に公式Homeを刷新しました。「動画生成を試す」から制作を開始でき、ログイン後はHomeと動画生成などのメニューを使い分けられます。3種類の字幕モードを選ぶ入口を用意し、詳細な使い方・完成作例は公式制作ガイドに掲載しています。今回の画面更新による料金・動画受付条件・字幕モードの変更はありません。 スマートフォンでは横スクロール等でメニューを表示します。StudioはPC専用で、スマートフォンでは対応する簡易字幕修正機能を利用できます。 [公式Home](https://frameprime.app/) ／ [制作ガイド](https://frameprime.app/features/guide/)

## 1. つくる

動画素材を受け取り、制作フローを開始します。字幕などの処理は、最終成果物を作るための品質Gateを通過しながら進みます。

動画をドラッグ＆ドロップして字幕を付ける流れを、[約17秒の動画](https://frameprime.app/features/guide/#workflow-dragdrop)で確認できます。流れを紹介するための動画で、処理時間を示すものではありません。

See how to add captions by dragging and dropping a video in this [17-second walkthrough](https://frameprime.app/features/guide/#workflow-dragdrop). It illustrates the steps and does not represent actual processing time.

## 2. 投稿準備

動画生成時に、投稿先に応じたSNS投稿文やハッシュタグを準備し、完成動画とともに確認します。Xでは投稿先のキャラクター・文体・無料／長文投稿可能の契約区分を選択・記憶し、対応する本文・自己リプライを個別コピーできます。投稿は利用者が行います。対応する動画の生成に付随する投稿文は追加0 Creditsです。既納品動画に紐づく投稿文のみの再生成経路も個別本番試験で追加0 Creditsを確認済みですが、独立したテキスト作成サービスや全画面での再生成の提供を意味しません。 対応する字幕修正はStudioで行い、実公開URL・日時と原稿を記録してGrowthへつなぎます。[詳細](growth.md)

## 3. 投稿

FramePrimeは、すべてのSNSへの自動投稿を前提にしていません。SNSごとに対応している導線とユーザー自身で行う操作を分離します。

## 4. 記録

投稿した動画をFramePrime内の記録と結びつけます。取得可能な場合は投稿後KPIもEvidenceとして保存します。

## 5. 学ぶ

Growthでは、実測KPIと動画構造を分離して扱います。未取得・非対応の指標を0として補完しません。

## 6. 次を伸ばす

改善提案はEvidenceへ紐づけ、次回は一度に多くを変えすぎず、比較可能な変更を積み重ねることを重視します。
