# Stage 1 — Provider Proof-of-Coverage

**Assessment date:** 2026-11-06  
**Status:** Documentation-based screening; no authenticated provider payloads or account entitlements verified  
**Related PR:** #11 — Six-sport data collection strategy  
**Purpose:** Decide which provider/competition combinations are worth a controlled sample-data test before any production adapter or subscription is approved.

> **Important:** A provider's product documentation is evidence that an API capability exists, not proof that a particular South African competition, season, field, or data-rights use is included in a specific account. No row below is marked production-approved.

> **Scope correction (7 November 2026):** This assessment must be read as a worldwide coverage investigation, not a South Africa-first launch gate. For each of soccer, tennis, basketball, golf, cricket and rugby, test the actual countries/competitions exposed by the provider account and the events/markets listed by configured bookmakers. The global target is defined in [GLOBAL-BETTABLE-EVENT-DISCOVERY-STRATEGY.md](GLOBAL-BETTABLE-EVENT-DISCOVERY-STRATEGY.md). South African rows below remain useful test examples only; they are not the complete or preferred event universe.

> **Critical distinction:** provider fixture coverage does not prove bookmaker market availability. A market listing does not prove sporting-evidence sufficiency. Capture both independently and never use odds as sporting evidence.

## 1. Executive finding

There is not yet sufficient evidence to approve one provider for all six sports and the complete first-release competition scope.

- **Sportradar** is the strongest documented multi-sport candidate across soccer, tennis, golf, cricket, and rugby, with basketball also listed in its general/league-specific product catalogue. It is a paid, package-specific candidate; exact competition coverage, history, fields, price, and rights must be checked in the account coverage matrix and contract.
- **SportsDataIO** documents NBA, soccer, and golf products, plus a Global API for competition/season discovery. The documentation reviewed does not establish BNL, Sunshine Tour, or the required coverage for the other sports.
- **Football-Data.org** is a useful low-cost soccer candidate for supported competitions and basic match/standing data. Its authenticated competition catalogue and plan permissions must be checked for the PSL, MTN8, Nedbank Cup, Carling Knockout, and UEFA Champions League before it is selected.
- **Cricsheet** is a useful historical cricket bulk-data candidate, not a live fixture/results provider. Its current download catalogue lists 23,241 matches and explicitly withholds 386 matches.
- **TheSportsDB** is already integrated for fixture discovery only. Its free-key limits make it unsuitable as the sole operational source for worldwide discovery.
- Official competition websites are valuable independent references for schedule/result reconciliation, but public web pages are not automatically API licences or permission for automated scraping.

**Decision:** No new provider adapter, subscription, or production data flow is authorised by this assessment. Proceed to controlled sample tests only after the user confirms available provider accounts/entitlements and permitted use.

## 2. Evidence labels

| Label | Meaning |
|---|---|
| Documented | Provider documentation describes the API/product or data type. |
| Account check required | Exact competition, season, field depth, package, quota, or historical availability must be checked in an authenticated account. |
| Sample not tested | No authenticated raw response has been captured and validated by this project. |
| Rights not confirmed | Storage, display, commercial use, caching, and redistribution rights have not been reviewed/approved. |
| Not established | The reviewed evidence does not establish the claimed coverage. This is not proof that the provider has no such data. |

## 3. Provider screening

| Provider / source | Relevant documented capabilities | Limitations / unresolved points | Screening decision |
|---|---|---|---|
| Sportradar | Soccer historical seasons/statistics; tennis schedules, scores, rankings, stats and 4,000+ competitions; golf tournament schedules, leaderboards, scorecards and historical tour data; cricket schedules, results, lineups, match statistics and ball-by-ball feeds; rugby competitions, seasons, lineups, results and team/player statistics. Basketball products appear in its league/general sports catalogue. | Separate packages and coverage tiers; actual competition availability must be checked in the interactive coverage matrix. Some sports/competitions have limited historical seasons or optional statistics. No account access, sample payload, quote, or rights review is available in this assessment. | **Primary multi-sport candidate for account-level proof**, not approved. |
| SportsDataIO | Documented NBA and soccer/golf products; Global API exposes competition, phase and season discovery. | Documentation reviewed does not establish BNL, Sunshine Tour, tennis, cricket, rugby, or complete target competition/field coverage. Confirm package-specific terms and historical depth. | **Secondary candidate** for NBA and selected soccer/golf comparisons. |
| Football-Data.org | Competition, season, match, team, standings and player resources; former-season match queries are documented. | Competition access is plan-gated. Historical standings and advanced player/stat fields are limited relative to specialist feeds. South African PSL/cup coverage not confirmed. | **Soccer-only candidate** for EPL/UCL and any South African competition actually present in the account catalogue. |
| Cricsheet | Downloadable historical ball-by-ball data in JSON/YAML and other formats; files can be filtered by match type, country, team, year and gender. | Historical dataset only; not a live schedule/results API. 386 matches are withheld. Verify attribution/licence and suitability for commercial use before import. | **Historical research candidate** for cricket only. |
| TheSportsDB | Existing OctaNet integration; day/league/season schedule endpoints and broad sport/event catalogue. | Free API limits vary by endpoint; docs state day schedule free limit 3 versus premium 1,500, season schedule 15 versus premium 3,000, and team next/previous free access only shows home events. Not a reliable authoritative evidence feed. | **Keep as discovery fallback only**; never promote its candidate event directly to evidence-eligible. |
| Official league/governing-body sites | Useful independent schedule, standings, leaderboard and final-result references for PSL, BNL, Sunshine Tour, CSA/SA20, SA Rugby/URC and international bodies. | Public pages do not establish API availability, bulk access, automated polling permission, or redistribution rights. | **Reconciliation references**, unless an explicit data feed/licence is obtained. |

## 4. Illustrative competition coverage matrix (not a whitelist)

All competition-level statuses below are **not yet verified**. Provider documentation alone does not prove coverage for the exact competition and season. These South African and international examples are illustrative test cases retained from the earlier research; they are not the global event universe, a South Africa-first priority order, or a whitelist. Worldwide scope is defined in `GLOBAL-BETTABLE-EVENT-DISCOVERY-STRATEGY.md`.

| Sport / competition group | Candidate source(s) to test first | What must be proven | Current decision |
|---|---|---|---|
| Soccer — Betway Premiership, Motsepe Foundation Championship, MTN8, Nedbank Cup, Carling Knockout | Sportradar Soccer; Football-Data.org; SportsDataIO Global; official PSL reference | Competition/season IDs; full fixture and final-result coverage; standings; team IDs; historical seasons; match statistics; kickoff timezone; rights | Discovery-only pending account catalogue and sample payload |
| Soccer — EPL and UEFA Champions League | Football-Data.org; Sportradar Soccer; SportsDataIO Soccer | Exact plan permissions, season depth, match IDs, results, standings, and required stats | Strong candidate set; no provider approved |
| Tennis — ATP/WTA singles and four Grand Slams | Sportradar Tennis; official tour/tournament data | Draws, rounds, player IDs, surface, rankings snapshots, match stats, retirement/walkover states, corrections, historical depth by competition tier | Strong documented technical candidate; account check required |
| Basketball — BNL men and women | Sportradar Basketball products; official BNL reference | Separate men's/women's competition IDs; full schedules, results, standings, team/player stats and historical seasons | Not established by reviewed vendor evidence; official reference only until proven |
| Basketball — NBA | Sportradar Basketball; SportsDataIO NBA; official NBA stats reference | Game/season IDs; schedules, box scores, standings, historical depth, roster/availability fields and rights | Strong candidate set; account/sample check required |
| Golf — Sunshine Tour | Direct Sunshine Tour feed/licence; Sportradar Golf only if the tour appears in coverage matrix | Event/field IDs; tee times; round and hole scores; cut/withdrawal status; leaderboard; historical seasons; data rights | Not established by reviewed Sportradar tour list; do not assume inclusion |
| Golf — PGA Tour, DP World Tour and four men's majors | Sportradar Golf; SportsDataIO Golf; official tour references | Event IDs; fields; tee times; rounds/scorecards; player statistics; historical depth; major championship coverage and rights | Strong documented candidate for PGA/DP World Tour; majors need event-by-event check |
| Cricket — Proteas men's internationals, SA20, CSA men's Division 1 formats | Sportradar Cricket; Cricsheet for historical matches; CSA/SA20 official references | Format-specific event IDs; scorecards; innings/overs/wickets; toss/XI; DLS; results; tournament tables; historical depth by format | Sportradar is documented for cricket, but SA20/CSA competition coverage is not confirmed; Cricsheet is historical only |
| Cricket — ICC men's senior events and IPL | Sportradar Cricket; Cricsheet where applicable; official ICC/IPL references | Competition/season IDs; match coverage levels; ball-by-ball/scorecards; player stats; result corrections; format boundaries | Strong documented candidate; verify exact events and tier |
| Rugby — Springbok men's internationals, URC, Currie Cup Premier Division | Sportradar Rugby Union; SA Rugby/URC/competition references | Competition/season/event IDs; team/player IDs; fixtures/results; lineups; boxscore flags; match statistics; history; rights | Strong documented technical candidate; exact South African competitions remain account-check items |
| Rugby — Six Nations and Rugby Championship | Sportradar Rugby Union; official competition references | Same checks as above, including season history and event coverage flags | Strong documented candidate; sample and rights not verified |

## 5. Sport-by-sport evidence and caveats

### Soccer

Football-Data.org documents competition catalogues, seasons, matches, teams, standings and player resources. The API returns the competitions available to an authenticated client, and permissions/plan tiers affect access. This makes an authenticated catalogue export the first low-effort test; do not infer PSL coverage from its general football catalogue.

Sportradar's soccer historical-data guidance says coverage varies by competition tier and season, and recommends checking the Seasons feed, Coverage Matrix and Season Info before retrieval. It notes that some competition history may reach 2007, but this is not a universal guarantee.

### Tennis

Sportradar's Tennis API documentation describes schedules, live scores, point-by-point timelines, rankings, player profiles, historical results and match statistics across more than 4,000 competitions. Coverage is tiered: Grand Slams and top ATP events have stronger coverage than lower-tier competitions; qualification rounds may have reduced coverage. The exact target competition and match coverage object must be inspected before selecting features.

### Basketball

SportsDataIO lists NBA and basketball products and documents a Global API competition/season catalogue. Sportradar also lists NBA and other basketball products in its API catalogue. Neither source reviewed here proves BNL men/women coverage. BNL's own published fixtures, standings and results can be used as a manual reconciliation reference, but an authorised machine-readable feed remains unproven.

### Golf

Sportradar documents PGA Tour historical data from 2013, DP World Tour from 2016, LPGA and other tours from later start dates, plus tournament schedule, leaderboard, scorecard and player-stat feeds. Its documented tour enum includes PGA, DP World Tour, LPGA, LIV, Champions and Korn Ferry, but the reviewed list does not establish Sunshine Tour coverage. Sunshine Tour must therefore be checked directly or via a separately licensed source.

### Cricket

Sportradar documents schedules, results, tournament seasons, lineups, summaries, standings, historical results and ball-by-ball data. Its upgraded Cricket v2 documentation specifically identifies official data for ICC, ECB and Caribbean Premier League; that statement does not establish SA20 or CSA coverage. Cricsheet provides historical ball-by-ball downloads, but it is not a live feed and has explicit withheld-match exclusions.

### Rugby

Sportradar documents Rugby Union, Rugby League and Sevens packages, with competition/season discovery, results, lineups, timelines and team/player statistics. Its Rugby FAQ explains that statistics vary by event coverage flags; some boxscore data is available only when the relevant coverage property is true. The Seasons endpoint documentation describes a maximum of three seasons in its season list response, so the historical retrieval workflow and actual target-season availability must be tested rather than assuming deep history.

