# Security and Authentication Posture

This document describes FramePrime's **public security/authentication posture** at a high level.

It is not a security certification and does not publish private implementation details, secret values, internal privileged routes, or exploit-relevant recovery procedures.

## Authentication — passwordless email OTP

FramePrime currently uses **email-based passwordless authentication**.

For the PWA / Home Screen flow, the implemented path includes:

- email address entry,
- **6-digit email OTP**,
- one-time-code input support,
- resend cooldown,
- existing-user return flow.

## Why email OTP instead of a FramePrime password

The current design rationale is to **minimize the credential surface that FramePrime asks users to create and manage**.

In practical terms:

- the user does not create another FramePrime-specific password,
- sign-in proof is tied to control of the user's email inbox,
- mobile/PWA login remains low-friction,
- password-reset/recovery UX is not introduced as another FramePrime-specific credential workflow,
- the authentication provider performs the verification flow rather than FramePrime storing a custom password system.

This is a product/security tradeoff, not a claim that email OTP is universally stronger than every password/MFA design.

FramePrime does **not** present the current email-OTP flow as multi-factor authentication.

## What is remembered

For convenience, FramePrime may remember the **last login email address** on the device.

The implementation contract explicitly keeps:

- OTP **not persisted**,
- auth token **not persisted by the remembered-email feature**.

Remembered email is a usability aid, not an authentication credential.

## Access-control principles

Publicly relevant security principles include:

- owner-scoped access for user data,
- Row Level Security / authenticated-user boundaries on protected data paths,
- no customer data should become another user's learning corpus by default,
- private-learning reads remain same-user / owner scoped,
- internal privileged authority is not exposed as a normal client capability,
- secrets and credentials are excluded from this public repository.

## Secret handling

FramePrime's public documentation and Showcase intentionally exclude secret values.

Public GitHub should not contain:

- API keys,
- access / refresh tokens,
- passwords,
- private keys,
- webhook signing secrets,
- privileged backend credentials.

## Security and reliability boundaries already visible in the product design

Several technical contracts are relevant to security or integrity even when they are not traditional login features:

- fail-closed behavior when source evidence is insufficient,
- no silent conversion of missing data into measured zero,
- owner-scoped Private Learning,
- read-only / non-authoritative evaluation mirrors,
- no analysis provider receives video-authoring authority merely by being connected,
- future MCP / Agent access is required to preserve the same ownership / safety / credit rules as the GUI.

## Formal pre-launch security audit — completed

FramePrime's **formal pre-launch authentication / authorization / information-leakage audit (October 12, 2026) is completed within its defined scope**. At closure, the audit had **0 Critical / High findings**.

The reviewed high-level areas included:

- OTP behavior,
- RLS / ownership boundaries,
- secret exposure,
- IDOR-style authorization failures,
- public/private permission boundaries,
- confirmation that no Critical / High defect remained at closure.

This completion does **not** validate later production changes or general-availability launch E2E, and does **not** mean that FramePrime is security-certified, that every possible vulnerability has been eliminated, or that future releases no longer require security review.

Therefore this repository should not be summarized as:

> “FramePrime security is fully audited/certified.”

A more accurate description is:

> “FramePrime completed its formal pre-launch authentication / authorization / information-leakage audit with 0 Critical / High findings at closure, while continuing to treat security review as an ongoing requirement.”

## Vulnerability reporting

Do not disclose suspected vulnerabilities through a public Issue.

See [SECURITY.md](../SECURITY.md) for the private reporting path.

## First sign-in and self-service account closure

初回のメール認証（OTP）が成功してログインした後、Home上の一画面で利用条件と外部AI処理を確認します。チェックは2個（利用規約・素材の利用条件への同意とプライバシーポリシーの確認は必須、通常動画制作・有料翻訳字幕制作・無料翻訳Previewの外部AI処理への同意は任意）で、詳細は5つのリンクから確認できます。認証前には表示せず、同意済みであれば制作・無料Previewの開始時に再同意ポップアップは表示しません。AI処理に同意しない場合は該当機能を利用できません。退会手続きや月額AI動画評価の個別同意は別管理です。

After the first successful email verification (OTP) and sign-in, a single consent dialog on Home presents two checkboxes: required acceptance of the terms and source-material conditions and acknowledgment of the privacy policy; and optional consent to external AI processing for standard video creation, paid translated-caption creation and free translation Preview. Five links provide the detailed notices. No consent dialog appears before authentication or repeats when starting creation or free Preview after consent. Declining AI processing leaves the relevant features unavailable. Account closure and separate consent for monthly AI video evaluation remain separate.

退会理由は任意で、「その他」には最大500文字の任意自由記述欄があります。退会確定直後には受付画面へ移動し、受付と実際の削除完了を区別します。確認リンクを保存すれば、ブラウザを閉じても後からログインなしで進捗を確認できます。画面上の三段階（退会受付、アカウント・データ削除、退会完了）は実際の処理状況を示し、表示中は15秒ごとに確認し、手動確認時には応答と最終確認時刻を表示します。完了メールは送信しません。実削除完了時に未使用Creditは失効し、発行・利用・失効の台帳は必要な記録として保持されます。

