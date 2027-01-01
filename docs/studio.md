# Studio｜AIで作った動画を、必要なところだけ仕上げる

## 2027-01-01｜字幕修正を次回改善へ / Caption correction learning

対応する確定字幕修正の差分と修正理由を、本人・対象投稿先の次回の翻訳字幕・投稿文生成に活かす経路を本番接続しました。個別の運営者試験で2件の英語字幕修正と追加0 Creditsの再出力、対応する局所修復を確認しました。正常な字幕・時刻を維持し、数値・対象範囲・増減方向の意味を確認します。全言語・全誤訳の完全検出、次回すべての素材への改善、成果向上を保証するものではありません。

The supported caption-correction path records confirmed differences and correction types for subsequent translation and post preparation within the same user and destination. An operator-run production check confirmed two English caption corrections and re-export at 0 additional Credits, with targeted repair in a subsequent check. Routine next-generation improvements remain under evaluation. See [Growth](growth.md).

## 2026-12-14｜動画演出設定 / Video decoration settings

2026年12月14日、動画演出設定（オープニング／エンディング、BGM・効果音、元音量、ロゴ、字幕スタイル、演出テンプレート）を本番環境へ配備しました。隔離環境での検証に加え、運営者による短尺Original Voiceの個別本番試験では、通常の認証済み利用経路でテンプレートの保存・再読込、18.333秒の入力から20.334秒の演出付き動画の納品、Libraryでの再生・ダウンロード、対応する修正・再出力を確認しました。初回制作は1 Credit、対応する修正は追加0 Creditsでした。全条件の本番受入が完了したことや一般利用者の実績を示すものではありません。当時の製品版v0.1.1、字幕3モード、料金・Credit消費条件、標準MP4入力4GB／270分、完成・修正版5GBの上限は変更していません。一般的なタイムライン編集ソフトの代替や全素材での成功を保証するものではありません。

On December 14, 2026, video decoration settings (opening/ending, background music and sound effects, source-audio volume, logos, caption styling and reusable decoration templates) were deployed to production. In addition to isolated verification, an operator-run short Original Voice production test through the regular authenticated user flow confirmed template saving and reloading, delivery of a 20.334-second decorated video from an 18.333-second input, Library playback and download, and supported revision and re-export. Initial creation consumed 1 Credit; the supported revision consumed 0 additional Credits. This individual test does not establish acceptance under all conditions or results for general users. At the time of that deployment, product version v0.1.1, the three caption modes, pricing and Credit rules, the 4 GB / 270-minute standard MP4 input limit and 5 GB completed/revised output limit were unchanged. This is not a full timeline editor or a guarantee for every source.

**Studioは、FramePrimeで制作した動画を確認し、気になる部分を修正して仕上げるPC専用機能です。** 動画編集を一から組み立て直すのではなく、完成した動画を見て「ここの字幕を直したい」「見せ方を調整したい」という作業を進めやすくすることを目指しています。

FramePrimeでは、動画ファイルのアップロードからAIによる動画制作、完成動画の確認、対応する修正、SNS投稿文の準備までを一つのサービスで扱います。Studioはそのうち、**完成後の仕上げと修正**を担当します。

