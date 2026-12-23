# Handoff: OriPost / OriSocial

Updated: 2026-12-23. Read `AGENTS.md`, then `NEXT-STEPS.md`.

**In short:** one Node.js app, two products. OriSocial is an AI assistant for local businesses. OriPost (`APP_MODE=social`) is the social media manager on its own: upload once, post or schedule everywhere, answer comments and DMs, see results. Both are live on Render as demos.

**State:** the code is built and 44 of 44 tests pass. No real social media post has been confirmed, and that is the next job. No pull requests were open before the one that adds these files.

**Built so far**
- OriPost screens: Home, Post, Inbox, Calendar, Results, Account setup and Business setup, in light and dark.
- Posting code for Facebook, Instagram, YouTube and TikTok, with separate accounts for each business.
- Keyword comment replies with DMs, a week planner, a scheduler, and R2 uploads.
- An OriKey screen: guided account setup with a vault encrypted in the browser.

**Traps**
- Without connected accounts, posts are only recorded as tests. "Sent" in the demo does not mean published.
- Render's free plan sleeps after about 15 minutes, so the first load is slow, and scheduled posts wait until the app is awake.
- Without `DATABASE_URL`, the live site forgets its data on restart.
- A live server refuses to start without a strong `ADMIN_PASSWORD` (10+ characters).
- The repo and product names changed several times. The list is in `AGENTS.md`.

**First task:** help Dozen connect one real Facebook Page and Instagram account, then make and check one real post.