## 6. Controlled sample-test protocol

Run this protocol for each provider/competition combination before writing an adapter.

1. **Entitlement:** record account/product tier, package, quota, and provider support confirmation for the exact competition.
2. **Rights:** record permitted use for internal modelling, user display, storage, caching, derived statistics, retention, and redistribution. If unclear, mark blocked.
3. **Catalogue:** retrieve the provider's competition and season list. Save the raw response and retrieval timestamp.
4. **Upcoming sample:** capture at least one upcoming event with stable event ID, participants, scheduled time and competition/season identifiers.
5. **Completed sample:** capture at least one completed event with final status and result.
6. **Historical sample:** retrieve at least one prior season and record earliest available date, event count and missing seasons.
7. **Evidence sample:** capture the actual sport-specific fields needed by the feature plan. Record null/missing fields rather than filling them.
8. **Corrections and edge cases:** inspect postponed/cancelled events and sport-specific cases such as tennis retirement/walkover, golf cut/withdrawal, cricket DLS/no-result, and rugby abandoned/postponed events.
9. **Identity:** test provider IDs, canonical mapping, participant aliases, duplicate ingestion, and same-participant events on different dates.
10. **Timestamp safety:** verify that every feature used for a pre-event prediction was observed before the prediction cutoff.
11. **Independent check:** compare final results with the official organiser or another approved source.
12. **Decision:** mark PASS, PARTIAL, or FAIL with test date, reviewer, exact package, source URLs, raw payload hashes, known gaps and rights evidence.

A test response from a trial account may prove schema and event availability, but it does not prove production quota, service-level guarantees, commercial rights, or production package coverage.

## 7. Proposed provider test sequence (coverage-led, worldwide)

To reduce cost and avoid signing up for six vendors, begin with the provider accounts and market feeds already available. The order below is a test workflow, not a South Africa-first coverage priority. For every sport, enumerate the actual global catalogue and bookmaker markets before narrowing to samples:

1. **Export existing provider entitlements first.** If no paid provider account is available, stop before any purchase and continue with public documentation only. For each of the six sports, enumerate the full country/competition catalogue and available bookmaker market feed before selecting event samples.
2. **Soccer:** enumerate Football-Data.org's authenticated global competition catalogue; compare available competitions and seasons with Sportradar's Soccer Coverage Matrix. Include EPL/UCL and South African competitions where actually available, without restricting discovery to them.
3. **Tennis:** enumerate available tours, countries, tournament tiers and seasons in the Tennis Coverage Matrix; include ATP, WTA and Grand Slams where covered, and verify tier and historical depth.
4. **Cricket:** enumerate international and domestic competition coverage across countries and formats; inspect SA20, Proteas and CSA formats where available, and separately evaluate Cricsheet's historical files and terms.
5. **Rugby:** enumerate Rugby Union, Rugby League and Sevens coverage worldwide; include URC, Currie Cup, Springbok tests, Six Nations and Rugby Championship where available, and record event-level coverage flags.
6. **Golf:** enumerate available tours and tournaments worldwide; check Sunshine Tour explicitly where relevant and evaluate PGA/DP World Tour and other covered tours separately.
7. **Basketball:** enumerate available leagues and countries; test NBA and BNL where relevant, and treat any league as unsupported until a reliable feed is demonstrated.

Do not purchase a multi-sport bundle solely because a provider advertises these sports. Obtain a quote against the exact competition list and required data categories first.

## 8. Current OctaNet implementation boundary

The current server integration remains TheSportsDB schedule discovery only. The endpoint returns candidate events and explicitly does not generate odds, rule scores or prediction evidence. It uses the public/demo key and an in-memory 12-hour cache. It does not provide durable raw-payload storage, ingestion-run history, canonical cross-provider identity, or verified outcomes.

Therefore, this assessment does **not** change application code or model behaviour. Keep the existing safeguards:

- Discovery candidates remain separate from prediction inputs.
- Do not treat a provider-listed fixture as evidence-eligible.
- No generated or guessed statistics, scores, odds, or synthetic live data.
- No AI-generated settlement as authoritative verification.
- No provider key in browser code, client bundles, logs, or commits.
- Preserve UNTRAINED startup, explicit training, provenance, and chronological holdouts.

## 9. Exit criteria for Stage 1

Stage 1 is complete only when:

- Every first-release competition has a named source and exact product/package.
- At least one upcoming and one completed sample payload have been captured for every approved competition.
- Historical depth and sport-specific field coverage are measured, not assumed.
- Stable event/participant identity and edge-case handling are tested.
- Data rights and intended-use permissions are documented.
- A PASS/PARTIAL/FAIL decision is recorded for each provider/competition pair.

Until then, the competition remains discovery-only or unsupported. No production adapter or training import should be enabled from this document alone.

## 10. Source documentation reviewed

- Football-Data.org API reference: https://www.football-data.org/documentation/api
- Football-Data.org quickstart: https://www.football-data.org/documentation/quickstart
- Sportradar general API coverage guidance: https://developer.sportradar.com/getting-started/docs/get-started
- Sportradar soccer historical data: https://developer.sportradar.com/soccer/docs/soccer-ig-historical-data
- Sportradar tennis overview: https://developer.sportradar.com/tennis/reference/overview
- Sportradar tennis coverage tiers: https://developer.sportradar.com/tennis/docs/tennis-ig-data-coverage-tiers
- SportsDataIO developer catalogue: https://sportsdata.io/developers
- SportsDataIO Global API: https://sportsdata.io/developers/api-documentation/global
- Sportradar golf historical data: https://developer.sportradar.com/golf/docs/golf-ig-historical-data
- Sportradar cricket overview: https://developer.sportradar.com/cricket/reference/cricket-overview
- Cricsheet downloads: https://cricsheet.org/downloads/
- Sportradar rugby statistics summary: https://developer.sportradar.com/rugby/reference/rugby-statistics-summary
- Sportradar rugby FAQ: https://developer.sportradar.com/rugby/reference/rugby-faqs
- TheSportsDB API documentation: https://www.thesportsdb.com/docs/api
- Official competition references are linked in FIRST-RELEASE-COMPETITION-SCOPE.md.


## 11. Global coverage interpretation

The competition examples in Section 4 are a starting test register only. They must not be treated as a whitelist or as the boundaries of OctaNet. Stage 1 should report coverage by sport, country, competition, date window, provider and bookmaker, including discovered fixtures, market-listed events, identity-reconciled events, evidence-eligible events and blocked events. A global search result is not complete unless its source catalogue, bookmaker set, time window, pagination and last successful retrieval are disclosed. Unknown coverage must be reported as unknown rather than inferred from a provider's marketing page.

The existing TheSportsDB integration remains fixture discovery only. It does not establish a bookmaker market and cannot make an event bettable by itself. Any future market-data source requires its own entitlement, rights and sample validation. Odds remain isolated from sporting evidence and model features.


## 12. Worldwide discovery and bookmaker-market proof

The coverage exercise is worldwide across soccer, tennis, basketball, golf, cricket and rugby. The competition examples in Section 4 are retained as concrete test cases only. They do not constrain discovery to South Africa, a set of major leagues, or the listed tournaments. For each sport, record the actual countries, competitions, seasons and event types exposed by the provider account. Separately record bookmaker market availability and its event/market identifiers, status and observation time. A fixture-only source cannot establish that an event is bettable; market odds cannot establish sporting form or evidence. Report catalogue pagination, date windows, freshness, bookmaker set and known coverage gaps so a partial response is never described as worldwide completeness.


## 13. Public bookmaker-catalogue comparison — 7 November 2026

**Assessment type:** public documentation/catalogue review only. No authenticated API requests, account entitlements, live event payloads, bookmaker identities for a particular event, commercial rights, or current market prices were verified. This section does not change any provider approval or production status.

### The Odds API — market-feed candidate

The provider's published sports catalogue states that coverage applies when a sport is in season and lists the following relevant catalogue groups:

| OctaNet sport | Publicly listed examples | Important qualification |
|---|---|---|
| Soccer | Numerous domestic and international leagues across Europe, the Americas, Asia and international competitions | The published list is not exhaustive proof of country-wide coverage. South African PSL/cup competitions were not visible in the reviewed catalogue. |
| Tennis | Named ATP and WTA tournaments, including selected Grand Slams and tour events | Coverage is tournament-specific; do not infer all ATP/WTA/ITF events from the general Tennis label. |
| Basketball | NBA, WNBA, NCAAB, WNCAAB, EuroLeague and Australia's NBL | Broad named coverage, but other countries/leagues remain unestablished until they appear in the live account catalogue. |
| Cricket | Named international and domestic competitions including ICC events, IPL, Big Bash, PSL, The Hundred and international formats | The catalogue lists markets, but the Scores & Results column is not marked for the listed cricket rows. This must not be mistaken for a verified results/evidence feed. |
| Golf | Masters, PGA Championship, The Open and US Open winner markets | These are outright-winner market entries, not evidence of broad round-by-round or head-to-head event-market coverage. |
| Rugby | Six Nations (Rugby Union) and NRL (Rugby League) | The published catalogue is narrow; it does not establish URC, Currie Cup, Rugby Championship or worldwide rugby coverage. |

**Screening decision:** retain The Odds API as a potential bookmaker-market discovery source, not as a sporting-evidence provider. Its public catalogue suggests useful coverage for soccer, tennis, basketball and cricket, but golf and rugby are materially narrower in the reviewed list. Every sport and competition still requires a live authenticated catalogue and event/market sample. The provider's own page says coverage is in-season; a catalogue row alone does not prove a current event has an available market.

### Sportradar — sporting-data candidate and separate betting products

Sportradar's developer documentation lists soccer, tennis, golf, cricket and rugby as popular sports, and global basketball among its general/league-specific basketball offerings. It explicitly says coverage varies by league, competition and event, and directs customers to its interactive Coverage Matrix to inspect package, tier and data category. The matrix exposes competition/season identifiers and coverage dimensions such as schedules, results, statistics, lineups and play-by-play.

Sportradar also documents separate Odds APIs (including live odds, pre-match, player props and futures). Therefore, the existence of a Sportradar sporting-data API for a sport must not be treated as proof that the relevant Sportradar odds product includes the same sport, competition, bookmaker or market. Evaluate the relevant sporting-data and odds packages independently.

**Screening decision:** retain Sportradar as a strong multi-sport sporting-data candidate for account-level proof. Use the Coverage Matrix to test exact competition/season and field depth, then separately verify any odds package if it is proposed for market discovery. No account-specific entitlement or event sample has been checked.

### Evidence and next test

Public source pages reviewed:

- The Odds API sports catalogue: https://the-odds-api.com/sports-odds-data/sports-apis
- The Odds API documentation: https://the-odds-api.com/liveapi/guides/v4/
- Sportradar developer overview: https://developer.sportradar.com/getting-started/docs/get-started
- Sportradar interactive Coverage Matrix: https://coverage-matrix.sportradar.com/

The next controlled test, once an authorised account is available, is to export the complete sports/competition catalogue, retain pagination and retrieval timestamps, then query a small sample of upcoming events for each sport and verify bookmaker, event ID, market ID, selection, market status and observed time. For Sportradar, export the selected package's competition/season coverage and the exact required sporting fields. Capture raw response hashes and rights evidence. Until those tests are completed, all account-level coverage remains **NOT TESTED** and all production decisions remain **BLOCKED**.


## 14. Additional odds-catalogue endpoint finding — 7 November 2026

A closer review of Sportradar's Odds Comparison documentation identifies a useful, more direct market-coverage test than relying on its general sports list:

