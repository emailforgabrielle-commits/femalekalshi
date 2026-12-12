# FemaleKalshi — product planning baseline

Date: 2026-12-11. Working repository name only; final brand not selected. SHEKNOWS / “The future is feminine” was an earlier unapproved suggestion.

## Founder direction
Build a feminine, inclusive prediction market comparable in functionality to Kalshi, focused on culture and women's broad interests. Research the competitor, categories and real-world data sources first; then explore ten genuinely distinct UI directions using My Style, select a design, build and independently audit a functional MVP. Financial partnerships and real-money launch come afterward. MVP uses clearly labeled, nonredeemable simulated funds; no actual deposits, withdrawals or trading before commercial and regulatory approval. Do not purchase services or expand architecture without approval.

## Competitor benchmark
Reference: https://kalshi.com/ and https://docs.kalshi.com/. Benchmark trending markets, category navigation, search, live event statistics where available, probability charts, binary and multiple-outcome contracts, buy/sell orders, order book, volume, market rules, verification sources, expiration, portfolio, watchlist, calendar, wallet and settlement. Earlier discussion identified sports, politics, economics, finance, crypto, culture, weather, science and technology as competitor categories. Recheck current taxonomy and actual screen flows before implementation. No competitor screenshots captured in this export.

Separate real-world evidence (what happened) from trading data (orders, prices, volume, history). Never invent probabilities or label simulations as live. Market prices arise from orders/trades, not AI news guesses. Use Kalshi demo documentation as a reference; no assumed permission to redistribute its data.

## Category catalog and 40 candidate markets
These are concepts, not approved or finalized contracts. Each needs exact scope, date, timezone, source and unambiguous outcome rules.

| Category | Candidate A | Candidate B |
|---|---|---|
| Beauty | Rhode perfume release in 2027 | Rare Beauty foundation launch in 2027 |
| Fashion | Miu Miu tops next Lyst Index | CFDA Womenswear Designer of the Year |
| Luxury | Hermès annual revenue growth exceeds 10% | Chanel opens new US boutique in 2027 |
| Celebrities | Zendaya wins acting Oscar in 2027 | Selena Gomez announces concert tour |
| Music | Rihanna releases new studio album in 2027 | Most streamed song next week |
| Reality TV | Next Love Island USA winner | Baddies season renewal |
| Movies & TV | Netflix weekly number one series | Female directed movie wins Best Picture |
| Awards & Red Carpets | Album of the Year winner | Official Met Gala co-chairs |
| Influencers | Named creator reaches 10 million YouTube subscribers | Creator announces beauty brand |
| Viral Trends | Highest ranked of five defined apps | Highest trending predefined search term |
| Travel | United announces another Caribbean route | TSA screenings exceed 3 million on specified date |
| Hotels & Resorts | Aman announces European property | Named resort opens before defined deadline |
| Food & Dining | Named restaurant earns Michelin star | Starbucks permanent matcha beverage launch |
| Wellness | Lululemon exceeds quarterly revenue guidance | Peloton announces device |
| Women's Health & Science | Named endometriosis drug receives FDA approval | Named trial publishes results |
| Technology & AI | AI tops defined benchmark | Apple announces foldable iPhone in 2027 |
| Money & Business | Named beauty company files IPO | Female founded company exceeds revenue target |
| Women's Sports | WNBA championship winner | Wimbledon women's singles winner |
| Books | Novel tops defined bestseller list | Named author publishes book in 2027 |
| Lifestyle | Pantone 2028 color family | Retailer with highest defined revenue growth |

Target: 100 templates across 20 categories (proposed, not yet approved or built). No subjective beauty judgments, private-life speculation or unverifiable outcomes.

## Source registry (25 candidates)
All entries require rights, access, freshness, source-specific tests and resolution review. Listed frequencies are indicative, not contractual guarantees.

| Source | Data | Frequency |
|---|---|---|
| https://charts.spotify.com/ | Music rankings | Daily/weekly |
| https://www.billboard.com/charts/ | Songs/albums | Weekly |
| https://luminatedata.com/ | Music consumption | Licensed |
| https://music.apple.com/ | Releases/rankings | Varies |
| https://www.netflix.com/tudum/top10 | Streaming rankings | Weekly |
| https://developers.google.com/youtube/v3 | Creator statistics | API |
| https://www.lyst.com/the-lyst-index/ | Fashion rankings | Quarterly |
| https://cfda.com/ | Fashion awards | Event |
| https://www.pantone.com/color-of-the-year | Color of the Year | Annual |
| https://www.vogue.com/ | Met Gala coverage | Event |
| https://www.grammy.com/ | Grammy winners | Annual |
| https://www.oscars.org/oscars | Oscar winners | Annual |
| https://www.emmys.com/ | Television awards | Event |
| https://www.rottentomatoes.com/ | Ratings | Varies |
| https://www.boxofficemojo.com/ | Box office | Daily/weekly |
| https://www.bravotv.com/ | Housewives announcements | Event |
| https://www.peacocktv.com/ | Reality TV results | Event |
| https://www.thezeusnetwork.com/ | Baddies announcements | Event |
| https://trends.google.com/ | Search popularity | Varies |
| https://www.tsa.gov/travel/passenger-volumes | Passenger counts | Daily |
| https://guide.michelin.com/ | Restaurant/hotel awards | Event |
| https://data.sec.gov/ | Corporate filings | Publication |
| https://www.fda.gov/drugs/drug-approvals-and-databases | Drug approvals | Publication |
| https://www.wnba.com/stats | Basketball stats | Game |
| https://arena.ai/ | AI rankings | Publication |

