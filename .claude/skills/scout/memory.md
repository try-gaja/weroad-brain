---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | llms.txt, the company pages in four languages, the team page, about, press, FAQ, gift card, blog | curl -sL raw HTML, 25 reads | /partner and /partner/crea-eventi empty shells, /gift-card 404, /foryourcompany 404 on .es and .fr |
| 2026-11-30 | company | press, founders' posts, the LinkedIn company page | Exa search 7; Firecrawl scrape 4 and search 1; the LinkedIn page read as a data-provider record | a TechCrunch archive page with no WeRoad article |
| 2026-11-30 | competitors | the sites of Always Friday, Kampaay and Smartbox | curl -sL raw HTML, about 38 reads, over its cap of 30 | smartbox.com/it/business and /smartbox-business/ 404, business.smartbox.com does not resolve |
| 2026-11-30 | competitors | funding, alternatives and third-party pages | Exa 10; Firecrawl scrape 1 and search 2 | none |
| 2026-11-30 | voice | the company pages in four languages, the team, home, about and press pages, 23 stylesheets and the logo files | curl, about 45 reads and 2 downloads | /press-kit 404 |
| 2026-11-30 | voice | the founders' and the company page's posts, Fabio Bin's letters, brand directories | Exa search 5 and fetch 2 | none |
| 2026-11-30 | narrative | the team and company pages, Trustpilot, the FT and Statista rankings, Sifted | curl 5; Firecrawl scrape 2 and search 1; Exa search 5 and fetch 1 | Trustpilot by curl, a bot check; the Sifted leaderboard an empty shell; Statista rows unread |
| 2026-11-30 | narrative | the Meta Ad Library, 7 queries, and the LinkedIn Ad Library, 3 | Chrome through claude-in-chrome, Playwright held by another chat | none |
| 2026-11-30 | audience | WeRoad's company, discount and team pages, the Teamtailor board and its RSS, Bending Spoons' events and careers pages, Soplaya's ad | curl, about 25 reads; Exa 4; Firecrawl search 1 and jobs_search 3 | jobs_search rejected every Head of People and welfare title, 0 rows; the Ashby, Greenhouse and Lever boards of WeRoad 404 |
| 2026-11-30 | audience-deep | profession surveys, job ads, the fringe benefit rules at INPS, MEF and the Agenzia delle Entrate, platform reviews | Exa 18; Firecrawl search 2 and scrape 7 | Edenred's summary page and Kampaay's Trustpilot returned nothing, a MilanoToday scrape an empty answer; Reddit read as search excerpts only |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
