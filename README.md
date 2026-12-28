# Glebe Assurance — glebeassurance.co.uk

Internal audit for parish and town councils only. A trading name of Edwards Bros (Spaldwick) Ltd (Peter, 28 Dec 2026).
Charity examinations moved to insightprofessionalpartners.com the same day.

Static site, no build step.

- `index.html` — homepage
- `/charity-check` redirects to insightprofessionalpartners.com/charity-examination-checker/

## Deploy
1. Vercel → Add New → Project → Import `Chadhauser/glebe-site` → Deploy (Framework: Other, no build command)
2. Settings → Domains → add `glebeassurance.co.uk` and `www.glebeassurance.co.uk`

## DNS (Namecheap → glebeassurance.co.uk → Advanced DNS)
| Type | Host | Value |
|------|------|-------|
| A | @ | 216.198.79.1 |
| CNAME | www | (value shown in Vercel) |

## Contact address
`peter@edwardsbros.co.uk`. The old `hello@` address had no mailbox we could find.