- The **Sport Competitions** endpoint returns competitions for a sport that have available odds.
- Competition records include country/category, competition ID and name, and flags for pre-match markets, futures and player props.
- The endpoint documentation says the catalogue changes as competitions gain or lose odds coverage, with a five-minute cache TTL.
- This makes it a candidate for discovering the competitions that actually carry odds in the configured Sportradar Odds Comparison feed. It still does not prove that a particular event has a currently open market, that a desired market/selection exists, or that the account is entitled to all competitions.

Reference: https://developer.sportradar.com/odds/reference/oc-live-odds-sport-competitions

**Important product separation:** Sportradar's Odds Comparison API and Sportradar's sport-specific data APIs are separate products and must be tested independently. A competition appearing in the odds catalogue does not establish the availability or depth of sporting evidence for that competition. Conversely, a sport-specific schedule/statistics package does not establish bookmaker odds coverage.

### Updated comparison and interpretation

The Odds API's current public homepage advertises 100+ sports and 100+ bookmakers and describes broad coverage across soccer, basketball, cricket, tennis and selected golf and rugby-league competitions. Its examples include golf majors and NRL, but do not establish broad Rugby Union coverage or all six OctaNet sports at competition level. The detailed sports catalogue and the authenticated `/sports` response must be treated as the authoritative discovery starting points for an account; public marketing claims are not event-level proof.

Reference: https://the-odds-api.com/

This refines, but does not reverse, the earlier screening: The Odds API remains a market-feed candidate; Sportradar remains a sporting-data candidate and may also be evaluated as a distinct market-feed candidate through Odds Comparison. Neither is approved without account-specific catalogue, event/market samples, entitlements and rights evidence.

### Revised controlled test order

1. If a Sportradar account is available, enumerate its Odds Comparison sports and Sport Competitions endpoints first. Record each competition's country, ID, market/futures/player-props flags, retrieval time and account/package.
2. Separately export the Sportradar sport-specific Coverage Matrix for the same competitions and record schedules, results, statistics, lineups and play-by-play depth.
3. If The Odds API account is available, export its authenticated sports catalogue, then query upcoming events by sport and region. Record the returned bookmaker, market, selection and last-update timestamps.
4. Reconcile both market feeds independently to sports-event identities. Never infer that an event is bettable from a sport/competition catalogue alone.
5. Keep all six sports in the report. Where no supported event-market endpoint is demonstrated (notably broad golf match markets or Rugby Union in a given account), report the gap instead of silently substituting a different sport/code or market type.

## 15. Sportradar Odds Comparison Core — global bookmaker tier clarified (7 November 2026)

A review of the current Odds Comparison v2 documentation identifies an important distinction that was not explicit in the earlier screening: **OC Core is a global access tier**, configured on the API key, rather than simply assuming the default US-focused Odds Comparison coverage.

The public documentation states that OC Core uses a global Core Crawlers pipeline and can return data from **140+ global bookmakers** across a broad range of sports and competitions. Its documented sports include all six OctaNet target sports: soccer, basketball, golf, cricket, rugby and tennis. Coverage depth still depends on bookmaker feed availability. The documentation also distinguishes OC US (curated US-focused coverage) from OC Core (global coverage).

References:
- OC Core overview: https://developer.sportradar.com/odds/reference/oc-core-overview
- Odds Comparison v2 overview: https://developer.sportradar.com/odds/docs/oc-ig-overview
- Sport Competitions endpoint: https://developer.sportradar.com/odds/reference/oc-live-odds-sport-competitions

**Interpretation:** this materially strengthens Sportradar Odds Comparison as a global market-feed candidate and gives us a concrete package/tier to ask about. It does not establish that any particular OctaNet account has OC Core enabled, that every sport has useful markets, or that all countries/competitions/bookmakers are covered. The Sport Competitions and Books feeds for the actual key, followed by event-level market responses, remain mandatory. Sporting-data Coverage Matrix entitlements remain a separate test.

### Revised market-provider screening

- **Sportradar OC Core:** elevate to first global market-feed candidate for an entitlement/catalogue/sample test, because its documented global pipeline explicitly lists all six target sports and 140+ bookmakers.
- **The Odds API:** retain as a second market-feed candidate; test its authenticated sports and event catalogue, with golf and Rugby Union coverage gaps explicitly measured.
- Do not infer price competitiveness or recommend a purchase from public documentation. Request a written quote and exact bookmaker/sport/competition schedule before any commercial decision.


## 16. OC Core access, trial and commercial gate — 7 November 2026

The public access documentation now clarifies the practical route to an account-backed test:

1. **Create/use a Sportradar developer account and application.** API keys are available in the account's application credentials. The general account guide says many products can be trialled through the Sportradar Marketplace; standard trials are described as 30 days, with lower request limits than production. Trial availability is product-specific and must not be assumed for every Odds Comparison package.
2. **Request OC Core enablement explicitly.** OC Core is not the default OC US pipeline. Sportradar Support or the account representative must configure Core on the API key. Ask for a trial of OC Core and confirmation of the enabled packages (Prematch, Player Props, Futures and Live Odds) rather than assuming one trial automatically enables all four.
3. **Verify the key's actual pipeline.** The OC API returns an `X-Origin-Id` response header. `MARKET_ORIGIN_CORE_CRAWLERS` identifies OC Core; `MARKET_ORIGIN_MAGIC_CRAWLERS` identifies OC US. Record this header for each test run.
4. **Run read-only discovery first.** The API uses the `x-api-key` request header. Keep the key server-side and never put it in source code, browser bundles, chat, issue comments or Actions logs. Begin with the Books and Sports feeds, then Sport Competitions, and only then retrieve a small set of event/market samples.
5. **Treat Live Odds separately.** Current Live Odds documentation says this product is not available as a self-issued trial and requires access through a sales representative. Do not assume Live Odds is included in an OC Core trial or quote.
6. **Request a written commercial proposal.** No public OC Core price was found in the official documentation reviewed. Request a quote that itemises the Core access tier, each package, sports/competitions, bookmaker list and regions, request quotas/rate limits, refresh cadence, historical snapshots, support/SLA, trial length, and permitted internal modelling, storage, display, caching and derived-data use.

Official access references:
- API authentication, package-specific base URLs and shared discovery feeds: https://developer.sportradar.com/odds/docs/oc-ig-api-basics
- OC Core enablement, response header and supported sports: https://developer.sportradar.com/odds/reference/oc-core-overview
- OC Core access FAQ and trial request route: https://developer.sportradar.com/odds/reference/oc-core-faqs
- Sportradar Marketplace, trial access and standard trial terms: https://developer.sportradar.com/getting-started/docs/your-account
- Live Odds trial requires sales access: https://developer.sportradar.com/odds/reference/oc-live-odds-overview

### Access and pricing status

| Item | Publicly verified position | OctaNet status |
|---|---|---|
| OC Core pipeline | Support enables it at API-key level | NOT REQUESTED / NOT VERIFIED |
| Trial route | Ask account representative or Support to trial OC Core | NOT REQUESTED |
| Standard trial duration | General account guide says 30 days for standard trials; product exceptions apply | OC Core-specific duration NOT CONFIRMED |
| Live Odds trial | Not self-issued; sales representative required | NOT REQUESTED |
| Public OC Core price | No official public price located | QUOTE REQUIRED |
| Exact configured bookmakers | Available from the authenticated Books feed | NOT TESTED |
| Exact sports/competitions | Available from authenticated Sports and Sport Competitions feeds | NOT TESTED |
| Production rights and SLA | Must be confirmed in contract/quote | NOT REVIEWED |

**Decision:** Do not purchase or integrate on the strength of the public 140+ bookmaker claim. The next low-risk action is a no-obligation request for an OC Core trial and written quote, followed by a read-only catalogue test. If trial access is declined or the commercial terms are unsuitable, retain The Odds API as the alternative candidate and do not treat either vendor as approved.

### Support contact and trial-limit clarification

Sportradar's current OC Core Overview identifies `support@sportradar.com` as the 24/7 Support contact for requesting OC Core enablement on an API key. The OC Core FAQ likewise directs customers to their account representative or Support to request a trial.

The general Sportradar account guide currently describes default trial limits of **30 days, 1,000 requests per rolling 30 days and 1 query per second**. These are general API-trial defaults, not a confirmed OC Core-specific entitlement. Ask Support to confirm the actual OC Core and package-specific trial limits in writing. Live Odds remains a separate sales-mediated access request.

The support request should explicitly ask for:
- OC Core enablement and the `MARKET_ORIGIN_CORE_CRAWLERS` response-header confirmation;
- configured bookmaker names and bookmaker-country/region coverage;
- sports and full competition catalogue for soccer, tennis, basketball, golf, cricket and rugby;
- separate entitlement and trial status for Prematch, Player Props, Futures and Live Odds;
- trial quota, QPS, duration, endpoint access, market refresh cadence and historical snapshots;
- itemised pricing, support/SLA and written permitted-use terms for internal modelling, storage, caching, user display and derived data.

References:
- OC Core Overview and support contact: https://developer.sportradar.com/odds/reference/oc-core-overview
- OC Core FAQ: https://developer.sportradar.com/odds/reference/oc-core-faqs
- General account and trial limits: https://developer.sportradar.com/getting-started/docs/your-account

**Status remains NOT REQUESTED / NOT VERIFIED.** This documentation update is not evidence that Support has been contacted, a trial has been granted, or an API key has been configured.

## 17. Zero-subscription provider-selection policy — 7 November 2026

The project owner has confirmed that subscription spending is not affordable. **No paid provider or bookmaker subscription is to be pursued.** This policy supersedes the earlier OC Core trial/quote as the next execution priority.

| Candidate/source | Revised disposition |
|---|---|
| Sportradar OC Core | PAID-CANDIDATE / DEFERRED. No trial request, purchase or integration. Reconsider only if a genuinely no-cost, no-card, no-commitment trial is explicitly approved by the owner. |
| The Odds API | FREE-TIER CANDIDATE ONLY. Verify current free allowance, eligible sports/markets, geographic coverage and terms before any test; no paid upgrade or overage. |
| SportsDataIO | FREE-ACCESS STATUS UNKNOWN. Do not request or activate a paid package; investigate only documented no-cost access. |
| Official governing-body, league and tournament sources | PRIORITY CANDIDATES for schedules/results and sport-specific evidence, subject to permitted automated access and use terms. |
| Existing public/open datasets and archives | RESEARCH CANDIDATES. Validate licence, provenance, completeness and sport/competition scope; historical data is not a live market feed. |

### Required zero-cost controls

1. Record the exact free-tier allowance and whether a payment card is required before enabling an account or making requests.
2. Do not allow paid overages, auto-upgrades, recurring billing or trial-to-paid conversion.
3. Keep request volumes within the confirmed free quota; stop before a quota boundary if charges could result.
4. Check terms for automated access, attribution, storage, caching, internal modelling, display and redistribution.
5. Do not bypass logins, CAPTCHAs, paywalls, rate limits or other access controls.
6. For each sport, test event schedules/results and sporting evidence independently from bookmaker markets.
7. Mark bookmaker availability VERIFIED only from a lawful, timestamped source showing the actual event and market. Otherwise use NOT VERIFIED.
8. Preserve the six-sport worldwide discovery objective and publish gaps; free-source limitations are not grounds to invent coverage.
9. Do not use bookmaker odds as sporting evidence, features or a substitute for missing player/team statistics.
10. No production integration, model/training change, purchase or deployment is authorised by this policy.

### Revised Stage 1 execution

