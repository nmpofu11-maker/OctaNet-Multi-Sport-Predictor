# Stage 0 — Global Coverage Execution Report

**Checked:** 2026-11-09  
**Repository branch:** `docs/six-sport-data-collection-blueprint`  
**Scope:** Worldwide event and bookmaker-market discovery across soccer, tennis, basketball, golf, cricket and rugby.  
**Execution type:** Public-documentation review plus limited unauthenticated metadata endpoint reads; no authenticated provider or bookmaker API calls were made.  
**Decision:** **PARTIAL — research shortlist established; account-level and live-sample proof remains blocked.**

## 1. Executive result

The public documentation review identifies two useful but distinct candidate layers:

1. **Sportradar** is a candidate multi-sport sporting-data provider. Its developer portal explicitly lists soccer, tennis, golf, cricket, rugby and global basketball. It also states that competition/event coverage and data depth vary by package, tier and competition. The public Coverage Matrix did not expose a populated competition result in this review, so no competition, season, field, or package entitlement is approved.
2. **The Odds API** is a candidate bookmaker-market aggregator. Its public sport catalogue lists markets/competitions across all six OctaNet sports, but depth is uneven: golf is shown as major-tournament winner markets; rugby includes selected Rugby League competitions and Six Nations; tennis is tournament-specific; cricket lists selected competitions. A public catalogue entry is not proof that a particular bookmaker currently offers a market on an event, nor proof of the user's account tier, region, quota, or commercial rights.

These candidates should not be treated as a preselected vendor pair or as approved integrations. They are the best next sources to test against actual account access and exact requirements. The Odds API is market-context data only; its prices and implied probabilities must never become sporting evidence, team/player form, evidence scores, or model features.

No provider has yet passed the controlled sample protocol. No bookmaker has been verified as actively listing an OctaNet event in a timestamped API response. No purchase, production integration, or training import is recommended by this report.

## 2. Candidate source review

| Source | Intended data class | Public documentation finding | Current decision |
|---|---|---|---|
| Sportradar | Sporting events, results and sport-specific evidence | Public developer portal lists Soccer, Tennis, Golf, Cricket, Rugby and Global Basketball. Coverage varies by package, tier, competition and event; the Coverage Matrix is the required competition-level reference. | **CANDIDATE / ACCOUNT TEST BLOCKED** |
| The Odds API | Bookmaker market availability and odds snapshots | Public sports catalogue lists all six product sports, but with uneven competition/market depth. | **CANDIDATE / LIVE MARKET TEST NOT RUN** |
| SportsDataIO Global API | Sporting events and data | Public documentation exposes competition, phase and season catalogue endpoints and advertises broad global coverage. The publicly accessible product/API catalogue reviewed here does not establish the required six-sport coverage, particularly cricket and rugby, at account level. | **SECONDARY CANDIDATE / COVERAGE UNKNOWN** |
| Football-Data.org | Soccer fixtures, results, standings and related data | Existing public catalogue check is limited and stale for some South African records; it is not a six-sport source or bookmaker market feed. | **SOCCER-ONLY CANDIDATE / TOKEN TEST REQUIRED** |
| TheSportsDB | Fixture discovery | Existing OctaNet use is schedule discovery only. It does not prove a bookmaker market or prediction-grade evidence. | **DISCOVERY ONLY** |
| Cricsheet | Historical cricket archive | Historical ball-by-ball archive; prior structural audits are recorded in the Cricsheet follow-up. Not a live event or bookmaker-market feed. | **HISTORICAL RESEARCH ONLY** |

### Public references

- Sportradar developer portal: https://developer.sportradar.com/getting-started/docs/get-started
- Sportradar Coverage Matrix: https://coverage-matrix.sportradar.com/
- The Odds API sports catalogue: https://the-odds-api.com/sports-odds-data/sports-apis
- The Odds API documentation: https://the-odds-api.com/liveapi/guides/v4/
- SportsDataIO Global API documentation: https://sportsdata.io/developers/api-documentation/global
- SportsDataIO developer catalogue: https://sportsdata.io/developers
- Football-Data.org API documentation: https://www.football-data.org/documentation/api
- TheSportsDB API documentation: https://www.thesportsdb.com/docs/api
- Cricsheet downloads: https://cricsheet.org/downloads/
- Cricsheet licensing: https://cricsheet.org/licensing/

## 3. Six-sport status matrix

The following statuses describe the current proof state, not whether the sport exists or is globally bettable.

| Sport | Event/evidence provider proof | Bookmaker-market proof | Current blocker |
|---|---|---|---|
| Soccer | **PARTIAL (documentation only)** — Sportradar and Football-Data.org candidates identified; no authenticated event/evidence sample. | **PARTIAL (catalogue only)** — The Odds API lists many global competitions; no authenticated current event/bookmaker/market sample. | Account entitlements, competition catalogue export, event samples, actual market snapshots and rights. |
| Tennis | **PARTIAL (documentation only)** — Sportradar candidate; no tour/draw/player-stat sample. | **PARTIAL (catalogue only)** — The Odds API lists selected ATP/WTA tournaments; catalogue does not prove every tour/tier or current books. | Tour/tournament catalogue, draw/retirement fields, event and market samples, rights. |
| Basketball | **PARTIAL (documentation only)** — Sportradar Global Basketball and league-specific options; no competition-level account proof. | **PARTIAL (catalogue only)** — The Odds API lists NBA, WNBA, EuroLeague, NCAAB and other selected competitions. | Country/league coverage, event-level statistics, current market samples and rights. |
| Golf | **PARTIAL (documentation only)** — Sportradar Golf candidate; no tour/round/field sample. | **LIMITED (catalogue only)** — The Odds API public catalogue shows outright/winner markets for four major tournaments; this does not prove regular round, matchup or player markets. | Tour coverage, tournament/round markets, field/withdrawal data, actual event snapshots and rights. |
| Cricket | **PARTIAL (documentation only)** — Sportradar Cricket candidate; Cricsheet is historical only; no live schedule/stat sample. | **PARTIAL (catalogue only)** — The Odds API lists selected international and domestic competitions; no live bookmaker sample. | Format/competition coverage, playing XI/scorecard fields, current market sample and rights. |
| Rugby | **PARTIAL (documentation only)** — Sportradar Rugby candidate; no Union/League/Sevens event/stat sample. | **LIMITED (catalogue only)** — The Odds API lists selected Rugby League competitions and Six Nations Rugby Union; no proof of broad global Union/League/Sevens coverage. | Code-specific catalogue, event/stat samples, bookmaker availability and rights. |

**Important:** There are currently zero authenticated event/evidence sample tests and zero authenticated bookmaker market sample tests recorded for all six sports. The public catalogue reviews above are not counted as completed live tests.

## 4. Required controlled tests

Run the following against each provider/account and each sport/competition the account actually exposes. Do not choose a fixed country whitelist; export the complete permitted catalogue first and report every country/competition returned, pagination, missing pages, date window and freshness.

### A. Sporting event and evidence provider

1. Record provider, account product/tier, entitlement, quota and retrieval timestamp.
2. Export all available sports, countries, competitions and seasons; preserve pagination/cursors and raw-response hashes.
3. Capture at least one upcoming event and one completed event for every competition proposed for approval.
4. Capture required sport-specific evidence fields and explicit null/missing values.
5. Capture historical depth, season gaps and event counts.
6. Test participant/event IDs, aliases, duplicate events and same participants on different dates.
7. Test timezone conversion, daylight-saving boundaries, postponements, cancellations and sport-specific edge cases.
8. Verify that all pre-event evidence timestamps precede the prediction cutoff.
9. Independently reconcile completed results against an official organiser/governing-body source or another approved independent source.
10. Record retention, caching, display, internal modelling, derived-data and redistribution rights.
11. Assign PASS/PARTIAL/FAIL/NOT TESTED/BLOCKED with evidence and named reviewer.

### B. Bookmaker-market provider

1. Export all available bookmakers, bookmaker country/region codes, sports, leagues, markets and supported market types.
2. Record account tier, quota, request costs, rate limits, update cadence and historical snapshot availability.
3. Capture current market samples for events across all six sports, where the provider reports them.
4. For each sample preserve provider event ID, bookmaker key, market ID/type, selection ID/name, price, market status, observed timestamp, commence time and source response hash.
5. Verify event identity independently against a sporting schedule source; do not match by names alone.
6. Repeat samples after a short interval to assess market freshness, suspension and closure behaviour.
7. Record country-specific bookmaker availability and distinguish an empty response from a failed or incomplete request.
8. Check provider rights for internal use, user display, storage, caching, derived data and redistribution.
9. Keep all odds in the market-data class only. Do not expose them as sporting evidence or feed them into prediction features.
10. Assign PASS/PARTIAL/FAIL/NOT TESTED/BLOCKED with evidence and named reviewer.

## 5. Mandatory evidence record

Every test result must include:

- Unique test ID and status.
- Test date/time in UTC and reviewer.
- Provider, product, package/tier and account entitlement.
- Sport, country, competition, season and event date window.
- Endpoint/resource, request parameters and pagination/cursor coverage.
- Sample size and expected versus actual outcome.
- Raw response location or permitted response hash; never store API keys or secrets.
- Provider event IDs and canonical identity outcome.
- Data fields present, missing, stale or conflicted.
- Market/bookmaker IDs and observation timestamp where applicable.
- Independent result/identity verification reference.
- Rights evidence and explicit permitted-use scope.
- Failure reason, remediation owner and retest requirement.

A documentation page or marketing claim cannot satisfy a sample test. A successful API response cannot establish commercial rights. A trial key cannot prove production quotas or SLA.

## 6. Current gate decision

**Stage 0 remains PARTIAL and is not approved for production.**

- No provider or bookmaker is approved.
- Sportradar is the leading multi-sport sporting-data candidate to test, subject to account-level coverage and written rights.
- The Odds API is a promising market-data candidate to test, subject to live bookmaker/event coverage, account tier, region, quota and rights.
- The Odds API's public catalogue appears materially thinner for golf and rugby than for soccer, tennis, basketball and cricket; those gaps must remain visible rather than being papered over.
- SportsDataIO remains a possible secondary research candidate, but its actual coverage for all six OctaNet sports must be proven.
- Existing TheSportsDB remains fixture discovery only.
- Cricsheet remains historical cricket research only.
- No app, provider integration, database, prediction, model or training code is changed by this report.

## 7. Repository quality checks

At the time of review, PR #11 remained open, draft and unmerged. On the current PR head `a056768713afdc6f7b3ecaf7c138f141f7fabab2`, GitHub Actions Quality Checks run **42338457774** (run #83) completed successfully. The `Test, typecheck, and production build` job passed dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. This validates the repository's software build/test path for this PR head; it does not validate any provider account, global competition catalogue, bookmaker market or data licence. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42338457774

## 8. Next execution step

The next meaningful proof step is to run the provider and market sample protocol using authorised account access. Do not paste API keys into chat or commit them. If credentials are later made available through an approved private secret store, use read-only catalogue/sample requests first and retain only permitted metadata and hashes in this repository. If access is not available, keep the relevant rows BLOCKED rather than simulating success.

## 9. Additional market-provider finding — Sportradar OC Core (7 November 2026)

The current Sportradar Odds Comparison documentation distinguishes **OC Core** from its US-focused tier. OC Core is described as a global pipeline with 140+ global bookmakers and documented support for soccer, basketball, golf, cricket, rugby and tennis. This is a material improvement over the earlier general-product screening: it identifies a specific global market-data tier that covers all six OctaNet sport categories at the product-documentation level.

References:
- OC Core overview: https://developer.sportradar.com/odds/reference/oc-core-overview
- Odds Comparison v2 overview: https://developer.sportradar.com/odds/docs/oc-ig-overview

### Revised Stage 0 interpretation

- Sportradar **OC Core** is now the leading public-documentation candidate for a single global six-sport bookmaker-market feed, subject to actual account entitlement, bookmaker configuration, competition/event markets and rights.
- Sportradar sport-specific data APIs remain a separate sporting-event/evidence-provider assessment. OC Core market coverage does not prove schedules, results, statistics or prediction-grade evidence.
- The Odds API remains a useful independent market-feed candidate, but its public catalogue shows narrower golf and rugby examples in the reviewed material.
- The 140+ bookmaker and six-sport statements are vendor documentation, not OctaNet coverage measurements. No event-level market sample has yet been tested.

**Decision remains PARTIAL / BLOCKED:** no authenticated account, catalogue export, event-market payload, entitlement, quote or licence has been verified. No purchase, integration, model or training action is authorised by this research.

## 10. Latest PR-head quality check — 7 November 2026

After the OC Core access-gate update, GitHub Actions **Quality Checks run #85** (run ID `42338583323`) completed successfully against PR #11 head `fb69bf7ca71a1523486ebe8aac22359d2f828ddc`. The `Test, typecheck, and production build` job passed all steps: dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42338583323

This is software quality evidence only. It does not change the Stage 0 decision: account-level OC Core access, worldwide competition/bookmaker catalogues, live event-market samples and data-use rights remain NOT TESTED or BLOCKED. PR #11 remains open, draft and unmerged.

## 11. Zero-budget decision and revised next step — 7 November 2026

**Owner budget constraint: no money is available for subscriptions.** This supersedes the earlier recommendation to request an OC Core trial/quote as the next execution priority. OctaNet's provider and bookmaker research must now follow a zero-subscription policy.

- Do not purchase Sportradar OC Core, The Odds API, SportsDataIO or another paid package.
- Do not initiate a paid trial, provide payment details, accept a minimum term, enable auto-renewal or incur chargeable overages.
- A genuinely no-cost trial with no payment method, commitment or automatic conversion may be reconsidered only after explicit owner approval. No trial request is currently authorised.
- Reclassify Sportradar OC Core as **PAID-CANDIDATE / DEFERRED — NOT AN EXECUTION DEPENDENCY**. Its public six-sport/bookmaker claims remain vendor documentation, not verified OctaNet coverage.
- Prioritise official public schedules/results, existing free access, free API tiers and openly licensed historical datasets. Verify each source's actual free quota, geographic/competition coverage, permitted automated access and licence before use.
- Do not treat a fixture feed as proof of a bookmaker market. If a real market cannot be verified through a lawful free source, record market status as **NOT VERIFIED** and do not label the event bettable.
- Keep the six-sport worldwide objective, while publishing actual sport/country/competition gaps. Do not substitute South Africa-only coverage or fabricate completeness to make the matrix look full.
- Odds remain market context only; all sporting evidence, identity, timestamps, outcomes and eligibility checks remain independent.
- No production integration, paid service, model change, training import or deployment is authorised.

### Revised next execution step

Build a source-by-source **free-access feasibility register** for soccer, tennis, basketball, golf, cricket and rugby. For each candidate record the public endpoint/page, access method, authentication requirement, free quota/cost, sport/country/competition coverage, pagination, freshness, historical depth, rights/terms, sample-test status and known gaps. Test only sources with no charge and permitted use. Keep all untested fields NOT TESTED or BLOCKED.

**Stage 0 remains PARTIAL.** No sport has yet passed complete event/evidence plus actual bookmaker-market verification. The zero-budget policy changes vendor selection priority; it does not weaken the evidence threshold.

## 12. Initial zero-cost source feasibility review — 7 November 2026

A public-documentation scan identified a small set of genuinely no-subscription candidates. This is a **research shortlist, not completed API verification**. No authenticated calls, event-market samples, production integrations or rights approvals were made.

| Sport | Free candidate(s) | What appears feasible at zero subscription | Important gap |
|---|---|---|---|
| Soccer | Football-Data.org; SportScore | Football-Data.org advertises a €0 tier with 12 competitions, delayed scores/schedules and 10 calls/minute. SportScore advertises free no-key schedules/results/statistics. | Neither proves worldwide coverage or bookmaker markets; SportScore needs independent sample/terms verification. |
| Tennis | SportScore; official public tournament pages | SportScore advertises free fixtures/results/stats. Official ATP/WTA/ITF pages can support manual spot checks where permitted. | No unrestricted official worldwide tennis API entitlement verified; no market feed verified. |
| Basketball | SportScore; public league sources | SportScore advertises free fixtures/results/stats; official league sources can be used for independent checks. | Competition coverage and statistical depth need sample verification; no market feed verified. |
| Golf | tourdata.golf; official tour pages | tourdata.golf documents free no-key tournament schedules for junior golf, 100 requests/day/IP and attribution. | Its public scope is junior golf; player/results/leaderboard/field data require partner access. No free professional-tour evidence feed verified. |
| Cricket | Cricsheet; SportScore; Play-Cricket API | Cricsheet provides free historical ball-by-ball archives; SportScore advertises free fixtures/results/stats; Play-Cricket documents token-based fixture/result endpoints. | Cricsheet is not live; Play-Cricket token scope/cost and global reach are unverified. |
| Rugby | rugbyAPI | A free no-card key is advertised at $0, with current/upcoming fixtures, results, tables and competition catalogue; 50 lookups/day. | Historical archive, deeper lineups/timelines and analytics are paid. Actual competition coverage still needs sample verification. |

### Cross-sport and rights observations

- TheSportsDB advertises a free API and 30 requests/minute, but its endpoint documentation imposes very low result limits on some methods and its current terms prohibit app-store publication unless the user is a paid subscriber. Treat it as a development/research candidate only until OctaNet's intended distribution and licence fit are resolved.
- No free bookmaker-market source has passed verification across all six sports. No event source is to be used as a substitute for market proof.
- Free access does not automatically confer rights to store, display, redistribute or train on data. Terms and attribution must be recorded per source.
- No source in this review is approved for production or prediction eligibility.

### References

- Football-Data.org free coverage and pricing: https://www.football-data.org/coverage ; https://www.football-data.org/pricing
- SportScore free access: https://sportscore.com/developers/
- TheSportsDB free API and terms: https://www.thesportsdb.com/docs_api ; https://api.thesportsdb.com/docs_terms_of_use.php
- Cricsheet: https://cricsheet.org/downloads/
- Play-Cricket Match Summary API: https://play-cricket.ecb.co.uk/hc/en-us/articles/360000130385-Match-Summary-API
- tourdata.golf access and terms: https://www.tourdata.golf/docs
- rugbyAPI free pricing and competition catalogue: https://rugbyapi.com/pricing ; https://rugbyapi.com/documentation/competitions/list

**Decision remains PARTIAL / NOT APPROVED.** The next low-risk tests are read-only, no-charge samples from SportScore, Football-Data.org and rugbyAPI, plus a limited junior-golf schedule check. Tennis and professional golf evidence remain open research gaps. Bookmaker markets remain NOT VERIFIED until a free, lawful, timestamped event-market source is demonstrated.

## 13. Zero-cost source and market-feed reassessment — 8 November 2026

**Review type:** fresh public documentation and public catalogue review. No API credentials were used, no account was created, and no API event/market sample was successfully retrieved in this review. Public product pages are not counted as authenticated coverage tests.

### 13.1 Free event/evidence candidates

| Source | Publicly documented free access and scope | Important limitations | Current status |
|---|---|---|---|
| SportScore | No-key public REST API for football, basketball, cricket and tennis; eight GET endpoints for matches, match detail, team fixtures, standings, top scorers, player statistics, brackets and tracker; approximately 10,000 requests/24h/IP; 60-second edge cache. | Requires a visible crawlable dofollow SportScore attribution link on every page/surface using the data. No SLA; data is provided as-is and is not guaranteed accurate. Terms permit early-stage commercial use with the badge, caching and combining data, but prohibit raw-feed/bulk redistribution and use as the sole source for financial decisions. No golf or rugby endpoint is documented. | **FREE DOCUMENTATION CHECKED / API SAMPLE NOT RUN** |
| rugbyAPI | Free key advertised at $0 forever, no payment card, Google sign-in, 50 lookups/day. Free tier includes yesterday/today/upcoming fixtures, current-season results/tables/teams/search; 11 of 31 endpoints. Public coverage page advertises 42 competitions across club, international and sevens and displays upcoming and completed records. | Free key is current-season depth; full archive/history, deeper matchday detail and live/webhook functionality are paid. Public coverage is a vendor page, not an account API export. Rugby League coverage is not established by the inspected public examples; Sevens examples are sparse and some are results-only. Terms allow use in own apps/products and user display but prohibit bulk resale; data is not guaranteed and must not be the sole source where betting errors could cause loss. | **FREE KEY DOCUMENTED / ACCOUNT AND API SAMPLE NOT RUN** |
| Football-Data.org | Anonymous access permits 100 requests/24h but only area and competition-list resources. Registered free tier advertises 12 competitions and 10 requests/minute, with delayed schedules/scores and tables. | Soccer only; fixed 12-competition free scope, delayed data and no bookmaker odds in the free tier. No token or response sample was used. | **FREE DOCUMENTATION CHECKED / SAMPLE NOT RUN** |
| tourdata.golf | No-key junior tournament schedules, tours and courses; 100 requests/day/IP; pagination via `meta.has_more` and `meta.next_offset`; permanent UUIDs and `updated_at` timestamps. Schedule use is commercially permitted with attribution. | Scope is junior golf schedules only. Player, results, leaderboard, field/roster and ranking data require a partner key. New events are added weekly and the full schedule is refreshed monthly; dates have no time or timezone. Not a professional-tour evidence or betting feed. | **LIMITED FREE SCHEDULE DOCUMENTATION CHECKED / SAMPLE NOT RUN** |
| Cricsheet | Public historical ball-by-ball archive; prior real archive audit is documented separately. | Historical completed cricket only, not live fixtures or markets. SA20 130/130 parsed (structural PASS); CSA T20 Challenge 314/314 parsed (REVIEW because 34 omit optional `player_of_match`). | **HISTORICAL STRUCTURAL TEST COMPLETED / RIGHTS AND SEMANTIC REVIEW STILL REQUIRED** |

### 13.2 Free bookmaker-market candidate

The Odds API's official public page currently advertises a **Starter FREE tier with 500 credits/month**, all sports, most bookmakers and all betting markets, with no historical odds. The public page says a key is issued after subscribing/registering but does not state whether a payment card is required; that requirement is therefore **NOT VERIFIED** and no account was created.

The same public page's sport examples list soccer, basketball, cricket, selected golf majors, selected tennis tournaments and Rugby League/NRL. It does not establish broad Rugby Union coverage. Its public bookmaker-region list includes US, UK, EU, AU, CA, FR, SE and FI; no South Africa-specific region is listed. Some bookmaker rows are explicitly marked paid-subscription-only. The free tier's actual sports, bookmakers and event markets must be read from an authorised key's `/sports` and event responses before any claim of usable coverage.

The provider's terms permit storage, user-facing display, derived values and model training, while prohibiting resale/redistribution as a standalone raw data feed. The terms also place independent verification responsibility on the user. This permission does not override OctaNet's separate rule: **odds are market context only and must never become sporting evidence or model features.** No odds will be imported into training.

References:
- The Odds API free Starter plan and sport examples: https://the-odds-api.com/
- The Odds API bookmaker regions/list: https://the-odds-api.com/sports-odds-data/bookmaker-apis.html
- The Odds API terms: https://the-odds-api.com/terms-and-conditions.html

### 13.3 Verification status by required evidence class

| Evidence class | Status | Reason |
|---|---|---|
| Package/account entitlements | **BLOCKED** | No authorised provider keys or account entitlement exports. No account was created during this review. |
| Global catalogue pagination | **NOT TESTED** | Public pages were reviewed, but no complete account-level API catalogue/cursor export was captured. |
| Country/competition coverage | **PARTIAL** | Public pages list selected countries/competitions and examples only. No complete six-sport country/competition export. |
| Upcoming/completed event API samples | **NOT TESTED** | No raw API event response was retrieved. Public website fixtures/results are not counted as API samples. |
| Historical samples | **PARTIAL** | Cricsheet archive structural audit completed; other providers' free-tier historical depth is either restricted or untested. |
| Sport-specific evidence fields | **PARTIAL** | Endpoint/field availability is described in public documentation, but no payloads/null rates/field quality were inspected. |
| Event identity and timestamp checks | **NOT TESTED** | No cross-source event reconciliation, alias/collision test or timestamp-cutoff test was run. Public claims of permanent IDs are not a validation. |
| Independent result verification | **NOT TESTED** | No completed event was reconciled to an independent official source in this run. |
| Bookmaker/event/market/selection IDs and observed timestamps | **NOT TESTED** | The Odds API has a documented free tier, but no authorised key or event-market payload was available. No actual bookmaker market is verified. |
| Data rights | **PARTIAL** | Public terms were reviewed for SportScore, rugbyAPI, tourdata.golf and The Odds API; no account-specific agreement, full product legal review or production licence approval. |
| Prediction eligibility | **BLOCKED** | No sport has passed independent event identity, market (where required), pre-event evidence, timestamp and rights gates. |

