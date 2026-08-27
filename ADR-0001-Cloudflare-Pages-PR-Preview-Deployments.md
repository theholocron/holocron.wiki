# ADR 0001: Cloudflare Pages for PR Preview Deployments

**Date:** 2026-08-26
**Status:** Accepted

## Context

The org's docs and Storybook sites deploy to GitHub Pages on every push to `main`. GitHub Pages provides exactly one live environment per repo — there is no native per-PR preview URL. Reviewers cannot see rendered docs changes before a merge.

Three options were evaluated:

| Option | Mechanism | PR previews | Effort | Cost |
|---|---|---|---|---|
| GitHub Pages subdirectory hack | Deploy each PR to `gh-pages/pr/<n>/` | Yes (non-obvious URL) | Medium | Free |
| Vercel | `vercel/action` or `holocron-plugin-vercel` | Yes (auto) | Low | Free tier; team tier for orgs |
| **Cloudflare Pages** | `cloudflare/pages-action` | Yes (auto + PR comment) | Low | Free |

## Decision

Use Cloudflare Pages for per-PR preview deployments, wired into the existing `deploy` workflow config via a `preview:` key.

### 1. Config stays a single entry — no separate workflow

The production deploy (push to `main` → GitHub Pages) and the preview deploy (pull_request → Cloudflare Pages) are expressed in one config entry:

```ts
{ name: "deploy", with: { docs: true, preview: { project: "theholocron-preview", domain: "preview.theholocron.dev" } } }
```

`holocron setup` generates a single `deploy.yml` thin caller with two jobs and `if:` guards — no second file in `.github/workflows/`.

### 2. One shared Pages project for the org

All repos deploy to a single Cloudflare Pages project (e.g., `theholocron-preview`). The `branch` input to `cloudflare/pages-action` is set to `${{ github.event.repository.name }}-pr-${{ github.event.pull_request.number }}`, giving each PR an isolated deployment.

With `*.preview.theholocron.dev` as a wildcard custom domain on the shared project, every PR automatically resolves at `<repo>-pr-<n>.preview.theholocron.dev`.

### 3. Setup is dogfooded via holocron capabilities

When `preview.domain` is provided, `holocron setup` provisions the infrastructure automatically using existing capabilities:

- `deployment.ensureProject` — creates the Cloudflare Pages project if absent
- `deployment.ensureCustomDomain` — adds `*.preview.theholocron.dev` as a custom domain on the Pages project
- `dns.upsertRecord` — adds the wildcard CNAME `*.preview.theholocron.dev → <project>.pages.dev`

No manual dashboard steps beyond the one-time token setup.

### 4. Why not GitHub Pages subdirectories?

Pollutes the `gh-pages` branch with PR-specific directories that require manual cleanup, and preview URLs are not posted automatically.

### 5. Why not Vercel?

Vercel is already in the stack as the `deployment` provider for full Next.js app deployments. It is scoped to dynamic app deployments with server-side rendering, databases, and env vars — overkill for fully-static docs sites. Vercel's team plan is $240/month per seat and not yet adopted. Keeping static previews on Cloudflare Pages and app production deploys on Vercel gives each service a clear role and avoids mixing billing contexts.

Cloudflare is already the org's DNS provider, so adding Pages is a natural extension with no new vendor relationship.

## Consequences

- PR authors get a unique preview URL posted as a comment on every push, without any extra config beyond adding two CI secrets.
- Production GitHub Pages deploy is unaffected — separate job, separate trigger.
- Cloudflare Pages free tier (unlimited sites, 500 builds/month) handles the org's static volume with headroom.
- Preview deployments persist for 90 days after PR close. Cleanup is manual via the dashboard or API; automated cleanup is out of scope for this ADR.
- Requires `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as repo or org secrets.
- The `deployment` and `dns` capabilities in `holocron-plugin-cloudflare` must be configured with `accountId` for `holocron setup` to provision DNS and Pages automatically.