The next work item is a **free-source feasibility and coverage register**, organised by sport and by data class (events, sporting evidence, outcomes, bookmaker markets). Each entry must record source, endpoint, access method, authentication, free quota/cost, supported countries/competitions, pagination, freshness, sample evidence, licence/terms and gaps. Start with sources that can be tested without payment and without violating their terms. Keep unknown coverage NOT TESTED.

**Status:** zero-cost strategy approved as project direction; no free provider or bookmaker is approved until its actual access, coverage, data quality and rights pass the documented tests.

## 18. Zero-cost source screening update — 8 November 2026

This update refines the Stage 1 free-source shortlist using current official public documentation and terms. It does not add any authenticated API sample or production approval.

| Data class / sport | Candidate | Free-access evidence | Coverage/quality boundary | Decision |
|---|---|---|---|---|
| Event/evidence — soccer, tennis, basketball, cricket | SportScore | No-key REST API; ~10,000 requests/24h/IP; 8 GET endpoints; 60-second cache. Terms last updated 23 April 2026. | Four sports only; attribution badge required on every data-bearing surface; no SLA; source disclaims guaranteed accuracy; no bulk raw-feed redistribution. | **FREE CANDIDATE / SAMPLE NOT RUN** |
| Event/evidence — rugby | rugbyAPI | $0 forever, no card, Google sign-in; 50 lookups/day; free key has 11/31 endpoints and current-season depth. | Public page lists 42 competitions across club/international/sevens; sample pages show uneven detail and sparse Sevens history. Rugby League coverage and full account catalogue remain unverified. | **FREE CANDIDATE / KEY AND SAMPLE NOT RUN** |
| Bookmaker markets — multiple sports | The Odds API Starter | Official public page lists FREE, 500 credits/month, all sports, most bookmakers, all betting markets, no historical odds. | Payment-card requirement not stated. Public bookmaker regions list US/UK/EU/AU/CA/FR/SE/FI, not ZA. Public sport examples include Rugby League/NRL, not broad Rugby Union; golf examples are majors. Actual free-key `/sports`, bookmaker and event-market responses are untested. | **FREE MARKET CANDIDATE / KEY NOT REQUESTED** |
| Event/evidence — soccer | Football-Data.org | Anonymous competition/area lists: 100 requests/24h; registered free tier: 12 competitions, 10 requests/minute, delayed schedules/scores. | Soccer only, narrow fixed free competition set, delayed data and no free bookmaker market. | **FREE CANDIDATE / SAMPLE NOT RUN** |
| Event discovery — golf | tourdata.golf | No-key junior schedules/tours/courses; 100 requests/day/IP; paginated; commercial schedule use with attribution. | Junior schedules only; players, results, leaderboards and fields require partner key; event dates have no time/timezone; refresh is weekly/monthly. | **LIMITED SCHEDULE CANDIDATE / SAMPLE NOT RUN** |
| Historical evidence — cricket | Cricsheet | Actual archive parser audit: SA20 130/130 structural PASS; CSA T20 Challenge 314/314 REVIEW due 34 missing optional player_of_match values. | Historical completed matches only; not a fixture or market source. Rights attribution and independent semantic/result checks remain. | **HISTORICAL STRUCTURAL TEST COMPLETED / NOT PRODUCTION-APPROVED** |

### Required proof status

- Account/package entitlement: **BLOCKED** — no authorised keys or account exports.
- Global catalogue pagination: **NOT TESTED** — no complete API catalogue/cursor capture.
- Country/competition coverage: **PARTIAL** — public examples only, not exhaustive account coverage.
- Upcoming/completed API samples: **NOT TESTED** — no raw API event payloads captured.
- Historical samples: **PARTIAL** — Cricsheet parser audit is the only completed archive test.
- Sport-specific fields/null rates: **PARTIAL** — documentation only, no payload inspection.
- Event IDs, identity reconciliation and timestamp cutoffs: **NOT TESTED**.
- Independent result verification: **NOT TESTED**.
- Bookmaker/event/market/selection IDs and observed timestamps: **NOT TESTED**.
- Data rights: **PARTIAL** — public terms reviewed; no full legal/account-specific sign-off.
- Prediction eligibility: **BLOCKED** — no sport has passed all event, market, identity, evidence and rights gates.

### Zero-cost controls

Do not register for The Odds API until the free plan's payment-method requirement is confirmed as no-card. Do not create a rugbyAPI account or use a key without owner-authorised access. SportScore and tourdata.golf are public no-key candidates, but actual API samples still need to be captured through a permitted read-only test. Keep bookmaker odds strictly in the market-data class and never as sporting evidence or training features.

## 19. Additional free bookmaker API findings and rights gate — 8 November 2026

### TheRundown Free

- $0/no card; 20,000 data points/day and 200,000/month; one request/second; five-minute-delayed pre-match main lines from DraftKings, FanDuel and BetMGM.
- Free excludes props, alternate lines, in-play, WebSocket and odds history. Public sports catalogue shows soccer, basketball, tennis and cricket; rugby is not listed; golf futures are not included in Free.
- Free and Starter are internal/personal use only. Commercial end-user display starts at Pro ($149/month). This is a private evaluation candidate, not a free production odds feed for a customer-facing app.
- No key or event/market response was used.

References: https://therundown.io/api · https://therundown.io/free-sports-data-api · https://therundown.io/docs/quickstart

### ParlayAPI Free

- $0/no card; 1,000 credits/month; 30+ sources and 90+ sport keys advertised. Sport/event catalogue endpoints are documented as zero-credit; odds calls consume credits by markets/regions. Free historical lookback is 48 hours.
- Documented response fields include `canonical_event_id`, `commence_time`, `commence_time_reported`, `last_update_ms` and `stale_seconds`; these are validation targets, not sampled values.
- Terms last updated 14 October 2026 restrict Free to personal evaluation/non-commercial research. Customer-facing display, commercial derived products, resale, redistribution and sublicensing require a separate signed agreement. No customer-facing OctaNet use is approved under standard Free terms. Sandbox data is synthetic and excluded.
- No key/account or API response was used.

References: https://www.parlay-api.com/docs · https://www.parlay-api.com/free-sports-odds-api · https://www.parlay-api.com/legal/terms

### Odds-API.io and Unabated/Gambly

- Odds-API.io's current official pricing page says new free keys are paused indefinitely; it is not an obtainable free option.
- Unabated/Gambly free publisher access requires tracked deeplinks and monthly partner traffic targets and focuses on US operators; it is not a neutral global feed.

References: https://odds-api.io/pricing/free · https://unabated.com/odds-api/free · https://docs.unabated.com/guides/deep-links

### Decision

TheRundown is the clearest no-card private odds-evaluation option, but only three US books and selected sports, and the free licence does not permit customer-facing commercial display. ParlayAPI offers broader advertised sport keys and useful event/freshness fields, but its Free licence also excludes customer-facing/commercial use without a separate signed agreement. Neither proves worldwide six-sport bookmaker coverage. No account was created, no key was requested, and no live API sample was captured.

## 20. Public no-auth checks and TheRundown new-account stats evaluation — 9 November 2026

### TheRundown Free: a separate statistics test path

The current official pricing page documents a Free-plan statistics catalogue and fixed complete-game sample for schema inspection, plus a **no-card seven-day current-season statistics evaluation** for qualifying new accounts. The stated policy applies to accounts created on or after `2026-09-07T18:00:00Z`. This is separate from the Free odds entitlement: 20,000 odds data points/day, 200,000/month, one request/second, five-minute-delayed pre-match main lines from BetMGM, DraftKings and FanDuel. Free display rights are internal/personal only; commercial end-user display starts on Pro.

This makes TheRundown a potentially useful limited **sporting-data field-evaluation** source as well as a separate market-context feed. However, the public page does not establish which of the six OctaNet sports and competitions are included in the seven-day stats evaluation, and no account/sample was accessed. Keep stats and odds tests separate; no stats payload is currently verified.

Reference: https://therundown.io/pricing/api

### ParlayAPI: unauthenticated monitoring evidence and limits

A public `GET /v1/status` JSON response was retrieved with `as_of=2026-11-08T16:15:24.554441Z`, a 15-minute reporting window, and source-level rows/sports-covered/latest-age/SLA fields. A separate public `GET /v1/meta/source-quality` response reported 24 sources and source-quality classifications, generated at `2026-11-08T08:30:16.462Z`. Both were already stale at the 9 November review time (approximately 14h07m and 21h52m old respectively). They are actual public monitoring responses, but **not** current bookmaker event-market samples and not proof of geographic or competition coverage.

The current official docs retrieved on 11 November do not document `/v1/try/{sport_key}/odds`. They document `/v1/sandbox/...` as no-auth deterministic synthetic data; exclude it from coverage evidence. The previously captured provider-labelled MLB `/v1/try` payload remains stale, outside OctaNet's six sports and schema-only; it does not establish a supported current real-data preview route. Regular event/odds calls are shown with API-key authentication. No current target-sport event-market payload was captured.

The ParlayAPI Free tier is advertised at 1,000 credits/month, no card and real-time access. Its FAQ also uses the unit "requests/month" while the docs/pricing use "credits/month"; resolve this discrepancy before capacity planning. Free is personal evaluation/non-commercial research only. Customer-facing display, commercial derived products and redistribution require a separate signed agreement, and a paid self-serve tier alone does not grant those rights.

References:
- https://parlay-api.com/v1/status
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/try
- https://parlay-api.com/docs
- https://parlay-api.com/limits
- https://www.parlay-api.com/legal/acceptable-use
- https://www.parlay-api.com/terms

**Evidence status:** public health metadata response = PARTIAL; event-market sample = NOT TESTED; account entitlement = BLOCKED; rights = PARTIAL; prediction eligibility = BLOCKED.


## 16. ParlayAPI public endpoint observations — 10 November 2026

Direct public endpoint retrieval adds limited, auditable evidence beyond documentation:

1. `GET /v1/meta/source-quality` returned a timestamped JSON snapshot generated at **2026-11-10T06:55:47.963Z**. It reported 31 sources (25 OK, 4 degraded, 2 breach, 0 stale/missing) and price-write classifications of 28 OK, 3 degraded, 0 breach/stale/missing. This is provider health telemetry only, not event-market coverage or sporting evidence.
2. `GET /v1/sports` returned an active-key catalogue snapshot. Visible target-sport entries included multiple soccer competitions across several countries, NBA/WNBA/NCAAB/EuroLeague, ATP/WTA/French Open, PGA Championship, IPL/Test cricket and NRL Rugby League. No Rugby Union or Sevens key was visible in this snapshot. The body did not include a generation timestamp, and pagination/account completeness were not established.
3. `GET /v1/bookmakers` returned a public registry with source/region/endpoint metadata. The `betway_mz` record was specifically scoped to Mozambique and TT Cup point-handicap markets; its `global` region label must not be interpreted as broad global coverage for OctaNet sports.
4. `GET /v1/try/baseball_mlb/odds` returned a provider-labelled demo payload with one MLB event, bookmaker, market, outcome and timestamp fields. The event commenced 2026-10-29 and its displayed bookmaker observations were 2026-10-28, so this was stale on 10 November and outside OctaNet's six sports. It is schema-only, not a current event-market test.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/v1/try/baseball_mlb/odds

### Assessment

The public catalogue provides a concrete, but uneven, six-sport screening signal. Soccer has the broadest visible competition list; basketball and tennis show several keys; golf is limited to PGA Championship; cricket shows IPL and Test Matches; rugby shows NRL only, with no Union/Sevens key visible. This is a snapshot of active provider keys, not proof of worldwide bookmaker coverage. No country/competition completeness or bookmaker/event matching test has passed.

The timestamped source-quality endpoint is **PASS for public metadata retrieval only**. The demo MLB tuple is **PARTIAL for response-schema inspection only**. All six target-sport current event-market tests remain **NOT TESTED**; account entitlements remain **BLOCKED**; prediction eligibility remains **BLOCKED**.


