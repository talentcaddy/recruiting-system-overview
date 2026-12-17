# Recruiting system overview

I run TalentCaddy, a recruiting firm for AI researchers and engineers, on a system I designed and built with Claude Code. This repo explains it: what the parts are, how they fit together, and the decisions behind them.

There is no code here. The code is private. These documents describe what the system does and why, not how to rebuild it.

- [ARCHITECTURE.md](ARCHITECTURE.md): the parts and how they connect
- [DECISIONS.md](DECISIONS.md): ten decisions, each with the problem, the test and the result
- [LESSONS.md](LESSONS.md): what broke, and what I changed because of it

## In one paragraph

Every search has its own AI agent that keeps the founder's bar, every reason they turned someone down, and everyone already approached. The agents find people through their work (code, papers and research profiles, not just job titles), read and rank them against the bar, and draft messages that a second model checks for accuracy. I decide who to approach and I send every message. Every reply and every rejection goes back into the bar, so the next people are closer.

## Two rules everything follows

1. **A person decides.** Models read and rank. I choose who to approach and who a founder meets, and nothing sends until I send it. That is enforced in code.
2. **Every model is tested against what really happened.** Not on examples I made up, but on the people clients hired and the people they turned down. If it doesn't measurably help, it goes.

## Numbers, December 2026

| | |
|---|---|
| Merged pull requests in 2026 | 1,700+ |
| Lines of Python / automated tests | 515K / 8,000+ |
| Search agents | 29 |
| Scheduled jobs | 80 |
| Candidate profiles | 149K |
| Published AI researchers mapped | 90K+ |
| Job postings tracked | 87K |

Built with Claude Code, Python, Postgres with pgvector on Supabase, Railway and Cloudflare. Models from Anthropic, DeepSeek, OpenAI and TypeSafe.

More: [jcbwebb.com](https://jcbwebb.com)
