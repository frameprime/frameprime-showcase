# Growth

2027年1月2日：確定済みの独立キャラクターシートを、同じログイン所有者の既定（または唯一の）X投稿先の本文・自己リプライ生成に接続しました。口調・絵文字・指定語尾を反映し、絵文字数・固定語尾を品質確認します。他の投稿先には混在させません。短い動画は根拠量に応じた原稿とし、長文のための水増しは行いません。

January 2, 2027 JST: confirmed independent character sheets are now connected to main and self-reply draft generation for the authenticated owner's default (or sole) X destination. Tone, emoji preference and configured endings are applied; emoji count and fixed endings are checked. Other destinations retain their own settings. Draft length follows source evidence rather than padding short videos.

隔離回帰・本番設定と配備ソースの読戻しで独立した3設定の接続を確認。今回の変更後の新規実生成、長尺動画の長文品質および成果学習は今後の実運用で確認します。

Isolated regression and live configuration/source readback confirmed the three separate bindings; no new paid video generation was run for this change. Long-source draft quality and routine-use outcome learning remain under evaluation.

## v0.1.4｜Personalized post preparation and learning — January 1, 2027 JST

共通の編集・投稿知識を活用しつつ、個々の利用者が設定した投稿先ごとに、人格・文体・修正履歴・実績を分離します。事実・権利・現行仕様を優先し、推薦の一般的な考え方を文章設計・品質確認に利用します。X非公開の順位係数を取得したものではなく、伸びることを保証しません。

```mermaid
flowchart TD
    A[Shared editorial knowledge / 共通知識] --> B[Destination-specific profile / 投稿先別設定]
    B --> C[Video, captions and post drafts / 動画・字幕・原稿]
    C --> D[User corrections / 利用者の修正]
    D --> E[Confirmed publication / 実公開文と投稿ID]
    E --> F[Observed 24h and 72h results / 独立した観測]
    F --> G[Evidence-linked improvement / 次回改善候補]
    D --> G
    G --> B
```

### Current production scope / 本番接続範囲

| 機能 / Capability | 現状 / Status |
| --- | --- |
| 投稿先別プロフィール・キャラクター・文体 / Destination-specific settings | Deployed; separate by authenticated owner and posting destination |
| X無料・長文投稿可能の契約区分 / X posting-length selection | User-selected and remembered per destination; not automatic X subscription detection |
| 投稿本文・対応する自己リプライ / Main and optional self-reply drafts | Separate generation, saving and copy; users publish manually |
| 原稿品質の確認 / Draft quality review | Check factual consistency, length and unnecessary repetition; preserve accepted drafts and retry only the failed part where supported |
| 字幕・原稿修正の学習 / Correction learning | Separate original and confirmed edits; use correction type and confirmed preferences, not stale numbers or one-off facts |
| 実公開文・投稿ID・成果 / Publication and outcomes | Separate generated, edited, copied and published text; main/reply and 24h/72h observations independently recorded where supported |
| 次回改善 / Next-generation improvement | Production path connected; complete routine-use learning cycle and outcome uplift remain unverified |

無料区分はXの加重280文字以内を確認します。長文投稿可能区分は素材の根拠量・読者・目的に応じて長さを調整します。フック、具体性、保存・共有価値、読みやすさ、事実性、自然な議論を重視します。品質チェックはすべての誤りを検出する保証ではありません。

利用者の修正や投稿実績は本人・対象投稿先に限定し、別ユーザーや別投稿先へ自動学習を混ぜません。編集から得られた好みと事実訂正、広告と自然流入、取得済みの0と欠測を区別します。比較可能な実績が十分になるまで成果学習を保留し、単一投稿から因果を断定しません。対応するX指標・取得期間はAPI・権限・実装範囲に依存します。

Shared editorial principles are informed by public guidance and testable hypotheses, not by access to proprietary X ranking weights. Learning remains private and destination-scoped; comparisons require sufficient matched evidence, with missing values and paid promotion separated from organic outcomes.

### Verification boundary / 検証範囲

個別の運営者本番試験で認証済みのX向け投稿文生成・保存・個別コピー、同一の既納品動画に対する3投稿先・5原稿の再生成経路、2件の字幕修正・再出力（追加0 Credits）と局所的な修復を確認しました。別ログインの分離は認証ロールおよび隔離ブラウザ試験で確認。すべての投稿先で新規動画を生成した実受入、本人の原稿編集から次回新規生成、実公開後の成果による改善一周は未検証です。公開できる一般顧客の改善事例や成果向上率はありません。

See the [production track record](track-record.md) and [private-learning boundary](evidence-and-private-learning.md).

X post drafts can use destination-specific profile, character and posting-length settings, with separate main-post and self-reply drafts and copy controls where configured. Supported corrections, actual published text and observed results are recorded separately; the account-scoped improvement path is deployed. Outcome improvements in routine use remain under evaluation.