Giving a closure reason is optional; Other provides an optional free-text field of up to 500 characters. Confirmation opens a receipt/status page immediately, distinguishing receipt from actual deletion completion. Save the confidential status link to check progress later without signing in, even after closing the browser. The page shows three actual stages (request received, account and data deletion, closure complete), checks every 15 seconds while open, and displays feedback and the last check time for manual refresh. No completion email is sent. Unused Credits expire when deletion actually completes; issuance, usage and expiry records are retained as required.

## 外部AIの学習利用と保存 / AI training and retention

FramePrimeが動画制作に使うOpenAIとAnthropicの商用APIでは、通常の入力と出力は既定で基盤モデルの学習に使われません。FramePrimeはOpenAIへの任意のデータ共有を無効にしています。OpenAIは一部の利用者について、不正利用を防ぐためにデータを安全性分類器の学習や評価に使う場合があります。Anthropicに明示的に送ったフィードバックには、学習利用を含む別の条件が適用されます。

FramePrimeは通常制作と翻訳で、OpenAIのResponses APIの応答を後から呼び出せる形で保存しないよう指定しています。不正利用の監視ログやAnthropicのAPI入出力には、それぞれの保持条件が適用されます。安全対策や法令対応で保存が長引く場合があり、すべてのデータが処理直後に消えるわけではありません。

2026年12月19日、運営者は両社の標準契約とデータ処理に関する補足契約（DPA）を、本番で使うAPIの設定と照合しました。個々のデータが事業者側で実際に消去された日時は確認していません。

FramePrime uses commercial APIs from OpenAI and Anthropic for video production. By default, neither provider trains foundation models on ordinary API inputs or outputs. FramePrime has disabled optional data sharing with OpenAI. For some customers, OpenAI may use API content to train safety classifiers and evaluate safeguards against abuse. Feedback explicitly submitted to Anthropic is subject to separate terms and may be used for training.

For video production and translation, FramePrime configures the OpenAI Responses API to avoid saving responses for later retrieval. Separate retention rules apply to abuse monitoring logs and to Anthropic API inputs and outputs. Safety or legal requirements can extend retention, so some data may remain after processing.

On December 19, 2026, the operator compared both providers’ standard commercial terms and data processing addenda (DPAs) with the API settings used in production. The operator did not verify when the providers erased individual records.

[国外提供について / International transfers](https://frameprime.app/legal/foreign-transfer) · [プライバシーポリシー / Privacy policy](https://frameprime.app/legal/privacy)

[OpenAI のデータ管理 / OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data) · [OpenAI の安全対策 / OpenAI safeguards](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai) · [Anthropic の保持条件 / Anthropic retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) · [Anthropic の学習利用 / Anthropic training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)

## 削除後の復旧と任意メール / Recovery and optional email

削除した作品や退会済みのアカウントが、古いバックアップから再び表示されるのを防ぐため、復旧時に照合する記録を別に保管します。この記録には照合用のハッシュ値を使い、動画本体やメールアドレスは含めません。

退会や識別子の切離しに関する照合記録は、古いデータを復元できるコピーがすべて失効し、保全の必要がなく、照合が済んだ時点で消去対象とします。条件を満たさない間は、引き続き保管の必要性を見直します。ライブラリの動画や会計・法務記録には、それぞれの保存条件が適用されます。

退会時には、保全などが必要な場合を除き、対象のX動画取得記録と紹介履歴のない未使用コードからアカウントとの紐付けを外します。必要な原価記録とコードの再利用を防ぐ情報は残します。Xの取得結果が未確定で、受付期限から60日を超え、素材や制作処理との関連がない記録は、保全や精算などの条件を確認して整理します。

ログインや登録だけで、任意のWelcomeメールの送信待ちにアドレスを登録することはありません。お客様が個別に同意した場合にだけ登録します。ログイン用の認証メールは別に扱います。

To help keep deleted projects and closed accounts from reappearing when an older backup is restored, FramePrime keeps a separate set of hashes for recovery checks. These records contain no videos or email addresses.

A record of account closure or identifier removal becomes eligible for deletion once all copies that could bring the old data back have expired, no hold applies and verification is complete. Until then, we review whether it is still needed. Library videos and required financial and legal records have their own retention rules.

When an account closes, we unlink eligible X video import records and unused referral codes with no associated claims from that account, subject to holds and other exceptions. We retain necessary cost records and information to prevent code reuse. Unresolved X imports may be cleared more than 60 days after their submission deadline if no media or production job is linked and checks for holds, settlement and other restrictions pass.

Signing in or creating an account does not queue a welcome email. We add your address to the welcome email queue only if you opt in separately. Sign-in verification emails are handled independently.

[検証範囲 / What we tested](track-record.md) · [プライバシーポリシー / Privacy policy](https://frameprime.app/legal/privacy)