## 16. ParlayAPI public endpoint observations — 10 November 2026

Direct public retrieval added limited evidence beyond documentation:

- `GET /v1/meta/source-quality` returned a JSON snapshot generated at **2026-11-10T06:55:47.963Z** (`generated_at_ms=1794293747963`). It reported 31 sources: 25 OK, 4 degraded, 2 breach, 0 stale/missing. Price-write counts were 28 OK, 3 degraded, 0 breach/stale/missing. This is provider-health telemetry only.
- `GET /v1/sports` returned an active-key snapshot with broad soccer examples; basketball NBA/WNBA/NCAAB/EuroLeague; tennis ATP/WTA/French Open; golf PGA Championship; cricket IPL/Test Matches; and rugby NRL Rugby League. No Rugby Union or Sevens key was visible in this snapshot. The body had no generated-at timestamp; cache freshness and catalogue completeness are unverified.
- `GET /v1/bookmakers` returned a public source registry. The `betway_mz` record is specifically scoped to Mozambique and TT Cup point handicaps; its `global` region label is not evidence of six-sport global coverage.
- `GET /v1/try/baseball_mlb/odds` returned a provider-labelled demo payload containing an event ID/canonical ID, commence time, bookmaker, h2h market, outcomes/prices and last-update fields. Its event date was 2026-10-29 and bookmaker observations 2026-10-28, so it was stale on 10 November and outside OctaNet's six sports. Treat as schema-only, not current market evidence.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://parlay-api.com/v1/try/baseball_mlb/odds

**Assessment:** public health metadata retrieval = PASS (metadata only); public sport/bookmaker catalogue = PARTIAL; target-sport event-market samples = NOT TESTED; account entitlement = BLOCKED; identity and independent result verification = NOT TESTED; rights = PARTIAL; prediction eligibility = BLOCKED. Odds remain market context, never sporting evidence.

## 17. ParlayAPI public catalogue refresh — 10 November 2026

A direct public retrieval on 10 November refreshed three metadata surfaces:

1. `GET /v1/meta/source-quality` returned `generated_at=2026-11-10T06:55:47.963Z`: 31 sources (25 OK, 4 degraded, 2 breach, 0 stale/missing) and price-write classifications 28 OK, 3 degraded, 0 breach/stale/missing. This is a recent provider-health snapshot only. The source set includes DFS, exchanges and prediction-market sources, so its counts are not bookmaker coverage counts. Reference: https://parlay-api.com/v1/meta/source-quality
2. `GET /v1/sports` returned active-key examples for soccer, tennis, basketball, golf, cricket and rugby. Soccer has the broadest visible competition set; basketball includes NBA/WNBA/NCAAB/EuroLeague; tennis includes ATP/WTA/French Open; golf shows PGA Championship; cricket shows IPL/Test; rugby shows NRL. No Rugby Union or Sevens key was visible. The response has no generated-at timestamp and no pagination/completeness evidence. Reference: https://parlay-api.com/v1/sports
3. `GET /v1/bookmakers` returned a bookmaker registry with regions and endpoint/market metadata. Examples are tightly scoped: Betway Mozambique is TT Cup point-handicap only; Bookmaker.eu is NFL/MLB moneylines; BetOnline examples are NFL/college football/MLB; bet365 lists multiple regions but its sample paths are NFL. This registry is not proof of a current target-sport event offer. Reference: https://parlay-api.com/v1/bookmakers

The current official docs do not document no-auth `GET /v1/try/{sport_key}/odds`; they document `/v1/sandbox/...` as deterministic synthetic data, which is excluded from evidence. No current real-data no-auth target-sport event-market response was captured. Current target-sport event-market sampling remains **NOT TESTED**.

GitHub Actions Quality Checks run **#101** (run ID `42772066003`) passed on PR head `9aee2121d778039263683228373fad13b7bcb2f1`: dependency installation, patched gRPC lock verification, dependency audit, unit tests, TypeScript and production build. This validates software only, not provider coverage.

**Assessment:** public health metadata = PASS (metadata only); public sports/bookmaker catalogues = PARTIAL; account entitlements = BLOCKED; catalogue pagination/completeness = NOT TESTED; six-sport event-market samples = NOT TESTED; identity/result verification = NOT TESTED; rights = PARTIAL; prediction eligibility = BLOCKED. Odds remain market context, never sporting evidence.

## 18. GitHub Actions verification update — 11 November 2026

Quality Checks run **#103** (run ID `42772921684`) completed successfully on the current PR head `e7b5a9a46bb0090853d14f03045ab1e12b06871f` on 10 November 2026 at 07:06:50 UTC. Its single job, `Test, typecheck, and production build`, passed all steps: setup, checkout, Node setup, dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build.

This supersedes the earlier #101 software-validation reference for the current PR head. It is repository CI evidence only. It does not prove provider/package entitlement, global event or bookmaker coverage, six-sport event-market samples, identity/timestamp reconciliation, independent results, sporting-evidence quality or data rights. All such statuses remain as separately recorded; no production or training gate is changed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42772921684

## 19. ParlayAPI source-health and API-access correction — 11 November 2026

A fresh public `GET /v1/meta/source-quality` snapshot generated at `2026-11-11T00:40:58.452Z` reported 45 total sources (40 returned), 45 pulse-only sources, 44 OK pulses and 1 degraded pulse. It reported `archive_source_count=0`, `latest_state_source_count=0`, and `price_write_counts` of **0 OK / 45 missing**. The OK pulse count is not a count of sources currently writing prices. This response is reachability metadata only; the ten-minute snapshot contains no positive latest-price/archive-write evidence. It does not prove that no odds exist globally, but cannot support a current market-availability claim. Reference: https://parlay-api.com/v1/meta/source-quality

The current `/v1/sports` documentation defines the endpoint as listing sport keys with at least one event in the last 24 hours. The returned active-key snapshot included soccer, tennis, basketball, golf, cricket and NRL Rugby League, but no Rugby Union/Sevens key. This is not a complete global competition catalogue; no pagination or exhaustive country/competition export was demonstrated. References: https://parlay-api.com/v1/sports ; https://parlay-api.com/docs

The bookmaker registry mixes sportsbooks with DFS, exchange and prediction-market sources. Examples are scope-specific: Betway Mozambique is TT Cup point-handicap only; Bookmaker.eu and BetOnline examples are NFL/MLB; bet365's sample paths are NFL. Registry presence does not prove a current OctaNet event offer. Reference: https://parlay-api.com/v1/bookmakers

**Correction to earlier preview wording:** the current official docs do not document `/v1/try/{sport_key}/odds`. They document `/v1/sandbox/...` as unauthenticated deterministic synthetic data, which must never count as coverage evidence. The regular event and odds endpoints are shown with API-key authentication. The previously captured `/v1/try/baseball_mlb/odds` payload remains a stale, out-of-scope, provider-labelled schema sample only; it does not establish a current supported real-data preview route. No target-sport event-market payload was captured. Reference: https://parlay-api.com/docs

Assessment: reachability metadata **PASS — metadata only**; price-write evidence for this observation window **FAIL (45 missing)**; active sport catalogue **PARTIAL**; global catalogue completeness **NOT TESTED**; live event-market samples **NOT TESTED**; account entitlement **BLOCKED**; prediction eligibility **BLOCKED**. Odds remain market context only.

Quality Checks runs **#104–#107** all completed successfully on the successive documentation heads. Latest run **#107** (`42973819394`) passed on the PR head `a5fa01a15853c3727348b0033fd4d286bf8d6a0d`. Its single `Test, typecheck, and production build` job passed dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. Runs #104, #105 and #106 also passed the same job/steps on their respective preceding documentation commits. This is software validation only; none of these runs tested provider entitlements, event/market availability, sporting evidence, identity/results or rights. Run #107: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42973819394

## 20. ParlayAPI public endpoint refresh — 12 November 2026

A timestamped public source-health response generated at **2026-11-12 03:30:03.532 UTC** (`window_minutes=10`) reported 46 total sources, 40 returned, 46 pulse-only, zero archive sources and zero latest-state sources. Reachability counts were 41 OK, 2 degraded, 2 breach and 1 stale. Price-write counts were **46 missing and zero OK/degraded/breach/stale**. The mismatch between `source_count_returned=40` and `pulse_only_source_count=46` is retained as a response-count discrepancy. This proves reachability metadata only; it provides no price-write evidence for that window and is not proof that all upstream bookmakers have no offers.

The current `/v1/sports` snapshot exposes active keys across the six broad categories, but unevenly: many soccer leagues; ATP/WTA and French Open tennis; NBA/WNBA/NCAAB/EuroLeague basketball; PGA Championship golf; IPL and Test cricket; and NRL Rugby League only. No Rugby Union or Sevens key appeared. Official docs define `/v1/sports` as keys with at least one event in the prior 24 hours; no pagination controls or response generation timestamp are documented. It is not a complete global competition inventory.

The current bookmaker registry mixes conventional sportsbooks with DFS, exchanges and prediction markets. `status=active` means configured, not currently priced; explicit `data_status=no_data` entries include Betway Mozambique and Bookmaker.eu. No target-sport event was linked to a current bookmaker market.

The docs describe `/events` as a free, canonical-event-deduplicated event list, but no event payload was obtained in this run. The regular `/odds` endpoint is API-key authenticated and metered; no authorised key or paid request was used. Documented parser safeguards include nullable `commence_time`, `commence_time_reported`, bookmaker-block `last_update_ms`/`stale_seconds`, and `topped_up` for older retained prices. Props pagination headers are documented, but no pagination request was run. These are contract observations, not actual sample verification.

Status: source reachability metadata **PASS — metadata only**; price-write evidence **FAIL for the observed ten-minute window (46 missing)**; active six-sport catalogue **PARTIAL**; complete global catalogue/pagination **NOT TESTED**; event/market samples **NOT TESTED**; account entitlement **BLOCKED**; data rights **PARTIAL**; prediction eligibility **BLOCKED**. Odds remain market context only.

Quality Checks **#108** (`42974026424`) passed on the prior PR head `023de00b8aca91b49736d035c6eb26852edd6193`; all nine job steps passed through production build. The documentation update below is newer and requires its own CI check. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42974026424

## 21. Zero-cost event/evidence candidates — 13 November 2026

Three additional candidates were screened separately from bookmaker-market feeds.

### SportsAPI.app

Public documentation lists 24 sports, including football, tennis, basketball, rugby and cricket, but not golf. Its Free tier is advertised at $0/no card with 1,000 requests/day during beta (100/day after beta), seven days of history and a required API key. Core fixtures, results, match events, lineups and statistics are included; odds are excluded from Free and appear only on paid Pro/Business/Enterprise plans.

Its documented global discovery route is stronger than a simple active-sport list: /v2/coverage, /v2/categories, /v2/leagues, /v2/fixtures/counts and /v2/fixtures. For whole-sport day queries, /v2/fixtures pages ten leagues at a time (page 0–99) and exposes hasNextPage; country/category queries can return a complete scoped day in one call. The country/league directory includes a complete indicator. None of these endpoints was called because v2 requires an API key; catalogue pagination and payload completeness remain untested.

Statistics are documented across the five relevant sports, but depth is graded; lower-tier fixtures may have only a subset of fields. No public OctaNet-specific redistribution/retention permission was established. Candidate classification: sporting event/evidence candidate, not a free odds source.

### rugbyAPI

Public coverage reports 42 club, international and Sevens competitions, 31,376 matches and 859 upcoming. The Free key advertises 50 successful lookups/day without a card, with current-season matches, fixtures, results, competitions, standings, teams and search. All-season archive/history is a paid feature.

