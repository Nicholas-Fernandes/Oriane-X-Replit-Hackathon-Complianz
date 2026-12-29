# COMPLAINZ

**UAE influencer campaign screening and creator contract review workspace** — built for the Oriane × Replit Hackathon (Sep 2026).

<img width="3014" height="1380" alt="COMPLAINZ homepage" src="https://github.com/user-attachments/assets/b85ecf1c-4d4f-41f8-a03e-2ed5f33da2a7" />

## What it does

### Brand workspace
- Search a live Instagram or TikTok creator by handle via the [Oriane API](https://www.oriane.xyz/free-tools), or explore labelled seeded profiles.
- Pull profile details and up to 10 recent posts (last 3 months, accounts with 5,000+ followers).
- Compute an explainable, **rule-based** risk score from disclosure signals, restricted-category terms, engagement, and recent content volume.
- Configure campaign categories, fees, commercial terms, contract guardrails, email drafts, and demo agreement PDFs.

### Creator workspace
- Upload a text-based PDF contract (up to 8 MB, 25 pages, 25,000 characters).
- Extract text server-side with PDF.js and analyze clauses with OpenAI `gpt-5.4-mini` via [Replit](https://replit.com/~) AI Integrations.
- Review a plain-language summary and up to six grounded clause suggestions (each verified against the uploaded text).
- Apply selected edits and export a revised PDF draft with a change register via `pdf-lib`.

## Tech stack & structure

- **Frontend** (`artifacts/complainz`): React, TypeScript, Vite, Tailwind CSS
- **API server** (`artifacts/api-server`): Express, TypeScript, PDF.js, OpenAI
- **Shared packages** (`lib/`): OpenAPI spec, generated React Query client, Zod schemas, Drizzle DB setup

## Run locally

```bash
pnpm install
pnpm run build
```

## Limits

COMPLAINZ is a decision-support prototype — not compliance certification, permit verification, e-signature, or legal advice. Seeded demo profiles are not live Oriane evidence, scanned PDFs without selectable text are unsupported, and PDF export currently supports Latin-script text.

<details>
<summary>Hackathon badge</summary>
<img width="320" alt="Oriane x Replit Hackathon" src="https://github.com/user-attachments/assets/1f29e24f-84f1-4ee8-8296-90be8f2a4b87" />
</details>
