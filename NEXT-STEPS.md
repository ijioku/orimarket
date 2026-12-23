# Next steps: OriPost / OriSocial

Updated: 2026-12-23. Private notes (not on GitHub's main branch) are in `docs/social-manager/NEXT-STEPS.md` on Dozen's PC.

## Done and tested (checked 2026-12-23)
- `npm test`: 44 of 44 pass. They cover posts, scheduling, planner, comments, results, uploads, separate accounts per business, and Meta/YouTube/TikTok posting against fake servers.
- `npm audit`: 0 vulnerabilities. No known key patterns found in the git history; `.env` was never committed.
- Both live sites answer, and their OriPost scripts, styles and app cache match GitHub `main`.
- OriKey (separate repo): its 3 tests pass.

## Done, not tested
- A real post to Facebook, Instagram, YouTube or TikTok: no evidence that one was ever made. Not sure.
- Real comment replies and DMs through Meta. Not sure.
- Real uploads to Cloudflare R2 on the live site. Earlier notes say R2 and the database are set up; not re-checked.
- Installing the app and the "Update now" bar in real Chrome, Edge, Android or iPhone.
- OriKey's Chrome extension on real sign-up pages (Facebook gender box, TikTok, YouTube, X).

## Broken or out of date
- No failing test or broken page found. Signed-in screens were not clicked through on 2026-12-23.
- The README still uses the old names and clone link and barely mentions OriPost.
- `docs/STATUS.md` is still an empty template.
- Local `main` on the PC is 4 commits behind GitHub (documents and settings only, no app code).
- Connecting accounts means pasting IDs and tokens by hand. There is no one-click "Continue with Facebook/TikTok/Google" yet.

## What comes next, in order
1. Connect one real Facebook Page and Instagram account (`docs/meta-setup.md`) and make the first real post.
2. Test comment replies and DMs on that account.
3. Do the security hardening item in the private notes before any paying client connects an account.
4. Connect YouTube and TikTok (`docs/youtube-tiktok-setup.md`).
5. Build one-click connections, then apply for Meta, TikTok and Google app review.
6. Test installing on a laptop, Android and iPhone.
7. Test OriKey's extension on real sign-up pages.
8. Update the README names and links.
9. Build the desktop installer.

## Waiting on Dozen
- Decide whether this repo should be public or private. Earlier notes say private; GitHub says public.
- Create the Meta app and paste the Page ID and tokens into OriPost → Business setup → Connected social accounts. Never into a chat.
- In Render, check that both services point to the renamed repo (Settings → Build & Deploy → Repository).
- Delete the old `orikella-social` Render service if it still exists. Not sure.
- Confirm the final repo name: notes say `orichestra`, GitHub says `orimarket`.
