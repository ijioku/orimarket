# Rules for AI tools in this repo

Dozen's rules and skills for AI tools live in his private repo ijioku/ori-kit (RULES.md). Read them there before you start.

**This GitHub repo is PUBLIC (checked 2026-12-23).** Never put keys, passwords, prices, client details or private notes in it.

## What this is
One codebase, two products:
- **OriSocial** (older names: Marketing Agent, Orichestra): AI assistant for local businesses. Website chat, WhatsApp/Instagram replies, win-back emails, inquiries, social posts.
- **OriPost** (older names: Orikella Social, Ori Post): the social media manager on its own, started with `APP_MODE=social`. Upload once, post or schedule to Facebook, Instagram, TikTok and YouTube, answer comments and DMs, see results.

Companion project, separate repo: **OriKey** (`C:\dev\account-setup-assistant`, ijioku/orikey), a guided account creator with an encrypted vault. OriPost also has an OriKey screen built in.

- Folder: `C:\dev\orisocial`
- GitHub: the folder's remote says `ijioku/orichestra`; GitHub now redirects it to `ijioku/orimarket` (was `ijioku/marketing-agent` first).
- Built with: Node.js 22.9+, Express 5, plain JavaScript/HTML/CSS, `pg` (Postgres), `aws4fetch` (Cloudflare R2). AI through any OpenAI-compatible API (Groq by default).

## Run (PowerShell, Normal)
    cd C:\dev\orisocial
    npm install
    $env:APP_MODE='social'; npm start

Open http://localhost:3000/admin and click **Try the demo**. Leave out `APP_MODE` to get OriSocial (use a new PowerShell window, because the setting stays for the whole window). It works without a `.env` file: test mode, JSON files in `data/`. Setting names are in `.env.example`.

## Test
    npm test
    npm audit --omit=dev
    agentshield scan --path C:\dev\orisocial

AgentShield reports "Azure storage keys" in `package-lock.json`. Those are false alarms (package checksums).

## Release
1. Raise the cache name in `public/sw.js` (now `ma-shell-v17`) when any page, style or script changes.
2. Run the tests and scans, open a small PR, and ask Dozen before it is merged or deployed.
3. Render hosts both sites (`render.yaml`). Whether a merge to `main` deploys by itself is not sure since the repo was renamed, so check Render after merging.
4. Check `/healthz`, then `/admin` → **Try the demo**:
   - OriPost: https://oripost.onrender.com/admin
   - OriSocial: https://marketing-agent-8qmi.onrender.com/admin

## Where things are
| Part | File |
|---|---|
| Server, routes, 30-second scheduler | `server.js` |
| OriPost screens | `public/oripost.html`, `oripost.js`, `oripost.css`, `oripost-accounts.js` |
| OriSocial dashboard | `public/admin.html`, `admin.js` |
| Posting and scheduling | `lib/publisher.js`, `meta-publish.js`, `youtube-publish.js`, `tiktok-publish.js` |
| Connected accounts per business | `lib/social-connections.js` |
| Comments, results, week planner | `lib/comments.js`, `results.js`, `planner.js` |
| Browser-side encrypted vault | `public/vault-crypto.js` |
| Uploads (R2 or local) | `lib/media.js` |
| Setup guides | `docs/meta-setup.md`, `docs/youtube-tiktok-setup.md` |

## Dozen's decisions
- OriPost is its own app and also part of the wider suite. It keeps sharing this code, so a fix reaches both.
- OriPost has its own screens in the "Calm Breeze" look (cream, sea blue, coral only for things needing attention), light and dark. It should feel easy, calm and relieving within 5 seconds.
- Post through official platform APIs from the server, so it works from any phone or laptop.
- OriPost is an installable web app for now. A desktop installer comes after online testing.
- Account creation is guided: people do SMS codes and CAPTCHAs themselves.
- Key selling point: passwords (and emails/usernames) are encrypted in the browser, and the software never sees them. The built-in self-test is a demo, not independent proof; say so honestly.
- Stay on Render's free plan for now.

## Do not touch or break
- The demo business must never post, email or connect for real.
- Never bypass CAPTCHAs or SMS codes. Never ask for or store clients' social media passwords.
- Keep the Render service name `marketing-agent` in `render.yaml`; renaming it could create a second copy.
- Never commit `.env` or `data/`. Add files by name, never `git add -A`: the folder can hold private untracked files.
- Don't delete the `wip/save-2026-12-19` branch or the uncommitted notes in `docs/social-manager/`.
- Every new code line gets a plain-English comment on the line above. No AI attribution anywhere.
- Ask Dozen before deploys, deletions, spending money, legal text or secrets.
- `server.js` reads the HTML pages once at start, so restart it after editing them.
