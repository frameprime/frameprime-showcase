# Authentication and data handling

FramePrime uses email verification. The installed web app supports a six-digit, single-use code, a resend delay and a return path for existing users. This flow depends on access to the email inbox. FramePrime does not classify it as multi-factor authentication.

The remembered-email feature may retain the last address on the device. It saves neither the code nor an authentication token.

## Access controls

Protected records use authenticated access and ownership checks, including row-level security. Private learning stays within the applicable account and posting destination. Optional analysis cannot authorize edits or disclose privileged operations.

The October 12, 2026 pre-launch review covered authentication, authorization, ownership and information exposure. It closed with no critical or high findings in scope. Its conclusions apply to the reviewed version only and confer no certification. [Report a vulnerability privately](../SECURITY.md).

## First sign-in and self-service account closure

After email verification, Home asks users to accept the terms and source conditions and acknowledge the privacy policy. A separate optional choice covers external AI processing for production, paid translation and free translation Preview. Declining leaves the corresponding features unavailable. Opening analysis requires its own consent.

Users may give a reason for closing an account, including up to 500 characters of free text. The confidential receipt link shows request receipt, deletion in progress and completion. It works without signing in, refreshes every 15 seconds while open and supports manual checks. No completion email follows. Unused Credits expire when deletion completes. Required records of grants, charges and expiry remain available for retention purposes.

## AI training and retention

FramePrime uses commercial APIs from OpenAI and Anthropic for video production. By default, neither provider trains foundation models on ordinary API inputs or outputs. FramePrime has disabled optional data sharing with OpenAI. For some customers, OpenAI may use API content to train safety classifiers and evaluate safeguards against abuse. Feedback explicitly submitted to Anthropic is subject to separate terms and may be used for training.

For video production and translation, FramePrime configures the OpenAI Responses API to avoid saving responses for later retrieval. Separate retention rules apply to abuse monitoring logs and to Anthropic API inputs and outputs. Safety or legal requirements can extend retention, so some data may remain after processing.

On December 19, 2026, the operator compared both providers’ standard commercial terms and data processing addenda (DPAs) with the API settings used in production. The operator did not verify when the providers erased individual records.

[International transfers](https://frameprime.app/legal/foreign-transfer) · [Privacy policy](https://frameprime.app/legal/privacy) · [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data) · [OpenAI safeguards](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai) · [Anthropic retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) · [Anthropic training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)

## Recovery and optional email

To help keep deleted projects and closed accounts from reappearing when an older backup is restored, FramePrime keeps a separate set of hashes for recovery checks. These records contain no videos or email addresses.

A record of account closure or identifier removal becomes eligible for deletion once all copies that could bring the old data back have expired, no hold applies and verification is complete. Until then, we review whether it is still needed. Library videos and required financial and legal records have their own retention rules.

When an account closes, we unlink eligible X video import records and unused referral codes with no associated claims from that account, subject to holds and other exceptions. We retain necessary cost records and information to prevent code reuse. Unresolved X imports may be cleared more than 60 days after their submission deadline if no media or production job is linked and checks for holds, settlement and other restrictions pass.

Signing in or creating an account does not queue a welcome email. We add your address to the welcome email queue only if you opt in separately. Sign-in verification emails are handled independently.
