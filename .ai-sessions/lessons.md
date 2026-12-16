# Lessons Learned

## Recent
<!-- 10 most recent lessons, newest first -->
- When conference tickets go on sale, update the announce banner in `docs/overrides/main.html` (precedent: `6bf202b`), the homepage Conference card, and `docs/conference.md`; check the price range and year in `docs/sponsorship/conference.md` against the current prospectus (2026-12-16)
- Sponsor contract acknowledgments must stay within the IRS qualified sponsorship clause in Exhibit A: no call to action, endorsement, or price/value language; the website's sponsor benefits must match the contract (2026-10-05)
- meetup.com returns HTTP 200 and a generic page title for nonexistent group URLs; confirm group URLs with Mason or the Meetup Pro page data instead of curl status codes (2026-09-29)
- mkdocs-redirects generates redirect pages without a stub source file; deleting a page and adding it to `redirect_maps` is enough (2026-09-29)
- The Meetup Pro network page at meetup.com/pro/pytexas only shows active groups; inactive but still-supported groups like Katy Python Coders won't appear (2026-09-29)
- Board minutes and officer elections live in the PyTexas shared Drive as "YYYY-MM-DD Annual Meeting" docs; search there before asking Mason for officer terms (2026-09-29)

## Tooling
- mkdocs-redirects generates redirect pages without a stub source file; deleting a page and adding it to `redirect_maps` is enough (2026-09-29)
- meetup.com returns HTTP 200 and a generic page title for nonexistent group URLs; confirm group URLs with Mason or the Meetup Pro page data instead of curl status codes (2026-09-29)

## Documentation
- When conference tickets go on sale, update the announce banner in `docs/overrides/main.html` (precedent: `6bf202b`), the homepage Conference card, and `docs/conference.md`; check the price range and year in `docs/sponsorship/conference.md` against the current prospectus (2026-12-16)
- The Meetup Pro network page at meetup.com/pro/pytexas only shows active groups; inactive but still-supported groups like Katy Python Coders won't appear (2026-09-29)
- Board minutes and officer elections live in the PyTexas shared Drive as "YYYY-MM-DD Annual Meeting" docs; search there before asking Mason for officer terms (2026-09-29)

## Sponsorship
- Sponsor contract acknowledgments must stay within the IRS qualified sponsorship clause in Exhibit A: no call to action, endorsement, or price/value language; the website's sponsor benefits must match the contract (2026-10-05)
