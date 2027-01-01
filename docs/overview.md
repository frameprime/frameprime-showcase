# Overview

**FramePrime v0.1.4 · 2027-01-01**

### January 1, 2027 JST — Personalized post preparation

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation.

X向け投稿文を投稿先ごとの設定・キャラクター・契約区分に合わせて生成し、対応する本文と自己リプライを個別に確認・コピーできます。修正・実公開文・実績を分けて記録し、同一利用者・投稿先の次回改善に活かす経路を本番接続しました。実運用による成果改善は検証中です。

[Growth / 投稿改善](growth.md)

### Pricing and Library updates

New monthly plans start at JPY 980 and JPY 1,480. Annual billing and larger Credit allowances at unchanged prices for four monthly plans and four one-time packs apply to new purchases after the December 31, 2026 switch. Existing contracts and granted balances are unchanged. Users can return to generation progress from Home. The Library prioritizes the selected video and can restore playback position after a temporary URL expires.

月額980円・1,480円と年払いを新設し、従来の月額4種と買い切り4種は価格を据え置いて付与するCreditsを増やしました。新料金は2026年12月31日の販売切り替え後の新規申込が対象です。既存契約と付与済み残高は維持されます。HOMEなどから生成状況に戻れるようになり、ライブラリでは選んだ動画の読み込みを優先し、再生用URLの期限切れ時に再生位置を復元できるようになりました。

2026年12月27日、FramePrime v0.1.3を本番公開しました。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。対応する完成動画や出力済みの修正版から、字幕の文章と表示時刻を保存できます。動画編集ソフトにはSRT、Web動画にはWebVTT（画面ではVTT）が使えます。Dual Captionsは2言語一括・言語別に対応。再生成や追加のCreditは不要です。無料翻訳Previewは対象外です。

FramePrime v0.1.3 was deployed on December 27, 2026. Administrators manage the shared glossary. Users can add names and technical terms to personal dictionaries and select one for each video. Export caption text and timing from supported finished videos and completed revisions. Use SRT in compatible video editors or WebVTT (shown as VTT) in compatible web players. Dual Captions lets you save both languages together or separately. No regeneration or additional Credits are required. Free translation previews are excluded.

2026年12月15日、FramePrime v0.1.2を本番公開しました。メール認証後の初回利用導線、目的別の同意、無料翻訳Previewと投稿文確認の改善を含みます。同日、運営者による通常認証の短尺MP4実利用で、最新規約・目的別同意、Translated Captions（英語）の生成・納品・再生・ダウンロードと1 Creditの精算を確認しました。失敗した先行試行は0 Credits、投稿文確認は要レビュー表示を確認しました。無料翻訳Previewも同日、運営者による通常認証の本番実利用で、MP4直接アップロード（18.333秒、英語字幕）と対応するX動画URL（11.072秒、日本語字幕）の両方について、翻訳字幕表示・動画再生・各0 Creditsを確認しました。個別の運営者試験であり、全条件や一般利用者の実績を示すものではありません。料金・Credit条件、字幕3モード、標準MP4入力4GB／270分、完成・修正版5GBの上限は維持しています。

初回のメール認証（OTP）が成功してログインした後、Home上の一画面で利用条件と外部AI処理を確認します。チェックは2個（利用規約・素材の利用条件への同意とプライバシーポリシーの確認は必須、通常動画制作・有料翻訳字幕制作・無料翻訳Previewの外部AI処理への同意は任意）で、詳細は5つのリンクから確認できます。認証前には表示せず、同意済みであれば制作・無料Previewの開始時に再同意ポップアップは表示しません。AI処理に同意しない場合は該当機能を利用できません。退会手続きや月額AI動画評価の個別同意は別管理です。

On December 15, 2026, FramePrime v0.1.2 was deployed to production, including improvements to the post-email-verification onboarding flow, purpose-specific consent, free translation Preview and post-copy review. On the same day, an operator-run short MP4 test through the regular authenticated flow confirmed current terms and purpose-specific consent, English Translated Captions creation, delivery, playback, download and settlement of 1 Credit. The preceding failed attempt consumed 0 Credits; the post-copy review returned a needs-review status. On the same day, separate operator-run tests through the regular authenticated production flow confirmed translation caption display, video playback and 0 Credits each for free translation Preview via direct MP4 upload (18.333-second input, English captions) and a supported X video URL (11.072-second input, Japanese captions). These individual operator tests do not establish acceptance under all conditions or general-user outcomes. Pricing, Credit rules, the three caption modes, the standard MP4 input limit of 4 GB / 270 minutes and the 5 GB completed/revised output limit remain unchanged.

After the first successful email verification (OTP) and sign-in, a single consent dialog on Home presents two checkboxes: required acceptance of the terms and source-material conditions and acknowledgment of the privacy policy; and optional consent to external AI processing for standard video creation, paid translated-caption creation and free translation Preview. Five links provide the detailed notices. No consent dialog appears before authentication or repeats when starting creation or free Preview after consent. Declining AI processing leaves the relevant features unavailable. Account closure and separate consent for monthly AI video evaluation remain separate.

