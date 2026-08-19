# Glebe Assurance — glebeassurance.co.uk

Internal audit for parish and town councils. Independent examination of charity accounts.
A service of Insight Professional Partners Ltd.

Static site, no build step.

- `index.html` — homepage
- `charity-check.html` — audit vs independent examination threshold checker, served at `/charity-check`

## Deploy
1. Vercel → Add New → Project → Import `Chadhauser/glebe-site` → Deploy (Framework: Other, no build command)
2. Settings → Domains → add `glebeassurance.co.uk` and `www.glebeassurance.co.uk`

## DNS (Namecheap → glebeassurance.co.uk → Advanced DNS)
| Type | Host | Value |
|------|------|-------|
| A | @ | 216.198.79.1 |
| CNAME | www | (value shown in Vercel) |

## Still to build
- `/public-rights` — public rights period calculator (30 working days, must include first 10 working days of July)
- `/exemption` — exemption eligibility checker (under £25k income AND expenditure, including loans, grants, CIL, VAT refunds)

## Contact address
`hello@glebeassurance.co.uk` is referenced throughout. Mailbox needs creating before the site goes live or enquiries go nowhere.
