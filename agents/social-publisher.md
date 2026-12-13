# Social publisher we run for DataLatte

A queue in a database plus small scheduled functions that publish our posts.

> Example template, not a client case. Test it on your own data before real customers see it.

## Flow
1. Posts wait in one table with platform, text, media and time.
2. A post is published only after a person has approved it.
3. A scheduled function per network sends what is due.
4. The result and the post link are written back.
5. Likes, views and followers are collected into a report.

## What you need
- Postgres with a scheduler (we use Supabase with pg_cron)
- Serverless functions, one per network
- The official API of each network

## Rules worth keeping
- Never retry a send that timed out without checking the channel first.
- Keep tokens in a secrets store, not in code.

Built for you: [AI agents and automation](https://datalatte.pro/services/ai-agents?utm_source=github&utm_medium=social&utm_campaign=profile) · [hi@datalatte.pro](mailto:hi@datalatte.pro) · [all examples](../README.md)