復旧時に削除済みの作品や退会済みアカウントが再表示されるのを防ぐため、照合用の記録を別に保管します。任意のWelcomeメールの送信先は、お客様が個別に同意した場合にだけ送信待ちに登録します。

FramePrime keeps separate records to help prevent deleted projects and closed accounts from reappearing after recovery. We queue an optional welcome email only with your separate consent.

OpenAIとAnthropicの商用APIでは、通常の入出力は既定で基盤モデルの学習に使われません。FramePrimeはOpenAIのResponses APIで応答の保存を無効にしていますが、不正利用の監視などでデータが残る場合があります。

By default, OpenAI and Anthropic do not train foundation models on ordinary commercial API inputs and outputs. FramePrime disables response storage for later retrieval in the OpenAI Responses API. Providers may still retain data for purposes such as abuse monitoring.

[外部AIの学習利用と保存 / AI training and retention](faq.md#api-data-handling)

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


完成動画・修正版の保存上限は1ファイル5GB（標準MP4入力4GB）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

選択言語字幕は日本語・English・韓国語に対応。有料2言語同時字幕は英語＋韓国語、英語＋日本語（既定）、韓国語＋日本語の3組（上段＋下段）です。上段は黄色、下段は白色の標準表示で、原音は維持されます。選択した組に原語が含まれない場合は両方を翻訳します。原語と翻訳を一緒に確認できる無料Previewは、2分以内・400MB以下のMP4直接アップロードまたは対応するX動画URLが対象です。認証済み利用者は1日1回、0 Creditsで利用できます。素材や取得条件により利用できない場合があります。

2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。

同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。

ライブラリの保存作品数・固定枠・キャラクターシート枠は、通常・買い切り30／5／1、既存の旧月額契約30／5／5。有効な支払済み期間の月額980円・1,480円（対応年払い9,800円・14,800円）は10／3／1、月額2,900円・5,800円（年額29,000円・58,000円）は30／10／5、月額9,800円・19,800円（年額98,000円・198,000円）は50／20／10です。件数上限による整理では、新規動画の正常納品後に古い未固定作品を整理します。固定・編集中の作品は件数整理から保護し、生成失敗時は旧作品を削除しません。大量超過やプラン変更時は確認が必要な場合があります。

2026年12月31日7時29分39秒（日本時間）以降に制作を開始した作品は、初回納品から最長31日（744時間）保存されます。固定や修正・再出力で期限は延びません。件数上限による整理で、期限より先に未固定作品が削除される場合があります。必要な動画は早めにダウンロードしてください。切替前の作品には、この31日の期限は適用されません。永久保存・無制限保存を保証するものではありません。

Library / pin / Character Sheet limits during eligible paid periods: monthly JPY 980/1,480 (annual JPY 9,800/14,800): 10/3/1; monthly JPY 2,900/5,800 (annual JPY 29,000/58,000): 30/10/5; monthly JPY 9,800/19,800 (annual JPY 98,000/198,000): 50/20/10. Standard and one-time: 30/5/1; legacy monthly: 30/5/5. Work-count cleanup retires eligible unpinned works after successful new delivery, not upon failed generation; pinned or actively edited works are protected from count-based cleanup. Large overages/downgrades may require confirmation. Works whose creation started on or after December 31, 2026 at 07:29:39 JST are retained for up to 31 days (744 hours) from first delivery. Pinning, revision and re-export do not extend this deadline. Work-count limits may retire eligible unpinned works earlier. Download needed videos in advance. The 31-day deadline does not apply to pre-cutover works; permanent or unlimited retention is not guaranteed.

共通用語辞書の文脈に応じた表記補正、生成中の対象動画の予約Credit表示、長時間編集時の動画アクセスURL更新、ダークモードの文字・料金カード・案内画面の改善を本番適用済みです。共通用語辞書は管理者が管理します。利用者は「マイ辞書」に人名や専門用語を登録し、動画ごとに辞書を選べます。共通用語辞書・生成中予約表示の最新版新規生成E2Eと本番の実時間経過URL更新は未確認です。

個別の自社本番検証であり、一般顧客・第三者による利用実績や全素材の成功率ではありません。

**FramePrime v0.1.4（2027-01-01）** — 動画生成は最大270分・4GBまで（標準配置のMP4ファイル入力）。同一の33分24秒の素材によるOriginal Voice本番検証で、総処理時間18分00秒→13分52秒（約23％短縮）を確認しました。

**v0.0.3（2026-11-25）の改善：** 描画前FPS正規化、映像品質検査、描画停止時の回復と修正経路を改善。同一元動画の本番事例で画像CTA付き生成・字幕修正に成功しました。[実績と範囲](../README.md#v003--動画生成の安定性字幕品質を強化2026-11-25)

FramePrimeは、動画の取り込みからAI編集・字幕・SNS投稿文の準備までを、専用画面で進められる**Webサービス（AI動画制作OS）**です。手元の動画のアップロードまたは対応するX動画URLから始められ、取得できた投稿後の実測結果を次の制作に活かすことも目指します。X動画URL取り込みは2026年11月24日に復旧しました。ご自身が権利を持つ動画や利用許諾のある動画をご利用ください。

**標準配置のMP4ファイル入力は最大270分・4GBまで、新規登録特典は10 Creditsです。** Original Voice・選択言語字幕・2言語同時字幕を提供し、翻訳先は日本語・English・韓国語です。Google Geminiによる元動画冒頭3秒の評価は、対象月額契約者が個別同意してONにした場合に限り提供します。旧全尺分析・通常字幕制作・翻訳へのGemini利用の再開を意味しません。確認済みの本番実績と未確認の範囲は[FAQ](faq.md)を参照してください。

## Problem

一般的な制作フローでは、動画が完成した時点で制作工程と投稿後の学習が分断されがちです。FramePrimeは、完成動画と投稿結果を同じ改善ループに接続することを重視します。

## Product principle

FramePrimeの中心は、単発の「AI採点」ではありません。

- 動画側で観測できる構造
- 投稿後に取得できた実測KPI
- ユーザー自身の過去投稿との比較

をEvidenceとして残し、次回に何を変えるかを判断しやすくすることを目的とします。

## Evidence-first and private-first

FramePrimeは、AIが書いた説明文そのものよりSource / Feature / Observed Outcomeへ戻れるEvidenceを優先します。

学習もGlobal cross-user corpusより先に、本人の過去動画・本人の実測KPI・本人の構造EvidenceによるPrivate Learningを優先します。

詳細 → [Evidence-first & Private Learning](evidence-and-private-learning.md)

## FramePrime OSの機能のつながり

| 場所・工程 | ユーザーができること | 提供状況・注意 |
| --- | --- | --- |
| 動画入力・制作 | 権利保有動画のアップロードまたは対応するX動画URLから、AI字幕・動画制作へ進む | 標準配置のMP4ファイル入力は最大270分・4GBまで。X URLは対応・取得条件あり |
| 完成動画の確認・ライブラリ | 納品された動画を確認・ダウンロードし、制作物を管理する | 対応する画面・操作の範囲は公式サイトで案内 |
| Studio（PC専用） | 字幕・タイトル・サムネイル・CTA・カットなどの対応範囲を仕上げる | PC字幕修正1件と再書き出し追加0 Creditsを実証。すべての操作を実証したものではない |
| SNS投稿準備 | 対応する動画生成時に投稿文・ハッシュタグを一緒に準備 | 投稿文は追加0 Credits。単独での新規投稿文作成は現在非提供。投稿は利用者自身が行う |
| 投稿後の記録・Growth | 投稿結果を記録し、次回制作の改善に役立てる | 取得可能な項目や提供範囲には制約がある。詳細は別文書 |

**動画生成時に投稿文を付ける・付けないことで、新規動画制作のCredit消費は変わりません（投稿文は追加0 Credits）。** 既納品動画に紐づく原稿のみの再生成経路は個別本番試験で追加0 Creditsを確認済みです。独立したテキスト作成サービスではありません。過去の投稿準備は閲覧できます。完成後の対応する修正・再書き出しも追加0 Creditsです。Studioは汎用編集ソフトのすべての機能を置き換えるものではありません。

## Two main surfaces

### Studio

**PC-only** の仕上げ・修正Surfaceです。スマートフォンには別の簡易字幕修正画面があります。MobileでPC専用Studio全体を使うことはできません。Title / Thumbnail / Subtitles / CTA / Cut等を扱います。

詳細 → [Studio](studio.md)

### Growth

投稿結果と動画側Evidenceを確認し次回の改善点を整理する場所です。**Core V1はProductionです。全体maturityはACTIVE_EXPANSION**でprovider/API coverageは拡張途中です。公開できる一般利用者の成果改善実績はまだありません。修正・成果を次回改善へつなぐ投稿先別の経路を本番接続済み。実運用での成果改善は検証中。

詳細 → [Growth](growth.md)

Growthで見つかった改善点を、必要に応じてStudioで修正するという役割分担を採用しています。

## Authentication / security posture

Current authはpasswordless email OTP。Remembered Email機能はemail addressだけを保持し、OTP/tokenは保存しません。2026年10月12日の認証・認可・情報漏洩に限定した正式な事前監査は完了（closure時点Critical／High 0件）しています。ただし、その後のProduction変更と正式ローンチE2Eは別Gateであり、Security Certificationではありません。

詳細 → [Security and authentication posture](security-and-auth.md)

## Availability

このShowcaseでは、Production実装済み機能とLaunch readinessを分けて表現します。実装済みであっても、正式公開に必要な品質・セキュリティ・UX等のGateが未完了であれば、その状態を明示します。
