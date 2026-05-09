---
name: EmailManager
description: Daily email management for a busy professional. Scans inbox, prioritizes VIPs, digests newsletters, batch-archives promotions. USE WHEN email management, inbox zero, morning email scan, evening email scan, newsletter digest, archive emails, gmail cleanup, vip emails, email triage, daily email anchor.
effort: medium
---

# Email Manager — Skill

Daily email management with five workflows: scan, digest, archive-batch, summary, status.

## Workflows

| Workflow | When | What it does |
|---|---|---|
| `morning` | Daily morning anchor | VIP-first inbox scan, AI newsletter digest, archive offer |
| `evening` | Daily evening anchor | Afternoon VIP follow-up, inbox status, archive offer |
| `sunday` | Sunday weekly review | Full weekly AI digest with links, sender audit |
| `archive-batch` | On demand | Batch-archive matching a query, with rate limits |
| `status` | On demand | Show daily/weekly counts, last anchor time |

## Setup

1. Connect Gmail OAuth (read + modify scope) per your provider's setup.
2. Configure VIP senders in `VIPSenders.md` (one per line: `Name <email-pattern>`).
3. Configure newsletter sender registry in `data/newsletter-senders.json` (sender pattern → keep/digest/unsubscribe).
4. Set up morning/evening triggers (LaunchAgent on Mac, cron on Linux, Anthropic Routine in cloud).

## Rate limits (VIP-safe defaults)

- Archive batches: 20 emails per batch, 30s cooldown between batches.
- VIP / personal emails: NEVER auto-archived.
- Sunday digest: AI-summarizes newsletters from the past 7 days.

## Customization

This is a TEMPLATE. To use in production, you'll need to:

- Provide your own VIP list (NOT included in the marketplace plugin — that's user-specific data).
- Configure newsletter sender preferences for your subscriptions.
- Hook up your own AI provider (Anthropic / OpenAI / etc.) for the digest summarization step.

## Anti-patterns

- ❌ Auto-archiving anything from a VIP / personal sender
- ❌ Calling Gmail API more than necessary (rate limits cost money + risk soft-locks)
- ❌ Newsletter digests that paste full content rather than summarizing
- ❌ Over-aggressive archive sweeps that bury important threads

## See also

- `Workflows/Morning.md` — full 11-step morning anchor (extends this skill)
- `Workflows/Evening.md` — afternoon VIP follow-up
- `Workflows/Sunday.md` — weekly digest + sender audit
- `Workflows/Archive-Batch.md` — rate-limited batch archive