### 13.4 Six-sport free-source decision

- **Soccer:** SportScore and Football-Data.org are free event/evidence candidates; their actual samples and exact competition gaps remain untested. The Odds API is a free market candidate, not a verified source.
- **Tennis:** SportScore is a free event/evidence candidate; global tour/tier coverage and sport-specific field quality remain untested. No free bookmaker market sample.
- **Basketball:** SportScore is a free event/evidence candidate; competition coverage and player/team fields remain untested. No free bookmaker market sample.
- **Golf:** tourdata.golf is limited to junior schedules; professional tour evidence remains an open gap. The Odds API's public examples are majors/outrights, not broad round or matchup market proof.
- **Cricket:** SportScore is a current-data candidate and Cricsheet is historical research; neither establishes a complete global live evidence feed or bookmaker markets.
- **Rugby:** rugbyAPI is a promising no-card current-season fixture/results candidate, but its 50-lookups/day allowance, competition/code depth and actual API responses need testing. Rugby League coverage is not yet proven. The Odds API's public example is NRL/Rugby League, not broad Union/Sevens markets.

**Stage 0 remains PARTIAL / NOT APPROVED.** The no-cost shortlist is stronger, but no free event/evidence source has passed API sample validation and no bookmaker market has been verified for any sport. Fixture discovery, actual market availability, sporting evidence and prediction eligibility remain separate gates.

### 13.5 Current PR-head CI check

On PR #11 head `f70bc317d9b5771dd324c3c8738fe4d4dfd21cca`, GitHub Actions Quality Checks run **#91** (run ID `42342422806`) completed successfully. The `Test, typecheck, and production build` job passed dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. This is software validation only; it does not validate any API sample, bookmaker market, global coverage or licence. The subsequent documentation-only update has not yet been checked by a new workflow run.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42342422806

### 13.6 Next practical step

Use read-only, no-charge tests only. First obtain permitted no-key API samples for SportScore and tourdata.golf, and an authorised no-card rugbyAPI free key if the owner chooses to create one. For The Odds API, do not register until its free-tier payment-method requirement is confirmed as no-card; if confirmed, use only the 500-credit free allowance and inspect the actual account sports/bookmaker catalogue before event-market queries. If no lawful free market response is available, keep market status NOT VERIFIED. Do not purchase, integrate, train or deploy.

## 14. Additional no-card odds feeds and rights gate — 8 November 2026

**Review type:** public documentation and terms review only. No accounts were created, no credentials were used, and no live API payload was retrieved.

### TheRundown Free — constrained private market evaluation

The official API documentation advertises $0/no-card access, 20,000 data points/day and 200,000/month, one request/second, and five-minute-delayed pre-match moneyline/spread/total prices from only DraftKings, FanDuel and BetMGM. Free excludes props, alternate markets, in-play, WebSocket and odds history. Its public sports catalogue shows soccer, tennis, basketball and cricket; rugby is not listed, and golf appears only as futures (not a Free feature).

**Licence boundary:** Free and Starter are internal/personal use only. Commercial end-user display begins at Pro ($149/month); Starter is $49/month and still internal/personal use. It can support a narrow private evaluation if an authorised no-card key is made available, but it is not a free production odds source for a customer-facing OctaNet app.

References: https://therundown.io/api · https://therundown.io/free-sports-data-api · https://therundown.io/docs/quickstart

### ParlayAPI Free — broad catalogue claims, strict non-commercial licence

Official docs advertise 1,000 credits/month at $0/no card, 30+ sources and 90+ sport keys. `/v1/sports` and `/v1/sports/{key}/events` are documented as zero-credit; odds calls consume credits according to markets and regions. The response contract documents canonical event IDs, `commence_time`, `commence_time_reported`, bookmaker `last_update_ms` and `stale_seconds`. Free historical lookback is only 48 hours.

**Licence boundary:** Terms last updated 14 October 2026 restrict Free to personal evaluation and non-commercial research. Public/customer-facing display, commercial derived products, redistribution, resale and sublicensing require a separate signed agreement. Terms also restrict model training intended to replicate/compete with the service and line-level retention beyond 90 days without written consent. The documented sandbox uses deterministic synthetic data and must never count as real evidence.

Decision: internal non-commercial evaluation only, and only after owner-authorised account access. Not approved for OctaNet production/public display under standard Free terms. No account was created and no API call was made.

References: https://www.parlay-api.com/docs · https://www.parlay-api.com/free-sports-odds-api · https://www.parlay-api.com/legal/terms · https://www.parlay-api.com/historical-coverage

### Odds-API.io and Unabated/Gambly

Odds-API.io advertises a 100-request/hour, 500/day free tier across 34 sports and two recreational books, but its current official pricing page says **new free keys are paused indefinitely**; existing keys only. Paid Solo starts at £49/month. It is not an obtainable free option for a new account.

Unabated/Gambly free publisher access is conditional on tracked sportsbook deeplinks and monthly partner traffic targets; its public examples focus on US operators. It is not a neutral global odds feed.

References: https://odds-api.io/pricing/free · https://unabated.com/odds-api/free · https://docs.unabated.com/guides/deep-links

### Revised market-provider decision

- TheRundown Free: clearest no-card private odds-evaluation option for selected soccer, tennis, basketball and cricket competitions; only three US books, five-minute delay, no customer-facing display rights, and no golf/rugby proof.
- ParlayAPI Free: broadest advertised sport-key catalogue and useful ID/freshness schema, but no customer-facing/commercial OctaNet use without a separate signed agreement; internal evaluation only after owner approval.
- The Odds API Starter: still advertises 500 credits/month at $0, but payment-card requirement remains unstated and public regions/sports have gaps; do not register until no-card status is confirmed.
- Odds-API.io: new free keys paused; remove from the obtainable-free shortlist.
- Sportradar OC Core: global candidate remains unverified; no free entitlement established.

**Evidence status remains unchanged:** no actual bookmaker/event/market/selection response has been captured for any provider. No provider has passed the global six-sport event-and-market protocol; no sport is prediction-eligible by this report.

## 15. Public no-auth market-health checks and new stats-evaluation route — 9 November 2026

**Execution type correction:** this Stage 0 review now includes a small number of public, unauthenticated metadata endpoint reads in addition to documentation review. No account was created, no key was used, no authenticated provider request was made, and no OctaNet event-market payload was captured.

### TheRundown — new-account statistics evaluation

The current official API pricing page now explicitly lists, for qualifying new accounts, a no-card seven-day current-season statistics evaluation. The Free plan exposes a catalogue and fixed complete-game sample for schema inspection; new accounts created on or after `2026-09-07T18:00:00Z` follow this new-access policy. The same Free plan provides 20,000 odds data points/day and 200,000/month, one request/second, five-minute-delayed pre-match main lines from three books (BetMGM, DraftKings and FanDuel), and internal/personal-use rights only. Commercial end-user display begins on Pro. The seven-day stats evaluation is a time-limited test route, not permanent free history or a production entitlement.

This creates a useful **event/evidence-field evaluation candidate** as well as a separate narrow odds-market candidate. The docs do not establish which of OctaNet's six sports/competitions are included in the new-account stats evaluation or which fields are populated. No account or stats sample was accessed, so this remains documentation-only.

References: https://therundown.io/pricing/api · https://therundown.io/free-sports-data-api · https://therundown.io/docs/quickstart

### ParlayAPI — public health metadata response actually retrieved

The public no-auth `GET /v1/status` endpoint returned a JSON payload with `as_of: 2026-11-08T16:15:24.554441Z`, a stated 15-minute window, and per-source fields including source name, rows, sports covered, latest age and SLA state. It named multiple odds/prop sources, including Superbet, FanDuel, Parx, BetRivers, RushBet, Unibet, Pinnacle, DraftKings and others. A separate `GET /v1/meta/source-quality` payload reported `source_count_total=24`, with 9 OK, 9 degraded, 5 breach and 1 stale; its separate price-write counts were 14 OK, 7 degraded, 3 breach, 0 stale and 0 missing. It was generated at `2026-11-08T08:30:16.462Z`.

At the review time (`2026-11-09T06:22:56Z`), those payloads were approximately 14h07m and 21h52m old respectively. They prove that public source-health metadata endpoints returned structured monitoring payloads at those timestamps; they do **not** prove current freshness, any specific upcoming event, an event/bookmaker/market/selection tuple, geographic completeness, or rights. Some sources were already classified degraded/breached in those stale snapshots. Treat this as **PARTIAL health-metadata evidence only**, not a bookmaker-market sample.

References: https://parlay-api.com/v1/status · https://parlay-api.com/v1/meta/source-quality · https://parlay-api.com/v1/meta/parser-coverage

### ParlayAPI — no-auth preview scope and free-tier gate

Earlier review notes described a no-auth `/v1/try/{sport_key}/odds` preview. The current official documentation retrieved on 11 November does not document that route. It documents `/v1/sandbox/...` as no-auth deterministic synthetic data, which is excluded from evidence. Regular event/odds calls are shown with API-key authentication. No current target-sport event-market sample was captured; event-market sampling remains **NOT TESTED**.

ParlayAPI's free tier is advertised as $0/no card, 1,000 monthly credits and real-time access, but its own FAQ elsewhere describes the allowance as 1,000 requests/month while its docs and pricing materials use credits. Record this unit discrepancy as unresolved; do not estimate capacity until clarified. Its Acceptable Use Policy/Terms last updated 14 October 2026 restrict Free to personal evaluation/non-commercial research. Customer-facing displays, commercial derived products, redistribution and sublicensing require a separate signed agreement; paid self-serve tiers do not automatically grant those rights either. Sandbox endpoints return synthetic data and are excluded from evidence.

References: https://parlay-api.com/try · https://parlay-api.com/docs · https://parlay-api.com/limits · https://www.parlay-api.com/legal/acceptable-use · https://www.parlay-api.com/terms

### Updated evidence ledger

| Required proof | Status | Reason |
|---|---|---|
| Package/account entitlements | **BLOCKED** | No authorised account/package export; no account was created. |
| Global catalogue pagination | **NOT TESTED** | No complete account-level sports/books/competition pagination export. |
| Country/competition coverage | **PARTIAL** | Public catalogue claims/examples only; no exhaustive six-sport country/competition export. |
| Upcoming/completed event API samples | **NOT TESTED** | One provider-labelled no-auth MLB demo payload was captured, but it is stale and outside OctaNet's six sports; no current six-sport event-market payload was captured. |
| Historical samples | **PARTIAL** | Cricsheet archive structural audit remains the only completed historical parser test; provider histories not queried. |
| Sport-specific evidence fields | **PARTIAL** | TheRundown documents a new-account stats sample/evaluation, but no account sample or field/null-rate inspection. |
| Identity and timestamp reconciliation | **NOT TESTED** | No event identity or cutoff reconciliation run. |
| Independent result verification | **NOT TESTED** | No completed API event was independently reconciled during this review. |
| Bookmaker/event/market/selection IDs and timestamps | **NOT TESTED** | ParlayAPI health metadata is not an event-market record; no event-market tuple captured. |
| Data rights | **PARTIAL** | Public terms reveal internal/non-commercial restrictions; no OctaNet-specific licence approval. |
| Prediction eligibility | **BLOCKED** | No sport has passed the separate event, market, identity, sporting-evidence, timing and rights gates. |

**Decision remains PARTIAL / NOT APPROVED.** The next zero-subscription test priority is a permitted, owner-authorised read-only stats evaluation on a qualifying TheRundown account if available, plus a fresh repeat of ParlayAPI's public metadata endpoints and an actual no-auth `/try` sample where the endpoint is accessible. Do not create accounts, accept new terms or use keys without owner authorisation. Do not treat odds as sporting evidence.


## 10. Public ParlayAPI endpoint observations — 10 November 2026

A public `GET /v1/meta/source-quality` response was retrieved with `generated_at_ms=1794293747963` (**2026-11-10T06:55:47.963Z**). It reported 31 sources (25 OK, 4 degraded, 2 breach, 0 stale/missing); price-write classifications were 28 OK, 3 degraded, 0 breach/stale/missing. This is timestamped provider-health metadata, not event-market coverage or sporting evidence. Reference: https://parlay-api.com/v1/meta/source-quality

The public `GET /v1/sports` active-key snapshot showed examples across the six OctaNet sports: broad soccer competitions across multiple countries; basketball NBA/WNBA/NCAAB/EuroLeague; tennis ATP/WTA/French Open; golf PGA Championship; cricket IPL and Test Matches; and rugby NRL (Rugby League). No Rugby Union or Sevens key was visible in this returned snapshot. The body had no generated-at timestamp and retrieval-cache age was not controlled, so this is not a guaranteed current or exhaustive inventory. No authenticated catalogue pagination/completeness test was performed. Reference: https://parlay-api.com/v1/sports

The public `GET /v1/bookmakers` registry included source, region and endpoint metadata. Its `betway_mz` entry identifies Betway Mozambique but explicitly limits the feed to TT Cup pre-match full-match point handicaps. A `global` region label therefore must not be interpreted as broad global coverage for OctaNet's six sports. Reference: https://parlay-api.com/v1/bookmakers

A provider-labelled no-auth `GET /v1/try/baseball_mlb/odds` demo response exposed event ID/canonical ID, commencement time, bookmaker, h2h market, outcomes/prices and last-update fields. The event commenced 2026-10-29 and displayed bookmaker observations were dated 2026-10-28; it was stale on 10 November and outside OctaNet's six sports. It is schema-only evidence, not a current market test. Reference: https://parlay-api.com/v1/try/baseball_mlb/odds

| Required proof | Status | Reason |
|---|---|---|
| Public sport catalogue retrieval | PARTIAL | Snapshot captured; generated-at/cache freshness not controlled |
| Package/account entitlements | BLOCKED | No authorised account export |
| Catalogue pagination/completeness | NOT TESTED | No authenticated complete export or pagination test |
| Country/competition coverage | PARTIAL | Public examples only; no exhaustive matrix |
| Timestamped provider-health metadata | PASS (metadata only) | Generated timestamp and source/price-write counts captured |
| Current upcoming events in six target sports | NOT TESTED | No current target-sport event response captured |
| Completed events / independent results | NOT TESTED | No completed target-sport result reconciled |
| Historical provider samples | NOT TESTED | Cricsheet parser audit remains separate; provider history not queried |
| Sport-specific sporting-evidence fields | PARTIAL | Documentation only; no evidence payload/null-rate test |
| Identity/timestamp reconciliation | NOT TESTED | No cross-provider matching/cutoff test |
| Bookmaker/event/market/selection tuple | PARTIAL | One stale MLB demo tuple exposes schema only; no current six-sport tuple |
| Data rights | PARTIAL | Public self-serve restrictions reviewed; no OctaNet-specific licence |
| Prediction eligibility | BLOCKED | No sport passed all event, market, identity, evidence, timing and rights gates |

**Stage 0 remains PARTIAL / NOT APPROVED.** Odds remain market context only and never sporting evidence.

## 11. Public ParlayAPI catalogue refresh and PR-head CI — 10 November 2026

**Review time:** approximately 2026-11-10 07:04 UTC (09:04 Africa/Johannesburg).  
**PR head reviewed:** `9aee2121d778039263683228373fad13b7bcb2f1`.

### GitHub software validation

GitHub Actions Quality Checks run **#101** (run ID `42772066003`) completed successfully on the reviewed PR head. Its `Test, typecheck, and production build` job passed dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. This is software validation only; it does not prove provider coverage, event/market availability, evidence quality or rights.

### Fresh public endpoint reads

- **Source health:** `GET /v1/meta/source-quality` returned a timestamped response generated at `2026-11-10T06:55:47.963Z`, about eight minutes before this review. It reported 31 sources: 25 OK, 4 degraded, 2 breach, 0 stale/missing; price-write classifications were 28 OK, 3 degraded, 0 breach/stale/missing. The response also exposed per-source observation ages and `archive_fetch_status=ok`. This is a useful, recent provider-pipeline health snapshot, but its source set includes non-sportsbook/DFS/exchange/prediction-market sources and is **not** proof of six-sport bookmaker market coverage. Reference: https://parlay-api.com/v1/meta/source-quality
- **Active sport keys:** `GET /v1/sports` returned active-key entries for the six broad OctaNet sports. The visible catalogue includes many soccer competitions, NBA/WNBA/NCAAB/EuroLeague, ATP/WTA/French Open, PGA Championship, IPL/Test cricket and NRL Rugby League. No Rugby Union or Sevens key appeared in this returned snapshot. The response body has no generation timestamp, and pagination/account completeness were not established. Reference: https://parlay-api.com/v1/sports
- **Bookmaker registry:** `GET /v1/bookmakers` returned bookmaker identifiers, regions, endpoint/market capabilities and example paths. The entries demonstrate why a bookmaker registry is not event coverage: Betway Mozambique is explicitly limited to TT Cup point handicaps; Bookmaker.eu is described for NFL/MLB moneylines; BetOnline examples concern NFL/college football/MLB; and bet365 lists several regions but its examples are NFL. No target-sport event was reconciled to any bookmaker from this registry. Reference: https://parlay-api.com/v1/bookmakers
- **No-auth event preview:** the current official docs do not document `/v1/try/{sport_key}/odds`. They document `/v1/sandbox/...` as deterministic synthetic data, which is excluded from evidence. No current real-data no-auth event route or target-sport event-market response was verified. Documentation: https://parlay-api.com/docs

### Updated evidence ledger

| Required proof | Status | Reason |
|---|---|---|
| Public source-health metadata | **PASS — metadata only** | Timestamped response retrieved; 31-source health and price-write classifications inspected. |
| Package/account entitlements | **BLOCKED** | No authorised account/package export. |
| Global catalogue pagination/completeness | **NOT TESTED** | Public active-key list has no demonstrated pagination or account-completeness proof. |
| Country/competition coverage | **PARTIAL** | Public active-key examples show breadth, especially soccer, but are not an exhaustive country/competition matrix. |
| Upcoming/completed event API samples | **NOT TESTED** | No current target-sport event response captured. |
| Historical provider samples | **PARTIAL** | Cricsheet structural audit remains separate; ParlayAPI historical odds were not queried. |
| Sport-specific evidence fields/null rates | **PARTIAL** | No sporting-evidence payload or field-quality/null-rate audit. |
| Event identity and timestamp reconciliation | **NOT TESTED** | No cross-source matching or cutoff test. |
| Independent result verification | **NOT TESTED** | No completed target-sport event independently reconciled. |
| Bookmaker/event/market/selection IDs and observed timestamps | **NOT TESTED** | Registry examples and preview documentation do not constitute a current event-market tuple. |
| Data rights | **PARTIAL** | Public self-serve terms reviewed; no OctaNet-specific rights approval. |
| Prediction eligibility | **BLOCKED** | No sport has passed all separate event, market, identity, sporting-evidence, timestamp and rights gates. |

**Decision remains PARTIAL / NOT APPROVED.** The refreshed public catalogue and health reads improve discovery intelligence, but do not change the six-sport live event-market proof status. Odds remain market context only, never sporting evidence.

## Verification update — 11 November 2026 (GitHub Actions Quality Checks #103)

The latest PR-triggered Quality Checks run retrieved for the current PR head completed successfully:

- Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42772921684 (run #103)
- Checked-out PR head: `e7b5a9a46bb0090853d14f03045ab1e12b06871f`
- Workflow: `.github/workflows/quality-checks.yml`
- Job: `Test, typecheck, and production build` — **SUCCESS**
- Steps: setup, checkout, Node setup, dependency install, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build — all completed successfully.
- Run completed: `2026-11-10T07:06:50Z`.

This run is on the current PR head and supersedes the previously recorded #101 result for software-validation reporting. It does not test provider account entitlements, global catalogue pagination, live bookmaker markets, six-sport event samples, independent result verification or data rights. The Stage 0 decision therefore remains **PARTIAL / NOT APPROVED**; account-backed and event-market checks retain their existing statuses.

## 12. ParlayAPI source-health and access-semantics correction — 11 November 2026

A fresh unauthenticated read of `GET /v1/meta/source-quality` returned `generated_at_ms=1794357658452` (**2026-11-11T00:40:58.452Z**), `window_minutes=10`, `source_count_total=45`, `source_count_returned=40`, `archive_source_count=0`, `latest_state_source_count=0`, `latest_state_only_source_count=0`, and `pulse_only_source_count=45`. Top-level pulse classifications were 44 OK, 1 degraded, 0 breach and 0 stale/missing. Critically, `price_write_counts` were **0 OK, 0 degraded, 0 breach, 45 missing**. Thus the 44 OK figure is reachability/pulse metadata, not proof that those sources wrote current prices. No archive/latest-state price rows were reported in this ten-minute observation window. This is not proof that no odds exist anywhere; it means this health snapshot supplies no positive price-write evidence. Reference: https://parlay-api.com/v1/meta/source-quality

The same fresh public `/v1/sports` response showed active keys for soccer, tennis, basketball, golf, cricket and Rugby League (NRL), but no Rugby Union/Sevens key in the returned snapshot. The current official API documentation defines this endpoint as listing sport keys with at least one event in the last 24 hours; it is therefore an active-key window, not a complete global competition master. No catalogue pagination or exhaustive country/competition export was demonstrated. References: https://parlay-api.com/v1/sports ; https://parlay-api.com/docs

The current public bookmaker registry includes conventional sportsbooks alongside DFS, exchanges and prediction-market sources. Its rows are scope-specific: for example, Betway Mozambique is described as TT Cup full-match point handicaps only; Bookmaker.eu and BetOnline examples are NFL/MLB; bet365's example paths are NFL despite multiple listed regions. A registry row is not an event-market observation. Reference: https://parlay-api.com/v1/bookmakers

**Important access correction:** the current official documentation does not document the previously referenced `/v1/try/{sport_key}/odds` route. It documents `/v1/sandbox/...` as unauthenticated deterministic synthetic data. Sandbox output must be excluded from all provider, event, bookmaker, market and coverage evidence. The documented regular event/odds calls use API-key authentication. The previously captured provider-labelled MLB `/v1/try` response remains historical schema-only material: it is stale, outside OctaNet's six sports, and does not establish that the route is a supported current live-data path. No current target-sport event-market payload was captured. Reference: https://parlay-api.com/docs

### Corrected interpretation

- Public source-health reachability metadata: **PASS — metadata only**.
- Price-write/latest-state evidence in the 11 November ten-minute snapshot: **FAIL — 45/45 sources reported missing price writes**; do not interpret this as a global provider outage, but do not count it as market availability.
- Six-sport active-key visibility: **PARTIAL**; rugby visibility is NRL only in this snapshot.
- Complete global catalogue/pagination: **NOT TESTED**.
- Current target-sport event-market samples: **NOT TESTED**; documented synthetic sandbox is excluded.
- Account entitlement: **BLOCKED**; rights and prediction eligibility remain unchanged.

Quality Checks runs **#104–#107** all completed successfully on the successive documentation heads. Latest run **#107** (`42973819394`) passed on the PR head `a5fa01a15853c3727348b0033fd4d286bf8d6a0d`. Its single `Test, typecheck, and production build` job passed dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. Runs #104, #105 and #106 also passed the same job/steps on their respective preceding documentation commits. This is software validation only; none of these runs tested provider entitlements, event/market availability, sporting evidence, identity/results or rights. Run #107: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42973819394

## Verification refresh — 12 November 2026 (public ParlayAPI snapshot and CI #108)

### Timestamped public source-health response

A fresh unauthenticated read of `https://parlay-api.com/v1/meta/source-quality` returned `generated_at_ms=1794454203532` (**2026-11-12 03:30:03.532 UTC**) for a ten-minute observation window. The response reported:

- `source_count_total=46`, `source_count_returned=40`;
- `pulse_only_source_count=46`, `archive_source_count=0`, `latest_state_source_count=0`;
- reachability classifications: 41 OK, 2 degraded, 2 breach, 1 stale, 0 missing;
- `price_write_counts`: 46 missing, 0 OK, 0 degraded, 0 breach and 0 stale.

The response's 40 returned count and 46 pulse-only count/list are not identical; preserve this as a response-level count discrepancy rather than assuming 46 detailed source records were returned. The health response is **PASS for timestamped reachability metadata only**. Price-write evidence is **FAIL for this ten-minute observation window (46 missing)**. This is not proof that every upstream bookmaker has no markets; it means this snapshot provides no recent price-write evidence for any listed source. It must not be counted as bookmaker availability.

Reference: https://parlay-api.com/v1/meta/source-quality

### Current active sport-key catalogue and bookmaker registry

The public `GET /v1/sports` response retrieved on 12 November lists active keys, while the current documentation defines this endpoint as keys with at least one event in the preceding 24 hours. Visible OctaNet examples remain uneven: soccer has many country/league keys; tennis includes ATP/WTA and French Open; basketball includes NBA/WNBA/NCAAB/EuroLeague; golf shows PGA Championship; cricket shows IPL and Test Matches; rugby shows NRL Rugby League only. No Rugby Union or Sevens key appeared in this snapshot. The response body carries no generation timestamp, and the endpoint documentation describes no pagination controls. It is an active-key snapshot, not a complete global competition master. Documentation advertises 90+ keys overall, but that does not prove all are active or available to an account today.

The current public bookmaker registry includes sportsbook, DFS, exchange and prediction-market integrations. Its `status: active` and `endpoints` describe configuration, not current data. Explicit `data_status: no_data` examples include Betway Mozambique and Bookmaker.eu; their registry presence is not a live offer. No registry row was reconciled to a current target-sport event and market.

References: https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://parlay-api.com/docs

### Event, market, pagination and identity contract review

The current documentation describes `/v1/sports/{sport_key}/events` as a zero-credit event-list endpoint deduped by `canonical_event_id`, with event ID, sport key, commencement time and home/away names. It does not document pagination parameters for `/v1/sports` or `/events`. The event endpoint was not successfully retrieved in this review; the web retrieval layer could not access the direct endpoint URL, and no HTTP status/body was obtained. Therefore actual upcoming-event samples remain **NOT TESTED**, not FAIL.

The regular odds endpoint is API-key authenticated and metered by markets and regions/bookmaker selection. No authorised key was available in this run, and no chargeable odds request was made. Documentation says `commence_time` can be null and carries `commence_time_reported`; bookmaker blocks expose `stale_seconds` and `last_update_ms` for the oldest price in that block, and a retained older price can be re-served for up to one hour with `topped_up=true`. These are useful parser/validation requirements, not verified observations from a live OctaNet market sample.

The props endpoint documents `limit`/`offset`, `x-next-offset`, `x-result-has-more`, `x-result-truncated` and `x-result-degraded`; none of those pagination paths or completeness headers was exercised. A completed page sequence would still not prove every upstream offer was captured. Global catalogue pagination remains **NOT TESTED**.

References: https://parlay-api.com/docs

### Verification status after this refresh

- Public source reachability metadata: **PASS — metadata only**.
- Price-write evidence in the 12 November ten-minute snapshot: **FAIL — 46 missing**; not a claim of universal upstream market absence.
- Active six-sport catalogue visibility: **PARTIAL**; rugby visible as NRL only; no exhaustive global catalogue.
- Bookmaker registry: **PARTIAL**; configured sources and explicit no-data rows visible, but no event-market reconciliation.
- Package/account entitlements: **BLOCKED**.
- Global catalogue pagination: **NOT TESTED**.
- Upcoming/completed event samples: **NOT TESTED**.
- Sport-specific evidence payloads, identity/timestamp reconciliation and independent results: **NOT TESTED**.
- Bookmaker/event/market/selection IDs and timestamps from a current target-sport offer: **NOT TESTED**.
- Data rights: **PARTIAL**; public documentation only, no OctaNet-specific written approval.
- Prediction eligibility: **BLOCKED**; odds remain market context only.

### GitHub software validation — 12 November 2026

Quality Checks **#108** (`42974026424`) completed successfully on the then-current PR head `023de00b8aca91b49736d035c6eb26852edd6193`. Its single `Test, typecheck, and production build` job passed setup, checkout, Node setup, dependency installation, patched gRPC lock verification, production dependency audit, unit tests, TypeScript check and production build. This is software validation only. This report update is being committed after that run; CI for the resulting new documentation head must be checked separately.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/42974026424

## 13. Public no-card event/evidence-source review — 13 November 2026

This review adds three sporting-event/evidence candidates, not bookmaker-market providers. Findings below are public documentation or a limited public sample; no account was created and no authenticated request was made.

### SportsAPI.app — five of OctaNet's six sports at the documentation level

The official coverage page lists 24 sports, including football, tennis, basketball, rugby and cricket, but does not list golf. It advertises 19,000+ leagues/competitions and 810,000+ fixtures, with coverage counts marked updated 12 November 2026. These are vendor-reported totals, not a verified account catalogue.

The Free plan is $0, advertises no-card access and currently has a beta allowance of 1,000 requests/day, returning to 100/day after beta. It includes core fixtures, live scores, results, match events, lineups, statistics, standings and player/team data for all 24 listed sports; history is limited to seven days. Every v2 request requires an API key. Betting odds are excluded from Free and listed only on Pro, Business and Enterprise. This is an event/evidence candidate, not a free bookmaker-market feed.

The docs provide a useful completeness protocol:
- GET /v2/sports lists supported sports.
- GET /v2/coverage returns coverage counts.
- GET /v2/categories and GET /v2/leagues expose category/country/competition discovery.
- GET /v2/fixtures/counts returns country/category counts and a completeness flag.
- GET /v2/fixtures can page whole-sport day results through pages 0–99, ten leagues per page, and says to continue until hasNextPage=false; country/category routes can return a country or region in one call.

The sport-detail matrix documents statistics for all five relevant sports; lineups are listed for football, basketball, rugby and cricket, while tennis has point-by-point data. Statistics depth is graded and lower-tier fixtures may contain only limited fields. No catalogue, fixture, statistics or completeness request was executed, and no account entitlement was verified. Public documentation reviewed did not establish OctaNet's data-display, retention or redistribution rights.

References:
- https://sportsapi.app/sports
- https://sportsapi.app/pricing
- https://sportsapi.app/faq
- https://sportsapi.app/docs
- https://sportsapi.app/docs/fixtures/list
- https://sportsapi.app/docs/fixtures/counts
- https://sportsapi.app/docs/discovery/leagues-list

### rugbyAPI — substantial rugby Union/Sevens discovery candidate

The public coverage dashboard reports 42 competitions across club, international and Sevens categories; 31,376 matches, 859 upcoming, 145,944 scoring events, 275,744 squad rows and 8,532 full timelines. Visible competitions include United Rugby Championship, Rugby Championship, Six Nations, Top 14, Currie Cup, Major League Rugby and Sevens World Series. These are dashboard claims and visible catalogue rows, not an authenticated API sample.

The Free key is advertised at €0, no card, 50 successful lookups/day and 11 of 31 endpoints. The endpoint matrix includes current-season matches, fixtures, results, competitions, standings, teams and search. The free tier does not provide the full all-season archive; historical depth is a paid Archive/Live feature. Public terms permit use in the user's own websites, apps, analysis and products, including commercial display, but prohibit bulk resale/redistribution or offering a competing raw feed. The terms also warn not to rely on the data alone where an error could cause loss, including betting.

The reviewed 42-competition catalogue shows club, international and Sevens coverage. It does not identify NRL/Rugby League in the visible list, so Rugby League must remain a separate gap until the complete catalogue is checked. No free-key account or API request was made; no event payload, pagination sequence, identity check or independent result check was run.

References:
- https://rugbyapi.com/coverage
- https://rugbyapi.com/pricing
- https://rugbyapi.com/documentation
- https://rugbyapi.com/legal/terms

### SportScore — actual no-key completed-football sample, limited scope

The developer portal documents a free no-key API for football, basketball, cricket and tennis, with live scores, historical fixtures, standings, brackets and player statistics. It advertises approximately 10,000 requests per 24 hours per IP. Its free terms require a visible dofollow Powered by SportScore attribution link; monetised apps are permitted with that badge. Bulk raw-data redistribution is prohibited and the provider disclaims guaranteed accuracy.

A public widget endpoint returned ten completed football fixtures. The response-level updated value was 2026-11-08T21:17:57.686660Z; this is a historical sample, not a current/upcoming feed proof. One returned row, Austin FC 0–2 Portland Timbers (MLS, 8 November 2026), was cross-publisher corroborated by theScore and an AP match report. This is a single-result score cross-check only; independent upstream provenance between publishers is not established.

The sample fields included team names, scores, status, ISO kickoff time, competition and a match-page slug. It did not expose a canonical event ID or bookmaker/market/selection tuple in the widget response. Direct retrieval of a date-filtered sample and other-sport widget URLs was inaccessible through the review retrieval layer; no HTTP failure is inferred. Basketball, cricket and tennis sample tests therefore remain NOT TESTED. SportScore does not document golf or rugby coverage.

References:
- https://sportscore.com/developers/
- https://sportscore.com/developers/api/
- https://sportscore.com/developers/terms/
- https://sportscore.com/api/widget/matches/?sport=football&limit=10
- https://www.thescore.com/mls/event/93401
- https://newsespn.pages.dev/soccer/report/_/gameId/761942

### Revised six-sport interpretation

| Sport | New event/evidence candidate evidence | Remaining gap |
|---|---|---|
| Soccer | SportsAPI.app documentation; SportScore no-key completed sample and one score cross-check | No current upcoming sample, account catalogue or complete country coverage |
| Tennis | SportsAPI.app and SportScore documentation | No actual tennis event/stat sample |
| Basketball | SportsAPI.app and SportScore documentation | No actual basketball event/stat sample |
| Golf | No new qualifying free event/evidence source | Remains an explicit source gap |
| Cricket | SportsAPI.app and SportScore documentation | No actual cricket match/innings sample |
| Rugby | SportsAPI.app generic rugby listing; rugbyAPI's 42 club/international/Sevens competition dashboard | No raw free-key API sample; Rugby League coverage not established |

### Updated evidence ledger and gate

- Public provider documentation: PARTIAL — three additional candidates/paths assessed.
- Actual public event payload: PARTIAL — one SportScore completed-football response only, five days old.
- One completed football score cross-check: PASS — one match only; upstream independence not established.
- Account/package entitlements: BLOCKED for SportsAPI.app and rugbyAPI; SportScore no-key access does not establish SLA or broader account rights.
- Global catalogue pagination: PARTIAL (contract only) for SportsAPI.app; NOT TESTED in execution. rugbyAPI/SportScore full catalogue pagination not demonstrated.
- Country/competition coverage: PARTIAL — public coverage pages and visible examples only.
- Upcoming/completed samples across all six sports: NOT TESTED; only one historical completed football sample obtained.
- Sport-specific field/null-rate validation: PARTIAL (documentation only).
- Cross-provider identity/timestamp validation: NOT TESTED.
- Independent result verification: PARTIAL — one score cross-check, independent upstream provenance unknown.
- Actual bookmaker/event/market/selection identifiers and observed timestamps: NOT TESTED.
- Rights: PARTIAL — SportScore and rugbyAPI public terms reviewed; SportsAPI.app rights remain unverified.
- Prediction eligibility: BLOCKED.

No new candidate supplies a verified free bookmaker-market feed across six sports. SportsAPI.app Free excludes odds; SportScore is a sporting-data API; rugbyAPI is rugby sporting data. ParlayAPI's authenticated odds route remains unavailable without an authorised key. Odds remain market context only and cannot be used as sporting evidence.

Stage 0 decision remains PARTIAL / NOT APPROVED. No account, purchase, production integration, model/training change, data import or deployment was performed.
## 22. Fresh no-cost bookmaker-feed documentation and live catalogue checks — 14 November 2026

This review found two materially useful public bookmaker-market candidates and corrected an earlier ParlayAPI assessment. Documentation, actual public catalogue responses and event-level market samples are kept distinct.

### ParlayAPI — public active catalogue and bookmaker registry actually retrieved

On 14 November 2026, the public no-key GET /v1/sports endpoint returned a JSON active-key catalogue. The returned snapshot contained active entries across all six OctaNet sport categories, with visible examples:

- Soccer: multiple country/competition keys, including EPL, MLS, UEFA Champions League and leagues in South America and Europe.
- Tennis: aggregate tennis, ATP, WTA and French Open keys.
- Basketball: NBA, WNBA, NCAAB and EuroLeague.
- Golf: PGA Championship.
- Cricket: IPL and Test Matches.
- Rugby: NRL, explicitly Rugby League.

This is an actual public endpoint response, stronger than a marketing-only list. The endpoint contract says the active list contains sport keys with at least one event in the preceding 24 hours. It is therefore a time-bounded active catalogue, not an exhaustive global master list; the response did not demonstrate pagination or complete country/competition coverage. Golf, cricket and rugby are visibly narrow; no Rugby Union key appeared in the returned sample.

The public no-key GET /v1/bookmakers registry was also retrieved. It exposes bookmaker keys, regions, configured endpoint families and example paths. Crucially, some rows are status=active while simultaneously carrying data_status=no_data (including Betway Mozambique and Bookmaker.eu). This directly confirms that registry/configuration status must not be treated as current market availability. No registry entry was reconciled to a current six-sport event/market tuple.

### Correction: ParlayAPI has a documented real-data no-auth preview route

The current official /try page and API documentation explicitly describe GET /v1/try/{sport_key}/odds as a live real-price preview, without signup, API key or credits, limited to the first five events and 60 requests/hour/IP. This is distinct from /v1/sandbox/..., which the API documentation explicitly labels deterministic synthetic data.

This corrects the earlier 12 November note that no real no-auth preview route was documented. The regular /v1/sports/{sport_key}/odds endpoint remains API-key authenticated and metered; the preview route is the no-auth exception.

A raw response from /v1/try/{sport_key}/odds could not be retrieved through the available public review interface during this run. Therefore, the route is DOCUMENTATION CHECKED; actual event-market payload NOT TESTED. No real bookmaker/event/market/selection tuple is claimed from this route.

The free key is advertised as 1,000 credits/month with no payment card. No account or key was created.

### OddsLink — promising free market candidate for a subset of OctaNet sports

Current public pricing documentation advertises a $0 Free plan with 1,000 odds requests/month, 2 requests/second, real-time pre-match prices, no payment details, and no in-play odds, player props, historical odds or push feed. The provider lists 46 sources across sportsbooks, exchanges and prediction markets; do not describe all 46 as conventional bookmakers.

The documented sport list includes soccer, tennis, NBA/NCAAB/WNBA basketball and several other sports, but does not list cricket, golf or rugby. Its published per-book coverage matrix also presents supported sport/market combinations, but these are provider coverage claims, not a current event-level offer sample.

The guest /v1/tryit/run route is documented for five public reads per UTC day. The API exposes free sports, bookmaker, market and upcoming-fixture discovery endpoints. The try endpoint could not be executed through the available review interface, so no actual OddsLink event/market payload is recorded.

Terms last updated 28 October 2026 state that the Free plan needs no payment details and permit use of returned data in the user's own products, apps, research and analysis, including display to their own users. They prohibit reselling or redistributing the data as a feed/API, sharing keys with other organisations, or making calls on behalf of other organisations. The user remains responsible for local legality; the provider does not guarantee price completeness, correctness or continued availability and says a bookmaker may show a different offer to a particular customer or region. This is a candidate licence review, not legal approval for OctaNet.

### Fast Odds API — narrow no-cost Rugby League candidate

The current pricing page, updated 5 November 2026, advertises a no-card, no-expiry Developer plan with 2,500 objects/month and a 10-request/minute ceiling. Free coverage is restricted to AFL, NRL, NFL, MLB and the men's/women's Rugby League World Cups, with Sportsbet, TAB and Ladbrokes. It is an Australian-market candidate for selected Rugby League competitions only; it does not close Rugby Union or the other five OctaNet sport categories. Its documented event schema has event, market and outcome IDs plus per-quote observed_at, but the displayed JSON is explicitly illustrative. No API key or live response was obtained.

### Updated market-feed shortlist

| Candidate | Free public/account route | Six-sport relevance | Current disposition |
|---|---|---|---|
| ParlayAPI | No-auth real-price preview (5 events, 60 req/hour/IP); optional 1,000-credit/month no-card key | Active public catalogue snapshot showed all six categories, but only narrow golf/cricket/Rugby League examples; preview payload not obtained | First no-auth preview test candidate, not approved |
| OddsLink | 5 guest reads/day; optional 1,000 odds requests/month, no card | Soccer, tennis and basketball; no documented golf, cricket or rugby | Subset market-feed candidate, not approved |
| Fast Odds API / SockOdds | No-card free key; 2,500 objects/month | Australian AFL/NRL and selected Rugby League World Cups; no six-sport breadth | Rugby League sub-coverage candidate, not approved |

### Evidence status after this review

- Public ParlayAPI active catalogue retrieval: PASS — current public snapshot only; exhaustive global coverage/pagination remains NOT TESTED.
- Public ParlayAPI bookmaker-registry retrieval: PASS — registry response only; actual event-level price availability remains NOT TESTED.
- ParlayAPI no-auth preview: DOCUMENTATION CHECKED; actual raw preview response NOT TESTED.
- OddsLink and Fast Odds API: DOCUMENTATION CHECKED; no account, key or live market response.
- Actual current bookmaker/event/market/selection tuple across the six sports: NOT TESTED.
- Package/account entitlements: BLOCKED pending authorised account access.
- Rights: PARTIAL; OddsLink public terms reviewed, but no OctaNet-specific legal review or provider agreement. Fast Odds API pricing/FAQ were reviewed; its data-use terms were not reviewed in this run.
- Prediction eligibility: BLOCKED.

No candidate is approved for production. A public active sport key or configured bookmaker is not proof of a current offer. Odds remain market context only and never sporting evidence. No purchase, account creation, chargeable call, production integration, model/training change, data import or deployment occurred.

References:
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/try
- https://parlay-api.com/docs
- https://oddslink.app/
- https://oddslink.app/pricing/
- https://oddslink.app/coverage/
- https://oddslink.app/terms/
- https://oddslink.app/try/
- https://fastoddsapi.com/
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


## Fresh ParlayAPI public catalogue, registry and source-health checks — 22–23 November 2026

Execution: unauthenticated public GETs only; no account was created, no API key was used, no metered odds request was made, and no purchase or integration occurred.

### Public catalogue and bookmaker registry — 23 November

- The public `GET /v1/sports` JSON response was retrieved on 23 November. Active catalogue entries were visible in all six OctaNet sport categories. Examples in the returned response include soccer country/competition keys and FIFA World Cup, ATP/WTA and French Open tennis, NBA/WNBA/NCAAB/EuroLeague basketball, PGA Championship golf, IPL/Test cricket, and NRL Rugby League.
- This remains a time-bounded active-key snapshot, not an exhaustive global competition catalogue. No complete country/competition export or pagination sequence was demonstrated. The observed rugby entry is Rugby League; Rugby Union and Sevens are not established by this response.
- The public `GET /v1/bookmakers` registry was also retrieved. It exposes source keys, regions and endpoint/market capabilities. The returned examples include `data_status=no_data` for Betway Mozambique and Bookmaker.eu. A registry row marked `status=active` is not proof of a current event offer. No bookmaker was reconciled to an OctaNet event, market and selection.

### Source-health observation — 22 November

The public `GET /v1/meta/source-quality` response reports a 10-minute window generated at **2026-11-22T18:19:26.726Z**:

- `source_count_total=46`, `source_count_returned=40`, `pulse_only_source_count=46`.
- Reachability pulse classifications: 43 OK, 2 degraded, 1 breach.
- Archive and latest-state source counts: 0 and 0.
- Price-write classifications: 0 OK, 0 degraded, 0 breach, 0 stale and **46 missing**.

This is a material negative observation for that health window: the endpoint reported no latest price-write evidence for its 46 listed sources. It is not proof that no bookmaker anywhere had a market, and pulse/reachability must not be interpreted as price delivery. The returned-count value (40) does not reconcile with the pulse-only count and status-count total (46); the discrepancy is preserved rather than normalised.

### Keyless widget attempts — 23 November

The documented `GET /v1/widget/odds?sport={sport_key}` route was attempted for representative soccer, tennis, basketball, golf, cricket and NRL keys. The review retrieval layer could not access any of the six URLs and returned no HTTP status or response body. These attempts are **NOT TESTED**; they are not provider HTTP failures and no live market sample is claimed.

Current documentation describes this widget as h2h-only, keyless and limited to 60 requests/hour/IP. The separate `/v1/sandbox/...` routes are explicitly deterministic synthetic data and remain excluded from all coverage evidence. The regular odds endpoint remains API-key authenticated and metered.

### Updated evidence disposition

| Evidence item | Status | Result |
|---|---|---|
| Public active catalogue across six broad categories | **PASS — snapshot only** | Actual public JSON retrieved 23 Nov; no exhaustive coverage claim |
| Country/competition completeness and pagination | **NOT TESTED / PARTIAL** | No complete export or pagination proof; examples remain uneven by sport |
| Public bookmaker registry | **PARTIAL** | Actual registry retrieved; configured sources/regions only, with some explicit no-data rows |
| Source-health price-write visibility, 22 Nov window | **FAIL — this snapshot only** | All 46 price-write classifications reported missing; pulse reachability does not establish prices |
| Keyless widget event-market payloads across six sports | **NOT TESTED** | Six retrieval attempts inaccessible; no HTTP status/body |
| Package/account entitlements | **BLOCKED** | No authorised account-level entitlement evidence |
| Event/bookmaker/market/selection identity and observed timestamps | **NOT TESTED** | No raw event-market tuple captured |
| Data rights | **PARTIAL** | Public endpoint documentation reviewed; no OctaNet-specific rights clearance |
| Prediction eligibility | **BLOCKED** | Sporting evidence, identity, timing and rights gates remain incomplete |

References:
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/v1/meta/source-quality
- https://api.parlay-api.com/docs (Embeddable Widget and Sandbox sections)

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.


## ParlayAPI source-health and public endpoint recheck — 24 November 2026

Execution: unauthenticated public GETs only. No account or API key was created or used; no metered odds request, purchase, production integration or paid action occurred.

### Source-health snapshot — 24 November 2026

The public `GET /v1/meta/source-quality` response was retrieved on 24 Nov. Its `generated_at_ms` converts to **2026-11-24T06:21:32.570Z** and describes a 10-minute window:

- Sources: 46 total, 40 returned, 32 archive sources, 0 latest-state sources and 14 pulse-only sources.
- Reachability classifications: 41 OK, 4 degraded, 1 breach, 0 stale and 0 missing.
- Price-write classifications: **29 OK, 3 degraded, 0 breach, 0 stale and 14 missing**.
- The 14 page-worthy missing-price-write sources are betonline, betway_mz, kalshi-crypto and the listed Unibet regional sources (AU, DE, DK, EE, FI, FR, IE, IT, NO, RO and SE).

The endpoint defines price-write classification using the latest priced row written to its archive, with a 60-second minimum tight threshold because unchanged archive rows are re-emitted on a slower cadence than reachability pulses. This is materially different from the 22 Nov snapshot, which reported all 46 price-write classifications missing. It is evidence of aggregator-level archived price-write visibility for this 10-minute observation window; it does **not** identify a target OctaNet event, prove a current bookmaker offer for any particular fixture, or establish six-sport coverage. The endpoint reports 40 returned sources while archive plus pulse-only counts total 46; this discrepancy is retained, not normalised.

### Public catalogue and registry — 24 November

The public no-key `GET /v1/sports` response was retrieved again and visibly listed active keys in all six broad OctaNet categories. Examples included NBA/WNBA/NCAAB/EuroLeague, ATP/WTA and French Open, PGA Championship, IPL/Test, NRL Rugby League and multiple soccer competitions. This remains an active-key snapshot, not an exhaustive worldwide country/competition export; no pagination or completeness sequence was demonstrated, and Rugby Union/Sevens remain unestablished in this catalogue response.

The public no-key `GET /v1/bookmakers` registry was also retrieved. It continues to expose configured source keys/regions and includes examples such as Betway Mozambique and Bookmaker.eu with `data_status=no_data`. Registry status and endpoint examples are not proof of a current event-level offer.

### Keyless widget attempts — 24 November

The documented keyless h2h widget was attempted for representative soccer, tennis, basketball, golf, cricket and NRL keys. All six URLs were inaccessible through the review retrieval interface; no HTTP status or response body was returned. These attempts remain **NOT TESTED**, not provider HTTP failures. No live bookmaker/event/market/selection payload or observed price timestamp is claimed.

### Updated gate

- Aggregator source-health price-write visibility: **PARTIAL** — 29 OK, 3 degraded and 14 missing in this specific 10-minute snapshot.
- Public six-category active-key catalogue: **PASS — snapshot only**; global coverage/pagination remains NOT TESTED/PARTIAL.
- Public bookmaker registry: **PARTIAL — registry only**.
- Actual target-event bookmaker-market availability and bookmaker/event/market/selection IDs with observed timestamps: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; data rights: **PARTIAL**; prediction eligibility: **BLOCKED**.

Fixture discovery, actual market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs


## ParlayAPI public source-health and catalogue recheck — 25 November 2026

Execution: unauthenticated public GETs only. No account or API key was created or used; no metered odds request, purchase, production integration or paid action occurred.

### Source-health snapshot

The public `GET /v1/meta/source-quality` response was retrieved on 25 Nov. Its `generated_at_ms` converts to **2026-11-25T06:54:25.057Z** and describes a 10-minute window:

- Sources: 46 total, 40 returned, 32 archive sources, 0 latest-state sources and 14 pulse-only sources.
- Reachability classifications: 42 OK, 1 degraded, 3 breach, 0 stale and 0 missing.
- Price-write classifications: **30 OK, 1 degraded, 1 breach, 0 stale and 14 missing**.
- The price-write page-worthy list includes the 14 missing sources and the breached source; it is not a count of additional sources.

The endpoint defines price-write classification using the latest priced row written to the archive, with a 60-second minimum tight threshold. Compared with the 24 Nov 06:21:32.570Z snapshot (29 OK, 3 degraded, 0 breach and 14 missing), this observation has one more OK, two fewer degraded, one breach and the same 14 missing. It is a later aggregator-level health observation only; it does not identify a target OctaNet event or establish a current bookmaker offer for any particular fixture or sport.

The endpoint reports 40 returned sources while archive plus pulse-only counts total 46 (32 + 14). This discrepancy is retained and not normalised. Reachability pulses must not be treated as price delivery.

### Public catalogue and bookmaker registry

The public no-key `GET /v1/sports` response was retrieved again on 25 Nov and still visibly included active keys in soccer, tennis, basketball, golf, cricket and NRL Rugby League. Examples include FIFA World Cup and country soccer competitions, ATP/WTA/French Open, NBA/WNBA/NCAAB/EuroLeague, PGA Championship, IPL/Test and NRL. This is a time-bounded active-key snapshot, not an exhaustive global competition export. No complete pagination sequence or country/competition completeness proof was obtained; Rugby Union and Sevens remain unestablished in this response.

The public no-key `GET /v1/bookmakers` registry was also retrieved. It continues to expose configured source keys, regions and endpoint capabilities, and includes explicit `data_status=no_data` rows such as Betway Mozambique and Bookmaker.eu. Registry status is not proof of a current target-event offer.

No new raw upcoming-event or event-level bookmaker-market payload was obtained in this recheck. The previously attempted six-sport keyless widget responses remain NOT TESTED because the review retrieval layer returned no HTTP status or body. No provider HTTP failure is inferred.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; global catalogue completeness/pagination **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — registry metadata only**.
- Aggregator price-write health: **PARTIAL — 30 OK, 1 degraded, 1 breach and 14 missing in this 10-minute snapshot**; not event-level market proof.
- Upcoming/completed target-event payloads across six sports: **NOT TESTED / PARTIAL** based on previously recorded bounded samples only.
- Actual bookmaker/event/market/selection tuple and observed price timestamp: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; data rights **PARTIAL**; prediction eligibility **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs


## ParlayAPI public source-health and market-access recheck — 26 November 2026

Execution: public unauthenticated GETs and current official documentation only. No account was created, no API key was used, no metered odds request was made, and no purchase or integration occurred.

### Source-health snapshot

The public `GET /v1/meta/source-quality` response was retrieved on 26 Nov. Its `generated_at_ms` converts to **2026-11-26T06:43:52.393Z** and describes a 10-minute window:

- Sources: 46 total, 40 returned, 0 archive sources, 0 latest-state sources and 46 pulse-only sources.
- Reachability classifications: **42 OK, 3 degraded, 1 breach**, 0 stale and 0 missing.
- Price-write classifications: **0 OK, 0 degraded, 0 breach, 0 stale and 46 missing**.

The immediately preceding accessible snapshot generated 2026-11-25T13:25:33.150Z reported 28 OK, 4 degraded, 0 breach and 14 missing price-write classifications, with the same 46 pulse-only / 0 archive / 0 latest-state profile. The 26 Nov observation therefore shows a material deterioration in archived price-write visibility for this 10-minute window, while reachability pulses remain mostly OK. Reachability is not price delivery.

The response again reports 40 returned sources while 46 are classified as pulse-only. This six-source discrepancy is retained and not normalised. The endpoint's price-write classification is based on the latest priced row written to its archive; the current response reports no archive sources and all 46 price-write classifications missing. This is aggregator-level health metadata only. It does not prove that no bookmaker anywhere has an offer, and it does not identify any OctaNet event, bookmaker/event/market/selection tuple or target-event price timestamp.

### Public catalogue and bookmaker registry

The public no-key `GET /v1/sports` catalogue was retrieved again. It visibly includes active examples in soccer, tennis, basketball, golf, cricket and Rugby League. Examples include soccer country competitions/FIFA World Cup, ATP/WTA/French Open, NBA/WNBA/NCAAB/EuroLeague, PGA Championship, IPL/Test and NRL. The list is a time-bounded active-key snapshot (the documentation defines active keys by events in the preceding 24 hours), not a complete worldwide country/competition export. No pagination or completeness sequence was demonstrated. The returned rugby example is NRL Rugby League; Rugby Union and Sevens remain unestablished.

The public no-key `GET /v1/bookmakers` registry was retrieved again. It exposes configured source keys, regions and endpoint capabilities, but includes explicit `data_status=no_data` rows such as Betway Mozambique. Registry status is not proof of a current offer for a target event.

### Widget and account-access documentation

The current official documentation states that the embeddable odds widget is keyless and free, h2h-only, displays next games and up to four major US books, is cached server-side for about one minute per sport, and requires the visible “Live odds by ParlayAPI” footer link as its widget licence. The documented backing route is `GET /v1/widget/odds?sport={sport_key}`.

Six representative widget URLs (soccer EPL, ATP, NBA, PGA Championship, IPL and NRL) were attempted on 26 Nov through the review retrieval interface. All were inaccessible there; no HTTP status or response body was returned. These remain **NOT TESTED**, not provider HTTP failures. No event-market sample is claimed.

The same official documentation advertises a Free tier of $0 with 1,000 credits/month and no card; `/v1/sports` and `/v1/sports/{key}/events` are listed as zero-credit endpoints, while full odds requests are metered and the quick-start requires an API key. This is public plan documentation, not an OctaNet account entitlement. No account/key was used. The widget footer attribution is a narrow documented permission; the documentation directs customer-facing display beyond the widget, resale/redistribution, commercial derived products and SLA to a separate signed agreement. OctaNet-specific rights therefore remain unapproved.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; global completeness/pagination **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — configuration metadata only**.
- Aggregator price-write health: **FAIL for price-write visibility in this 10-minute window; PARTIAL for reachability metadata** (42 OK / 3 degraded / 1 breach, but 46 price-write classifications missing).
- Six-sport keyless widget: **NOT TESTED** — review retrieval interface returned no status/body for all six attempts.
- Upcoming target-event samples: **NOT TESTED**; previous bounded completed/historical samples remain partial and do not establish six-sport live coverage.
- Actual bookmaker/event/market/selection tuple and observed price timestamp: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; public free-tier documentation is not account proof.
- Data rights: **PARTIAL**; widget attribution documented, broader product rights require separate written terms.
- Verified sporting evidence and prediction eligibility: **BLOCKED** pending independent sport-specific evidence, identity, timestamp and rights proof.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

## ParlayAPI public source-health, catalogue and market-access recheck — 27 November 2026

Execution: public unauthenticated GETs and current official documentation only. No account was created, no API key was used, no metered odds request was made, and no purchase or production integration occurred.

### Source-health observations

Two separately timestamped responses were retrieved from the public `GET /v1/meta/source-quality` endpoint. Both describe a 10-minute window.

| Generated at (UTC) | Total / returned | Archive | Latest state | Pulse-only | Reachability OK / degraded / breach | Price-write OK / degraded / breach / missing |
|---|---:|---:|---:|---:|---:|---:|
| 2026-11-27T02:30:13.760Z | 45 / 40 | 32 | 0 | 13 | 41 / 2 / 2 | 29 / 2 / 1 / 13 |
| 2026-11-27T06:09:59.353Z | 46 / 40 | 32 | 0 | 14 | 41 / 3 / 2 | 28 / 4 / 0 / 14 |

The later 06:09:59Z observation is the latest retrieved snapshot. Compared with the earlier same-day observation, one more source is listed, pulse-only rises from 13 to 14, price-write OK falls from 29 to 28, degraded rises from 2 to 4, and missing rises from 13 to 14. The returned count remains 40 in both responses and does not reconcile with archive plus pulse-only counts (45 and 46 respectively). Preserve this source-count discrepancy; do not normalise it.

Price-write classifications are aggregator-level archive/health metadata, not a target-event market sample. Even the 28 OK classifications in the later response do not identify which OctaNet fixture was priced or provide a bookmaker/event/market/selection tuple. Reachability pulses are not price delivery.

### Public sports catalogue and competition examples

The public no-key `GET /v1/sports` JSON response was retrieved on 27 Nov. Active entries were visible in all six broad target categories: soccer, tennis, basketball, golf, cricket and Rugby League. The response included examples such as ATP/WTA/French Open; NBA/WNBA/NCAAB/EuroLeague; PGA Championship; IPL/Test Matches; NRL; and multiple soccer competitions. The soccer excerpt included Brazil Serie A/B, Bulgaria, Chile, China, Colombia, Costa Rica, Croatia, Czech Republic, Denmark, Ecuador, England Championship/League Two/EPL, Finland, France, Germany, MLS and UEFA Champions League.

This is an active-key snapshot, not an exhaustive global competition inventory or proof that every listed competition has upcoming events or bookable markets. The exact key `soccer_south_africa_premier_league` was not found in this response; this does not exclude an alternate key or an inactive South African competition. No Rugby Union key was found; the returned rugby example is NRL Rugby League. Rugby Union and Sevens remain unestablished.

### Catalogue/event contract and pagination clarification

Current official documentation lists `GET /v1/sports` and `GET /v1/sports/{key}/events` as zero-credit endpoints on the advertised Free tier. The event example includes `id`, `canonical_event_id`, `sport_key`, `commence_time`, `home_team` and `away_team`; the documented canonical ID is derived from sport, date and sorted team names. The docs explicitly state that `commence_time` may be null when no source reports a start time, with `commence_time_reported=false`; no kickoff should be inferred. Bookmaker blocks document `stale_seconds` and `last_update_ms`, with row freshness fields also described for streaming.

The pagination/completeness headers and `limit`/`offset` controls found in the current reference are in the Player Props section. They are not evidence that the global sports catalogue or event catalogue has been exhaustively paginated. No catalogue cursor/page walk, event-window enumeration or completeness-header sequence was executed in this review. Global catalogue pagination remains **NOT TESTED**.

These are documented response contracts only. No actual six-sport upcoming-event payload was obtained, so no real event identity or kickoff was validated against these fields.

### Bookmaker registry and live widget attempts

The public no-key `GET /v1/bookmakers` registry was retrieved again. It remains configuration/region/endpoint metadata rather than proof of a target-event offer. The Betway Mozambique entry (`betway_mz`) is marked `status=active` but `data_status=no_data`, with a note that its source is not currently available.

Six documented keyless h2h widget URLs were attempted for soccer EPL, ATP, NBA, PGA Championship, IPL and NRL. The review retrieval interface reported each URL inaccessible and returned no HTTP status or response body. Record all six as **NOT TESTED**; this is not evidence of six provider HTTP failures. No live bookmaker offer was captured.

### Access, entitlement and rights

Current official documentation advertises a $0 Free tier with 1,000 monthly credits and no card; `/v1/sports` and `/v1/sports/{key}/events` are listed as zero-credit, while full odds requests are metered and the quick-start requires an API key. This is public plan documentation, not an OctaNet account entitlement; account access remains **BLOCKED**.

The documented keyless widget is h2h-only, displays next games and up to four major US books, is cached for about one minute per sport, and requires visible “Live odds by ParlayAPI” footer attribution as its widget licence. Customer-facing display beyond that widget, resale/redistribution, sublicensing, commercial derived products and SLA require a separate signed agreement. OctaNet-specific rights remain **PARTIAL / NOT APPROVED**.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Global catalogue pagination and exhaustive event enumeration: **NOT TESTED**.
- Country/competition coverage: **PARTIAL**; broad soccer examples, narrow golf/cricket/Rugby League, no Rugby Union/Sevens established, and no exact South Africa Premier League key in this snapshot.
- Public bookmaker registry: **PARTIAL — configuration metadata only**.
- Aggregator source health: **PARTIAL**; later snapshot has 28 price-write OK, 4 degraded and 14 missing, but no event linkage.
- Upcoming event samples across six sports: **NOT TESTED**.
- Completed/historical evidence: **PARTIAL** from earlier bounded football and Cricsheet audits only; no new sample.
- Sport-specific event fields and identity/timestamp checks: **PARTIAL — documentation contract only; no live payload validation**.
- Independent result verification: **PARTIAL** from the previously recorded single football cross-check; no new independent result sample.
- Actual bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Package/account entitlement: **BLOCKED**; data rights: **PARTIAL**.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs


## ParlayAPI public recheck — 29 November 2026

Execution: public unauthenticated GETs for source health, active sport keys and bookmaker registry, plus current official documentation. Six documented keyless h2h widget URLs were attempted through the public review retrieval interface. No account was created, no API key was used, no metered odds request was made, and no purchase or production integration occurred.

### Latest accessible source-health observation

The public GET /v1/meta/source-quality response retrieved on 29 Nov reports generated_at_ms corresponding to **2026-11-28T18:24:36.370Z**, for a 10-minute observation window. It reports 46 total sources, 40 returned, 32 archive sources, 0 latest-state sources, 14 pulse-only sources; reachability **42 OK / 1 degraded / 3 breach / 0 stale**; price-write classifications **29 OK / 2 degraded / 1 breach / 0 stale / 14 missing**.

Compared with the last recorded 27 Nov 06:09:59.353Z observation (reachability 41 / 3 / 2; price-write 28 / 4 / 0 / 14), price-write OK increases by one, degraded decreases by two, one breach appears, and missing remains 14. Reachability has one more OK, two fewer degraded and one more breach. This is a mixed, modest change in aggregator health, not evidence of a target-event bookmaker offer. The response timestamp is 28 Nov 18:24:36Z; no newer generated timestamp was returned in this review. The 40 returned-source count still does not reconcile with 32 archive plus 14 pulse-only sources; preserve the discrepancy.

Price-write classifications are aggregator-level archive/health metadata. They do not identify an OctaNet fixture or provide a complete bookmaker/event/market/selection tuple. Reachability pulses are not price delivery.

### Catalogue and bookmaker registry recheck

The public no-key GET /v1/sports response retrieved on 29 Nov again exposes active examples in soccer, tennis, basketball, golf, cricket and Rugby League. The rugby example is NRL Rugby League only. A search of this response did not find a Rugby Union key or the exact key soccer_south_africa_premier_league; alternate keys and inactive competitions are not excluded. This is an active-key snapshot, not an exhaustive worldwide country/competition catalogue or proof of upcoming events or markets.

The public no-key GET /v1/bookmakers response retrieved on 29 Nov remains registry/configuration evidence. Betway Mozambique is listed as active but data_status=no_data. No target-event bookmaker offer was established.

### Widget, event contract, pagination and rights

Six documented keyless widget URLs were attempted on 29 Nov for soccer EPL, ATP, NBA, PGA Championship, IPL and NRL. All six were inaccessible through the review retrieval interface; no HTTP status or response body was returned. Record these as **NOT TESTED**, not provider HTTP failures. No live market payload or observed price timestamp is claimed.

Current official docs advertise a $0 Free tier with 1,000 monthly credits and no card; /v1/sports and /v1/sports/{key}/events are listed as zero-credit, while full odds requests are metered and the quick-start requires an API key. Docs describe event id/canonical_event_id, teams and commencement time; commencement can be null when unreported. Bookmaker blocks document last_update_ms and stale_seconds. These are response-contract and public-plan statements only: no six-sport event or odds payload was captured, so no identity/timestamp validation was executed. Pagination/completeness controls found in the docs are in the Player Props section; no global sport/event catalogue pagination sequence was executed. The keyless widget is h2h-only, limited to next games/up to four major US books, cached about one minute and requires visible attribution. Broader customer-facing display, redistribution, sublicensing, derived products and SLA require separate signed terms.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Global catalogue pagination and exhaustive event enumeration: **NOT TESTED**.
- Country/competition coverage: **PARTIAL**; soccer examples are broader, golf/cricket/Rugby League remain narrow, and Rugby Union/Sevens are not established.
- Public bookmaker registry: **PARTIAL — configuration metadata only**; Betway Mozambique remains explicitly no-data.
- Aggregator source health: **PARTIAL**; latest accessible snapshot has 29 price-write OK, 2 degraded, 1 breach and 14 missing, with no target-event linkage.
- Six-sport keyless widget attempts: **NOT TESTED**; no status/body was returned by the review interface.
- Upcoming six-sport event samples: **NOT TESTED**; prior bounded completed/historical samples remain partial.
- Sport-specific fields and event identity/timestamp checks: **PARTIAL — documentation contract only; no live payload validation**.
- Independent result verification: **PARTIAL** from the previously recorded single football score cross-check; no new independent result sample.
- Actual bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Package/account entitlement: **BLOCKED**; public free-tier documentation is not account proof.
- Data rights: **PARTIAL / NOT APPROVED**; broader OctaNet use requires written scope confirmation.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

## ParlayAPI public recheck — 30 November 2026

Execution: unauthenticated public retrieval of source health, active sports catalogue and bookmaker registry, plus current official documentation. Six documented zero-credit event-catalogue URLs and six keyless widget URLs were attempted through the review retrieval interface. The interface returned no HTTP status or response body for those twelve URLs; these are **NOT TESTED**, not provider HTTP failures. No API key was used, no metered odds request was made, and no purchase or production integration occurred.

### Latest accessible source-health observation

The public `GET /v1/meta/source-quality` response retrieved on 30 Nov contains `generated_at_ms=1795965576994`, corresponding to **2026-11-29T15:19:36.994Z**, for a 10-minute observation window. No newer generated timestamp was returned in this review.

It reports 46 total sources, 40 returned, **0 archive sources**, 0 latest-state sources and **46 pulse-only sources**. Reachability classifications are **40 OK / 4 degraded / 2 breach / 0 stale / 0 missing**. Price-write classifications are **0 OK / 0 degraded / 0 breach / 0 stale / 46 missing**.

Compared with the prior accessible observation generated 2026-11-28T18:24:36.370Z (32 archive, 14 pulse-only; reachability 42 / 1 / 3; price-write 29 / 2 / 1 / 14), this is a material deterioration in archive-backed price-write visibility for the reported window: archive sources fall from 32 to 0 and all 46 price-write classifications are missing. Reachability also changes to 40 / 4 / 2. This does **not** prove that no bookmaker anywhere has a market; it means this ParlayAPI response supplies no archive-backed price-write evidence in its stated observation window. Reachability pulses are not price delivery.

The response still reports 40 returned sources while listing 46 pulse-only sources. Preserve this unresolved count discrepancy.

### Current catalogue and bookmaker registry

The public no-key `GET /v1/sports` response was retrieved on 30 Nov. It still shows active examples across soccer, tennis, basketball, golf, cricket and Rugby League: ATP/WTA/French Open; NBA/WNBA/NCAAB/EuroLeague; PGA Championship; IPL/Test Matches; NRL; and multiple soccer competitions. The returned rugby key is NRL Rugby League. A search of this response did not find an exact `soccer_south_africa_premier_league` key or a Rugby Union key; alternate/inactive keys are not excluded. This is an active-key snapshot, not an exhaustive worldwide country/competition catalogue or proof of upcoming events.

The public `GET /v1/bookmakers` registry remains configuration and endpoint metadata, not an event-level offer. Betway Mozambique and Bookmaker.eu are explicitly `data_status=no_data`; Betway UK is also marked `data_status=no_data`, with registry notes distinguishing its UK source from a separate default-off Betway Africa source (ZA/NG/GH/KE). Sportsbet AU is also marked no-data. These entries do not establish actual offers in any target event.

### Event endpoint and widget retrieval attempts

Official docs list `GET /v1/sports/{key}/events` as zero-credit and describe event IDs, `canonical_event_id`, teams and nullable `commence_time`. Six representative event URLs were attempted for soccer EPL, ATP, NBA, PGA Championship, IPL and NRL. The review retrieval interface returned inaccessible/no response for all six, with no HTTP status or response body. This is not an HTTP-level API test and must remain **NOT TESTED**. No actual upcoming event payload or identity/timestamp validation was obtained.

Six documented keyless widget URLs were also attempted for the same sport examples; all were inaccessible through the review retrieval interface without HTTP status or response body. Retain **NOT TESTED**, not provider failure. No live bookmaker offer or observed price timestamp was captured.

The current docs' `limit`/`offset` and completeness headers apply to the Player Props endpoint. They do not demonstrate exhaustive pagination of the global sports or event catalogue. No cursor/page sequence was executed.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition coverage: **PARTIAL**; soccer examples are broader, while golf, cricket and Rugby League examples remain narrow; Rugby Union/Sevens and an exact South Africa Premier League key are not established in this snapshot.
- Global sports/event catalogue pagination and exhaustive event enumeration: **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — configuration metadata only**; multiple entries explicitly report no data.
- Aggregator source health: **FAIL — archive-backed price-write visibility for this observation window; PARTIAL for reachability**. No target-event linkage.
- Six-sport event endpoint retrieval attempts: **NOT TESTED**; no HTTP response was obtained.
- Six-sport keyless widget attempts: **NOT TESTED**; no HTTP response was obtained.
- Upcoming event samples across six sports: **NOT TESTED**.
- Completed/historical evidence: **PARTIAL** from earlier bounded football and Cricsheet audits only; no new sample.
- Sport-specific fields and identity/timestamp checks: **PARTIAL — documentation contract only; no live payload validation**.
- Independent result verification: **PARTIAL** from the previously recorded bounded football cross-check; no new independent result sample.
- Actual bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Package/account entitlement: **BLOCKED**; public free-tier documentation is not account proof.
- Data rights: **PARTIAL / NOT APPROVED**; broader OctaNet use requires written scope confirmation.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

## ParlayAPI public recheck — 1 December 2026

Execution: public unauthenticated reads of source health, the active sports catalogue and bookmaker registry, plus the current public documentation. No account was created, no API key was used, no API-key-gated event request or metered odds request was made, and no purchase or production integration occurred.

### Latest accessible source-health observation

The public `GET /v1/meta/source-quality` response retrieved on 1 Dec reports `generated_at_ms=1796103552470`, corresponding to **2026-12-01T05:39:12.470Z**, for a 10-minute window. It reports 45 total sources, 40 returned, **31 archive**, 0 latest-state, 0 latest-state-only and 14 pulse-only sources. Reachability is **43 OK / 1 degraded / 1 breach / 0 stale / 0 missing**. Price-write classifications are **31 OK / 0 degraded / 0 breach / 0 stale / 14 missing**.

Compared with the latest accessible 30 Nov observation generated 2026-11-29T15:19:36.994Z (0 archive, 46 pulse-only; reachability 40 / 4 / 2; price-write 0 OK / 46 missing), archive-backed price-write visibility has recovered materially for this observation window: 31 OK classifications are again present and 14 remain missing. This is a recovery in aggregator-level visibility, not proof of an OctaNet event or bookmaker market. The returned-source count (40) remains inconsistent with 31 archive plus 14 pulse-only (45); preserve the discrepancy.

The health response does not identify target events or provide a complete bookmaker/event/market/selection tuple and observed price timestamp. Reachability pulses remain distinct from price delivery.

### Catalogue and bookmaker registry recheck

The public no-key `GET /v1/sports` response retrieved on 1 Dec again exposes active examples across all six broad categories: soccer (including FIFA World Cup 2026 and domestic competition keys), tennis (ATP/WTA and French Open), basketball (NBA/WNBA/NCAAB/EuroLeague), golf (PGA Championship), cricket (IPL/Test Matches) and Rugby League (NRL). This is an active-key snapshot, not an exhaustive worldwide country/competition export. The returned rugby example establishes Rugby League only; Rugby Union/Sevens coverage is not established.

The public no-key `GET /v1/bookmakers` response remains registry/configuration evidence. Betway Mozambique is listed as active but explicitly `data_status=no_data`. A registry entry, even when active, is not an event-level bookmaker offer.

### Event access, pagination and rights

Current documentation advertises a $0/no-card Free tier with 1,000 monthly credits and lists the sports and event catalogue endpoints as zero-credit. The quick-start still demonstrates API-key authentication. No authorised account/key was available, so no API-key-gated six-sport event request was made. The event endpoint remains **NOT TESTED**; no upcoming event payload or identity/timestamp validation is claimed. Full odds remain metered and were not requested.

Pagination/completeness controls documented for Player Props do not establish exhaustive pagination of the global sports or event catalogue. No global page/cursor sequence was executed. The documented keyless h2h widget permission remains narrow and attribution-bound; broader customer-facing display, redistribution, sublicensing, derived products and SLA require separate signed terms. No OctaNet account entitlement or product-specific rights clearance was established.

### Updated disposition

- Public six-category active-key catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition coverage: **PARTIAL**; active examples span the six categories, but no exhaustive country/competition export or Rugby Union/Sevens proof exists.
- Global sports/event pagination: **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — configuration metadata only**; Betway Mozambique remains explicitly no-data.
- Aggregator source health: **PARTIAL — archive-backed price-write visibility recovered to 31 OK / 14 missing for this window; no target-event linkage**.
- Upcoming six-sport event samples: **NOT TESTED**; no authorised API-key event request was made.
- Completed/historical evidence: **PARTIAL** from previously bounded football and Cricsheet work only; no new sample.
- Sport-specific fields and identity/timestamp checks: **PARTIAL — schema documentation only; no live event payload validation**.
- Independent result verification: **PARTIAL** from the previously recorded bounded football cross-check; no new independent result sample.
- Actual bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Package/account entitlement: **BLOCKED**; public free-tier documentation is not account proof.
- Data rights: **PARTIAL / NOT APPROVED**; broader OctaNet use requires written scope confirmation.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs

## ParlayAPI public source-health and coverage recheck — 2 December 2026

A fresh unauthenticated public `GET /v1/meta/source-quality` response was retrieved on 2 Dec. Its `generated_at_ms` converts to **2026-12-01T19:11:54.266Z** and describes a 10-minute observation window. It reports 46 total sources, 40 returned, 32 archive, 0 latest-state, 0 latest-state-only and 14 pulse-only. Reachability counts are **42 OK / 2 degraded / 2 breach / 0 stale / 0 missing**. Price-write counts are **31 OK / 1 degraded / 0 breach / 0 stale / 14 missing**.

Compared with the prior 1 Dec observation generated at 2026-12-01T05:39:12.470Z (45 total, 40 returned, 31 archive, 14 pulse-only; reachability 43 / 1 / 1; price-write 31 / 0 / 0 / 14), archive count increased by one, price-write OK remained 31, one source moved into degraded, and 14 remain missing. Reachability OK decreased by one, degraded increased by one and breach increased by one. The 40 returned count still does not reconcile with 32 archive + 14 pulse-only (46). Preserve this discrepancy.

The public `GET /v1/sports` catalogue retrieved during this review continues to expose active examples in all six broad categories: soccer, tennis, basketball, golf, cricket and Rugby League. This is an active-key snapshot only, not an exhaustive worldwide country/competition export or a completed pagination test. The latest accessible bookmaker registry remains configuration metadata; Betway Mozambique is marked active but `data_status=no_data`. No target-event bookmaker offer is established.

No authorised provider account/API key was available. No API-key-gated event call or metered odds request was made. No upcoming event payload, sport-specific live-field validation, event identity/timestamp match, bookmaker/event/market/selection tuple or observed price timestamp was captured. The source-health response is aggregator-level metadata and has no target-event linkage.

### Updated disposition

- Public six-category catalogue: **PASS — snapshot only**; worldwide/country/competition completeness **PARTIAL**.
- Global sports/event pagination: **NOT TESTED**.
- Public bookmaker registry: **PARTIAL — configuration metadata only**; no event-level offer.
- Aggregator source health: **PARTIAL — 31 price-write OK / 1 degraded / 14 missing** for this window; not proof of target-event market availability.
- Package/account entitlement: **BLOCKED**; public free-tier documentation is not account proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical evidence: **PARTIAL** from previously bounded football and Cricsheet work only; no new sample.
- Sport-specific fields and identity/timestamp checks: **PARTIAL — schema documentation only; no live payload validation**.
- Independent result verification: **PARTIAL** from the previously recorded bounded football cross-check; no new result sample.
- Actual bookmaker/event/market/selection identifiers and observed price timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; broader OctaNet use still requires written scope confirmation.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only and never sporting evidence or model features.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/docs


## Verification update — 3 December 2026

A fresh public no-key source-health retrieval at 2026-12-03T05:50:06.554Z (10-minute window) reports 46 total sources, 40 returned, 32 archive, 14 pulse-only and 0 latest-state. Reachability is 42 OK / 3 degraded / 1 breach. Price-write classifications are 31 OK / 0 degraded / 1 breach / 0 stale / 14 missing. An earlier retrieval at 05:10:33.250Z reported reachability 42/2/2 and price-write 28/3/1/14, with the same 32 archive and 14 pulse-only. This shows short-window classification variation; it does not establish event-level bookmaker availability. The 40 returned count remains inconsistent with 32 archive + 14 pulse-only = 46.

The public sports catalogue still returns active examples in all six target categories; the bookmaker registry remains configuration metadata and Betway Mozambique is explicitly `data_status=no_data`. No authorised account/key was available; no event endpoint or metered odds request was made. No new event payload, independent result sample, or bookmaker/event/market/selection tuple was captured.

CI correction: GitHub Actions run #130 (PR #11 merge ref `15e022cbda3902cecea780f19bbc4aadabc3a852`, incorporating head `7c42ceed34b7bed42a45c26f41cea527b894092b`) **FAILED** at `npm audit --omit=dev --audit-level=high`. The audit reported critical `websocket-driver <=0.8.0` and high `ws 8.0.0–8.22.2`; unit tests, TypeScript and build steps were skipped. This is a software/security validation failure, not a coverage result. No remediation was attempted in this evidence-only update.

Disposition remains: public six-category catalogue **PASS — snapshot only**; global/country/competition completeness **PARTIAL**; pagination **NOT TESTED**; account entitlement **BLOCKED**; upcoming six-sport samples **NOT TESTED**; actual bookmaker-market availability and full market identifiers **NOT TESTED**; verified sporting evidence and prediction eligibility **BLOCKED**. Odds remain market context only, never sporting evidence or model features.


## GitHub Actions recheck — 4 December 2026

GitHub Actions PR #11 Quality Checks run **#132** completed with conclusion **FAILURE** on 4 December 2026. The workflow checked out the PR merge ref `03a802d96c2ba7f442d1464c26cedb87bef9f173`, which merges PR head `bb626a6bb9d86f6f81958449bb2bc40de9411970` into base commit `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. Dependency installation and the patched gRPC lock verification passed. The production dependency audit `npm audit --omit=dev --audit-level=high` failed with two production dependency findings: critical `websocket-driver <=0.8.1` (six listed denial-of-service/memory-exhaustion advisories) and high `ws 8.0.0–8.22.2` (memory-exhaustion denial of service). Unit tests, TypeScript and production build were skipped after the audit failure. No dependency remediation was performed. This is software/security validation evidence only; it does not change event or bookmaker coverage status.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/47051101762

Current PR state at this review: open, draft, unmerged. PR head: `bb626a6bb9d86f6f81958449bb2bc40de9411970`. No new provider account entitlement, six-sport upcoming-event sample, exhaustive catalogue pagination, target-event bookmaker offer, complete bookmaker/event/market/selection tuple, independent result sample or new data-rights approval was obtained in this review. Existing Stage 0 and Stage 1 coverage dispositions therefore remain unchanged.


## Public provider recheck — 4 December 2026

Fresh public no-key ParlayAPI observations were retrieved on 4 Dec. The source-health response was generated at **2026-12-04T03:18:46.992Z** for a 10-minute window: 46 total sources, 40 returned, **0 archive**, 46 pulse-only, 0 latest-state; reachability **43 OK / 1 degraded / 2 breach / 0 stale / 0 missing**; price-write **0 OK / 0 degraded / 0 breach / 0 stale / 46 missing**. The 40 returned count remains inconsistent with 0 archive + 46 pulse-only. This is a material reversal from the 3 Dec archived price-write visibility, but remains aggregator-level source-health metadata and does not prove that every bookmaker has no markets or identify any target event.

The public sports catalogue retrieved on 4 Dec still contains active examples across soccer, tennis, basketball, golf, cricket and Rugby League. This is a catalogue snapshot, not worldwide completeness or exhaustive pagination. The public bookmaker registry remains configuration metadata; Betway Mozambique and Bookmaker.eu explicitly report `data_status=no_data`. No event-level bookmaker offer is established.

No authorised account/API key was available. No event endpoint or metered odds request was made. No upcoming six-sport payload, live sport-specific field validation, event identity/time reconciliation, independent result sample or complete bookmaker/event/market/selection tuple was obtained. Package/account entitlement remains BLOCKED; global pagination NOT TESTED; country/competition completeness PARTIAL; upcoming samples NOT TESTED; actual bookmaker-market availability NOT TESTED; data rights PARTIAL / NOT APPROVED; verified sporting evidence and prediction eligibility BLOCKED. Odds remain market context only, never sporting evidence or model features.

Sources: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers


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


## GitHub Actions recheck — latest run for current PR head (6 December review)

The branch head remains `5b595f45c5a5566986de5b08955e5766342c05e5` (last documentation commit: 5 Dec). GitHub Actions run **#136**, ID **47488760786**, is the latest pull_request workflow associated with that head and completed with **FAILURE**. Its job checked out merge ref `87c721de84d687994bb4a9b95bcde02369ed0180` (PR head merged with base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`). Dependency installation and the pinned `@grpc/grpc-js` lock check passed. The production audit `npm audit --omit=dev --audit-level=high` failed with 2 production vulnerabilities: critical `websocket-driver <=0.8.2` (eight advisories listed in the job log) and high `ws 8.0.0–8.22.2` (unbounded automatic-pong memory-exhaustion advisory). Unit tests, TypeScript and production build were skipped. No dependency remediation was attempted.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/47488760786

This newer run confirms the same blocking production-dependency issue; its log refines the affected `websocket-driver` range to `<=0.8.2`. It is software/security validation only and provides no additional sports-coverage or bookmaker-market evidence. PR #11 remains open, draft and unmerged. The global catalogue, account entitlement, upcoming-event, event-to-bookmaker-market, independent-result and rights dispositions remain as recorded above; no new provider or bookmaker sample was obtained.


## Public ParlayAPI recheck — latest accessible observation on 6 December review

A fresh public unauthenticated `GET /v1/meta/source-quality` response was retrieved during this review. Its `generated_at_ms=1796451829910` corresponds to **2026-12-05T06:23:49.910Z**, with a 10-minute window. It reports 46 total sources, 40 returned, 32 archive, 0 latest-state and 14 pulse-only. Reachability is **42 OK / 3 degraded / 1 breach / 0 stale / 0 missing**. Price-write classifications are **30 OK / 2 degraded / 0 breach / 0 stale / 14 missing**.

Compared with the prior recorded 5 Dec observation (30 price-write OK / 1 degraded / 1 breach / 14 missing), one source moved from breach to degraded; two degraded classifications now remain and 14 are still missing. Archive count remains 32. The source inventory arithmetic discrepancy remains: 40 returned versus 32 archive + 14 pulse-only = 46. Preserve it pending provider explanation. This remains aggregator-level health only; it provides no target-event linkage or complete bookmaker/event/market/selection identifiers and observed price timestamp.

The current public catalogue still exposes examples across soccer, tennis, basketball, golf, cricket and Rugby League, but is not an exhaustive worldwide country/competition export or pagination test. The public bookmaker registry still identifies Betway Mozambique as active with `data_status=no_data`. No authenticated event call or metered odds request was made. No new event samples, independent result evidence, account entitlement or data-rights approval was obtained. All Stage 0/Stage 1 event and market proof dispositions remain unchanged.

Source observations: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers


## GitHub Actions recheck — 7 December 2026

GitHub Actions Quality Checks run **#138**, run ID **47619892055**, completed with **FAILURE** on the current PR head `907a65f85f851f2316a523ff659060e4c72ee78a`. The workflow checked out merge ref `a857b40f4be2a42a5ea831c18a3913993674c302` (PR head merged with base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`). Dependency installation and the pinned `@grpc/grpc-js` lock verification passed. The production dependency audit `npm audit --omit=dev --audit-level=high` failed on two production dependency findings: critical `websocket-driver <=0.8.2` (eight listed denial-of-service/memory-exhaustion advisories) and high `ws 8.0.0–8.22.2` (unbounded automatic-pong memory-exhaustion advisory). Unit tests, TypeScript and production build were skipped. No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/47619892055

This is a software/security validation failure only; it provides no additional event, bookmaker-market or data-rights evidence. PR #11 remains open, draft and unmerged. No new authenticated provider entitlement, six-sport upcoming-event payload, exhaustive global pagination, target-event bookmaker offer, complete bookmaker/event/market/selection tuple, independent result sample or rights approval was obtained. Existing Stage 0 and Stage 1 coverage dispositions remain unchanged: catalogue snapshot PASS only; worldwide completeness PARTIAL; global pagination NOT TESTED; account entitlement BLOCKED; upcoming samples NOT TESTED; actual bookmaker-market availability NOT TESTED; verified sporting evidence and prediction eligibility BLOCKED. Odds remain market context only, never sporting evidence or model features.


## GitHub Actions recheck — 8 December 2026

GitHub Actions Quality Checks run **#139**, run ID **47762070295**, completed with **FAILURE** for PR #11 head `6184e8e7d036976010fd3900e144aa856d9bc505`. The workflow checked out merge ref `a79290c324c1552efb556a011daee88e58334850`, merging that head with base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. Dependency installation and the pinned `@grpc/grpc-js` lock verification passed. The production dependency audit `npm audit --omit=dev --audit-level=high` failed on critical `websocket-driver <=0.8.2` (eight listed denial-of-service/memory-exhaustion advisories) and high `ws 8.0.0–8.22.2` (unbounded automatic-pong memory-exhaustion advisory). Unit tests, TypeScript and production build were skipped. No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/47762070295

This run is the first completed pull-request workflow observed for head `6184e8e7`; it confirms the existing security gate failure on the latest reviewed head. It is software/security validation only and provides no new sports-coverage evidence. PR #11 remains open, draft and unmerged. No new provider account entitlement, exhaustive global pagination, six-sport upcoming-event payload, event-to-bookmaker offer, complete bookmaker/event/market/selection tuple, independent result sample or data-rights approval was obtained in this review. Existing dispositions remain: public catalogue PASS (snapshot only); worldwide/country/competition completeness PARTIAL; pagination NOT TESTED; account entitlement BLOCKED; upcoming samples NOT TESTED; actual bookmaker-market availability NOT TESTED; verified sporting evidence and prediction eligibility BLOCKED. Odds remain market context only, never sporting evidence or model features.


## GitHub Actions recheck — 9 December 2026

GitHub Actions Quality Checks run **#140**, run ID **48000345015**, completed with **FAILURE** for PR merge ref **05c79265898cb89dea78f0ea19dc63806c5ce645**, which merges PR head **e43a6e4dae65ce74d639f4cdc67f0433102eff63** into base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**. Dependency installation and pinned `@grpc/grpc-js` lock verification passed. The production dependency audit `npm audit --omit=dev --audit-level=high` failed on critical `websocket-driver <=0.8.2` (eight listed denial-of-service/memory-exhaustion advisories) and high `ws 8.0.0–8.22.2` (memory-exhaustion denial of service). Unit tests, TypeScript and production build were skipped. No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/48000345015

This run validates the latest observed PR head as of this review and confirms the production security gate remains blocking. It is software/security validation only; it provides no new sports-coverage or bookmaker-market evidence. PR #11 remains open and draft; it is not merged. The PR still changes 10 files: the Cricsheet audit workflow/script and its follow-up/runbook, the data-collection blueprint, competition-scope and global-discovery strategy, Stage 0 report, and the two Stage 1 registers. No new provider account entitlement, exhaustive catalogue pagination, upcoming six-sport payload, target-event bookmaker offer, complete bookmaker/event/market/selection tuple, observed market timestamp, independent result sample or data-rights approval was obtained. Existing Stage 0/Stage 1 dispositions remain unchanged: public six-category catalogue PASS (snapshot only); worldwide and country/competition completeness PARTIAL; pagination NOT TESTED; account entitlement BLOCKED; upcoming samples NOT TESTED; actual bookmaker-market availability NOT TESTED; verified sporting evidence and prediction eligibility BLOCKED. Odds remain market context only, never sporting evidence or model features.



## GitHub Actions recheck — current PR head, 11 December 2026

GitHub Actions Quality Checks run **#141**, run ID **48246175634**, is the latest pull-request workflow returned for the current PR head **4060d68d8f6362f97733f708ee609e8ae67c2789**. It completed with **FAILURE**. GitHub checked out merge ref **08f124a0d351239babc5e01d05cdfbe664d8ef09**, which merges the current PR head into base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The job log confirms:
- `npm ci` installed 385 packages and reported 10 total vulnerabilities (7 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` 1.13.6 override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 on critical `websocket-driver <=0.8.2` (eight listed denial-of-service/memory-exhaustion advisories) and high `ws 8.0.0–8.22.2` (unbounded automatic-pong memory-exhaustion advisory).
- Unit tests, TypeScript and production build were skipped because the dependency audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/48246175634

This is software/security validation only; it supplies no sports-coverage or bookmaker-market evidence. The current PR remains open, draft and unmerged. The PR still changes the same 10 files. The Stage 1 provider and public-access registers were inspected on the current branch and contain no newer authenticated provider entitlement, exhaustive global catalogue pagination, upcoming six-sport event sample, target-event bookmaker offer, complete bookmaker/event/market/selection identifier tuple, observed market timestamp, independent result sample or new rights approval. Their existing coverage dispositions therefore remain unchanged: public catalogue PASS (snapshot only); worldwide and country/competition completeness PARTIAL; pagination NOT TESTED; account entitlements BLOCKED; upcoming samples NOT TESTED; actual bookmaker-market availability NOT TESTED; verified sporting evidence and prediction eligibility BLOCKED. The last recorded ParlayAPI health observation remains the 5 December 2026 public observation documented above; it is not a fresh 11 December measurement. Odds remain market context only, never sporting evidence or model features.



## GitHub Actions recheck — current PR head, 12 December 2026

GitHub Actions Quality Checks run **#142**, run ID **48726523747**, completed with **FAILURE** on PR head **67eb07acc67a1facb3ad065182582a83161ef4c0** (the current branch HEAD at this review). The run was triggered by the 11 December documentation commit and is the latest completed pull-request workflow returned by GitHub.

The workflow job "Test, typecheck, and production build" completed with failure. Step summaries show:
- Set up job, checkout, Node.js setup and dependency installation: **success**.
- Pinned gRPC lock verification: **success**.
- Production dependency audit: **failure**.
- Unit tests, TypeScript check and production build: **skipped**.

The available job-step summary does not expose the full audit log in this review, so this entry does not independently restate dependency names, advisory counts or the precise audit exit text. The failure is confirmed; the exact current vulnerability detail should be taken from the run's job log, not inferred from prior runs.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/48726523747

This is software/security validation only. It provides no sports-coverage or bookmaker-market evidence. PR #11 remains open, draft and unmerged. Its head is **67eb07acc67a1facb3ad065182582a83161ef4c0**, with 115 commits and 10 changed files. The current ten-file scope remains the Cricsheet audit workflow/script and supporting documents, the six-sport blueprint, competition scope, global discovery strategy, Stage 0 report and two Stage 1 registers.

The Stage 1 provider and public-access registers were re-read at this head. They remain documentation-based screening and public documentation/catalogue checks; no authenticated provider payloads or account entitlements are verified. No new exhaustive global pagination, country/competition export, upcoming six-sport event samples, target-event bookmaker offer, complete bookmaker/event/market/selection identifier tuple, observed market timestamp, new independent result sample or rights approval is recorded. The last ParlayAPI source-health observation in the report remains generated on 5 December 2026; it is not a fresh 12 December measurement.

Current dispositions remain: public six-category catalogue **PASS — snapshot only**; worldwide and country/competition completeness **PARTIAL**; global pagination **NOT TESTED**; package/account entitlement **BLOCKED**; upcoming samples **NOT TESTED**; completed/historical samples **PARTIAL — bounded prior audits only**; sport-specific live field and identity/timestamp validation **PARTIAL — documentation/limited historical checks, no live six-sport payload validation**; independent result verification **PARTIAL — bounded prior checks only**; actual bookmaker-market availability **NOT TESTED**; complete bookmaker/event/market/selection identifiers and market timestamps **NOT TESTED**; data rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features.



## GitHub Actions recheck — current PR head, 13 December 2026

GitHub Actions Quality Checks run **48940641522** completed with **FAILURE** for PR #11. It was triggered by the current PR head **cab4009a84a50ee0725da8894ef64207fc44e714** and checked out merge commit **9d1836b85d3782719b6c000d132cf1c392a5d8d6**, merging that head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual job log confirms:
- Dependency installation succeeded: 385 packages added; npm reported 10 total vulnerabilities (7 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` 1.13.6 override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1.
- The production audit identified critical `websocket-driver <=0.8.2` with eight listed denial-of-service/memory-exhaustion advisories, and high `ws 8.0.0–8.22.2` with an unbounded automatic-pong memory-exhaustion advisory.
- Unit tests, TypeScript check and production build were skipped after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/48940641522

This is software/security validation only; it provides no event-coverage or bookmaker-market evidence. PR #11 remains open, draft and unmerged. Current PR head is **cab4009a84a50ee0725da8894ef64207fc44e714**, with 116 commits and 10 changed files. The branch is 116 commits ahead of main and one behind; the ten-file scope is unchanged.

The Stage 1 provider and public-access registers were re-read. They remain documentation-based screening and limited public catalogue checks. No authenticated provider entitlement or live six-sport payload has been added. No exhaustive global pagination, complete country/competition export, upcoming six-sport samples, event-linked bookmaker offer, complete bookmaker/event/market/selection identifier tuple, observed market timestamp, new independent result sample or new rights approval is recorded. The latest ParlayAPI source-health observation documented in the report remains dated 5 December 2026; it is not a fresh 13 December observation.

Current dispositions remain: public six-category catalogue **PASS — snapshot only**; worldwide and country/competition completeness **PARTIAL**; global pagination **NOT TESTED**; package/account entitlement **BLOCKED**; upcoming samples **NOT TESTED**; completed/historical samples **PARTIAL — bounded prior audits only**; sport-specific live fields and identity/timestamp validation **PARTIAL — documentation and limited historical checks, no live six-sport payload validation**; independent result verification **PARTIAL — bounded prior checks only**; actual bookmaker-market availability **NOT TESTED**; complete bookmaker/event/market/selection identifiers and market timestamps **NOT TESTED**; data rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features.


## GitHub Actions recheck — current PR head, 14 December 2026

GitHub Actions Quality Checks run **#144**, run ID **49076543019**, completed with **FAILURE** for PR #11 head **e51a15225e6d9731846ad4f86ffef1628f971809**. GitHub checked out merge commit **463063a5ecf2e1b33e1f7fa82bffbf84f965a64b**, merging that head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual workflow job log confirms:
- Dependency installation succeeded: 385 packages added; npm reported 10 total vulnerabilities (7 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` 1.13.6 override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1.
- Critical `websocket-driver <=0.8.2` was reported with eight listed denial-of-service/memory-exhaustion advisories.
- High `ws 8.0.0–8.22.2` was reported with an unbounded automatic-pong memory-exhaustion advisory.
- Unit tests, TypeScript check and production build were skipped after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/49076543019

This is software/security validation only; it provides no event-coverage or bookmaker-market evidence. PR #11 remains open, draft and unmerged. Current PR head is **e51a15225e6d9731846ad4f86ffef1628f971809**, with 117 commits and 10 changed files. The ten-file scope is unchanged.

The Stage 1 provider and public-access registers were re-read at this head. They still record documentation and public-catalogue screening, not authenticated account entitlement or live six-sport payload proof. No exhaustive global pagination, complete country/competition export, upcoming six-sport samples, target-event bookmaker offer, complete bookmaker/event/market/selection tuple, observed market timestamp, new independent result sample or new data-rights approval is recorded. The latest ParlayAPI source-health observation in these registers remains dated 5 December 2026; it is not a fresh 14 December observation.

Current dispositions remain: public six-category catalogue **PASS — snapshot only**; worldwide and country/competition completeness **PARTIAL**; global pagination **NOT TESTED**; package/account entitlement **BLOCKED**; upcoming samples **NOT TESTED**; completed/historical samples **PARTIAL — bounded prior audits only**; sport-specific live fields and identity/timestamp validation **PARTIAL — documentation and limited historical checks, no live six-sport payload validation**; independent result verification **PARTIAL — bounded prior checks only**; actual bookmaker-market availability **NOT TESTED**; complete bookmaker/event/market/selection identifiers and market timestamps **NOT TESTED**; data rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features.


## GitHub Actions recheck — current PR head, 15 December 2026

GitHub Actions Quality Checks run **#145**, run ID **49226262203**, completed **14 December 2026 at 06:20:50Z** with conclusion **FAILURE**. It is associated with PR #11 head **d9e2a5f7ccb8d11f109946b9478fc8507c15efdf**, the current branch HEAD at this review. GitHub checked out merge commit **f66da23a335cc13a6d9507511ee23fa022f4cf05**, merging that PR head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual job log confirms:
- Node.js **24.12.0** and npm **11.6.2** were used.
- `npm ci` installed 385 packages and reported 10 total vulnerabilities (7 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1.
- Critical `websocket-driver <=0.8.2` was reported with eight listed advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
- High `ws 8.0.0–8.22.2` was reported with GHSA-37g9-w4hg-h9qr (memory exhaustion via unbounded automatic pong responses).
- Unit tests, TypeScript check and production build were skipped after the production dependency audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/49226262203

This is software/security validation only; it supplies no sports-coverage or bookmaker-market evidence. The run is the latest completed pull-request workflow returned for the current head. PR #11 remains **open, draft and unmerged**. GitHub currently reports the PR as mergeable; the branch comparison is **118 commits ahead and 1 behind main**, with the same **10 changed files**. The latest PR head is d9e2a5f7ccb8d11f109946b9478fc8507c15efdf.

The Stage 1 provider and public-access registers were re-read at this head. They remain provider screening and bounded public-catalogue/health observations, not authenticated account entitlement or live six-sport event-market proof. The latest ParlayAPI source-health observation recorded in the registers remains generated on **5 December 2026**; it is not a fresh 15 December measurement. The public six-sport catalogue remains a snapshot and does not prove exhaustive worldwide coverage. The registry is configuration metadata; Betway Mozambique is marked `data_status=no_data`. The returned-source arithmetic discrepancy (40 returned versus 32 archive plus 14 pulse-only = 46) remains unresolved in the last recorded observation.

Updated dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded prior Cricsheet and football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No account credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


## GitHub Actions recheck — current PR head, 16 December 2026

GitHub Actions Quality Checks run **#146**, run ID **49482565680**, completed on **15 December 2026 at 06:49:48Z** with conclusion **FAILURE**. It was triggered for PR #11 head **0d596ddb0bfaba3767ef0f4b997b9d0c02bbd1d0**. GitHub checked out merge commit **2c85622cf115c5f49db81e29d455970b6784a077**, merging that head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual job log confirms:
- Node.js **24.12.0** and npm **11.6.2** were used.
- `npm ci` installed 385 packages and reported 10 total vulnerabilities (7 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1.
- Critical `websocket-driver <=0.8.2` was reported with eight advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
- High `ws 8.0.0–8.22.2` was reported with GHSA-37g9-w4hg-h9qr (memory exhaustion via unbounded automatic pong responses).
- Unit tests, TypeScript check and production build were skipped after the production dependency audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/49482565680

This is software/security validation only; it supplies no sports-coverage or bookmaker-market evidence. PR #11 remains **open, draft and unmerged**. At this review GitHub reports it **mergeable=true**. The PR has **119 commits and 10 changed files**; the current head is **0d596ddb0bfaba3767ef0f4b997b9d0c02bbd1d0**. Run #146 is the latest completed workflow and directly tests the current head.

The Stage 1 provider and public-access registers were re-read at this head. They remain provider screening and bounded public-catalogue/health observations, not authenticated account entitlement or live six-sport event-market proof. The latest ParlayAPI source-health observation recorded in the registers remains generated on **5 December 2026**; it is not a fresh 16 December measurement. The public six-sport catalogue remains a snapshot and does not prove exhaustive worldwide coverage. The bookmaker registry is configuration metadata; Betway Mozambique is marked `data_status=no_data`. The returned-source arithmetic discrepancy (40 returned versus 32 archive plus 14 pulse-only = 46) remains unresolved in the last recorded observation.

Updated dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded prior Cricsheet and football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No account credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.



## GitHub Actions recheck — current PR head, 17 December 2026

GitHub Actions Quality Checks run **#147**, run ID **49733926531**, completed on **16 December 2026 at 06:20 UTC** with conclusion **FAILURE**. The run is associated with PR #11 head **25ea445acbe94b19af3e6d693129173cb5be4924**, the current PR head reviewed on 17 December. GitHub checked out merge commit **b7937a37355e26763c6a1936f9fb48c9de81d24d**, merging that head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual job log confirms:
- Node.js **24.12.0** and npm **11.6.2** were used.
- `npm ci` installed 385 packages and reported **11 total vulnerabilities** (8 moderate, 1 high, 2 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **2 production vulnerabilities** (1 high, 1 critical).
- Critical `websocket-driver <=0.8.2` was reported with eight advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
- High `ws 8.0.0–8.22.2` was reported with GHSA-37g9-w4hg-h9qr (memory exhaustion via unbounded automatic pong responses).
- Unit tests, TypeScript check and production build were skipped after the production dependency audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/49733926531

This is software/security validation only; it supplies no sports-coverage or bookmaker-market evidence. PR #11 remains **open, draft and unmerged**. GitHub currently reports **mergeable=true**. The PR head is **25ea445acbe94b19af3e6d693129173cb5be4924**, with **120 commits ahead of main, 1 behind**, and **10 changed files**. The ten files remain the Cricsheet audit workflow/script and supporting documents, the six-sport blueprint, competition scope, global discovery strategy, Stage 0 report and two Stage 1 registers.

The Stage 1 provider and public-access registers were inspected at this head. They remain documentation screening and bounded public catalogue/health observations, not authenticated account entitlement or live six-sport event-market proof. The latest ParlayAPI source-health observation recorded in the registers remains dated **5 December 2026**: 46 total sources, 40 returned, 32 archive, 14 pulse-only; reachability 42 OK / 3 degraded / 1 breach; price-write 30 OK / 1 degraded / 1 breach / 14 missing. The 40-returned versus 32-plus-14 classification discrepancy remains unresolved. The public six-category catalogue is a snapshot, not an exhaustive worldwide country/competition export or pagination test. Betway Mozambique remains marked `data_status=no_data`. No authenticated event request or metered odds request was made.

Updated dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded prior Cricsheet and football audits only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No account credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.



## GitHub Actions recheck — current PR head, 18 December 2026

GitHub Actions Quality Checks run **#148**, run ID **49991874399**, completed on **17 December 2026 at 06:26 UTC** with conclusion **FAILURE**. It was triggered for the current PR #11 head **94262d78314ffa65f3b7b3bff91561d478b5d15d**. The job checked out merge commit **2d1d6b32b4c772f68432e6022dfa05e22c610bc4**, merging this head with base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

The actual job log confirms:
- Node.js **24.12.0** and npm **11.6.2**.
- `npm ci` installed 385 packages and reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical).
- Critical Vite **8.3.0–8.3.6**: GHSA-p4f5-76q4-ffq7, network-exposed development server remote-code-execution advisory.
- Critical `websocket-driver <=0.8.2`: eight listed denial-of-service/memory-exhaustion advisories (GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv).
- High `ws 8.0.0–8.22.2`: GHSA-37g9-w4hg-h9qr, memory exhaustion via unbounded automatic pong responses.
- Unit tests, TypeScript check and production build were skipped after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/49991874399

This is software/security validation only; it supplies no event-coverage or bookmaker-market evidence. PR #11 remains **open, draft and unmerged**. GitHub reports **mergeable=true**. The current PR head is **94262d78314ffa65f3b7b3bff91561d478b5d15d**; the PR has **121 commits and 10 changed files**. The current branch comparison reports **121 commits ahead and 1 behind main**. The ten-file scope remains unchanged.

The Stage 1 provider proof-of-coverage and public-access registers were inspected. They remain documentation-based screening and bounded public catalogue/health observations, not authenticated package/account entitlement or live six-sport event-market proof. The latest ParlayAPI health observation recorded in the registers remains dated **5 December 2026**; it is not a fresh 18 December measurement. The public catalogue is a six-category snapshot, not an exhaustive worldwide country/competition export or completed pagination test. The public bookmaker registry is configuration metadata; Betway Mozambique is recorded as `data_status=no_data`. The 40-returned versus 32 archive plus 14 pulse-only source-count discrepancy remains unresolved.

Updated dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


## GitHub Actions recheck — current PR head, 19 December 2026

GitHub Actions Quality Checks run **#149**, run ID **50238133551**, completed on **18 December 2026 at 06:13 UTC** with conclusion **FAILURE**. The run is associated with PR #11 head **6ec3aaddd3abef4b1c91d51a40f44afae422b341** and checked out merge commit **0fb15aa55b4ec3ad21c83f3a8dffc04bede94ce1**.

The actual job log and step results confirm:
- Node.js **24.12.0** and npm **11.6.2**.
- `npm ci` installed 385 packages and reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical).
- Critical Vite **8.3.0–8.3.6**, advisory **GHSA-p4f5-76q4-ffq7**, concerning remote code execution through a network-exposed development server.
- Critical `websocket-driver <=0.8.2`, with eight listed denial-of-service/memory-exhaustion advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
- High `ws 8.0.0–8.22.2`, advisory **GHSA-37g9-w4hg-h9qr**, memory exhaustion via unbounded automatic pong responses.
- Unit tests, TypeScript check and production build were skipped after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/50238133551

This is software/security validation only; it supplies no event-coverage or bookmaker-market evidence. PR #11 remains **open, draft and unmerged**. GitHub currently reports **mergeable=true**. The current PR head remains **6ec3aaddd3abef4b1c91d51a40f44afae422b341**, with **122 commits and 10 changed files**. The exact ten changed paths were rechecked and are unchanged.

The Stage 1 provider proof-of-coverage and public-access registers were inspected. No new provider entitlement, live event sample, event-linked bookmaker offer, complete bookmaker/event/market/selection tuple, independent result sample or rights approval was found. The latest ParlayAPI health observation recorded in the registers remains dated **5 December 2026**; it is not a fresh 19 December measurement. The public six-category catalogue remains a snapshot, not an exhaustive worldwide country/competition export or completed pagination test. The public bookmaker registry remains configuration metadata; Betway Mozambique is recorded as `data_status=no_data`. The 40-returned versus 32 archive plus 14 pulse-only source-count discrepancy remains unresolved.

Updated dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


### PR metadata correction — 19 December 2026

A post-commit PR metadata refresh returned **mergeable=false** (the pre-update metadata response had returned true). The cause is not supplied by the connector and has not been established; do not label this a confirmed merge conflict. PR #11 remains open, draft and unmerged. The report-only commit **bf1b88799924b4a31a5aeab016eda5f7d84826ea** is the current head, with 123 commits and 10 changed files. No completed workflow is currently associated with this new report commit; run #149 above tested its parent head, not this documentation update.

## GitHub Actions recheck — current PR head, 20 December 2026

GitHub PR #11 was re-read directly. It remains **OPEN, DRAFT and UNMERGED**. Its current head is **26f46878fd161651d7ae6efc8a1a52138ee1731d** on `docs/six-sport-data-collection-blueprint`; GitHub reports **124 commits** and **10 changed files**. The exact changed paths were re-enumerated and remain the same ten documentation/audit files. GitHub currently reports **mergeable=true**. This supersedes the earlier 19 December mergeability observation of false; no merge conflict is currently indicated by the latest metadata.

The latest workflow associated with this exact PR head is Quality Checks run **#151**, run ID **50456927642**, completed **19 December 2026 at 06:55 UTC** with conclusion **FAILURE**. It checked out PR merge commit **5897543bb831f7dadfe22ac2cd6db9589563cb65**, which merges head `26f46878fd161651d7ae6efc8a1a52138ee1731d` into base commit `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`.

The actual job steps and full log confirm:
- Node.js **24.12.0** and npm **11.6.2**.
- `npm ci` installed **385 packages** and reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned `@grpc/grpc-js` **1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical):
  - Critical Vite **8.3.0–8.3.6**, **GHSA-p4f5-76q4-ffq7**, network-exposed development-server remote-code-execution advisory.
  - Critical `websocket-driver <=0.8.2`, with eight listed advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
  - High `ws 8.0.0–8.22.2`, **GHSA-37g9-w4hg-h9qr**, memory exhaustion via unbounded automatic pong responses.
- Unit tests, TypeScript check and production build were **SKIPPED** after the production audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/50456927642

This run is software/security validation only and supplies no event-coverage or bookmaker-market evidence.

The Stage 1 provider proof-of-coverage and public-access registers were re-read. No new authorised account entitlement, live event sample, event-linked bookmaker offer, complete bookmaker/event/market/selection identifier tuple, observed market timestamp, independent six-sport result sample or broader data-rights approval was found. The latest ParlayAPI health observation recorded in the registers remains dated **5 December 2026**; it is not a fresh 20 December measurement. The public six-category catalogue remains a snapshot, not an exhaustive worldwide country/competition export or completed pagination test. The public bookmaker registry remains configuration metadata; Betway Mozambique is recorded as `data_status=no_data`. The 40-returned versus 32 archive plus 14 pulse-only source-count discrepancy remains unresolved.

Current evidence dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.

### Post-update PR metadata recheck — 20 December 2026

After the Stage 0 report commit, a fresh PR metadata response returned **mergeable=false** (the immediately preceding response had returned true). PR #11 remains **open, draft and unmerged**; the latest head is the report-only commit `a1b2af1c69a7ac655180dd1dd5e5a14d0fed4ed1`, with **125 commits and 10 changed files**. GitHub has not supplied a cause for the changing mergeability flag. Treat mergeability as **UNRESOLVED / fluctuating**, not as a confirmed merge conflict. No completed workflow is associated with this new report commit at the time of this check.

## GitHub Actions recheck — current PR head, 21 December 2026

GitHub Actions Quality Checks run **#153**, run ID **50592001096**, completed on **20 December 2026 at 06:36 UTC** with conclusion **FAILURE**. The run is associated with PR #11's exact current head **fd220bfa8c769c4ccb092f482074a1c76b9addc1** and merge commit **f18187f8129e66f7c3c166f6e5169839b454c20a** (base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**).

The actual job-step results and full job log confirm:
- Node.js **24.12.0**, npm **11.6.2**; npm ci installed **385 packages**.
- npm reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned **@grpc/grpc-js 1.13.6** override and lock verification passed.
- npm audit --omit=dev --audit-level=high failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical):
  - Critical Vite **8.3.0–8.3.6**, **GHSA-p4f5-76q4-ffq7**, network-exposed development-server remote-code-execution advisory.
  - Critical **websocket-driver <=0.8.2**, with eight listed advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
  - High **ws 8.0.0–8.22.2**, **GHSA-37g9-w4hg-h9qr**, memory exhaustion via unbounded automatic pong responses.
- Unit tests, TypeScript check and production build were **SKIPPED** after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/50592001096

PR #11 was re-read directly and remains **OPEN, DRAFT and UNMERGED**. Current head is **fd220bfa8c769c4ccb092f482074a1c76b9addc1**, with **126 commits and 10 changed files**. GitHub reports **mergeable=true** in the current PR response. The exact ten changed paths were re-enumerated; they remain the same documentation and isolated Cricsheet audit files.

The Stage 1 provider proof-of-coverage and public-access registers were inspected. No new authenticated package/account entitlement, upcoming event sample, event-linked bookmaker offer, complete bookmaker/event/market/selection tuple, observed market timestamp, independent six-sport result sample or broader data-rights approval was found. The latest ParlayAPI health observation recorded in the registers remains dated **5 December 2026**; it is not a fresh 21 December measurement. The public six-category catalogue remains a snapshot, not an exhaustive worldwide country/competition export or completed pagination test. The public bookmaker registry remains configuration metadata; Betway Mozambique is recorded as data_status=no_data. The 40-returned versus 32 archive plus 14 pulse-only source-count discrepancy remains unresolved.

Current evidence dispositions:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no broader OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

This run is software/security validation only; it provides no event-coverage or bookmaker-market evidence. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.
### Post-update PR metadata recheck — 21 December 2026

After recording run #153, GitHub returned a fresh PR #11 metadata response with **mergeable=false** (the response immediately before the report update had returned true). PR #11 remains **open, draft and unmerged**. The latest head is the report-only commit **2b750238a2c0b23e5b1cf22520ef20be1549da5b**, with **127 commits and 10 changed files**. The changing mergeability value has no supplied cause; record it as **UNRESOLVED / fluctuating**, not as a confirmed merge conflict. No completed workflow was returned for the new report commit at this recheck.

## GitHub Actions and PR recheck — 22 December 2026

A fresh direct GitHub PR/API review confirms PR #11 remains **OPEN, DRAFT and UNMERGED**. Current head: **5d9ea4c415dd7e69e7f1c65097634c3859663c84** on `docs/six-sport-data-collection-blueprint`; GitHub reports **128 commits**, **10 changed files**, and **mergeable=true**. The ten changed paths remain the same documentation and isolated Cricsheet audit files. This current metadata supersedes earlier report entries that described head `2b750238...` as the latest head and mergeability as unresolved.

The latest completed workflow is Quality Checks **run #155**, run ID **50742364603**, created **21 December 2026 at 06:22:20 UTC**, conclusion **FAILURE**, associated with the exact current PR head **5d9ea4c415dd7e69e7f1c65097634c3859663c84**. Its checkout was PR merge commit **5a195d95a0092cd5c28547f871e9e8fdd0a5ef8a**, merging that head into base **e9ff0e8f15ca4ea331d889a7af823b8f756e6e71**.

Actual job steps and full log confirm:
- Node.js **24.12.0**, npm **11.6.2**; `npm ci` installed **385 packages**.
- npm reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned **@grpc/grpc-js 1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical):
  - Critical Vite **8.3.0–8.3.6**, **GHSA-p4f5-76q4-ffq7**, network-exposed development-server remote-code-execution advisory.
  - Critical **websocket-driver <=0.8.2**, with eight listed advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
  - High **ws 8.0.0–8.22.2**, **GHSA-37g9-w4hg-h9qr**, memory exhaustion via unbounded automatic pong responses.
- Unit tests, TypeScript check and production build were **SKIPPED** after the production audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/50742364603

Run #154 (ID **50742346799**) also completed with failure immediately before run #155, against head **2b750238a2c0b23e5b1cf22520ef20be1549da5b**. Run #155 is the latest and directly tests the current PR head.

The Stage 1 provider proof-of-coverage and public-access registers were re-read at the current branch head. They remain documentation-based screening and bounded public metadata observations; no new authenticated package/account entitlement, live upcoming event payload, event-linked bookmaker offer, complete bookmaker/event/market/selection identifier tuple, observed market timestamp, independent six-sport result sample or broader rights approval was found. The latest ParlayAPI health observations documented in the registers are public monitoring metadata, not event-market proof; no new authorised account or live event-market response was captured. The public six-category catalogue is a snapshot, not an exhaustive worldwide country/competition export or completed pagination test. The registers document free candidates and their restrictions, but candidate documentation is not a completed sample test or production approval.

Current evidence dispositions remain:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet structural audits and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — documentation/schema and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no complete OctaNet-specific legal/account approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. CI is software/security validation only and does not prove global coverage. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


## GitHub Actions and PR recheck — 23 December 2026

A fresh GitHub connector review confirms PR #11 is **OPEN, DRAFT and UNMERGED**. The PR head is **c116e9a776b56645c892e77e772840b96216b70d** on `docs/six-sport-data-collection-blueprint`; GitHub reports **129 commits** and **10 changed files**. The exact changed paths were enumerated: `.github/workflows/cricsheet-archive-audit.yml`, `docs/CRICSHEET-ARCHIVE-FOLLOW-UP.md`, `docs/CRICSHEET-LOCAL-AUDIT-RUNBOOK.md`, `docs/DATA-COLLECTION-BLUEPRINT.md`, `docs/FIRST-RELEASE-COMPETITION-SCOPE.md`, `docs/GLOBAL-BETTABLE-EVENT-DISCOVERY-STRATEGY.md`, `docs/STAGE-0-GLOBAL-COVERAGE-EXECUTION-REPORT.md`, `docs/STAGE-1-PROVIDER-PROOF-OF-COVERAGE.md`, `docs/STAGE-1-PUBLIC-ACCESS-TEST-REGISTER.md` and `scripts/cricsheet-archive-audit.py`. GitHub currently reports **mergeable=true**. No merge was performed.

The latest workflow returned for the exact PR head is Quality Checks **run #156**, run ID **50988912802**, completed **22 December 2026 at 06:18 UTC**, conclusion **FAILURE**. The workflow checked out PR merge commit **8eb1aefa8a488756cd99ae49c2b89bae0c74a2ea**, merging head `c116e9a...` into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`.

The actual job steps and decoded job log confirm:
- Node.js **24.12.0**, npm **11.6.2**; `npm ci` installed **385 packages**.
- npm reported **12 total vulnerabilities** (8 moderate, 1 high, 3 critical).
- The pinned **@grpc/grpc-js 1.13.6** override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1 and reported **3 production vulnerabilities** (1 high, 2 critical): Vite **8.3.0–8.3.6**, critical advisory **GHSA-p4f5-76q4-ffq7**; **websocket-driver <=0.8.2**, critical with eight advisories; and **ws 8.0.0–8.22.2**, high advisory **GHSA-37g9-w4hg-h9qr**.
- Unit tests, TypeScript check and production build were **SKIPPED** after the audit failed.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/50988912802

The two Stage 1 registers were re-read: `docs/STAGE-1-PROVIDER-PROOF-OF-COVERAGE.md` and `docs/STAGE-1-PUBLIC-ACCESS-TEST-REGISTER.md`. Their evidence remains documentation-based screening and bounded public observations. No authorised package/account entitlement, complete worldwide catalogue pagination export, live upcoming-event payload across the six sports, event-linked bookmaker offer, complete bookmaker/event/market/selection identifier tuple, market observation timestamp, independent six-sport result sample or comprehensive OctaNet data-rights approval was found. No fresh ParlayAPI account or market observation was present; the previously recorded monitoring observation remains stale and must not be represented as a current test.

Evidence dispositions remain: public six-sport catalogue **PASS (snapshot only)**; worldwide completeness and country/competition coverage **PARTIAL**; global pagination **NOT TESTED**; account entitlements **BLOCKED**; upcoming six-sport samples **NOT TESTED**; completed/historical samples **PARTIAL (bounded Cricsheet structural audits and prior football work only)**; sport-specific live fields and identity/timestamp checks **PARTIAL**; independent result verification **PARTIAL (bounded prior football cross-check only)**; actual bookmaker-market availability **NOT TESTED**; complete bookmaker/event/market/selection IDs and market timestamps **NOT TESTED**; data rights **PARTIAL / NOT APPROVED**; verified sporting evidence **BLOCKED**; prediction eligibility **BLOCKED**.

Cricsheet's executed audit is limited to the named historical SA20 and CSA T20 Challenge archives. It establishes parsing and specified structural checks only, not completeness of either competition, independent correctness of results, live fixtures, bookmaker markets, or product rights. The CSA `player_of_match` omissions remain a feature-specific metadata limitation; do not impute them.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. CI is software validation only and does not prove worldwide coverage. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


## GitHub Actions and PR recheck — 24 December 2026

A fresh GitHub connector review confirms PR #11 remains **OPEN, DRAFT and UNMERGED**. The current PR head at the start of this review was **1f5b2bed0562c643ae45bd5775c153749ac5e5f4** on `docs/six-sport-data-collection-blueprint`; GitHub reports **130 commits**, **10 changed files**, and **mergeable=true**. The ten changed paths were enumerated and are unchanged: the Cricsheet audit workflow, script and supporting documentation; the six-sport/global discovery documents; and the Stage 0 and two Stage 1 registers. No merge was performed.

The latest workflow returned for that exact head is Quality Checks **run #157**, run ID **51265210682**, completed **23 December 2026 at 06:23 UTC**, conclusion **FAILURE**. The job checked out the PR merge ref for head `1f5b2bed...` into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`.

The actual job-step summary and decoded log confirm:
- Node.js **24.12.0**, npm **11.6.2**; `npm ci` installed **385 packages**.
- npm reported **13 total vulnerabilities**: 8 moderate, 2 high and 3 critical.
- The pinned `@grpc/grpc-js 1.13.6` override/lock verification passed.
- `npm audit --omit=dev --audit-level=high` failed with exit code 1. The production audit listed **4 vulnerabilities (2 high, 2 critical)**:
  - **es-toolkit >=1.26.0 <1.53.1**, high, **GHSA-mc5p-3gj7-h877** (attacker-controlled template/options compiled into executable source).
  - **Vite 8.3.0–8.3.6**, critical, **GHSA-p4f5-76q4-ffq7**.
  - **websocket-driver <=0.8.2**, critical, with eight listed advisories: GHSA-c4gv-fww2-jp3r, GHSA-v36f-rjg3-3v46, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-mxfr-rg9v-vp3c and GHSA-pgmr-8h6h-x8vv.
  - **ws 8.0.0–8.22.2**, high, **GHSA-37g9-w4hg-h9qr**.
- Unit tests, TypeScript check and production build were **SKIPPED** after the audit failure.
- No dependency remediation was performed.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/51265210682

The two Stage 1 registers were re-read at the branch head. They contain no new authorised package/account entitlement, exhaustive worldwide catalogue pagination, upcoming six-sport event samples, event-linked bookmaker offer, complete bookmaker/event/market/selection identifier tuple, market observation timestamp, new independent six-sport result sample or comprehensive OctaNet data-rights approval. The latest ParlayAPI source-health observation recorded in the registers remains **5 December 2026**; it is stale and is not a fresh 24 December check. The public six-category catalogue remains a snapshot rather than exhaustive worldwide country/competition proof. The public bookmaker registry remains configuration metadata; Betway Mozambique is recorded as `data_status=no_data`. The 40-returned versus 32 archive plus 14 pulse-only discrepancy remains unresolved.

A necessary correction to the prior report history: the PR API's current head/commit count is authoritative for this run (**1f5b2bed... / 130 commits**). Earlier historical entries in this report describe earlier heads and should not be read as current metadata.

Current evidence dispositions remain:
- Public six-category catalogue: **PASS — snapshot only**.
- Worldwide completeness and country/competition coverage: **PARTIAL**; no exhaustive global export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account-level proof.
- Upcoming six-sport event samples: **NOT TESTED**.
- Completed/historical samples: **PARTIAL — bounded Cricsheet structural audits and prior football work only**.
- Sport-specific live fields and identity/timestamp validation: **PARTIAL — schema/documentation and bounded historical checks; no live six-sport payload validation**.
- Independent result verification: **PARTIAL — bounded prior football cross-check only; no new six-sport independent result sample**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observed market timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no comprehensive OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Cricsheet's executed audit remains limited to the named historical SA20 and CSA T20 Challenge archives. It establishes parsing and specified structural checks only, not worldwide cricket completeness, independent correctness of results, live fixtures, bookmaker markets or product rights. The CSA `player_of_match` omissions remain a feature-specific metadata limitation; do not impute them.

Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. Odds remain market context only, never sporting evidence or model features. CI is software/security validation only and does not prove worldwide coverage. No credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment was performed.


## Public ParlayAPI diagnostic recheck — 24 December 2026

Fresh public no-key HTTP reads were made on 24 Dec; this is a new observation, not the stale 5 Dec register entry.

- `GET /v1/meta/source-quality` returned a JSON response generated at **2026-12-24T06:15:19.726Z** for a 10-minute window: **47 total sources, 40 returned, 0 archive, 47 pulse-only, 0 latest-state**; reachability **46 OK / 0 degraded / 1 breach**; price-write **0 OK / 0 degraded / 0 breach / 0 stale / 47 missing**. The returned count (40) does not reconcile with 0 archive + 47 pulse-only = 47. This is a significant deterioration from the last recorded 5 Dec observation (32 archive and 30 price-write OK, 14 missing), but remains aggregator-wide health metadata, not target-event market evidence.
- `GET /v1/sports` returned a public catalogue snapshot with active examples in basketball (NBA/WNBA/NCAAB/EuroLeague), tennis (ATP/WTA), golf (PGA Championship), cricket (IPL/Test), rugby (NRL Rugby League) and soccer (including FIFA World Cup and domestic competition keys). This confirms category examples only. It does not prove exhaustive worldwide competition coverage, Rugby Union/Sevens coverage, or pagination completeness.
- `GET /v1/bookmakers` was fetched, but the web extraction exposed only the initial part of the registry; no complete current registry audit or event-linked offer is claimed.
- The no-auth NBA odds preview endpoint `/v1/try/basketball_nba/odds` returned a JSON demo wrapper. The extracted response was truncated before any complete event/bookmaker/market/selection record could be inspected; therefore this does **not** upgrade actual bookmaker-market availability from **NOT TESTED**.
- Current ParlayAPI public documentation (updated 22 Dec) advertises a Free tier of 1,000 credits/month without a card and a no-auth preview capped at five events / 60 requests per hour. This is public plan documentation, not an OctaNet account entitlement or evidence of sustained six-sport access. The same documentation states that availability varies by sport, market and time; customer-facing/public display, redistribution and derived-product rights require separate agreement. No signup, credential, paid request or metered call was made.

Updated interpretation: public catalogue remains **PASS — snapshot only**; global/country/competition completeness **PARTIAL**; global pagination **NOT TESTED**; account entitlement **BLOCKED**; upcoming six-sport samples **NOT TESTED**; event-level bookmaker market tuple **NOT TESTED**; current aggregator source health **PARTIAL — adverse 24 Dec observation**; rights **PARTIAL / NOT APPROVED**. No new independent sporting-result sample was obtained. Odds remain market context only, never sporting evidence or model features.

Public references:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/v1/try/basketball_nba/odds
- https://api.parlay-api.com/getting-started
- https://parlay-api.com/pricing


## Public provider recheck — 25 December 2026

Fresh public documentation and diagnostic review was performed on 25 Dec 2026. No authenticated account was used, no API key was requested, and no metered odds or event request was made.

| Test ID | Source / scope | Status | Actual evidence and limitation |
|---|---|---|---|
| PUB-PARLAY-ARCHIVE-HEALTH-2026-12-25 | Public no-key `GET /v1/meta/source-quality` | **PARTIAL — archive/source-health metadata** | Retrieved in this review; payload generated **2026-12-24T06:15:19.726Z** for a 10-minute window. 47 total / 40 returned; archive 0; latest-state 0; pulse-only 47; reachability 46 OK / 0 degraded / 1 breach; price-write 0 OK / 0 degraded / 0 breach / 0 stale / 47 missing. Returned count 40 does not reconcile with 47 pulse-only. This endpoint describes archive/latest-state write visibility and reachability; it is not a target-event offer. |
| PUB-PARLAY-LIVE-STATUS-2026-12-25 | Public live status snapshot | **PARTIAL — recent aggregator activity** | Publisher status search snapshot measured **2026-12-25T03:49:09Z**: 22/23 odds sources in range (15m), 41,943 odds writes in 15m, maximum 33 sports per source, 548,351 live prop writes and 278,284 archived prop closing lines in the preceding hour. The page says source health reflects each book's latest write, not every quote or endpoint. These aggregate counts do not identify an OctaNet target event or establish six-sport worldwide market coverage. They are not contradictory to the archive endpoint's 0 archive-source count because the surfaces measure different activity/retention signals. |
| PUB-PARLAY-SIXSPORT-CATALOGUE-2026-12-25 | Public no-key `GET /v1/sports` | **PASS — catalogue snapshot only / PARTIAL global coverage** | Current public response includes examples for soccer, tennis, basketball, golf, cricket and Rugby League. Rugby Union/Sevens are not established by the observed rugby key (`rugbyleague_nrl`). No exhaustive global pagination, country/competition completeness export or upcoming-event sample was performed. |
| PUB-PARLAY-BOOKMAKER-REGISTRY-2026-12-25 | Public no-key `GET /v1/bookmakers` | **PARTIAL — registry/configuration only** | Current registry includes active source entries but explicitly marks Betway Mozambique (`betway_mz`) and Bookmaker.eu (`bookmaker_eu`) as `data_status=no_data`. A configured bookmaker is not proof of a live offer on a specific event. |
| PUB-PARLAY-MARKET-TUPLE-2026-12-25 | Event-linked bookmaker offer | **NOT TESTED** | No complete real event/bookmaker/market/selection identifier tuple, price, market status and observation timestamp was obtained. Public aggregate source activity is insufficient. |
| PUB-PARLAY-ACCESS-RIGHTS-2026-12-25 | Free tier and data rights | **PARTIAL / BLOCKED** | Public documentation advertises a no-card free tier and limited public previews, but account-specific package entitlement remains BLOCKED. Docs distinguish narrow h2h widget display with attribution from broader display, redistribution, sublicensing, derived products and SLA requiring separate terms. No OctaNet-specific rights approval. |

### Updated interpretation

The public live status shows substantial recent aggregate feed activity, but the separate source-quality endpoint still reports no archive-backed priced rows and 47 pulse-only sources. Do not collapse these measurements: live activity does not establish archived price availability, and neither establishes an event-level market. The 40-returned versus 47-pulse-only discrepancy remains unresolved.

Updated disposition: six-sport catalogue **PASS — snapshot only**; worldwide/country/competition completeness **PARTIAL**; global pagination **NOT TESTED**; account entitlement **BLOCKED**; upcoming six-sport event samples **NOT TESTED**; completed/historical samples **PARTIAL** from bounded prior work; sport-specific live fields and event identity/timestamp checks **PARTIAL — documentation only**; independent result verification **PARTIAL** from bounded prior football/Cricsheet work; actual bookmaker-market availability and complete bookmaker/event/market/selection identifiers/timestamps **NOT TESTED**; data rights **PARTIAL / NOT APPROVED**; verified sporting evidence and prediction eligibility **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/status
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://api.parlay-api.com/faq



## Verification recheck — 26 December 2026

### GitHub PR and Actions

A fresh GitHub connector check confirms PR #11 remains **OPEN and DRAFT**; the PR description explicitly says it is intentionally unmerged. The branch comparison against `main` reports **133 commits ahead, 1 behind**, and exactly the same ten added paths (the Cricsheet audit workflow/script and supporting documentation, six-sport discovery documents, Stage 0 report and two Stage 1 registers). No merge or production change was made. GitHub's current mergeability flag was not returned by the available PR search response in this check; do not infer it from the earlier value.

Quality Checks **run #160**, run ID **51743171668**, completed **25 December 2026** with conclusion **FAILURE**. The job log checked out merge ref `9c818d1f8a83f43c06a9a9d499991be624d4a105`, which merges PR head `94d2e768de0bae3bd5ad853b35773a41e63b7ff3` into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. Node 24.12.0/npm 11.6.2; `npm ci` installed 385 packages; the pinned `@grpc/grpc-js 1.13.6` lock verification passed. The production audit failed with four production vulnerabilities (2 high, 2 critical): `es-toolkit >=1.26.0 <1.53.1` (GHSA-mc5p-3gj7-h877), Vite 8.3.0–8.3.6 (GHSA-p4f5-76q4-ffq7), `websocket-driver <=0.8.2` (eight advisories listed in the job log), and `ws 8.0.0–8.22.2` (GHSA-37g9-w4hg-h9qr). npm reported 13 total vulnerabilities (8 moderate, 2 high, 3 critical). Unit tests, TypeScript and production build were **SKIPPED** after the audit failure. No remediation was performed. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/51743171668

### Fresh ParlayAPI public diagnostics — 26 December review

A new unauthenticated read of `GET /v1/meta/source-quality` returned payload generated **2026-12-25T06:54:43.681Z** for a 10-minute window: **47 total sources, 40 returned, 34 archive, 13 pulse-only, 0 latest-state**; reachability **44 OK / 3 degraded / 0 breach**; archive price-write **33 OK / 1 degraded / 0 breach / 0 stale / 13 missing**. The returned count (40) still does not reconcile with 34 archive + 13 pulse-only = 47. Compared with the last recorded 24 Dec observation (0 archive, 47 pulse-only, 0 price-write OK, 47 missing), this is a material recovery in archive-backed price-write visibility. It remains aggregator-wide source-health metadata, not proof of any target event's bookmaker offer or of six-sport global market coverage.

The current public `GET /v1/sports` snapshot again shows active keys for soccer, tennis, basketball, golf, cricket and Rugby League. The visible rugby key is `rugbyleague_nrl`; this does not establish Rugby Union or Sevens. The public bookmaker registry still includes entries explicitly marked `data_status=no_data` (including Betway Mozambique). Registry/configuration is not an event-linked offer.

Official ParlayAPI documentation now describes a per-book/per-sport parser-coverage matrix generated from real ingest activity in a trailing window, with market-key counts indicating parser-observed activity rather than promises. This is useful discovery evidence, but the review did not obtain a complete six-sport per-book matrix or reconcile any parser cell to a specific OctaNet event and timestamp. The changelog records a 24 Dec fix so NBA/NFL arbitrage, EV and best-bets routes read every game for selected books; this is a provider product change, not OctaNet validation. The changelog also states that its source-history sampler stopped writing in May 2026, so no continuous post-May historical source-health series should be claimed.

References: https://parlay-api.com/v1/meta/source-quality ; https://parlay-api.com/v1/sports ; https://parlay-api.com/v1/bookmakers ; https://parlay-api.com/coverage ; https://parlay-api.com/changelog

### Updated evidence disposition

- Public six-sport catalogue: **PASS — active-key snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition completeness: **PARTIAL**; no exhaustive global export.
- Global catalogue/event pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised OctaNet account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier Cricsheet structural audits and football checks only.
- Sport-specific live fields and event identity/timestamp validation: **PARTIAL**; schema/documentation evidence, no live six-sport payload validation.
- Independent sporting-result verification: **PARTIAL**; no new six-sport independent sample.
- Aggregator source health: **PARTIAL — material archive price-write recovery in the 25 Dec generated snapshot**, but counts remain inconsistent and no target-event linkage.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and market observation timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no complete OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI is software validation only and does not prove global coverage. No account was created, no credentials were requested or exposed, no metered request or purchase was made, and no production integration, model/training change, data import, merge or deployment occurred.



## Verification recheck — 27 December 2026

### GitHub PR and branch

GitHub connector search confirms PR #11 remains **OPEN and DRAFT**; its description continues to state that it is intentionally unmerged. Comparison of `main` with `docs/six-sport-data-collection-blueprint` reports **134 commits ahead and 1 behind**. The exact ten changed paths remain unchanged: the Cricsheet audit workflow/script and supporting documentation, six-sport discovery documents, this Stage 0 report and the two Stage 1 registers. No merge, production integration or prediction/model/training change was made. The current PR search result does not expose head SHA or mergeability; no mergeability claim is made.

### GitHub Actions — latest verified run #161

Quality Checks run **#161**, ID **51908301540**, completed on 26 Dec 2026 with conclusion **FAILURE**. The actual job log shows checkout of merge ref `7baccc35dd897296628fb1c591f73b4730af5208`, merging PR head `c040743680fef896f8f868ebc9fb6805595f6791` into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. Node 24.12.0/npm 11.6.2; `npm ci` installed 385 packages; the pinned `@grpc/grpc-js 1.13.6` lock verification passed. `npm audit --omit=dev --audit-level=high` failed on four production vulnerabilities (2 high, 2 critical):
- `es-toolkit >=1.26.0 <1.53.1`, high, GHSA-mc5p-3gj7-h877.
- Vite 8.3.0–8.3.6, critical, GHSA-p4f5-76q4-ffq7.
- `websocket-driver <=0.8.2`, critical, eight advisories listed in the job log.
- `ws 8.0.0–8.22.2`, high, GHSA-37g9-w4hg-h9qr.

npm reported 13 total vulnerabilities (8 moderate, 2 high, 3 critical). Unit tests, TypeScript and production build were **SKIPPED** after the audit failure. No remediation was performed. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/51908301540

### Fresh ParlayAPI public diagnostics — 27 December 2026

A fresh unauthenticated web retrieval of `GET /v1/meta/source-quality` returned a payload generated **2026-12-27T04:03:11.286Z** for a 10-minute window: **48 total sources, 40 returned, 0 archive, 0 latest-state, 48 pulse-only**; reachability **48 OK / 0 degraded / 0 breach / 0 stale / 0 missing**; archive price-write **0 OK / 0 degraded / 0 breach / 0 stale / 48 missing**. The 40 returned-source count does not reconcile with 0 archive + 48 pulse-only. Compared with the 25 Dec generated snapshot recorded on 26 Dec (34 archive, 33 price-write OK, 13 pulse-only), this is a material regression in archive-backed price-write visibility. The response is roughly two hours old at this review and represents an aggregate 10-minute window, not a continuous historical series. Reachability pulses are not priced archive rows and do not establish event-level bookmaker availability.

The public `GET /v1/sports` response remains a catalogue snapshot with examples across soccer, tennis, basketball, golf, cricket and Rugby League. It does not prove exhaustive worldwide country/competition coverage, pagination completeness or Rugby Union/Sevens. The public bookmaker registry still includes sources explicitly marked `data_status=no_data`, including Betway Mozambique and Bookmaker.eu; registry configuration is not an event-linked offer.

The public parser-coverage matrix documentation describes per-book/per-sport distinct market-key counts based on observed ingest activity, which is useful as a provider-side discovery signal. The actual parser-coverage endpoint did not return accessible content in this review, so no current six-sport matrix values are claimed. Provider changelog entries dated 23–24 Dec describe parser, enumeration, stream and price-freshness changes; these are vendor change notes, not OctaNet tests. The changelog also says the source-history sampler stopped writing in May 2026; do not infer a continuous historical series from it.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/coverage
- https://parlay-api.com/changelog

### Updated evidence disposition

- Public six-sport catalogue: **PASS — active-key snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition completeness: **PARTIAL**; no exhaustive worldwide export.
- Global catalogue/event pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised OctaNet account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier Cricsheet structural audits and football checks only.
- Sport-specific live fields and event identity/timestamp validation: **PARTIAL**; schema/documentation only, no live six-sport payload validation.
- Independent sporting-result verification: **PARTIAL**; no new six-sport independent sample.
- Aggregator source health: **PARTIAL — current reachability pulses are healthy, but archive-backed price-write visibility regressed to 0/48 in this observation; source counts remain inconsistent and no target-event linkage exists**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and market observation timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no complete OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI is software/security validation only and does not prove worldwide coverage. No account was created, no credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment occurred.



## Verification recheck — 28 December 2026

### GitHub PR and branch

GitHub PR search confirms PR #11 remains **OPEN and DRAFT**, and the PR body states it is intentionally unmerged. The current comparison of `main` with `docs/six-sport-data-collection-blueprint` reports **135 commits ahead and 1 behind**, with the same ten changed paths. No mergeability value was exposed in the current PR search response; no mergeability claim is made. No merge or production change was made.

### GitHub Actions — new run #162

Quality Checks run **#162**, ID **52067615985**, completed on 27 Dec 2026 with conclusion **FAILURE**. The actual job log shows checkout of merge ref `9f117d101f8798279eba98e23c6e311278f51e88`, merging PR head `d25a8442c7c5a7d5f647def64a92f62c305b1497` into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. Node 24.12.0/npm 11.6.2; `npm ci` installed 385 packages; the pinned `@grpc/grpc-js 1.13.6` lock verification passed. `npm audit --omit=dev --audit-level=high` failed on the same four production vulnerabilities (2 high, 2 critical): `es-toolkit >=1.26.0 <1.53.1` (GHSA-mc5p-3gj7-h877), Vite 8.3.0–8.3.6 (GHSA-p4f5-76q4-ffq7), `websocket-driver <=0.8.2` (eight advisories listed in the job log), and `ws 8.0.0–8.22.2` (GHSA-37g9-w4hg-h9qr). npm again reported 13 total vulnerabilities (8 moderate, 2 high, 3 critical). Unit tests, TypeScript and production build were **SKIPPED** after the audit failure. No remediation was performed. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/52067615985

### ParlayAPI public source-quality recheck

A fresh retrieval during this review of `GET /v1/meta/source-quality` exposed a payload generated at **2026-12-27T06:14:52.658Z**, for a 10-minute window. It reports **48 total sources, 40 returned, 34 archive sources, 14 pulse-only sources, 0 latest-state sources**; reachability **47 OK / 1 degraded / 0 breach / 0 stale / 0 missing**; archive price-write **34 OK / 0 degraded / 0 breach / 0 stale / 14 missing**. The returned count (40) does not reconcile with 34 archive + 14 pulse-only = 48. This corrects the earlier 27 Dec entry, which cited a 04:03 UTC payload reporting 0 archive and 48 pulse-only. The later payload indicates archive-backed write activity had recovered to 34 sources by 06:14 UTC on 27 Dec. **It is not a current 28 Dec measurement**: its generated timestamp is more than 24 hours old at this review. No continuous health trend can be inferred from these isolated snapshots.

The public sports catalogue remains a snapshot with examples in soccer, tennis, basketball, golf, cricket and Rugby League. The visible rugby key does not establish Rugby Union or Sevens. The bookmaker registry contains configured sources and entries explicitly marked `data_status=no_data`; neither configuration nor aggregate source health proves a target event's market. The documented per-book/per-sport parser-coverage matrix is based on observed ingest market keys, but the actual parser-coverage endpoint could not be retrieved in this review; no current six-sport matrix values are claimed.

ParlayAPI's current public pricing documentation says customer-facing products, public display, redistribution, resale, sublicensing and derived products require a separate signed agreement beyond limited internal-use rights. No OctaNet-specific rights approval is available. Public plan descriptions are not account entitlement proof.

References:
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/meta/parser-coverage?window_hours=72
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/coverage
- https://parlay-api.com/pricing
- https://parlay-api.com/changelog

### Updated evidence disposition

- Public six-sport catalogue: **PASS — active-key snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition completeness: **PARTIAL**; no exhaustive worldwide export.
- Global catalogue/event pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised OctaNet account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier Cricsheet structural audits and football checks only.
- Sport-specific live fields and event identity/timestamp validation: **PARTIAL**; schema/documentation only, no live six-sport payload validation.
- Independent sporting-result verification: **PARTIAL**; no new six-sport independent sample.
- Aggregator source health: **PARTIAL — latest retrieved snapshot is 27 Dec 06:14 UTC, with 34 archive sources and 34 successful archive price-write classifications; it is stale for 28 Dec and the returned-source arithmetic remains inconsistent**.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and market observation timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; separate signed agreement appears required for customer-facing/redistributed/derived use, and no OctaNet-specific approval exists.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI is software/security validation only and does not prove worldwide coverage. No account was created, no credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment occurred.



## Verification recheck — 29 December 2026

### GitHub PR and changed-file inventory

GitHub's current PR metadata confirms PR #11 remains **OPEN, DRAFT and UNMERGED**. The head branch is `docs/six-sport-data-collection-blueprint`, head SHA `ee42cb7dffe342a396d0da957ea73d911b490ebc`; the PR reports **136 commits** and **10 changed files**. GitHub currently reports `mergeable=true` (this supersedes earlier observations where mergeability was false or unavailable). The comparison against `main` reports **136 commits ahead and 1 behind**. The ten changed paths are unchanged: the workflow, Cricsheet follow-up/runbook, data collection blueprint, first-release scope, global discovery strategy, Stage 0 report, both Stage 1 registers and isolated audit script. No merge or production change was made.

### GitHub Actions — new run #163 on the current PR head

The workflow lookup for exact PR head `ee42cb7dffe342a396d0da957ea73d911b490ebc` returned Quality Checks run **#163**, ID **52243245785**, completed with **FAILURE**. Its job checked out merge ref `efe756e63c1d0cd4b04f005da2c4a60a5fe3f8f9`, which merges the current PR head into base `e9ff0e8f15ca4ea331d889a7af823b8f756e6e71`. The actual job steps show checkout, Node.js 24.12.0 setup, dependency installation and pinned `@grpc/grpc-js 1.13.6` lock verification passed. `npm ci` installed 385 packages. The production audit `npm audit --omit=dev --audit-level=high` failed on four production dependency findings: high `es-toolkit >=1.26.0 <1.53.1` (GHSA-mc5p-3gj7-h877); critical Vite 8.3.0–8.3.6 (GHSA-p4f5-76q4-ffq7); critical `websocket-driver <=0.8.2` (eight advisories in the log); and high `ws 8.0.0–8.22.2` (GHSA-37g9-w4hg-h9qr). npm reported 13 vulnerabilities overall (8 moderate, 2 high, 3 critical). Unit tests, TypeScript and production build were **SKIPPED** after the audit failure. No remediation was performed. Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/52243245785

### ParlayAPI public source-quality recheck

A public no-key retrieval of `GET /v1/meta/source-quality` during this 29 Dec review returned a payload with `generated_at_ms=1798440837412`, equivalent to **2026-12-28T06:53:57.412Z**, for a 10-minute window. It reports **48 total sources, 40 returned, 34 archive sources, 0 latest-state sources and 14 pulse-only sources**. Reachability is **47 OK / 0 degraded / 1 breach / 0 stale / 0 missing**. Archive price-write status is **30 OK / 1 degraded / 3 breach / 0 stale / 14 missing**. Compared with the 27 Dec 06:14:52.658Z snapshot recorded above (34 archive, 34 price-write OK, 0 degraded, 0 breach, 14 missing; reachability 47 OK / 1 degraded), archive-source count remains 34 but price-write health has deteriorated: 34 OK to 30 OK, with 1 degraded and 3 breach. Reachability breach count is now 1. The response is generated on 28 Dec, not on the 29 Dec review date, so it is not a same-day live measurement. The source-count arithmetic remains inconsistent: 40 returned versus 34 archive + 14 pulse-only = 48. No target-event linkage or complete bookmaker/event/market/selection tuple is present.

The public parser-coverage endpoint `GET /v1/meta/parser-coverage?window_hours=72` could not be retrieved by the web reader in this run; no current parser matrix values are claimed. The public book-coverage endpoint opened but its response was not exposed as inspectable rows, so no per-book/sport coverage conclusions are drawn from it. The public sports and bookmaker catalogue endpoints were reached, but this run did not yield inspectable event-level payloads or an exhaustive catalogue/pagination sequence. Aggregate source health and registry presence remain separate from actual event-linked market availability.

### Updated evidence disposition

- Public six-sport catalogue: **PASS — previously observed active-key snapshot only**; worldwide completeness **PARTIAL**. No new exhaustive catalogue proof.
- Country/competition completeness: **PARTIAL**; no exhaustive worldwide export.
- Global catalogue/event pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised OctaNet account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier Cricsheet structural audits and football checks only.
- Sport-specific live fields and event identity/timestamp validation: **PARTIAL**; schema/documentation only, no live six-sport payload validation.
- Independent sporting-result verification: **PARTIAL**; no new six-sport independent sample.
- Aggregator source health: **PARTIAL — 28 Dec 06:53:57Z snapshot reports 34 archive sources, 30 price-write OK, 1 degraded, 3 breach and 14 missing; reachability 47 OK / 1 breach. Snapshot is not generated on 29 Dec and returned-source arithmetic remains inconsistent.**
- Parser coverage: **NOT TESTED for current 72-hour matrix**; endpoint retrieval failed in this review.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and market observation timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no complete OctaNet-specific approval.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI is software/security validation only and does not prove worldwide coverage. No account was created, no credentials were requested or exposed, no paid or metered request was made, and no production integration, model/training change, data import, merge or deployment occurred.


## Public documentation and catalogue recheck — 30 December 2026

### Current public catalogue and bookmaker registry

A fresh public retrieval of ParlayAPI's no-key sports catalogue on 30 December exposed active entries in soccer, tennis, basketball, golf, cricket and Rugby League. The visible examples include multiple soccer competitions, ATP/WTA and selected Grand Slams, NBA/WNBA/NCAAB/EuroLeague, PGA Championship, IPL/Test cricket and NRL. This is a current active-key snapshot only: it does not prove exhaustive country/competition coverage, catalogue pagination, event availability, or Rugby Union/Sevens coverage.

The public bookmaker registry was also retrieved. It remains configuration metadata, not evidence of a market on a particular event. Betway Mozambique and Bookmaker.eu are explicitly marked `data_status=no_data`; their registry keys return empty results. No complete event-linked bookmaker/market/selection record was observed.

The public source-quality and 72-hour parser-coverage endpoints were attempted during this review but were not accessible to the web retrieval tool. This is a retrieval limitation, not proof that the provider endpoints are down. No 30 December source-health or parser-coverage values are claimed. The latest usable source-health payload already recorded in this report remains dated 28 December 2026 06:53:57Z and must not be represented as a 30 December measurement.

### Current public plan and rights documentation

ParlayAPI's public documentation, updated 22 December 2026, advertises a Free tier with 1,000 credits per month, no card, and up to 48 hours of historical lookback where records exist. The provider states that the sports list and event list are free endpoints, while odds calls consume credits. Full odds WebSocket/SSE streaming is gated to Business and higher tiers; the separate live play-by-play stream has different tier access. These are published plan descriptions only, not OctaNet account entitlement or a successful authenticated request.

The provider's current pricing and Terms state that self-serve access is limited to internal use. Customer-facing products, public display, redistribution, resale, sublicensing and commercial derived products require a separate signed agreement specifying the permitted use. No OctaNet-specific agreement or rights approval is available. No account was created, no credentials were requested, and no paid or metered request was made.

References:
- https://parlay-api.com/v1/sports
- https://parlay-api.com/v1/bookmakers
- https://parlay-api.com/v1/meta/source-quality
- https://parlay-api.com/v1/meta/parser-coverage?window_hours=72
- https://parlay-api.com/pricing
- https://api.parlay-api.com/limits
- https://api.parlay-api.com/legal/terms
- https://api.parlay-api.com/getting-started

### GitHub Actions correction — run #164

The latest completed pull-request workflow is Quality Checks run **#164**, ID **52462575255**, created 29 December 2026 06:13:31Z against PR head `deb29c21477d6f78eebf0a05a453c530dd37bed3`. It completed **FAILURE**. Checkout, Node.js 24.12.0 setup, dependency installation and pinned `@grpc/grpc-js 1.13.6` lock verification passed. The production audit failed on four dependency findings: high `es-toolkit >=1.26.0 <1.53.1`; critical Vite 8.3.0–8.3.6; critical `websocket-driver <=0.8.2`; and high `ws 8.0.0–8.22.2`. npm reported 13 vulnerabilities overall (8 moderate, 2 high, 3 critical). Unit tests, TypeScript and production build were skipped. No remediation was performed.

### Updated evidence disposition

- Public six-sport catalogue: **PASS — current active-key snapshot only**; worldwide completeness **PARTIAL**.
- Country/competition completeness: **PARTIAL**; no exhaustive export or pagination proof.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; public Free-tier description is not account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier audits only.
- Sport-specific live fields and event identity/timestamps: **PARTIAL — documentation/schema only; no live six-sport validation**.
- Independent result verification: **PARTIAL**; no new six-sport independent sample.
- Bookmaker registry: **PARTIAL — configuration only; at least two entries explicitly no-data**.
- Current source health/parser coverage: **NOT TESTED for 30 Dec**; endpoint retrieval was inaccessible to this web reader. Last usable source-health snapshot is 28 Dec and is stale.
- Actual bookmaker-market availability: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and market observation timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; public terms require separate signed agreement for customer-facing/redistributed/derived use.
- Verified sporting evidence: **BLOCKED**.
- Prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI is software validation only and does not prove worldwide coverage. No purchase, production integration, model/training change, data import, merge or deployment occurred.


## Verification update — 31 December 2026

### GitHub Actions — latest PR-head run

PR #11 remains open, draft and unmerged. Its current head is `66549c0c4e20dfc15918a9bb000ed456be002694`; GitHub reports 139 commits, 10 changed files and mergeable=true. The latest workflow associated with this exact head is Quality Checks run **#165**, run ID **52692720383**, conclusion **FAILURE**.

The actual job steps show checkout, Node setup, dependency installation and the pinned gRPC lock check succeeded. `npm audit --omit=dev --audit-level=high` failed. The production dependency audit reports:
- High: `es-toolkit >=1.26.0 <1.53.1`.
- Critical: Vite 8.3.0–8.3.6.
- Critical: `websocket-driver <=0.8.2`.
- High: `ws 8.0.0–8.22.2`.

The full dependency installation reported 17 vulnerabilities (4 low, 8 moderate, 2 high, 3 critical); the production-only audit reported 8 (4 low, 2 high, 2 critical). Unit tests, TypeScript and production build were skipped after the audit failure. No dependency remediation was performed. This is software/security validation only, not sports coverage evidence.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/52692720383

### Public parser-coverage matrix — additional catalogue evidence

The publicly rendered ParlayAPI parser-coverage page currently describes a matrix of **31 books × 139 sport keys** and includes a `rugbyunion` sport key, alongside cricket, basketball, tennis and numerous soccer keys. This corrects any blanket statement that the public parser-coverage catalogue contains no Rugby Union key.

Important limitation: the accessible page excerpt does not provide verifiable per-cell values or sample market names for the six-sport combinations. The matrix dimensions and presence of a key are catalogue-level evidence only. They do not establish that a particular bookmaker is actively returning a market for a real event, that every country/competition is covered, or that Rugby Union has usable market depth. No per-book/per-sport PASS is assigned from the page dimensions alone.

Reference: https://api.parlay-api.com/coverage

### Updated evidence disposition

- PR #11 state: **OPEN / DRAFT / UNMERGED**; current head and 10-file scope checked.
- Latest CI: **FAIL** — run #165 production dependency audit; tests, TypeScript and build **SKIPPED**.
- Public parser-coverage catalogue: **PASS — matrix catalogue snapshot only** (31 books × 139 sport keys; `rugbyunion` key present); actual six-sport per-cell market depth **NOT TESTED**.
- Worldwide event completeness and country/competition coverage: **PARTIAL**; no exhaustive global event export.
- Global catalogue pagination: **NOT TESTED**.
- Package/account entitlements: **BLOCKED**; no authorised account proof.
- Upcoming six-sport event payloads: **NOT TESTED**.
- Completed/historical samples: **PARTIAL**; bounded earlier audits only.
- Sport-specific live fields and event identity/timestamps: **PARTIAL — schema/documentation only; no live six-sport validation**.
- Independent result verification: **PARTIAL**; no new six-sport independent sample.
- Actual bookmaker-market availability and complete bookmaker/event/market/selection identifiers/timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. No account was created, no paid or metered request was made, and no purchase, production integration, model/training change, data import, merge or deployment occurred.


## Verification update — 1 January 2027

### PR #11 and latest CI

PR #11 remains **OPEN / DRAFT / UNMERGED**. The current branch head remains `39a3958340bb399bb2c03447ff80961a2bedce89`; GitHub reports 140 commits and 10 changed files. The latest completed pull-request workflow is Quality Checks **run #166**, ID **52919246044**, created 2026-12-31T06:54:11Z against this exact head. It concluded **FAILURE**.

The job-step record confirms checkout, Node setup, dependency installation and pinned gRPC lock verification succeeded. **Audit production dependencies** failed. Unit tests, TypeScript and production build were skipped. The connector's job-step response did not expose the audit's detailed package findings, so this update does not assume that the prior run's exact four findings are unchanged.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/52919246044

### Fresh public parser-coverage snapshot — 1 January

The public ParlayAPI coverage page was retrieved on 1 January. Its displayed snapshot is **2027-01-01T06:26:43Z**, covering approximately the preceding six hours and listing **31 books**. It describes counts as distinct parser-observed market keys, not merely configured integrations.

Visible six-sport evidence in this snapshot includes:

- **Soccer:** multiple competition keys on Superbet, Tenbet, Unibet, Betrivers, Parx and other sources; examples include EPL, Serie A, La Liga, Championship and other domestic competitions. Some displayed cell counts are substantial (for example Tenbet shows 50 for Serie A and 49 for EPL).
- **Tennis:** Kalshi has one observed market key each for ATP, WTA and other tennis; Novig shows one for WTA; PrizePicks and Underdog show seven for tennis-other. Kalshi is a prediction-market source, not to be conflated with a conventional sportsbook.
- **Basketball:** NBA is visible across multiple sources, including DraftKings (156), BetMGM (32), Betrivers (22), BallyBet (26), FanDuel (20), and others. NCAAB and other basketball keys also appear.
- **Cricket:** the snapshot shows one observed key for Australia's Big Bash on FanDuel and one each for Big Bash, ODI and Test cricket on Kalshi. The Kalshi entries are prediction-market observations, not proof of conventional sportsbook coverage. This is narrow observed activity, not broad cricket-market completeness.
- **Rugby Union:** BallyBet and Betrivers CA each show two observed market keys for Rugby Union Premiership, Six Nations, Top 14 and United Rugby Championship. This is materially stronger than a catalogue key alone, but remains parser-observed aggregate activity, not a supplied event-level offer with all identifiers.
- **Golf:** no golf sport key appears in the visible 31-book, six-hour matrix. Current golf bookmaker-market availability is therefore **NOT OBSERVED in this snapshot**, not proof that no provider can ever cover golf.

The page's own definitions state that 1+ is minimal, 5+ partial, 10+ solid, 25+ deep and 50+ comprehensive distinct market keys. A count is not a count of events, selections, countries or competitions. The matrix does not expose a verified OctaNet event-to-offer tuple or prove account entitlements, event identity, timestamps, result correctness or rights.

Source: https://api.parlay-api.com/coverage

### Current endpoint limitations

Direct public retrieval of the source-quality and parser-coverage JSON endpoints was not available to this review. The coverage page itself supplied the dated six-hour snapshot above. No current source-health counts are claimed. The public sports and bookmaker catalogues remain catalogue/registry evidence; registry presence does not establish an offer, and entries marked no-data remain excluded from actual market counts.

### Updated disposition

- PR #11: **OPEN / DRAFT / UNMERGED**; 140 commits; 10 changed files.
- Latest CI run #166: **FAIL** at production dependency audit; unit tests, TypeScript and build **SKIPPED**. Detailed audit package list not available from the returned job-step record.
- Six-sport parser-observed market activity: **PARTIAL**; current dated six-hour matrix gives per-book/per-sport key counts for soccer, tennis, basketball, cricket and Rugby Union.
- Rugby Union parser activity: **PARTIAL**; four competition keys observed across BallyBet and Betrivers CA, two market keys per listed book/competition.
- Golf parser activity: **NOT OBSERVED** in this six-hour matrix.
- Global catalogue pagination and exhaustive country/competition coverage: **NOT TESTED / PARTIAL**.
- Upcoming event samples and event-level bookmaker offers: **NOT TESTED**.
- Complete bookmaker/event/market/selection identifiers and observation timestamps: **NOT TESTED**.
- Account/package entitlements: **BLOCKED**; no authorised account proof.
- Independent sporting-result verification: **PARTIAL** from bounded prior work only; no new six-sport independent sample.
- Data rights: **PARTIAL / NOT APPROVED**; no OctaNet-specific agreement.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. CI remains software validation only. No account was created, no credentials were requested or exposed, no paid or metered request was made, and no production integration, prediction/model/training change, data import, merge or deployment occurred.


## Verification update — 2 January 2027

### PR #11 and latest CI

PR #11 remains **OPEN / DRAFT / UNMERGED**. The PR search result was updated 1 Jan 2027 06:36Z. The branch comparison against `main` reports **142 commits ahead, 1 behind and 10 changed files**. Latest verified PR-head commit remains `09c8b6593ea45f8518ff38205c7ef277e3edd677` (`docs: add 1 Jan public parser coverage evidence`); no later branch commit was established in this review.

The latest associated pull-request workflow is Quality Checks **run #168**, ID **53101493880**, against merge commit `fdeb5c2382cd0292858de145e0b09295705f79cd`, which merges PR head `09c8b659...` into base `e9ff0e8f...`. It **FAILED** on 1 Jan 2027. Actual steps: checkout, Node 24.12.0, dependency installation and pinned gRPC 1.13.6 lock check passed; production dependency audit failed; unit tests, TypeScript and production build were skipped. The log reports 8 production vulnerabilities (4 low, 2 high, 2 critical), including:
- `@grpc/grpc-js <=1.13.6` (advisory GHSA-f596-whhp-79r4), reached through Firebase Firestore dependencies;
- `es-toolkit >=1.26.0 <1.53.1` (high);
- Vite 8.3.0–8.3.6 (critical);
- `websocket-driver <=0.8.2` (critical);
- `ws 8.0.0–8.23.3` (high).

The workflow reports 17 total installed-tree vulnerabilities (4 low, 8 moderate, 2 high, 3 critical). The gRPC lock check passing does not mean the pinned version passes the production audit: npm audit explicitly flags versions through 1.13.6. No dependency changes were made.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/53101493880

### Fresh public bookmaker-source page — Unibet (BE)

A public ParlayAPI source-specific coverage page was retrieved on 2 Jan. Its displayed latest observation is **2027-01-02 06:52 UTC**: newest Unibet (BE) row 15 seconds old and 32,920 rows in the preceding hour. It lists last-72-hour sports/markets including:
- Soccer: numerous named competitions, including EPL, Serie A, La Liga, Ligue 1, Bundesliga, Champions League, FA Cup and several additional national leagues; market types moneyline and h2h.
- Basketball: NBA; moneyline, h2h and spreads.
- Tennis: ATP and WTA; moneyline and h2h.

The page describes partial coverage and says some rows use sport keys absent from the public sports list. Each price is documented as carrying its own `last_update`. This is stronger source-specific, recent parser/write evidence than a bookmaker registry entry or aggregate book count. It remains provider-reported aggregate activity: the page does not expose a representative OctaNet event with bookmaker event ID, market ID, selection ID, price and per-offer timestamp. No authenticated OctaNet account request was made.

Source: https://parlay-api.com/books/unibet_be

### Provider changelog — 31 December

The provider changelog dated 31 Dec reports improvements to `/v1/event-markets/search`: response time reduced from 9–11 seconds to about 3 seconds, repeated results may be served from a copy up to 90 seconds old, missing sources are named in `missing_sources`, and `price_read_at` identifies when prices were read. It also reports changes to historical final-score fields and the semantics of market `last_update`. These are provider release notes, not independently executed OctaNet tests. They identify fields and freshness behaviour that a future permitted sample should verify.

Source: https://parlay-api.com/changelog

### Updated dispositions

- Public six-sport catalogue: **PASS — snapshot only**; worldwide completeness **PARTIAL**.
- Source-specific bookmaker activity: **PARTIAL** — Unibet (BE) reports recent soccer, NBA and ATP/WTA parser rows and market types; not an event-linked offer sample.
- Global pagination and exhaustive country/competition coverage: **NOT TESTED / PARTIAL**.
- Package/account entitlements: **BLOCKED**; no authorised OctaNet account proof.
- Upcoming/completed/historical event samples across all six sports: **NOT TESTED / PARTIAL**; existing historical audits remain bounded.
- Sport-specific fields and event identity/timestamps: **PARTIAL** — schemas/provider documentation only; no six-sport live payload reconciliation.
- Independent result verification: **PARTIAL** from bounded prior work only.
- Actual event-level bookmaker availability and complete bookmaker/event/market/selection identifiers with per-offer timestamps: **NOT TESTED**.
- Data rights: **PARTIAL / NOT APPROVED**; no OctaNet-specific signed rights approval.
- CI run #168: **FAIL**; unit tests, TypeScript and production build **SKIPPED**.
- Verified sporting evidence and prediction eligibility: **BLOCKED**.

Odds remain market context only, never sporting evidence or model features. Fixture discovery, actual bookmaker-market availability, verified sporting evidence and prediction eligibility remain separate gates. No account was created, no credentials were requested or exposed, no paid/metered request was made, and no production integration, model/training change, data import, merge or deployment occurred.


### Post-update GitHub check — 2 January 2027

After the two documentation updates above, PR #11 was updated at 2027-01-02T06:52:14Z. The branch comparison now reports **144 commits ahead, 1 behind, 10 changed files**. The two new documentation commits are `10278127f83f4bba7a99c080693feaeac4602e7b` (Stage 0 report) and `21bdce678c2e5aee5c49259917546febf436d111` (Stage 1 public-access register).

A new associated Quality Checks workflow **run #169**, ID **53262646523**, is currently **IN_PROGRESS** for the latest Stage 1 register commit. The job has completed setup and checkout; Node.js setup is in progress. Dependency installation, gRPC lock check, production audit, unit tests, TypeScript and production build are still pending. No conclusion is assigned until GitHub reports completion.

Run: https://github.com/nmpofu11-maker/OctaNet-Multi-Sport-Predictor/actions/runs/53262646523
