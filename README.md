# Bill Buster

Paste a bill, pay less. Built for the Convex "All Gas" Hackathon.

Paste the content of a bill email (internet, mobile, insurance, subscriptions), or add the bill manually. Bill Buster extracts what you pay, checks competitor and vendor promo pricing with Firecrawl, drafts a negotiation email and a phone script with OpenAI, and sends the email through AgentMail once you approve. A live dashboard tracks your bills and total savings.

Live app: https://blessed-scorpion-677.convex.site/

## Demo

[![Bill Buster demo video](https://img.youtube.com/vi/jZWoIH1JpZU/hqdefault.jpg)](https://youtu.be/jZWoIH1JpZU)

## Stack

- Frontend: Vite + React + TypeScript + Tailwind, served from Convex via the `@convex-dev/static-hosting` component (`*.convex.site`)
- Backend: Convex (queries, mutations, actions, crons, HTTP actions, realtime subscriptions)
- Auth: `@convex-dev/auth` with the Password provider
- Web data: `@firecrawl/firecrawl-convex` component (search + scrape competitor and promo pricing)
- Email: approved drafts are sent with a direct AgentMail REST call from `convex/outreach.ts` (`POST /v0/inboxes/{id}/messages/send`), using `AGENTMAIL_API_KEY` and `AGENTMAIL_INBOX_ID`. The `@agentmail/convex` component stays registered for the inbound webhook at `/agentmail/webhook` and is not used to send. Forwarding a bill to that inbox never worked end to end, so the app takes a pasted email or a manual entry.
- Drafting and extraction: OpenAI structured output

## Environment variables

Set these in the Convex dashboard (Settings > Environment Variables) for the deployment:

| Variable | Used for |
| --- | --- |
| `OPENAI_API_KEY` | Bill extraction and negotiation draft generation |
| `FIRECRAWL_API_KEY` | Competitor and vendor promo pricing lookups (20k free credits for hackathon participants registered on Luma) |
| `AGENTMAIL_API_KEY` | Bearer token for the direct AgentMail send call |
| `AGENTMAIL_INBOX_ID` | Inbox id that send call posts to |
| `AGENTMAIL_WEBHOOK_SECRET` | Required app env var named for the inbound webhook. The send path does not read it, and `app.use(agentmail)` does not forward it into the component. |

`OPENAI_MODEL` overrides extraction and drafts (default `gpt-4o-mini`). `AGENTMAIL_BASE_URL` overrides the AgentMail API base (default `https://api.agentmail.to/v0`). `FIRECRAWL_WEBHOOK_SECRET` is optional and is forwarded to the Firecrawl component.

The frontend needs `VITE_CONVEX_URL` at build time (the Convex deployment URL, e.g. `https://<name>.convex.cloud`). The static-hosting component injects this automatically on `*.convex.site` deploys; for local dev, put it in a `.env.local` file (not committed).

## Local development

```bash
npm install
npx convex dev   # sign in with your Convex account when prompted
npm run dev
```

`npx convex dev` runs codegen, syncs functions, and prints your dev deployment URL. Copy it into `.env.local` as `VITE_CONVEX_URL`.

## Deploy

```bash
npm run deploy
```

That runs `npx @convex-dev/static-hosting deploy`: it builds the frontend, pushes the Convex functions, and uploads `dist/` through the static-hosting component. The site is served at the deployment's `*.convex.site` URL (see `convex/convex.config.ts`).

## Project layout

- `convex/schema.ts` : bills, priceChecks, drafts, savings (+ auth tables)
- `convex/auth.ts` : auth config (Password provider)
- `convex/bills.ts` : user-gated queries and mutations for bills
- `convex/ingest.ts` : paste-in extraction (`ingestPastedBill`) and the inbound AgentMail handler; both extract bill fields with OpenAI
- `convex/negotiate.ts` : action that Firecrawl-checks pricing and drafts the negotiation email and phone script
- `convex/outreach.ts` : user-approved send through the AgentMail REST API
- `convex/crons.ts` : weekly price re-check
- `convex/http.ts` : AgentMail inbound webhook and static-hosting routes
- `src/` : React UI (sign in, dashboard, bill detail, add bill, settings)
