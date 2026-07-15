---
name: review-signatures
description: Audit the "Nourish the American Dream" Declaration signature wall for inappropriate, fake/implausible, or duplicate names. Use when asked to review/check/audit the signatures, or when run on a schedule (e.g. daily). Flags for human review only — never deletes without explicit approval.
---

# Review Declaration signatures

A back-office review pass over the public signature wall (`/our-declaration`, backed by the
`declaration-signatures` Cloudflare Worker + D1). The **public submission filter is pure
string-logic** (shape + blocklist) and by design CANNOT catch a plausible-but-fake name like
"Formaldehyde Eversoul". This skill is the human-in-the-loop second pass: **you (Claude) apply
judgment** to flag suspect names; the **user decides** what to remove. This does not change the
submission filter.

## Authentication (Cloudflare)

Every command here hits the **production Cloudflare account for this project**:

- Account: **nourishtheamericandream@gmail.com**, account id `4c17d679f5d15db6eda3804eaeda81ce`
  (pinned in `cloudflare/declaration-signatures/wrangler.toml`). This is NOT the SummerEBT account.

Always confirm the account before running anything:

```
npx wrangler whoami
```

It must report the account id above. If it shows a different account or "not authenticated",
authenticate one of two ways:

- **Interactive (local machine):** `npx wrangler login` — opens the browser OAuth flow; sign in as
  nourishtheamericandream@gmail.com. This is how the local dev machine is set up.

- **Headless / scheduled routine (no browser):** provide a Cloudflare **API token** via env vars;
  wrangler picks them up automatically, no login step:
  ```
  export CLOUDFLARE_API_TOKEN="<token for the Nourish account>"
  export CLOUDFLARE_ACCOUNT_ID="4c17d679f5d15db6eda3804eaeda81ce"
  ```
  Create the token once in the Cloudflare dashboard (signed in as nourishtheamericandream@gmail.com):
  **My Profile → API Tokens → Create Token → Custom token**, scoped to **this account only**, with
  permission **Account → D1 → Edit** (covers read + row deletes). Add **Account → Workers Scripts →
  Edit** only if a routine will ever redeploy the worker (not needed for review/flag). Then re-run
  `npx wrangler whoami` to verify.

NEVER commit or print the token — store it only in the routine's secret/env settings. If neither
auth method is present, STOP and tell the user to set `CLOUDFLARE_API_TOKEN` rather than proceeding.

## 1. Pull the current signatures

From the repo root, query production D1 (this gives the `id` you need to act on):

```
cd cloudflare/declaration-signatures
npx wrangler d1 execute declaration-signatures --remote --json \
  --command="SELECT id, name, title, org, created_at FROM signatures ORDER BY id"
```

- Requires `wrangler` authenticated to the **Nourish** account — see **Authentication (Cloudflare)**
  above. Confirm with `npx wrangler whoami` before proceeding.
- `title` / `org` are internal-only context — often a nonprofit or food pantry, which is a strong
  legitimacy signal. Never shown publicly; use them only to judge.
- Names-only fallback (no ids): `curl -s https://declaration-signatures.nourishtheamericandream.workers.dev/names`

## 2. Skip already-cleared names

Read `cloudflare/declaration-signatures/review-cleared.json` (a JSON array of ids the user has
already decided to keep). **Exclude those ids from your report** so borderline names the user
already okayed don't get re-flagged every run. Missing/empty file = nothing cleared yet.

## 3. Flag candidates (judgment)

Review every not-yet-cleared row and flag + categorize:

- **Offensive** — slurs / profanity / hate, including obfuscated, leetspeak, or spaced-out forms
  that slipped the filter. Highest priority.
- **Implausible / fake** — joke names, obvious pseudonyms, gibberish, celebrity or impersonation,
  "Test Test", non-name phrases. Judge by real-world plausibility: "Formaldehyde Eversoul" → flag;
  an unusual-but-real name → keep. When genuinely unsure, lean toward *flag for review* (it is only
  a flag, not a deletion).
- **Spam** — URLs, social handles, promo text, phone numbers.
- **Duplicate** — same normalized name appearing more than once. Same name CAN be two real people,
  so label it "possible duplicate" and show both ids + their title/org so the user can judge.
- **Org/group name in the name field** (e.g. "Culinary Arts Kids Eat") — low priority, data-quality
  only. Note it; don't push to delete (orgs are part of the movement).

## 4. Report

Output a concise list, sorted most → least severe. For each flag: `id`, `name`, category, a
one-line reason, and a recommended action. If nothing is flagged, say so plainly (e.g. "Reviewed
N signatures — all clean"). Do NOT dump the entire signature list; show only the flags plus a
one-line total reviewed.

## 5. Acting on flags (only with explicit user approval)

- **Never auto-delete.** Present the flags and wait for the user to name which ids to remove.
- Delete a confirmed-bad row, guarded by BOTH id and name:
  ```
  npx wrangler d1 execute declaration-signatures --remote \
    --command="DELETE FROM signatures WHERE id=<ID> AND name='<NAME>'"
  ```
  Escape any `'` in the name as `''`. The `/names` edge cache (60s TTL) refreshes on its own within
  a minute — no manual purge needed.
- When the user says a flagged name is actually fine, append its id to
  `cloudflare/declaration-signatures/review-cleared.json` so it won't resurface next run.

## Safety
- **NEVER** delete or drop the database. Never run a bare `wrangler d1 delete` or `wrangler delete`.
  Only ever `DELETE` specific rows by id, and only after explicit user approval.
- D1 Time Travel can recover row deletes within the retention window (~7 days) — but it CANNOT
  recover a dropped database. Treat the production DB as irreplaceable.