Its public terms permit use in the user's own apps/products, including commercial display, but prohibit bulk resale/redistribution and warn against relying on the service alone where errors could cause loss. The visible competition list includes URC, Rugby Championship, Six Nations, Top 14, Currie Cup, Major League Rugby and Sevens World Series. It does not show NRL/Rugby League; do not treat it as proof of League coverage. No API key or sample request was used.

### SportScore

The no-key free API documents football, basketball, cricket and tennis; approximately 10,000 requests/day/IP; live scores, historical fixtures, standings and player stats. The free licence allows monetised apps if a visible dofollow Powered by SportScore link is retained; bulk raw-data redistribution is prohibited.

One public widget response contained ten completed football matches and was updated at 2026-11-08T21:17:57.686660Z. Austin FC 0–2 Portland Timbers (8 November 2026) matched a theScore result page and an AP match report. This is one historical completed-match score cross-check, not current fixture coverage, full independent upstream verification or a six-sport validation. The response had no canonical event ID or market tuple. No other sport's actual sample was obtained.

### Stage 1 disposition

These candidates improve the free sporting-event/evidence shortlist but do not close global proof:
- SportsAPI.app: five target sports at the product level, golf absent; account/API sample and rights blocked.
- rugbyAPI: substantial club/international/Sevens catalogue; Rugby League not established; raw API sample not run.
- SportScore: four target sports; one stale completed-football sample and one score cross-check only; no golf/rugby.
- No candidate above establishes bookmaker-market availability.

Required next tests, if authorised free access becomes available: export complete sport/country/competition catalogues; preserve page/cursor and completeness flags; retrieve upcoming and completed events by sport; validate IDs, kickoff timestamps, timezone, participant identity, score/stat nulls and update freshness; independently reconcile results; document retention/display rights. Keep event/evidence tests separate from bookmaker-market tests and prediction eligibility.

References:
- https://sportsapi.app/sports
- https://sportsapi.app/pricing
- https://sportsapi.app/docs/fixtures/list
- https://sportsapi.app/docs/discovery/leagues-list
- https://rugbyapi.com/coverage
- https://rugbyapi.com/pricing
- https://rugbyapi.com/legal/terms
- https://sportscore.com/developers/
- https://sportscore.com/developers/terms/
- https://sportscore.com/api/widget/matches/?sport=football&limit=10
## 22. Market-provider refresh — ParlayAPI live catalogue, OddsLink and Fast Odds API (14 November 2026)

### ParlayAPI public endpoint evidence

Two public no-key JSON endpoints were retrieved on 14 November:

1. GET /v1/sports returned an active sport-key catalogue with visible keys across all six OctaNet categories: soccer, tennis, basketball, golf, cricket and rugby. Examples included EPL/MLS/UEFA Champions League, ATP/WTA/French Open, NBA/WNBA/NCAAB/EuroLeague, PGA Championship, IPL/Test Matches and NRL Rugby League. The contract defines this as keys with at least one event in the prior 24 hours. It is an actual active-catalogue snapshot, not a complete competition inventory; no pagination or exhaustive country coverage was demonstrated.
2. GET /v1/bookmakers returned bookmaker keys, regions, endpoint families and example paths. Some entries show status: active but data_status: no_data; registry/configuration status therefore cannot be treated as live price availability. No event was reconciled to a current book/market.

The official /try page and documentation now explicitly identify GET /v1/try/{sport_key}/odds as a no-auth, no-credit live real-price preview, capped at five events and 60 requests/hour/IP. This is distinct from /v1/sandbox/..., which is synthetic deterministic data. Correction to earlier assessment: a documented no-auth real-price preview route does exist. However, a raw preview payload could not be retrieved through the available review interface; event-level market status remains NOT TESTED. The regular odds endpoint still requires a key and credits. No key/account was created.

### OddsLink free market tier

Public pricing advertises $0, no payment details, 1,000 odds requests/month, 2 requests/second, real-time pre-match odds, no in-play/props/history/push. The 46-source catalogue mixes sportsbooks, exchanges and prediction markets. Its documented sport catalogue includes soccer, tennis and basketball, but not golf, cricket or rugby. Free guest try-it is limited to five reads/day.

Terms last updated 28 October 2026 allow use in own products/apps/research, including display to own users, but prohibit resale or redistribution as a raw data feed/API and prohibit sharing keys with other organisations. The provider disclaims guaranteed accuracy/completeness and notes that a bookmaker may show different prices by customer or region. No guest request or account/API sample was completed.

### Fast Odds API / SockOdds

The 5 November 2026 pricing page advertises a no-card/no-expiry free plan with 2,500 objects/month and 10 requests/minute, limited to AFL, NRL, NFL, MLB and Rugby League World Cups with Sportsbet, TAB and Ladbrokes. This is a narrow Australian Rugby League/AFL sub-coverage candidate, not a six-sport solution. Sample JSON in the documentation is illustrative; no live API request was made.

### Disposition

| Provider | Documentation / public catalogue | Actual event-market payload | Entitlement / rights |
|---|---|---|---|
| ParlayAPI | PARTIAL / PASS for public active catalogue snapshot | NOT TESTED; no-auth route documented, raw payload unavailable | Account key BLOCKED; no-key preview terms documented, no OctaNet agreement |
| OddsLink | PARTIAL; supported list includes soccer/tennis/basketball only | NOT TESTED | Free terms reviewed; no account/sample |
| Fast Odds API | PARTIAL; Australian limited Rugby League/AFL free catalogue | NOT TESTED | No-card free tier documented; no account/sample |

References:
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/try
- https://parlay-api.com/docs
- https://oddslink.app/pricing/
- https://oddslink.app/coverage/
- https://oddslink.app/terms/
- https://fastoddsapi.com/pricing/
- https://fastoddsapi.com/faq/


## ParlayAPI public catalogue refresh and endpoint-contract correction — 17 November 2026

### Public active-sport catalogue refresh

The public no-key `GET https://parlay-api.com/v1/sports` endpoint was retrieved again on 17 November 2026. The returned JSON visibly contained active entries in all six broad OctaNet sport categories:

- Soccer: multiple country/competition keys, including Argentina, Australia, Austria, Belgium, Brazil, Chile, China, Colombia, Costa Rica, Croatia, Czechia, Denmark, Ecuador, England, France, Germany, MLS and UEFA examples.
- Tennis: umbrella Tennis, ATP, WTA and French Open keys.
- Basketball: NBA, WNBA, NCAAB and EuroLeague.
- Golf: PGA Championship.
- Cricket: IPL and Test Matches.
- Rugby: NRL, explicitly Rugby League.

This is a fresh, actual public catalogue response, not an account-level export. The API documentation defines `/v1/sports` as listing keys with at least one event in the preceding 24 hours. It is therefore a time-bounded active-key snapshot, not an exhaustive worldwide competition master. No pagination, complete country/competition matrix, historical inventory or account entitlement was demonstrated. Rugby Union and Sevens were not visible in this response.

### Correction to the 14 November no-auth preview-route statement

The current official API reference reviewed on 17 November documents `/v1/sandbox/...` endpoints as unauthenticated deterministic synthetic data. It does not document `/v1/try/{sport_key}/odds` in the current reference. The earlier 14 November statement that this route was documented as a real-price preview is therefore **not currently substantiated and must not be relied upon** unless current official documentation or a verifiable raw response is obtained.

The current reference separately documents `GET /v1/widget/odds?sport={sport_key}` as a keyless, live, h2h-only widget feed, cached for about one minute, with a 60-requests/hour/IP limit and a visible attribution link requirement. This is a narrow display widget, not the full bookmaker/event/market API or proof of six-sport market coverage. The raw widget endpoint could not be retrieved through the available review interface on this run; its event-level output is **NOT TESTED**.

The regular `GET /v1/sports/{sport_key}/odds` endpoint remains API-key authenticated and metered. No key was created, no paid service was purchased, and no chargeable request was made.

### Updated evidence disposition

| Test | Status | Evidence / limitation |
|---|---|---|
| Public active sport-key catalogue, 17 Nov | **PASS — snapshot only** | Actual no-key JSON response visibly lists all six broad sport categories; no exhaustive pagination or global coverage proof |
| Country/competition coverage | **PARTIAL** | Multiple soccer countries and selected tennis/basketball competitions visible; golf, cricket and Rugby League remain narrow; no complete matrix |
| ParlayAPI `/v1/try/{sport_key}/odds` | **NOT TESTED / PRIOR DOCUMENTATION CLAIM UNVERIFIED** | Route absent from the current API reference reviewed; no raw response |
| ParlayAPI keyless widget odds endpoint | **PARTIAL — documentation only** | Current docs describe keyless live h2h widget; raw payload not retrieved |
| Synthetic sandbox | **EXCLUDED FROM EVIDENCE** | Official docs explicitly identify sandbox data as deterministic synthetic data |
| Current bookmaker/event/market/selection tuple with observed timestamps | **NOT TESTED** | No raw target-sport widget or odds payload captured |
| Package/account entitlements | **BLOCKED** | No authorised account-level entitlement export |
| Data rights | **PARTIAL** | Widget attribution requirement documented; complete OctaNet-specific rights approval not established |
| Prediction eligibility | **BLOCKED** | No sport passed the separate sporting-evidence, identity, timestamp and rights gates |

References reviewed:
- https://api.parlay-api.com/docs
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/widget/odds?sport=soccer_epl

The public catalogue refresh improves evidence that the provider currently advertises active keys in six categories. It does not establish a live bookmaker market for any OctaNet event. Fixture discovery, actual market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence.


## Fresh ParlayAPI catalogue and market-feed health review — 22–23 November 2026

Unauthenticated public endpoints and current official documentation were reviewed; no account, API key, metered request, purchase or integration was used.

- **Catalogue (23 Nov): PASS — snapshot only / PARTIAL for global coverage.** The public `/v1/sports` JSON showed active keys in soccer, tennis, basketball, golf, cricket and Rugby League. Examples included multiple soccer competitions, FIFA World Cup, ATP/WTA/French Open, NBA/WNBA/NCAAB/EuroLeague, PGA Championship, IPL/Test and NRL. This is an active-key snapshot, not a complete country/competition export; no pagination was demonstrated. Rugby Union and Sevens remain unproven.
- **Bookmaker registry (23 Nov): PARTIAL — registry only.** Public `/v1/bookmakers` returned configured source keys, regions and endpoint capabilities. Some rows explicitly reported `data_status=no_data` (including Betway Mozambique and Bookmaker.eu). `status=active` does not establish a current event-level offer.
- **Source health (22 Nov): FAIL for price-write visibility in this observation window; PARTIAL for source reachability metadata.** The 10-minute response generated at 2026-11-22T18:19:26.726Z reported 46 total sources, 40 returned, 46 pulse-only, 43 OK / 2 degraded / 1 breach pulses, zero archive/latest-state sources, and all 46 price-write classifications missing. The returned-count/pulse-count discrepancy is retained. This does not prove universal absence of markets; it shows no price-write evidence in this snapshot.
- **Widget (23 Nov): NOT TESTED.** Six representative sport-key widget URLs were attempted through the review retrieval layer, but all were inaccessible without an HTTP status or response body. No provider failure or live market is inferred. Current docs describe the widget as keyless, h2h-only and limited to 60 requests/hour/IP.
- **Sandbox:** excluded; official docs label sandbox responses deterministic synthetic data.

No bookmaker/event/market/selection tuple with observed timestamps was captured. No sport has passed event identity, sporting-evidence, independent-result, timing and rights checks. Package/account entitlements remain BLOCKED; data rights remain PARTIAL; prediction eligibility remains BLOCKED.

