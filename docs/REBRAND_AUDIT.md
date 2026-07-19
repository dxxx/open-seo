# Rebrand audit: OpenSEO → SEO

Full audit of every occurrence of the old brand in the repository, with the
disposition of each category. Rule applied: **the display brand "OpenSEO"
becomes "SEO"; machine identifiers, live domains, and historical records are
unchanged** so nothing operational breaks.

Baseline before the change: 919 brand-related occurrences across 226 files
(all case variants). After the change, every remaining occurrence is in one of
the intentionally-kept categories below.

## Changed

- **~500 display-brand occurrences across 143 files**: UI strings, page
  titles, meta/OG tags, web manifests, marketing pages, docs (`docs/`,
  `web/content/`), specs, runbooks, agent skills (`.agents/skills/`,
  `.claude/skills/`), MCP server display name and tool descriptions, email
  copy, onboarding fact sheet, error messages, comments, and the badseo
  fixture site's visible link text.
- **Wording smoothed where the rename created duplication**:
  - `README.md`: "SEO is an SEO tool" → "SEO is a search optimization tool".
  - `web/src/routes/_marketing/features/mcp.tsx`: "SEO is an SEO MCP server"
    → "SEO is an MCP server".
  - `.agents/skills/seo-project-setup/SKILL.md`: "# SEO SEO Project Setup" →
    "# SEO Project Setup".
  - `web/content/docs/self-hosting/index.md`: "unaffiliated with SEO" →
    "unaffiliated with this project".
  - `src/server/features/onboarding/openseo-fact-sheet.md`: "open-source SEO
    platform" → "open-source platform" (list already enumerates SEO features).
- **Legal docs** (`web/content/legal/privacy.md`,
  `terms-and-conditions.md`): product-name references updated; the legal
  entity "Every App, Inc", the site URL, and contact emails are untouched.

## Intentionally kept (machine identifiers / live infrastructure)

| Token | Where | Why kept |
| --- | --- | --- |
| `openseo.so` (+ emails `ben@`, `support@`) | everywhere | Live domain; renaming is a separate infra decision |
| `open-seo` | package names, Worker/DO/queue names, Docker image, GitHub URLs, lockfile | Deploy + repo identifiers; renaming breaks deploys and links |
| `OpenSeoMcpRequest`, `OpenSeoMcpServer`, `OpenSeoMcpTools`, `OpenSeoOAuthProvider`, `OpenSeoOAuthEnv`, `openSeoFactSheet`, `openSeoAuth`, `openSeoAnalyticsLoaded` | src code | Internal symbols with no user-facing surface; pure churn to rename |
| `OPENSEO_TELEMETRY_DISABLED` | Dockerfile, docs, src | Env-var contract with existing self-hosters |
| `openseo`, `openseo-dark` | `app.css` theme names, `theme.ts` | Persisted in users' localStorage; renaming resets saved themes |
| `openseo:lastProjectId`, `openseo:reddit-*` | client storage keys | Persisted client state |
| `OpenSEO-Audit/1.0`, `OpenSEO-Onboarding/1.0`, `OpenSEOBot` | crawler user agents + the UI/docs copy that quotes them | Site owners have WAF allowlist rules keyed on these exact strings; the in-app "allowlist this UA" instructions still match the real UA |
| `openseo` MCP alias | `claude mcp add … openseo` examples in docs/UI | Matches existing users' installed MCP config |
| `openseo` postgres user/db, `openseo-postgres` container, hyperdrive `openseo` | wrangler.jsonc, alchemy.run.ts, docs | Provisioned infrastructure names |
| `openseo-signup`, `openseo-waitlist` | Loops email sources | External analytics identifiers |
| `producthunt.com/products/openseo` | `_marketing.tsx` | External URL |
| `openseo-fact-sheet.md`, `openseo-release-notes` skill dirs | file/dir names | Referenced by imports and tooling; contents updated |
| `release-notes/*.md` (16 occurrences) | historical releases | Dated announcements of what actually shipped under the old name |
| Landing-page testimonials (3 quotes) | `landing-page.tsx` | Real, attributed quotes — what those people actually said ("OpenSEO") is preserved |

## Flagged for follow-up (cannot be fixed in this change)

1. **`web/public/social-card.png`** — the OG/social image contains the
   OpenSEO wordmark. Needs a redesigned asset.
2. **Domain, GitHub org/repo, ProductHunt listing** — still `openseo.so` /
   `open-seo` / `openseo`. Renaming these is an infra/marketing decision with
   redirect implications.
3. **Legal review** — product-name edits in the Terms and Privacy Policy
   should get a legal once-over.
4. **Review-control-plane paths** — this change touches `.agents/skills/**`,
   `.claude/skills/**`, and `.greptile/rules.md` (text-only brand mentions).
   Per repo policy these require explicit maintainer review.
5. **Crawler UA naming** — if the crawler should eventually be `SEOBot`, plan
   a migration (dual-UA period + updated allowlist copy) rather than a rename.

## Verification

- `oxlint` — 0 warnings, 0 errors (690 files).
- `tsc --noEmit` — clean for the root app and the `web/` workspace.
- `vitest run` — 86 files, 703 tests passed (brand-string assertions updated
  alongside sources).
- `web` production build fails only on a pre-existing sandbox network
  restriction (fumadocs fetching a remote image size); it fails identically
  on the unmodified tree.
