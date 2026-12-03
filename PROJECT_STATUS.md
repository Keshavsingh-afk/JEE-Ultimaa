# JEE Ultima 2.0 — PROJECT_STATUS.md
Last updated: 2026-12-03 (audit session, no code changed yet)

## Source of truth (verified from uploaded zips)
- App: `web-app/jee-ultima-v5.html` (742,211 bytes, single file, no build step, localStorage: `prepbuddy`, `pbq`, `pbv`). Currently only a Claude artifact: https://claude.ai/artifact/BjArtJ22qvUuRjszzDhc8H
- PYQ bank: 1,134 records (2024: 579, 2026: 555), original SHA-256 starts `97876dd8df4db104`. Keep unchanged.
- Companion products (untouched): `chrome-extension/` (works), `android-app/` (never compiled).
- No GitHub repo, no hosting project known yet.

## Connectors actually tested
| Connector | Result |
|---|---|
| Supabase | CONNECTED. Project `JEE_Ultima` (id ygwbxhjydbwtimftxols, ap-southeast-2, Postgres 17, ACTIVE_HEALTHY, created 2026-12-02). Empty: 0 migrations, 0 edge functions. |
| Cloudflare (account identity) | CONNECTED (whoami OK). |
| Cloudflare Developer Platform (workers list) | NOT TESTED: approval prompt timed out. |
| Wolfram | NOT TESTED: approval prompt timed out. |
| Vercel, Netlify, others | Not tested (not needed for the free-first stack). |
| GitHub | NO connector present in this chat. |
| Groq, OpenRouter, Firebase, Mistral | NO connector present. API keys needed. |
| "Gemini" connector | It is the Gemini crypto exchange, NOT Google Gemini AI. Do not use. Google AI Studio API key needed. |

## Data findings
- Prepared explanations Batch 5 file contains 70 unique explanations; only the `e` field changed on 70 records, all other fields identical to original.
- Blank explanations: 572 originally, 502 now (2026 Maths 186, Physics 185, Chemistry 129; 2024 Chemistry 2).
- 19 records share identical question text (possible duplicates; review, do not auto-delete).
- 106 records flagged for manual review (missing options/diagrams) in `manual_review_queue.json`.
- Not available: verified 2023/2025 question text. Official answer keys exist, but papers are mostly missing; do not fabricate.
- 70 explanations were drafted by ChatGPT: label as "AI-drafted, unverified" until checked.
- No API keys found in the HTML.

## Plan (free-first, additive)
1. Stage 0: Git repo + backup of original HTML and JSON (needs GitHub).
2. Stage 1: Cloudflare Pages staging + Supabase schema (additive, RLS on, answers kept server-side).
3. Stage 2: AI router as Cloudflare Worker / Supabase Edge Function (Gemini, Groq, OpenRouter; keys as secrets), `ai_jobs` queue table + cron worker, results stored with model name and `verified=false` flag.
4. Stage 3: CBT test series, analytics, import 2023/2025 only from verified sources.
5. Stage 4: regression test, PWA, staging approval, then production.

## Needs from owner
- GitHub repo (create empty private repo, authorise a GitHub connector or give push route).
- API keys entered as secrets (never in chat): Google AI Studio, Groq, OpenRouter.
- Approve Cloudflare/Wolfram tool prompts when they appear.

## Next exact task
Create the GitHub repo, commit original files untouched on `main`, then apply the first Supabase migration (tables: profiles, questions, explanations, ai_jobs, test_attempts, test_responses with RLS).