References:
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/v1/meta/source-quality
- https://api.parlay-api.com/docs

Odds remain market context only, never sporting evidence or model features. Fixture discovery, market availability, sporting evidence and prediction eligibility remain separate.


## ParlayAPI source-health recheck — 24 November 2026

An unauthenticated public `GET /v1/meta/source-quality` response retrieved 24 Nov was generated at **2026-11-24T06:21:32.570Z** for a 10-minute window. It reported 46 total sources, 40 returned, 32 archive sources, 14 pulse-only sources and no latest-state sources. Reachability was 41 OK / 4 degraded / 1 breach. Price-write classifications were **29 OK / 3 degraded / 0 breach / 0 stale / 14 missing**.

This improves on the 22 Nov observation, which reported all 46 price-write classifications missing. The endpoint defines this classification from the latest priced row written to its archive, with a 60-second minimum tight threshold. It is aggregator-level source-health evidence only: it does not identify which OctaNet event was priced, establish bookmaker/event/market/selection IDs, or prove market availability for each of the six sports. The reported 40 returned sources do not reconcile with 32 archive plus 14 pulse-only sources; the discrepancy is preserved.

The public active-key catalogue and bookmaker registry were retrieved again on 24 Nov. The catalogue still showed examples across all six broad categories but remains time-bounded and non-exhaustive; Rugby Union/Sevens are not established by the returned Rugby League key. The registry remains configuration metadata, with explicit `data_status=no_data` examples; it is not a live event offer.

Six representative keyless h2h widget URLs (soccer, tennis, basketball, golf, cricket and NRL) were attempted on 24 Nov. All were inaccessible through the review retrieval interface without an HTTP status or response body. Mark **NOT TESTED**, not provider failure. No event-market payload was captured.

Disposition: public source-health **PARTIAL**; public six-category catalogue **PASS — snapshot only**; global pagination **NOT TESTED**; account entitlements **BLOCKED**; actual event-market tuple **NOT TESTED**; rights **PARTIAL**; prediction eligibility **BLOCKED**. Odds remain market context only, never sporting evidence.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs


## ParlayAPI public recheck — 25 November 2026

An unauthenticated public `GET /v1/meta/source-quality` response retrieved 25 Nov was generated at **2026-11-25T06:54:25.057Z** for a 10-minute window. It reported 46 total sources, 40 returned, 32 archive sources, 14 pulse-only sources and no latest-state sources. Reachability was 42 OK / 1 degraded / 3 breach. Price-write classifications were **30 OK / 1 degraded / 1 breach / 0 stale / 14 missing**.

Compared with the 24 Nov 06:21:32.570Z observation (29 OK / 3 degraded / 0 breach / 0 stale / 14 missing), this is a later health snapshot with a small change in classifications. The endpoint uses the latest priced archive row and a 60-second minimum tight threshold. This remains aggregator-level health evidence only: it does not identify which OctaNet event was priced, establish bookmaker/event/market/selection IDs, or prove current market availability for any of the six sports. The 40 returned count does not reconcile with 32 archive plus 14 pulse-only sources; preserve the discrepancy.

The public no-key active-key catalogue and bookmaker registry were also rechecked on 25 Nov. The catalogue still shows active examples across soccer, tennis, basketball, golf, cricket and NRL Rugby League, but is not an exhaustive worldwide country/competition export and no pagination sequence was demonstrated. Rugby Union/Sevens remain unestablished by this response. The registry remains configuration metadata, with explicit no-data examples; it is not a live event offer.

Disposition: public source-health **PARTIAL**; public six-category catalogue **PASS — snapshot only**; global pagination **NOT TESTED**; account entitlements **BLOCKED**; actual event-market tuple **NOT TESTED**; rights **PARTIAL**; prediction eligibility **BLOCKED**. Odds remain market context only, never sporting evidence.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs


## ParlayAPI source-health and access-documentation recheck — 26 November 2026

A public no-key `GET /v1/meta/source-quality` response retrieved 26 Nov was generated at **2026-11-26T06:43:52.393Z** for a 10-minute window. It reports 46 total sources, 40 returned, 0 archive, 0 latest-state and 46 pulse-only; reachability 42 OK / 3 degraded / 1 breach; price-write classifications **0 OK / 0 degraded / 0 breach / 0 stale / 46 missing**. The 40 returned count does not reconcile with 46 pulse-only sources and remains an explicit discrepancy.

Compared with the immediately preceding accessible 25 Nov 13:25:33.150Z snapshot (28 OK / 4 degraded / 0 breach / 14 missing price-write; 46 pulse-only and no archive/latest-state sources), price-write visibility has deteriorated for this observation window. This is aggregator health metadata, not a target-event market sample and not proof of universal market absence. Reachability pulses are not price delivery.

The public active-key catalogue and bookmaker registry were retrieved again on 26 Nov. The catalogue still shows active examples in soccer, tennis, basketball, golf, cricket and NRL Rugby League, but is not a complete country/competition export and no pagination sequence was demonstrated. Rugby Union and Sevens remain unestablished. The registry remains configuration metadata and includes `data_status=no_data` examples; it is not an event-level offer.

Current official ParlayAPI documentation describes a keyless/free h2h embeddable widget, next games and up to four major US books, approximately one-minute server cache, and visible footer attribution as the widget licence. Six representative sport-key widget URLs were attempted through the review retrieval interface but returned no accessible status/body; mark **NOT TESTED**, not provider failure. Documentation advertises a $0/no-card Free tier with 1,000 monthly credits and lists sports/events catalogue endpoints as zero-credit, while full odds are metered and the quick-start requires an API key. This is not account-level entitlement proof. Customer-facing display beyond the widget, resale/redistribution, commercial derived products and SLA require separate signed terms in the documentation; OctaNet-specific rights remain unapproved.

Disposition: catalogue **PASS — snapshot only**; global pagination **NOT TESTED**; registry **PARTIAL**; source-health **FAIL for price-write visibility in this window / PARTIAL for reachability**; live six-sport event and market samples **NOT TESTED**; account entitlement **BLOCKED**; rights **PARTIAL**; verified sporting evidence and prediction eligibility **BLOCKED**. No account, key, metered request, purchase or integration was used.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

Odds remain market context only, never sporting evidence or model features. Fixture discovery, market availability, sporting evidence and prediction eligibility remain separate.

## ParlayAPI public source-health, catalogue and market-access recheck — 27 November 2026

Public unauthenticated review on 27 Nov found a newer ParlayAPI health snapshot and refreshed catalogue/registry evidence. No account/key, metered odds request, purchase or integration was used.

- Latest source-health response generated **2026-11-27T06:09:59.353Z** (10-minute window): 46 total, 40 returned, 32 archive, 0 latest-state, 14 pulse-only; reachability 41 OK / 3 degraded / 2 breach; price-write **28 OK / 4 degraded / 0 breach / 14 missing**. A second same-day response at 02:30:13.760Z reported 45 total, 40 returned, 32 archive, 13 pulse-only; reachability 41 / 2 / 2; price-write 29 / 2 / 1 / 13. The returned-source count does not reconcile with archive plus pulse-only counts in either snapshot. This is aggregator health only, not a target-event market observation.
- The public sports catalogue again returned active examples across all six broad categories, but not a complete worldwide country/competition export. Soccer examples span multiple countries; golf is represented by PGA Championship, cricket by IPL/Test, and rugby by NRL. No Rugby Union/Sevens key was established. The exact South Africa Premier League key searched was absent from this snapshot, without proving no alternate/inactive key exists.
- The public bookmaker registry remains configuration metadata; Betway Mozambique is marked active but `data_status=no_data`.
- Current docs describe free-tier catalogue/events endpoints, canonical event identity and nullable reported kickoff, plus bookmaker freshness timestamps. These are schema/plan claims, not actual six-sport payload tests. Pagination headers found in the reference belong to Player Props; no global catalogue/event pagination test was run.
- Six keyless h2h widget URLs (EPL, ATP, NBA, PGA, IPL, NRL) were inaccessible through the review interface with no HTTP status/body; all remain **NOT TESTED**, not provider failures.
- Docs advertise a $0/no-card Free tier with 1,000 credits/month, but no OctaNet account entitlement was checked. Widget attribution is a narrow documented permission; broader customer-facing display, redistribution, sublicensing, derived products and SLA require separate signed terms.

Disposition: catalogue **PASS — snapshot only**; worldwide completeness **PARTIAL**; global pagination **NOT TESTED**; account entitlement **BLOCKED**; actual event-market availability and complete bookmaker/event/market/selection tuples **NOT TESTED**; rights **PARTIAL**; sporting evidence and prediction eligibility **BLOCKED**.

Fixture discovery, bookmaker-market availability, sporting evidence and prediction eligibility remain separate. Odds remain market context only, never sporting evidence or model features.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs


## ParlayAPI public source-health and coverage recheck — 29 November 2026

The latest accessible public source-health response was retrieved 29 Nov and generated at **2026-11-28T18:24:36.370Z** for a 10-minute window. It reports 46 total / 40 returned sources, 32 archive, 0 latest-state and 14 pulse-only; reachability 42 OK / 1 degraded / 3 breach; price-write **29 OK / 2 degraded / 1 breach / 14 missing**. Compared with the last recorded 27 Nov 06:09:59.353Z response (28 / 4 / 0 / 14 price-write), OK rises by one, degraded falls by two, one breach appears and missing remains 14. The 40 returned count remains inconsistent with 32 archive plus 14 pulse-only. No newer generated timestamp was returned in this review.

This is aggregator-level health metadata only. It does not identify an OctaNet event or provide bookmaker/event/market/selection identifiers and an observed price timestamp. It must not be treated as proof of actual market availability.

The public no-key sports catalogue retrieved 29 Nov still exposes active examples in all six broad categories, but only NRL Rugby League is established in the returned rugby entries; no Rugby Union key or exact soccer_south_africa_premier_league key was found in this response. Alternate or inactive keys are not excluded. The public bookmaker registry remains configuration metadata; Betway Mozambique is marked active but data_status=no_data.

Six keyless h2h widget URLs (EPL, ATP, NBA, PGA Championship, IPL and NRL) were attempted through the review retrieval interface on 29 Nov. All were inaccessible without an HTTP status or response body. Mark **NOT TESTED**, not provider failure. No live event-market tuple was captured.

Current documentation advertises a $0/no-card Free tier with 1,000 monthly credits; sports/events catalogue endpoints are zero-credit and full odds requests are metered. It documents event ids/canonical_event_id, nullable commencement time and bookmaker freshness fields last_update_ms/stale_seconds. These are plan/schema claims only; no six-sport raw event or odds payload was obtained. Widget permission is narrow h2h display with visible attribution; broader customer-facing display, redistribution, sublicensing, derived products and SLA require separate signed terms.

Disposition: public six-category catalogue **PASS — snapshot only**; global coverage **PARTIAL**; pagination **NOT TESTED**; bookmaker registry **PARTIAL**; aggregator health **PARTIAL**; actual event-market availability **NOT TESTED**; package/account entitlements **BLOCKED**; rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**. Odds remain market context only, never sporting evidence or model features.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs

## ParlayAPI public recheck — 30 November 2026

The latest accessible public `GET /v1/meta/source-quality` response retrieved 30 Nov was generated at **2026-11-29T15:19:36.994Z** for a 10-minute window. It reports 46 total / 40 returned sources, **0 archive**, 0 latest-state and **46 pulse-only**; reachability **40 OK / 4 degraded / 2 breach**; price-write **0 OK / 0 degraded / 0 breach / 0 stale / 46 missing**.

