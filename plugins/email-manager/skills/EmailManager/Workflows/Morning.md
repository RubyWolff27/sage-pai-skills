# Morning Workflow — Email Manager

The morning anchor for email triage.

## Steps

1. **Scan since last evening** — fetch unread emails since 18:30 yesterday (or since last archive run, whichever is more recent).
2. **VIP detection** — match against `VIPSenders.md` patterns. VIPs go to top of summary.
3. **Categorize remaining** — split into: action-required, FYI, newsletters, promotional, automated.
4. **Newsletter digest** — pass the newsletters subset through your AI provider with a "extract key points + 1 link per source" prompt. Output: a single digest section with 5-15 bullet points, each linked back to source.
5. **Brief summary** — surface to the user: VIP count, action-required count, digest, archive offer.
6. **Archive offer** — present the user with the archive-batch query. They confirm, the workflow fires `archive-batch` with rate limits.

## Anti-patterns

- ❌ Don't auto-archive without explicit confirmation, even for newsletters.
- ❌ Don't display full newsletter content — summarize.
- ❌ Don't skip the VIP scan to save tokens — VIPs are the whole point.
