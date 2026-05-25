# Railway Deployment Plan — May 25 2026

## Overview
Deploy doe-tutor (Next.js 16 + Anthropic API) to Railway via GitHub integration for auto-deploy on push.

## Steps

### 1. Add `.node-version` — pin Node 20 for Railway/nixpacks
### 2. Add `railway.toml` — explicit start command + healthcheck
### 3. Initial git commit
### 4. Create GitHub repo via `gh` CLI and push
### 5. Connect Railway project to GitHub repo (manual in dashboard)
### 6. Add `ANTHROPIC_API_KEY` env var in Railway Variables tab
### 7. Generate public domain in Railway Networking settings

## Files Created
| File | Purpose |
|---|---|
| `.node-version` | Pins Node 20 |
| `railway.toml` | Build/start config + healthcheck |

## Environment Variables Required
| Variable | Where to set |
|---|---|
| `ANTHROPIC_API_KEY` | Railway → Service → Variables |
| `NEXT_PUBLIC_APP_TITLE` | Railway → Service → Variables (optional) |

## Verification
1. Railway build logs → `next build` completes cleanly
2. Visit `*.up.railway.app` → scenario cards load
3. Submit a response → AI feedback streams in

## Notes
- `.env.local` is gitignored — API key won't be committed
- SSE streaming uses Node.js runtime (not edge) — fully Railway-compatible
- CSP headers in `next.config.ts` allow iframe embedding in Articulate/LMS