Post copy attached to supported video generation costs 0 additional Credits. A draft-only regeneration path for an existing delivered video was also verified in a limited production check at 0 additional Credits; this is not a standalone text-writing service or a claim that regeneration is exposed on every screen.

Growthは、FramePrimeで**結果から学び、次の動画を良くする**ためのSurfaceです。

## 現在の到達点（2027-01-01 JST）

- **提供中：** 投稿の記録・取得できた数値の確認・次に変える点の整理。数値の自動取得はXの一部（対応する期間）に限られます。
- **月額AI動画評価：** 月額2,900円以上の現行プランの有効な契約者は、初回に個別通知へ同意して自動評価をONにすると、納品された作品の元動画冒頭3秒のAI評価・改善提案を追加Credit消費なしで利用できます。通常の字幕制作・翻訳とは独立した機能です。既存980円月額・買い切り・単発β体験は対象外です。 対象月額契約者による初回同意・制作・自動評価・結果受領までの一連の実利用は未確認です。AI評価による再生数や投稿成果の改善は保証されません。 https://frameprime.app/legal/fp-hook-ai-notice-v1
- **本番接続済み・実運用検証中：** 投稿先別のキャラクター設定、投稿文・字幕修正の差分学習、実公開文・投稿成果を次回改善へつなぐ経路。十分な比較データがなければ成果学習は保留します。
- **実績：** 公開できる利用者の改善事例・集計値はまだありません。[実績・検証結果](track-record.md)

## Product maturity

Current public status:

- **Growth Core V1: PRODUCTION**
- **Growth Auto Reflection / X exact-window collection: Production capability**
- **Overall Growth maturity: ACTIVE_EXPANSION**

This means the core learning surface exists, but available evidence and broader provider coverage are limited. Since December 10, 2026, eligible subscribers to the current monthly plans starting at JPY 2,900 may opt in to AI evaluation and improvement suggestions for the first three seconds of the source video after successful delivery, at no additional Credit charge. Separate consent for Google Gemini processing is required. Caption creation and translation remain independent. Legacy JPY 980/month, one-time purchases and the one-time beta trial are excluded. Eligible-customer end-to-end use is not yet verified; evaluation does not guarantee social media outcomes. A production surface does not mean every user has enough matched videos and observed results for personal learning. Demonstration screens with illustrative numbers are not customer outcomes or proof of performance uplift.

Metric availability depends on the social platform, API scope, account type, permissions, and FramePrime's implemented adapter coverage. A metric or provider that is not available is not fabricated.

Do not summarize Growth as either:

> “not implemented”

or

> “complete for every SNS and every metric.”

A more accurate summary is:

> “Growth Core V1 is live, while cross-platform breadth and advanced learning coverage are still expanding.”

## Principle

Growthは「AIが伸びる動画を予言する場所」ではありません。

優先するのは次の3種類のEvidenceです。

1. 投稿後に取得できた実測KPI
2. 動画側で観測できた構造
3. ユーザー自身の過去投稿との比較

## Current information architecture

### 01 投稿後の数値変化

取得可能なViews、Watch Time、Share Rate、Save Rate、Comment Rate等を扱います。

SNSや権限によって取得できる項目は異なります。

### 02 動画側の数値構造化

3s Hook、Opening Static、First Visual Change、Frame Change、Visual Evidence等、動画そのものから得られる構造を扱います。

### 03 過去動画との比較

本人の過去投稿をPersonal Baselineとして比較します。異なるSNSのraw viewsを単純ランキングすることは目的にしません。

### 04 改善レビュー

Evidenceに紐づいたNext Actionを整理します。一度に多数を変えるのではなく、比較可能なOne-change Testを重視します。

### 05 分析状況

KPI Status、Hook Evidence、Source Context、Data Coverageを表示し、どこまでEvidenceが揃っているかを明示します。

## Data integrity

FramePrimeでは、たとえば次の状態を区別する考え方を採用しています。

- measured
- not fetched
- unsupported
- provider missing
- permission failure
- acquisition failure
- not applicable

欠損値を便宜上0に置換すると、改善判断を誤るためです。

## Private Learning

Growthの学習方向は **private-first** です。

本人の過去動画、本人の実測KPI、本人の構造EvidenceからPersonal Baselineを作り、Evidence-linkedな比較へつなげます。

個人の観測データが十分にそろっている場合に、記述的な比較や探索的な関係性を示します。少ない事例でパターンを断定せず、件数と限界を踏まえて説明します。統計的因果や将来の成果を保証するものではありません。

詳細 → [Evidence-first & Private Learning](evidence-and-private-learning.md)

## Prediction boundary

動画分析は、原因候補や改善候補を示すために利用できますが、再生数・フォロワー増などの未来値を実測値のように表示することは目的にしません。また、相関を因果として断定しません。
