# Safety and Quality

## January 1, 2027 JST — Post-copy and caption quality review

Supported X drafts are checked for destination settings, posting-length budget, factual consistency and unnecessary repetition. Accepted parts are retained where only another draft requires repair. For high-confidence caption issues, supported repairs can be restricted to affected captions without changing normal caption timing. Unconfirmed facts are not fabricated to reach a target length. This is not a guarantee that every language or error will be detected. See [Growth](growth.md) and [production verification](track-record.md).

## 2026-12-14｜動画演出設定 / Video decoration settings

2026年12月14日、動画演出設定（オープニング／エンディング、BGM・効果音、元音量、ロゴ、字幕スタイル、演出テンプレート）を本番環境へ配備しました。隔離環境での検証に加え、運営者による短尺Original Voiceの個別本番試験では、通常の認証済み利用経路でテンプレートの保存・再読込、18.333秒の入力から20.334秒の演出付き動画の納品、Libraryでの再生・ダウンロード、対応する修正・再出力を確認しました。初回制作は1 Credit、対応する修正は追加0 Creditsでした。全条件の本番受入が完了したことや一般利用者の実績を示すものではありません。当時の製品版v0.1.1、字幕3モード、料金・Credit消費条件、標準MP4入力4GB／270分、完成・修正版5GBの上限は変更していません。一般的なタイムライン編集ソフトの代替や全素材での成功を保証するものではありません。

On December 14, 2026, video decoration settings (opening/ending, background music and sound effects, source-audio volume, logos, caption styling and reusable decoration templates) were deployed to production. In addition to isolated verification, an operator-run short Original Voice production test through the regular authenticated user flow confirmed template saving and reloading, delivery of a 20.334-second decorated video from an 18.333-second input, Library playback and download, and supported revision and re-export. Initial creation consumed 1 Credit; the supported revision consumed 0 additional Credits. This individual test does not establish acceptance under all conditions or results for general users. At the time of that deployment, product version v0.1.1, the three caption modes, pricing and Credit rules, the 4 GB / 270-minute standard MP4 input limit and 5 GB completed/revised output limit were unchanged. This is not a full timeline editor or a guarantee for every source.

完成動画・修正版の保存上限は1ファイル5GB（標準MP4入力4GB）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。

同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

変更字幕の画像確認・字幕結合、接続境界のデコード、完成MP4の保存後照合を行いました。全字幕を独立して目視したものではなく、長尺全素材の保証ではありません。

## v0.0.4 — 長時間動画への対応拡張・生成高速化（2026-11-26）

**もっと長く、もっと速く。**

- 動画生成は最大270分・4GBまで（標準配置のMP4ファイル入力）。
- 長時間動画の字幕生成に対応し、生成の安定性を向上。字幕描画・参照映像生成・画像検証を高速化。
- 同一の33分24秒の素材によるOriginal Voice本番検証で、総処理時間18分00秒→13分52秒（約23％短縮）を確認しました。

同一入力素材を使用した個別事例です。新規AI生成のため字幕数は異なり、全素材・全モードの処理時間を保証するものではありません。33分24秒の素材でOriginal Voice（13分44秒）と選択言語字幕・日本語（19分19秒）の本番納品および各16 Creditsの精算を確認済みです。2026年11月28日には同一59分51秒・720p素材で選択言語字幕（日本語）と英日2言語同時字幕の本番納品および各28 Creditsの精算を確認しました。各883字幕。無料翻訳プレビュー・焼き込み字幕回避は2分以内です。


FramePrimeは、生成処理の成功だけでなく、最終成果物が要求された状態になっているかを確認することを重視します。

## v0.0.3 品質改善と確認範囲

CTA同時表示時の字幕欠落検査、描画停止時の自動回復、描画前フレームレート正規化を追加・強化しました。実際に失敗した素材で画像CTA付き生成と字幕Revisionが本番成功し、代表字幕24/24の検査を確認しました。検査を緩めて納品するのではなく、比較映像の整合を改善する方針です。全動画・全障害からの回復を保証するものではありません。

## Subtitle coverage

字幕では、動画内の必要な発話・情報が不必要に欠落しないことを重視します。

## Collision avoidance

字幕・テロップが重要な映像要素と衝突する場合、表示位置を調整できる設計を採用します。

## Source-grounded audio safety

FramePrimeでは、source audio / transcriptの根拠が不足・曖昧な場合に unsupported subtitle を創作で埋めるより、fail-closedを優先します。

詳細 → [Subtitle & audio safety](subtitle-and-audio-safety.md)

## Revision workflow

完成後の修正は、元の制作処理と区別したRevisionとして扱い、修正後の成果物が成立していることを確認します。

## Fail-closed thinking

検証不能な状態を成功として扱うより、未成立・取得不能・失敗を区別して残すことを優先します。

## Non-blocking analysis

投稿後分析や補助的な動画分析は、動画生成そのものの成功条件と不用意に結びつけないことを重視します。

## Public disclosure boundary

このShowcaseは安全設計の考え方を説明するものであり、内部の閾値、provider別判定、private prompt、privileged path、復旧手順等を公開するものではありません。
