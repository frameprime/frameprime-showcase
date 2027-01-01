# Engineering and Intelligence Ecosystem

## 2027-01-01｜投稿準備・修正学習 / Post preparation and feedback

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation.

X向け投稿文を投稿先ごとの設定・キャラクター・契約区分に合わせて生成し、対応する本文と自己リプライを個別に確認・コピーできます。修正・実公開文・実績を分けて記録し、同一利用者・投稿先の次回改善に活かす経路を本番接続しました。実運用による成果改善は検証中です。

Shared editorial guidance, scoped preferences, confirmed corrections and observed outcomes are separate inputs. The quality check can retain accepted draft parts and retry only a rejected part where supported; meaning-preserving caption repair is targeted when the affected caption is identifiable. See [Growth](growth.md) and [production validation](track-record.md).

## 2026-12-14｜動画演出設定 / Video decoration settings

2026年12月14日、動画演出設定（オープニング／エンディング、BGM・効果音、元音量、ロゴ、字幕スタイル、演出テンプレート）を本番環境へ配備しました。隔離環境での検証に加え、運営者による短尺Original Voiceの個別本番試験では、通常の認証済み利用経路でテンプレートの保存・再読込、18.333秒の入力から20.334秒の演出付き動画の納品、Libraryでの再生・ダウンロード、対応する修正・再出力を確認しました。初回制作は1 Credit、対応する修正は追加0 Creditsでした。全条件の本番受入が完了したことや一般利用者の実績を示すものではありません。当時の製品版v0.1.1、字幕3モード、料金・Credit消費条件、標準MP4入力4GB／270分、完成・修正版5GBの上限は変更していません。一般的なタイムライン編集ソフトの代替や全素材での成功を保証するものではありません。

On December 14, 2026, video decoration settings (opening/ending, background music and sound effects, source-audio volume, logos, caption styling and reusable decoration templates) were deployed to production. In addition to isolated verification, an operator-run short Original Voice production test through the regular authenticated user flow confirmed template saving and reloading, delivery of a 20.334-second decorated video from an 18.333-second input, Library playback and download, and supported revision and re-export. Initial creation consumed 1 Credit; the supported revision consumed 0 additional Credits. This individual test does not establish acceptance under all conditions or results for general users. At the time of that deployment, product version v0.1.1, the three caption modes, pricing and Credit rules, the 4 GB / 270-minute standard MP4 input limit and 5 GB completed/revised output limit were unchanged. This is not a full timeline editor or a guarantee for every source.

## Production processing update — 2026-11-28

The configured completed-output/revision storage limit is 5 GB per file, distinct from the 4 GB standard MP4 input limit. Operator-run production tests delivered all three modes on the same 3.899 GB, 269-minute-30-second input. Delivery at the exact configured limits or for every source is not guaranteed.

On 2026-11-28, operator-run production checks delivered Translated Captions (Japanese) and English + Japanese Dual Captions on the same 59:51, 720p input, 883 captions and 28 Credits settled for each.

On the same 59:51 source, Translated Captions (Japanese) active processing time, excluding queue/waiting, decreased from 36:18 to 19:13 (about 47%). Receipt-to-delivery was 22:07 for the later selected-language run and 23:10 for the English + Japanese Dual run. These are individual cases.

On the same 59:51 English + Japanese Dual Captions work, operator-run revision checks took about 15:47 for full rendering, 3:46 for one qualifying small caption revision and 1:50 for another (about 88% shorter than the full render). These are individual output-reservation-to-delivery measurements with different edits and positions, not a universal speed guarantee. Other revisions may require full rendering.

The current supported revision workflow keeps the source video and the latest completed output; the previous completed version is retired only after the replacement is successfully delivered. Download an earlier completed version before replacing it if needed. Older coexistence examples describe the behavior at the time.

Context-aware shared terminology normalization, per-video reserved-Credit display during creation, media access renewal during long editing, and dark-mode/price-card/legal-page readability improvements are deployed. Administrators manage the shared glossary. Users can add names and technical terms to personal dictionaries and select one for each video. The shared glossary and in-progress Credit display still need a new-generation end-to-end check, and timed media renewal still needs a live elapsed-time check.

These are operator-run production checks, not independent reviews, customer outcomes or aggregate success rates.

## v0.0.4 — Long-form video support and generation acceleration (2026-11-26)

Initial release history (36-minute input guidance at release); the updated acceptance and delivery evidence below reflects the current OS as of 2026-11-28.

- Standard-layout MP4 file inputs are accepted up to 270 minutes and 4 GB for Original Voice, Translated Captions and Dual Captions, subject to source and processing requirements. Free translation preview and embedded-caption avoidance remain limited to 2 minutes. Production delivery and 16-Credit settlement were verified for Original Voice and Translated Captions (Japanese) on the same 33:24 input. On 2026-11-28, operator-run production checks delivered Translated Captions (Japanese) and English + Japanese Dual Captions on the same 59:51, 720p input, 883 captions and 28 Credits settled for each.
- Improved video generation reliability and processing speed.
- In an operator-run production comparison on the same 33:24 Original Voice source with CTA off, end-to-end generation time decreased from about 18:00 to 13:52 (about 23%). The runs produced different cue counts; this is a case-specific measurement, not a guarantee for every input or mode.


## Engineering and quality

FramePrime uses video production and quality checks to improve subtitle presentation, rendering stability and supported revisions. The public product features and scoped verification results describe the available service; they do not disclose the internal development workflow.

## HyperFrames and video rendering

HyperFrames participates in designated FramePrime video-rendering paths; it is not a mandatory dependency for every workflow. The v0.0.3 improvements focused on subtitle visibility, rendering stability and support for different frame rates.

An individual production check on a previously failing source showed approximately 86% lower visual comparison error. Image-CTA delivery, subtitle revision and zero additional revision Credits were confirmed. Generation conditions differed; this is not a service-wide success or speed measure.

## Public verification

See [track record and verification](track-record.md) for dated, scoped results and limitations. The service is evaluated by its current capabilities and delivered results, not by the development tools used to build it.
