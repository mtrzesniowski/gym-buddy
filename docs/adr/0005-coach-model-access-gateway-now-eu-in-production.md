# The Coach reaches models through Vercel AI Gateway while testing, and production must process in the EU

During personal testing, the Coach calls models through Vercel AI Gateway. One key covers Anthropic, OpenAI and Google, tokens carry no markup, and switching models is a configuration change, so comparing models on the same inputs is cheap. Each Coach task has its own model setting in server configuration: the Interview, the Posture Assessment, plan writing and the Check-in review.

Before launch, hard requirements fix the production route, not price:

- processing in the EU,
- no training on our data,
- no retention of posture photos, or as little as possible.

Neither Anthropic's own API nor Google's Gemini Developer API offers EU processing. Gemini's free tier is also barred for apps serving users in the EEA. That leaves these candidates:

- AI Gateway with EU inference and zero data retention,
- Google Cloud's `eu` endpoint, which serves both Claude and Gemini under one processor,
- OpenAI's EU endpoint, after OpenAI's sales team approves it.

The route is chosen after the model comparison. The evidence is in [docs/research/llm-providers.md](../research/llm-providers.md).

## Consequences

- Model names live only in configuration, never in Coach logic.
- Only the author's own data, sent with consent, goes through the testing route. No other Athlete's data uses it.
- Some candidates keep data even on an EU route. Gemini 4 Carbon and Neon on Vertex log every prompt and response for 30 days, and OpenAI keeps images flagged by its safety classifier. If such a model wins for a task that handles photos, the retention is disclosed to Athletes or the task moves to another model.