[FramePrime公式サイト](https://frameprime.app/) · [公式の制作ガイド](https://frameprime.app/features/guide/) · [料金とCredits](credits-and-revisions.md) · [よくある質問](faq.md)

## 現在の修正・再出力（2026-11-28）

スマートフォンではPC版Studioとは別の簡易字幕修正画面を利用できます。完成動画・修正版の保存上限は1ファイル5GB（標準MP4入力4GB）。運営者の本番試験では3.899GB・269分30秒の同一素材で3モードの納品を確認済みです。上限値ちょうどの制作や全素材の成功は保証しません。

長尺の字幕を区間単位で選択・編集できます。同じ59分51秒の英日2言語字幕作品で、従来の全尺再出力約15分47秒に対し、対応する少数字幕修正で約3分46秒、別の少数字幕修正で約1分50秒（約88%短縮）の本番事例を確認しました。出力受付から納品までの個別測定です。変更内容・位置・条件は異なり、すべての修正での速度向上を保証するものではありません。対応範囲外では全尺再出力となります。

現行の通常の修正版出力は元動画と最新の完成動画を保持し、新しい修正版が正常に納品された後に旧完成版を整理します。以前の完成版が必要な場合は出力前に保存してください。過去の修正版共存例は当時の仕様です。

長時間編集中の動画アクセスURLの自動更新は本番適用済みです。実時間経過による本番確認は未実施です。個別の自社本番検証であり、一般顧客・第三者による利用実績や全素材の成功率ではありません。

## Studioでは何ができる？

| 対応する編集項目 | 何をするための機能？ |
| --- | --- |
| 字幕（Subtitles） | 生成された字幕の内容やタイミングを確認し、対応する部分を修正する |
| タイトル（Title） | 動画のタイトルなど、表示する内容を整える |
| サムネイル（Thumbnail） | 動画の見せ方に関わるサムネイル設定を整える |
| CTA | 視聴者への案内や次の行動につながる表示を調整する |
| カット（Cut） | 対応範囲で動画のカットを調整する |
| 修正・再書き出し | 対応する修正を保存し、修正版の動画を書き出して受け取る |

**注意：** 上記はStudioで扱う編集領域です。すべての編集項目について、任意の素材・設定での操作や再書き出しが本番検証済みという意味ではありません。実際に確認できた操作は下記の「本番で確認した修正例」をご覧ください。

## 実際のBefore／After｜字幕のない動画から字幕付き動画へ

[実際のBefore／After動画・9秒地点の字幕部分の拡大比較を見る](https://frameprime.app/features/guide/#comparison)

**Before：** 字幕のない元動画。

**After：** FramePrimeで字幕を追加した完成動画。

同じ約18秒の動画による制作例です。**この画像はAIによる字幕付き動画制作のBefore／Afterであり、Studioの全編集機能を実証する画像ではありません。** 実際の比較動画は[公式サイト](https://frameprime.app/)で案内しています。字幕の表示品質や編集結果は素材・設定によって異なります。

## 完成した動画の字幕を直すには？

以下は、**2026年11月23日にPCで本番確認した字幕1か所の修正例**に基づく操作の流れです。

1. **完成動画を開く。** 動画の納品画面から、PCで「字幕・動画を修正」を選びます。
2. **気になる字幕を直す。** 修正画面で該当する字幕の文字を編集します。
3. **変更を保存する。** 修正した字幕内容を保存します。
4. **修正版を書き出す。** 対応する再書き出し処理を行います。
5. **修正版を確認・ダウンロードする。** 書き出された動画を受け取り、表示内容を確認します。

この2026年11月23日の確認では、**元の納品動画を残したまま修正版をダウンロードでき、追加Credit消費は0**でした。現在は最新版への置換方式であり、上記の保持条件が適用されます。字幕の文字修正1か所の本番実績であり、すべての字幕編集・カット・CTA・サムネイル等について同じ操作が検証済みとは限りません。

**画面を見る：** [公式の制作ガイド](https://frameprime.app/features/guide/) ／ [FramePrimeのアプリを開く](https://frameprime.app/)

*画面資料について：上のBefore／Afterは実際の制作結果です。Studioの編集画面そのもののスクリーンショットは、この公開リポジトリにはまだ収録されていません。ログイン後の画面構成や操作できる項目は、実際のアプリ画面でご確認ください。*

## 編集ソフトとの違い

Premiere ProやCapCutのような編集ソフトは、タイムライン上で細かい編集を自由に組み立てる用途にも向いています。

一方、**FramePrimeは「動画をAIで作る → 完成を確認する → 必要なところを直す → 投稿の準備をする」という流れをまとめること**を重視しています。

- **FramePrimeが向いている場合：** 難しい編集操作を最初から覚えるより、動画をアップロードしてAIに制作を支援してもらい、完成後は必要な修正に集中したい場合。
- **一般的な編集ソフトが向いている場合：** 複雑なタイムライン編集、多数の素材の細かい合成、自由度の高い演出など、FramePrimeの対応範囲を超える編集を行いたい場合。

両者は必ずしも置き換え関係ではありません。必要に応じて使い分けられます。

## Credits｜修正にも投稿文にも、追加消費はありません

| 作業 | Credits |
| --- | ---: |
| 入力動画2分以内の対応する新規動画制作 | 1 Credit |
| 対応する完成後の修正・再書き出し | **追加0 Credits** |
| 対応する動画生成時に付随するSNS投稿文・ハッシュタグの準備 | **追加0 Credits** |

**動画制作時にSNS投稿文を作成するか、作成しないかによって、その動画制作で消費するCreditsは変わりません。** 投稿文の単独新規作成は現在提供しておらず、過去の投稿準備履歴は閲覧できます。

なお、**新しい動画制作や、対応範囲外の再生成まで無制限に無料という意味ではありません。** 標準配置のMP4ファイル入力は最大270分・4GBまでです。長尺動画はすべての素材の制作成功や長尺Revisionを保証しません。詳しくは[料金とCredits](credits-and-revisions.md)をご確認ください。

## 利用環境と現在の確認範囲

- **PC：** Studioの対象環境です。
- **スマートフォン：** PC版Studio全体は対象外です。専用の簡易字幕修正画面で対応する字幕修正・再出力を行えます。
- **本番確認済み：** 2026年11月23日、PCで字幕1か所を修正・保存し、修正版の再書き出し・ダウンロード、元動画の保持、追加0 Creditsを確認しました。
- **個別に未検証の範囲：** すべてのTitle / Thumbnail / CTA / Cut操作、すべての字幕タイミング編集、全素材・端末での成功率など。今後の機能追加も、提供開始・本番検証が確認されるまでは利用可能と断定しません。

字幕の文字とタイミングを編集する画面はありますが、非常に短い字幕区間を自動補正する機能まで本番提供済みとは案内していません。必要に応じて手動で調整する場合があります。

## FramePrime全体の中での位置づけ

```text
動画をアップロード
      ↓
AIで動画を制作・字幕を追加
      ↓
完成動画を確認
      ↓
Studioで必要なところを修正（PC）
      ↓
SNS投稿文・ハッシュタグを準備
      ↓
ユーザー自身がSNSへ投稿
```

Studioは**いまの動画を仕上げる機能**です。投稿後の実測結果を記録・分析して次の動画の改善に活かす機能とは役割が異なります。SNSへの投稿そのものは現在ユーザー自身が行います。

[OS全体の概要](overview.md) · [基本ワークフロー](workflow.md) · [FAQ](faq.md)
