# LLM providers for the Coach

Checked 2026-12-10 against the vendors' official docs (sources at the end). Prices are in USD per 1M tokens, as input / cached input / output, and output prices include reasoning or thinking tokens. Prices and model names change every few months, so re-check before relying on them.

## Candidate models per Coach task

| Coach task | Anthropic | OpenAI | Google |
|---|---|---|---|
| Interview chat (cheap, fast) | Claude Haiku 5.5: 0.10 / – / 0.50 | `gpt-6-luna`: 0.10 / 0.01 / 0.50 | `gemini-3.5-flash-lite`: 0.30 / 0.03 / 2.50 |
| Posture Assessment (vision) | Claude Opus 5.5: 4 / 0.20 / 20, or Sonnet 5.5: 2 / – / 10 | `gpt-6.1-terra` ("visual reasoning"): 1 / 0.05 / 5 | `gemini-4-hydrogen`: 1.50 / 0.075 / 7.50 |
| Plan writing and Check-in review | Claude Opus 5.5 or Sonnet 5.5 | `gpt-6.2-sol`: 2 / 0.10 / 10. Flagship `gpt-6.2-astra`: 8 / 0.40 / 40 | `gemini-4-neon`: 3 / 0.15 / 15. Strongest: `gemini-4-carbon`, 4 / 0.20 / 20 |

- No published benchmark covers Polish, schema-constrained planning under many constraints, or posture photos. So the choice has to come from our own evaluation on the same inputs.
- All three providers accept images together with schema-constrained JSON output, and so does the Vercel AI SDK (`ai`) for all three [OpenAI 7,8; Google 4,5; Vercel 22,23].
- Schema limits:
  - OpenAI strict schemas require every field to be listed as required and allow up to 1,000 enum values [8].
  - Gemini ignores some keywords (such as `minLength` and `uniqueItems`) and rejects overly complex schemas [Google 5].

  Either way, the Plan Guardrails still re-check everything.
- Image cost is small:
  - OpenAI: up to about 3,000 tokens per high-detail image [7].
  - Gemini at `media_resolution: high`: 1,120 tokens per image [Google 4].

## EU processing and data handling

| Route | EU processing | Price uplift | Used for training | Retention | Zero data retention |
|---|---|---|---|---|---|
| Anthropic API | **None**: `inference_geo` is `global` or `us` only [Anthropic 19] | – | No, by default [16] | Up to 30 days; flagged content up to 2 years [17] | Through sales, per organisation [18] |
| Claude on Google Cloud | `eu` multi-region for Opus, Sonnet and Haiku 5.5 [Anthropic 21] | +10% | No | Google Cloud terms | Google Cloud terms |
| Claude on Amazon Bedrock | `eu.` model prefix for the 5.5 models [Anthropic 22] | +10% | No | AWS terms | AWS terms |
| OpenAI API | `eu.api.openai.com`, needs sales approval; image support in the region needs extra approval [OpenAI 11] | +10% on gpt-6.x | No, by default [10] | Abuse logs up to 30 days; Responses API state 30 days unless `store: false` [10] | Through sales; flagged images kept even then [10] |
| Gemini Developer API | **None**: global pool [Google 9]. The free tier must not be used for apps serving EEA users and is used to improve Google products [6] | – | Free: yes. Paid: no [6] | Paid: abuse logs 55 days [7] | No; Google points to Vertex [8] |
| Gemini on Vertex AI (Agent Platform) | `eu` multi-region for Gemini 4 and the 3.x Flash models. `gemini-3.1-pro-preview` is global only [Google 11,12] | +10% | No, without permission [13] | `gemini-4-carbon` and `gemini-4-neon` log **all** prompts and responses for up to 30 days; flagged prompts up to 90 days [14] | Configurable [13] |
| Vercel AI Gateway | EU inference (+5%) plus the EU entry endpoint `eu.ai-gateway.vercel.sh`; usage metadata and billing are stored in the US [Vercel 19,20] | No token markup [17] | – | Prompts and responses are not stored [18] | Per request on paid plans. Gemini qualifies only through Vertex; OpenAI only "with safety retention" [18] |

## Gotchas

1. Never use the Gemini free tier. It is barred for apps serving EEA users, and its data is used to improve Google's products.
2. There is no EU option on Anthropic's own API. EU-only processing of Claude goes through Google Cloud or Bedrock.
3. On Vertex, Gemini 4 Carbon and Neon keep every prompt and response, photos included, for up to 30 days. Prefer Hydrogen for photos, or accept and disclose that retention.
4. OpenAI's EU residency and image approvals go through sales, so ask early because they take time.
5. The AI SDK's OpenAI provider defaults `store` to true, which means 30 days of retention. Set it to false.
6. Gemini's terms forbid clinical practice and medical advice. Posture Observations must read as non-medical hypotheses.
7. Keep personal data out of JSON schemas: Anthropic caches schemas for up to 24 hours, separately from prompts [Anthropic 18].
8. `gemini-3.8-flash` doubles in price on 2027-01-01.

## Sources

**Anthropic**
- [16] https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training
- [17] https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
- [18] https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- [19] https://platform.claude.com/docs/en/manage-claude/data-residency
- [21] https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed
- [22] https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy
- Claude prices: Anthropic's model table as of 2026-11-03

**OpenAI**
- [1] https://developers.openai.com/api/docs/pricing
- [2] https://developers.openai.com/api/docs/models
- [7] https://developers.openai.com/api/docs/guides/images-vision
- [8] https://developers.openai.com/api/docs/guides/structured-outputs
- [10] https://developers.openai.com/api/docs/guides/your-data
- [11] https://developers.openai.com/api/docs/guides/data-residency
- [13] https://openai.com/policies/data-processing-addendum/

**Google**
- [1] https://aistudio.google.com/docs/pricing
- [2] https://aistudio.google.com/docs/models
- [4] https://aistudio.google.com/docs/media-resolution
- [5] https://aistudio.google.com/docs/structured-output
- [6] https://aistudio.google.com/docs/terms
- [7] https://aistudio.google.com/docs/usage-policies
- [8] https://aistudio.google.com/docs/zdr
- [9] https://firebase.google.com/docs/ai-logic/locations
- [10] https://cloud.google.com/vertex-ai/generative-ai/pricing
- [11] https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency
- [12] https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/supported-capabilities
- [13] https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention
- [14] https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/abuse-monitoring

**Vercel**
- [17] https://vercel.com/docs/ai-gateway/pricing
- [18] https://vercel.com/docs/ai-gateway/security-and-compliance/zdr
- [19] https://vercel.com/docs/ai-gateway/security-and-compliance/regional-inference
- [20] https://vercel.com/docs/ai-gateway/security-and-compliance/regional-hosting
- [22] https://ai-sdk.dev/providers/ai-sdk-providers
- [23] https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data