Add official brand newsrooms (Rhode, Rare Beauty, Fenty Beauty, SKIMS, Chanel, Dior, Louis Vuitton, airlines and hotels) plus book publisher/bestseller sources. Public access is not redistribution permission. No source integration has been implemented. Preserve primary source URL, observed and published timestamps, evidence, rule version, reviewer, freshness and correction history. Missing/stale/conflicting data must be visibly flagged; do not settle without sufficient evidence.

## Product architecture (concept only)
Official APIs, published results and newsrooms -> ingestion and normalization -> evidence verification -> market registry and resolution -> mobile/web UI. Separate simulated order book, ledger, positions and price history from event evidence. Future provider interface is a boundary, not permission to activate real money. No tech stack selected. Market lifecycle: draft, reviewed, open, closed, awaiting evidence, resolved or void under predefined rules. Admin dashboard manages sources, markets and evidence with audit trail.

Rihanna example: new studio album commercially released by Dec 31 2027 (timezone to define); official artist/label announcement corroborated by release listing. Single, teaser, reissue or announcement alone does not qualify. Earlier demo used illustrative 64¢ Yes/36¢ No, not live data; whole contracts, $1 correct-outcome payout, explicit cost, profit before fees and maximum loss.

## 18 proposed screens
1. Welcome
2. Registration
3. Onboarding / interests
4. Home / personalized discovery
5. Explore
6. Trending
7. Categories
8. Search
9. Market detail (chart, order book, rules, source, volume, timestamps)
10. Trade (simulated buy/sell)
11. Order confirmation
12. Portfolio
13. Wallet (simulated)
14. Activity
15. Watchlist
16. Calendar
17. Notifications
18. Profile / safety settings

Internal admin dashboard in addition. Earlier concept also mentioned leaderboard; defer pending scope approval. UI direction: luxury editorial meets financial technology, pearl glass, soft pink, white marble, champagne, elegant typography; not a finalized design. Ten distinct visual directions precede selection. Use only exact project screenshots when reviewing; no stock substitutions. Accessibility, responsive layouts, clear demo labels and non-manipulative design required.

## Deferred real-money research
Earlier discussion identified ten possible routes: Plaee white label, Alpaca + Kalshi, Crypto.com exchange partnership, direct Kalshi distribution, guaranteed introducing broker, independent introducing broker, Interactive Brokers integration, exchange joint venture, licensed exchange acquisition, independent DCM.
Earlier provisional top three: Plaee (turnkey), Alpaca (custom app), Crypto.com (entertainment precedent). Revalidate all claims and availability before action. Links for diligence:
https://plaee.com/
https://plaee.com/resources/blog/underdog-and-plaee-partner-to-power-new-prediction-market-venues
https://alpaca.markets/blog/alpaca-partners-with-kalshi-to-expand-prediction-market-access-through-its-global-brokerage-infrastructure/
https://docs.alpaca.markets/us/docs/prediction-markets-faqs
https://crypto.com/
https://www.cftc.gov/IndustryOversight/TradingOrganizations/DCMs/dcmhowto.html
https://www.cftc.gov/PressRoom/PressReleases/9300-26

Provider diligence: startup eligibility, setup/monthly fees, minimum capital, own brand, USD deposits/withdrawals, exclusive lifestyle contracts, required registration, revenue sharing, compliance responsibilities, integration timeline. Prior estimates and legal claims are not verified for this export; no partner selected, contacted or approved. No real money until legal review, provider approval, identity/age verification, geographic eligibility, risk controls and production certification. Earlier illustrative monetization: premium analytics $9.99/month, sponsored editorial $500+, trend reports $299+, business intelligence $99/month, advertising and negotiated regulated trading revenue. None approved.

## Delivery order
Competitor evidence -> categories/templates -> source rights and data validation -> brand and ten UI concepts -> founder selection -> functional simulation MVP -> full independent audit -> financial partner integration and approval. Preserve existing files, do not expand scope without approval.

## Single acceptance register
Export: this planning baseline (PRODUCT_PLAN.md), dated 2026-12-11; exact commit is recorded by GitHub history. PASS applies only to documentation content, not implementation. Review every export after changes; missing evidence = FAIL. Record commit/export, timestamp, concrete evidence and binary result for every correction. Independent review before release.

| ID | Requirement | Evidence in this export | Result |
|---|---|---|---|
| 01 | Competitor benchmark documented | Competitor benchmark section | PASS |
| 02 | Actual competitor screen/source audit | No captured screens or independently reopened evidence in this export | FAIL |
| 03 | 20 adjacent feminine categories | Category catalog, 20 rows | PASS |
| 04 | 40 candidate markets | Two candidates per category | PASS |
| 05 | 25 candidate sources | Source registry, 25 rows | PASS |
| 06 | Separate trading data from external evidence | Competitor and architecture sections | PASS |
| 07 | Source rights and live integration verified | No integrations or rights receipts | FAIL |
| 08 | Final resolution rules | Candidate concepts only | FAIL |
| 09 | 100 templates | 40 concepts only | FAIL |
| 10 | Ten distinct UI concepts and founder approval | No design exports | FAIL |
| 11 | 18 screen scope and admin | Screen list | PASS |
| 12 | Functional MVP and simulated ledger | No software export | FAIL |
| 13 | Simulation isolation and real-money disabled | Documented intent only, no runtime evidence | FAIL |
| 14 | Full export independent audit | Not performed | FAIL |
| 15 | Real-money authorization and integration | Deferred; no approvals | FAIL |
| 16 | Financial routes and top three documented | Deferred research section | PASS |
| 17 | Exact screenshot review and editorial quality | No UI export | FAIL |

This is a consolidated planning record, not a verbatim chat transcript or a completed application. Earlier research links are retained as candidate references, not freshly verified claims.
