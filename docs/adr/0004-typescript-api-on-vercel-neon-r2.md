# TypeScript API on Vercel with Neon and Cloudflare R2, in one repo with the iOS app

The server is a TypeScript API built with Hono, Drizzle and Postgres. It lives in this repo next to the iOS app, each app in its own folder (`api/`, `ios/`, and later `web/`) with no shared workspace, and the iOS client is generated from the API's OpenAPI contract.

Python was considered because the product leans heavily on AI. But the AI here is calls to a hosted model (chat, images, schema-constrained output), and TypeScript covers that just as well as Python, for Anthropic, OpenAI and Google alike, through the Vercel AI SDK or each provider's own TypeScript SDK. TypeScript is also the author's main language and matches a setup already proven in another project. And one Zod schema of the Plan can both validate the Coach's output and define the API contract. If real machine-learning work appears, such as server-side pose estimation, it goes into a separate Python service.

## Hosting

The API runs on Vercel Functions pinned to Frankfurt (`fra1`). The database is Neon Postgres in Frankfurt, and posture photos are in a Cloudflare R2 bucket under EU jurisdiction. Vercel's function duration covers the Coach's long calls, and the future web panel can run on the same platform. Rejected alternatives:

- **Render:** its free Postgres is deleted 30 days after creation.
- **Supabase:** its functions stop at 150 s, which is tight for the Coach.
- **Railway:** the free plan has no region choice.
- **Cloudflare Workers:** EU processing is not guaranteed below Enterprise.

## Consequences

- Vercel Hobby forbids commercial use, and going over its limits pauses the account. Moving to Vercel Pro is part of the launch.
- Coach calls stream, and each one must finish within the function limit: 300 s on Hobby, 800 s on Pro.
- Function request bodies are capped at 4.5 MB. So photos go straight from the phone to R2 through short-lived pre-signed upload URLs, never through the API.
- The function region must stay pinned to `fra1`, because Vercel's default region is in the US. R2's EU jurisdiction is fixed when the bucket is created.
- Neon's free plan scales to zero, so the first query after a quiet spell is slower.