Compared with the prior accessible 28 Nov 18:24:36.370Z response (32 archive, 14 pulse-only; reachability 42 / 1 / 3; price-write 29 / 2 / 1 / 14), archive-backed price-write visibility has materially deteriorated for this observation window. This is aggregator health metadata, not proof of universal market absence and not a target-event offer. The response's 40 returned count remains inconsistent with 46 pulse-only sources. No newer generated timestamp was returned.

The current public sports catalogue still shows active examples in soccer, tennis, basketball, golf, cricket and NRL Rugby League. The exact South Africa Premier League key and a Rugby Union key were not found in this snapshot; alternate/inactive keys are not excluded. The public bookmaker registry remains configuration metadata; Betway Mozambique, Bookmaker.eu and Betway UK are explicitly marked `data_status=no_data` (the registry distinguishes the UK Betway source from a separate default-off Betway Africa source). Sportsbet AU is also marked no-data. No target-event offer is established.

Official docs list `GET /v1/sports/{key}/events` as zero-credit, but six representative event URLs (EPL, ATP, NBA, PGA Championship, IPL, NRL) were inaccessible through the review retrieval interface without HTTP status or response body. Mark **NOT TESTED**, not provider failure. Six keyless widget URLs for the same sports were likewise inaccessible. No actual event or market payload was obtained. The docs' pagination/completeness controls are for Player Props, not proof of global sports/event catalogue pagination.

Disposition: public six-category catalogue **PASS — snapshot only**; worldwide completeness and country/competition coverage **PARTIAL**; global catalogue pagination **NOT TESTED**; bookmaker registry **PARTIAL**; aggregator price-write visibility **FAIL for this observation window**; event and widget retrieval attempts **NOT TESTED**; account entitlement **BLOCKED**; upcoming six-sport samples **NOT TESTED**; actual event-market availability and complete bookmaker/event/market/selection tuples **NOT TESTED**; rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

## ParlayAPI public source-health and coverage recheck — 1 December 2026

A fresh unauthenticated public source-health response retrieved 1 Dec was generated at **2026-12-01T05:39:12.470Z** for a 10-minute window. It reports 45 total / 40 returned sources, 31 archive, 0 latest-state, 14 pulse-only; reachability **43 OK / 1 degraded / 1 breach**; price-write **31 OK / 0 degraded / 0 breach / 14 missing**.

Compared with the latest accessible 30 Nov response generated 2026-11-29T15:19:36.994Z (0 archive, 46 pulse-only; price-write 0 OK / 46 missing), archive-backed price-write visibility has recovered for this window. This remains aggregator-level health only. It does not identify an OctaNet event, bookmaker offer, market/selection identifiers or an observed price timestamp. The 40 returned count remains inconsistent with 31 archive plus 14 pulse-only (45); preserve the discrepancy.

The public active-key catalogue retrieved 1 Dec still exposes examples in soccer, tennis, basketball, golf, cricket and Rugby League: FIFA World Cup 2026/domestic soccer keys; ATP/WTA/French Open; NBA/WNBA/NCAAB/EuroLeague; PGA Championship; IPL/Test; and NRL. This is a snapshot, not global completeness. The returned rugby example is Rugby League; Rugby Union/Sevens coverage is not established. The public bookmaker registry remains configuration metadata; Betway Mozambique is active but explicitly `data_status=no_data`.

No authorised account/API key was available. No API-key-gated six-sport event call or metered odds request was made. The event schema and free-tier/zero-credit endpoint statements remain documentation only; global pagination was not executed. No event-market tuple or live event identity/timestamp validation is claimed.

Disposition: public six-category catalogue **PASS — snapshot only**; worldwide completeness **PARTIAL**; global pagination **NOT TESTED**; registry **PARTIAL**; source-health **PARTIAL — recovery to 31 archive-backed price-write OK / 14 missing for this window**; account entitlement **BLOCKED**; upcoming six-sport event samples **NOT TESTED**; actual event-market availability and complete bookmaker/event/market/selection tuples **NOT TESTED**; rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Fixture discovery, bookmaker-market availability, sporting evidence and prediction eligibility remain separate. Odds remain market context only, never sporting evidence or model features.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs

## ParlayAPI public source-health and coverage recheck — 2 December 2026

The latest accessible public no-key `GET /v1/meta/source-quality` response was retrieved on 2 Dec and generated at **2026-12-01T19:11:54.266Z** for a 10-minute window. It reports 46 total / 40 returned sources, **32 archive**, 0 latest-state and 14 pulse-only; reachability **42 OK / 2 degraded / 2 breach**; price-write **31 OK / 1 degraded / 0 breach / 0 stale / 14 missing**.

Compared with the prior 1 Dec observation generated at 2026-12-01T05:39:12.470Z, archive count increased 31→32, while price-write OK stayed at 31, degraded increased 0→1 and missing stayed 14. Reachability changed from 43/1/1 to 42/2/2. The returned count (40) remains inconsistent with archive plus pulse-only (32 + 14 = 46). This is aggregator-level health metadata only; no source is linked to a target OctaNet event or complete market tuple.

The public sports catalogue retrieved during this review still exposes examples across soccer, tennis, basketball, golf, cricket and Rugby League. It remains a snapshot, not an exhaustive worldwide country/competition export. The latest accessible bookmaker registry remains configuration metadata; Betway Mozambique is marked active but `data_status=no_data`. No event-level offer is established.

No authorised account/API key was available. No event API call or metered odds request was made. Consequently, no upcoming event payload, sport-specific live-field validation, canonical identity reconciliation, commencement-time validation, independent result sample, bookmaker/event/market/selection tuple or observed price timestamp is claimed.

Disposition: catalogue **PASS — snapshot only**; worldwide completeness and country/competition coverage **PARTIAL**; global pagination **NOT TESTED**; registry **PARTIAL**; aggregator health **PARTIAL**; account entitlement **BLOCKED**; upcoming six-sport events **NOT TESTED**; live sport-specific fields and identity/timestamps **PARTIAL — schema only**; independent results **PARTIAL** from prior bounded football cross-check; actual event-market availability and complete market identifiers **NOT TESTED**; rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://api.parlay-api.com/docs


## Provider verification update — 3 December 2026

Public no-key source-health observations retrieved today: at 05:50:06.554Z, 46 total / 40 returned / 32 archive / 14 pulse-only / 0 latest-state; reachability 42 OK / 3 degraded / 1 breach; price-write 31 OK / 0 degraded / 1 breach / 14 missing. An earlier 05:10:33.250Z observation showed reachability 42/2/2 and price-write 28/3/1/14, with archive/pulse counts unchanged. These are aggregator health classifications only. The returned-source arithmetic discrepancy (40 versus 32 + 14 = 46) persists. No target-event linkage or actual offer is established.

The six-category public catalogue remains an active-key snapshot, not global coverage proof. The bookmaker registry remains configuration metadata; Betway Mozambique is explicitly no-data. No authorised account/API key was available, and no event endpoint or metered odds request was made. No live event sample, sport-field validation, canonical identity/time reconciliation, independent result sample or full bookmaker/event/market/selection tuple was obtained.

CI evidence correction: PR #11 run #130 failed its production dependency audit on the PR merge ref. Reported findings were critical `websocket-driver <=0.8.0` and high `ws 8.0.0–8.22.2`. Unit tests, TypeScript and build were skipped after the audit failure. No code remediation was made.

Provider account entitlement **BLOCKED**; global pagination **NOT TESTED**; worldwide country/competition coverage **PARTIAL**; upcoming six-sport events **NOT TESTED**; actual event-market availability **NOT TESTED**; rights **PARTIAL / NOT APPROVED**; prediction eligibility **BLOCKED**. Odds remain market context only, never sporting evidence or model features.


## Provider public recheck — 4 December 2026

ParlayAPI public no-key source-health response generated **2026-12-04T03:18:46.992Z** (10-minute window): 46 total / 40 returned / 0 archive / 46 pulse-only / 0 latest-state; reachability 43 OK / 1 degraded / 2 breach; price-write 0 OK / 46 missing. This is a material reversal from the 3 Dec archive-backed price-write observation. The returned count (40) does not reconcile with 0 archive + 46 pulse-only; discrepancy retained. This is aggregator health only, not event-level bookmaker availability.

The public active-key catalogue still has examples in all six broad sports, but no exhaustive global pagination or country/competition completeness test. Betway Mozambique and Bookmaker.eu are configured registry entries marked `data_status=no_data`. No authorised account/API key was available; no event endpoint or metered odds request was made. No upcoming event payload, live field/identity/timestamp validation, independent result sample or bookmaker/event/market/selection tuple was obtained. Account entitlement BLOCKED; upcoming samples NOT TESTED; actual market availability NOT TESTED; rights PARTIAL / NOT APPROVED; prediction eligibility BLOCKED. Odds remain market context only.

Source: https://parlay-api.com/v1/meta/source-quality


## Verification update — 5 December 2026

### Fresh public ParlayAPI source-health observation

The public no-key `GET /v1/meta/source-quality` endpoint was retrieved on 5 Dec. The response reports `generated_at_ms=1796443671286`, equivalent to **2026-12-05T04:07:51.286Z**, for a 10-minute window. It reports 46 total sources, 40 returned, 32 archive, 0 latest-state, 14 pulse-only; reachability **42 OK / 3 degraded / 1 breach / 0 stale / 0 missing**; price-write **30 OK / 1 degraded / 1 breach / 0 stale / 14 missing**.

Compared with the latest recorded 4 Dec observation (0 archive, 46 pulse-only; price-write 0 OK / 46 missing), archive-backed visibility has recovered to 32 archive sources and 30 price-write OK classifications. This is a material improvement in the aggregator's reported archive/price-write state for this window, but one source is degraded, one is in breach and 14 remain missing. The 40 returned-source count still does not reconcile with 32 archive + 14 pulse-only = 46. Preserve the discrepancy. This metadata does not identify an OctaNet event or provide a bookmaker/event/market/selection tuple and observed price timestamp; it is not proof of event-level market availability.

The current public no-key sports catalogue still exposes examples across soccer, tennis, basketball, golf, cricket and Rugby League. It remains a catalogue snapshot, not an exhaustive worldwide country/competition export or pagination test. The public bookmaker registry remains configuration metadata; Betway Mozambique is explicitly `data_status=no_data`. No authenticated event request or metered odds request was made.

### GitHub Actions recheck — latest PR run

GitHub Actions Quality Checks run **47280716534** on PR #11's current merge ref completed with conclusion **FAILURE**. The job installed dependencies and passed the patched `@grpc/grpc-js` lock verification. The production dependency audit `npm audit --omit=dev --audit-level=high` failed on:
- Critical `websocket-driver <=0.8.1`, with six listed denial-of-service/memory-exhaustion advisories.
- High `ws 8.0.0–8.22.2`, with an unbounded automatic-pong memory-exhaustion advisory.

The workflow skipped unit tests, TypeScript and production build after the audit failure. No dependency remediation was performed. This is a software/security validation failure, not a sports-coverage result.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/47280716534

### Updated disposition

- Public six-category catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global sports/event pagination: **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — configuration metadata only**; no event-level offer.
- Aggregator source health: **PARTIAL — material recovery to 32 archive / 30 price-write OK, 1 degraded, 1 breach and 14 missing**; no target-event linkage.
- Package/account entitlement: **BLOCKED**; no authorised account proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL** from bounded earlier football and Cricsheet audits; no new sample.
- Sport-specific fields and identity/timestamp checks: **PARTIAL — schema documentation only; no live six-sport payload validation**.
- Independent result verification: **PARTIAL** from the earlier bounded football cross-check; no new independent result sample.
- Actual bookmaker-market availability: **NOT TESTED**.
- Bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no OctaNet-specific broader-use approval.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features.
