# Awesome Football (Open Datasets & Open Source Apps)

A collection of awesome football (national teams, clubs, match schedules, players, stadiums, etc.) datasets

**Contributions welcome. Anything missing? Send in a pull request. Thanks.**

## Awesome Series @ Planet Open Data

[World (Countries, Cities, Codes, ...)](https://github.com/planetopendata/awesome-world) •
[Football (Clubs, Players, Stadiums, ...)](https://github.com/planetopendata/awesome-football) •
[SQLite (Tools, Books, Schemas, ...)](https://github.com/planetopendata/awesome-sqlite)

---

## V3 — What's News in 2026?

### World Cup 2026
- [Onside World Cup 2026 model outputs](https://onsidearena.com/data) — model predictions (open data); per-match win/draw probabilities, champion odds (10,000-run Monte Carlo simulation) and the full 104-match schedule as CC BY 4.0 CSVs, refreshed through the tournament; includes a [public graded accuracy record](https://onsidearena.com/world-cup-2026/model-record) and a [Kaggle mirror](https://www.kaggle.com/datasets/wr0027/world-cup-2026-predictions-onside-model-outputs)

- [uanalyse World Cup 2026 predictions](https://github.com/uanalyse/world-cup-2026-predictions) — daily, timestamped forecasts published before kickoff; per-match win/draw/loss probabilities and expected goals, plus tournament probabilities (reach each stage, champion) from a 10,000-run Monte Carlo group stage with the knockout bracket solved exactly by dynamic programming (computed, not sampled). Append-only, signed CC BY 4.0 CSVs, refreshed daily through the tournament, with a live [interactive portal](https://uanalyse.co.uk/world-cup-2026). Widely used: 300+ repo clones in two weeks, plus independent bracket and Kicktipp projects building on it.

- [World Cup AI Forecast](https://worldcupaiforecast.com/) — multilingual World Cup 2026 forecast and analysis dashboard with match win probabilities, score predictions, group standings, lineup notes, completed-match backtesting, transparent [methodology](https://worldcupaiforecast.com/methodology-en.html) and [data-source notes](https://worldcupaiforecast.com/data-sources-en.html). Entertainment-only informational analytics.
- [FootyTips World Cup backtest](https://github.com/tuofangzhe/footytips-worldcup-backtest) — reproducible backtest of an open Elo + Poisson (Dixon-Coles) model across all 22 World Cups (1930–2022, 964 matches): 56.6% win/draw/loss hit rate, replayed walk-forward from the CC0 [martj42 dataset](https://github.com/martj42/international_results) with no future data. ~250 lines, zero dependencies, `npm run backtest` reproduces the numbers; live 2026 picks [settled publicly](https://footytips.io/track-record/) after each match, including the misses.

- [World Cup 2026 Tour schedule dataset](https://ay-worldcup2026.zeabur.app/dataset) — all 104 fixtures with UTC kickoff times, match pages, CSV/JSONL snapshots, a free local-time JSON API, OpenAPI spec, ICS calendar feed, and [Hugging Face](https://huggingface.co/datasets/abaiii168/world-cup-2026-tour-match-schedule) / [Kaggle](https://www.kaggle.com/datasets/ayworldcup2026/world-cup-2026-tour-match-schedule) mirrors.

- [World Cup 2026 Player Data](https://github.com/risingtransfers/world-cup-2026-data) — all 48 squads (1,363 players) with per-90 stats and AI player similarity examples. CC BY 4.0.

- [WC2026 Live Tracker](https://github.com/Krymets/wc2026) — Live scores, goals & cards by minute, group standings, knockout bracket and player stats for all 104 matches. Single HTML file, no dependencies, auto-updates via ESPN API.

- [lefProg/claudial](https://github.com/lefProg/claudial) — a small fun project that lets you see live updates for the 2026 World Cup right in your Claude Code status line.

- [TopScorers World Cup 2026](https://www.top-scorers.com/en/mundial-2026) — live top scorers, assists and the Golden Boot race for the 2026 World Cup, plus group standings, results and the full 104-match schedule. Bilingual (EN/ES), free, no signup.

---

## V2 — What's News in 2022?

[**jfjelstul/worldcup**](https://github.com/jfjelstul/worldcup) — The Fjelstul World Cup Database covers all 21 World Cup tournaments (1930–2018), with 27 datasets (~1.1M data points).

[**JaseZiv/worldfootballR**](https://github.com/JaseZiv/worldfootballR) — Extract world football results and player statistics from FBref, Transfermarkt, Understat, and Fotmob. `load_` functions for rapid pre-collected data loading.

[**dcaribou/transfermarkt-datasets**](https://github.com/dcaribou/transfermarkt-datasets) — Clean, public football dataset from Transfermarkt, automated and kept up to date on Kaggle, data.world, and awesome-public-datasets.

[**somdeep/Statball**](https://github.com/somdeep/Statball) — Football stats analyser from top 5 European leagues using Fbref and Statsbomb.

[**probberechts/soccerdata**](https://github.com/probberechts/soccerdata) — Collection of wrappers across Club Elo, ESPN, FBref, FiveThirtyEight, Football-Data.co.uk, SoFIFA, and WhoScored.

---

## V1 — Before 2022

**Football Data Guides / Articles**
- [Guide to Football Data and APIs](http://www.jokecamp.com/blog/guide-to-football-and-soccer-data-and-apis/) — The Definite Football Data List collected by Joe Kampschmid
- [Article: Using open football data — Get ready for the World Cup in Brazil 2014](http://okfnlabs.org/blog/2014/05/06/open-data-world-cup.html) by Gerald Bauer

**Football Datasets**
- **World Cup:** [openfootball/world-cup](https://github.com/openfootball/world-cup), [import-io/worldcup2014](https://github.com/import-io/worldcup2014), [estiens/world_cup_json](https://github.com/estiens/world_cup_json), [sanand0/fifadata](https://github.com/sanand0/fifadata), [pratapvardhan/FIFAWorldCup](https://github.com/pratapvardhan/FIFAWorldCup)
- **England:** [engsoccerdata](https://github.com/jalapic/engsoccerdata) — all top 4 tier football matches in England 1888–2014
- **Misc:** [jokecamp/FootballData](https://github.com/jokecamp/FootballData), [llimllib/soccerdata](https://github.com/llimllib/soccerdata), [milkysunshine91/sport_db.Football](https://github.com/milkysunshine91/sport_db.Football)

**Stadium Datasets**
- [openfootball/stadiums](https://github.com/openfootball/stadiums)

**Football Apps**
- [worldcup-2014 gem](https://github.com/hpoydar/worldcup-2014), [standings gem](https://github.com/scottluptowski/standings), [soccer_league](https://github.com/mrjabba/soccer_league), [architv/soccer-cli](https://github.com/architv/soccer-cli), [4teamwork/ftw.footballchallenge](https://github.com/4teamwork/ftw.footballchallenge), [sigi/bookie](https://github.com/sigi/bookie)

---

## ⚽ Football Culture & Fan Experiences

> The cultural dimension of football — match day traditions, fan communities, and away day experiences — is as essential to the game as the data and technology around it.

### The 3 A's: What Defines Non-League Match Days?

| A | Non-League | Premier League |
|---|-----------|---------------|
| **Affordability** | £5–£15 tickets; £12–27 full away day | £30–£100+ tickets; £50–£130 full away day |
| **Accessibility** | Walk-on gate, 20 min before kick-off | Book ahead, queues 45+ min |
| **Accountability** | Volunteer-run; chairman knows your name | Anonymous corporate ownership |

### 13 Core Match Day Traditions

| # | Tradition | Description |
|---|-----------|-------------|
| 1 | The Pub Signal | Pre-match pub gatherings; scarf on the doorknob 90 min before kick-off |
| 2 | The Walk to Ground | 5–15 min stroll with pre-match banter through town streets |
| 3 | The Turnstile Ritual | Drop coins in the slot; friendly nod from the steward |
| 4 | Pie, Mash & Gravy | The undisputed king of "footy scran" (£3–4) |
| 5 | The Social Club | Volunteer-run, sponsorship-free pints; quiz nights, birthdays |
| 6 | The Terraces | Standing wherever you like, chanting freely, no segregation |
| 7 | Manager's Half-Time Chat | Managers address the crowd from the tunnel — rare in pro football |
| 8 | Post-Match Digestion | Lingering to soak up the atmosphere after full-time |
| 9 | The Pub Finish | Debating the result with pundit intensity over bitter |
| 10 | Away Day Reception | Home fans welcoming opponents with hospitality |
| 11 | Community Connection | Players and managers know fans by name |
| 12 | The Loyalty Cycle | Following through promotion, relegation, everything |
| 13 | The 12th Man Spirit | Volunteer stewards, groundsmen, bar staff who are fans first |

### Fan Sentiment Highlights

> *"Walk into any non-league ground on a Saturday afternoon and you'll see it: handshakes at the gate, familiar nods at the bar, and someone talking tactics over a pint of bitter."* — The Non-League Football Paper

> *"The manager was in the bar at full time having a pint with us. You can't get that at Stamford Bridge."* — The Non-League Football Paper

> *"Non-league football forges a connection you simply don't find in the top divisions. It has nothing to do with glory or riches. It's about belonging."* — The Non-League Football Paper

> *"For the price of one PL programme, you can go to 10 non-league grounds."* — r/CasualUK

### Key Statistics

| Metric | Value |
|--------|-------|
| Away day cost (non-league) | £25–£44 vs £70–£148 PL |
| Cost advantage | 4–8× cheaper |
| NL fans attend in person | 73% vs 21% PL |
| PL fans open to non-league | 55% (up from 49%) |
| r/nonleaguefootball | 30,000+ members (+40% since 2024) |
| Non-League Day 2026 | 15th anniversary (28 March) |
| PL funding to NL + grassroots | £230.6M total |

### Community Discussion Platforms

- **r/nonleaguefootball** (30k+) — Primary match day discussion hub
- **r/nonleague** (40k+) — Broader non-league including National League
- **r/NationalLeague** (15k+) — Top tier of non-league
- **r/CasualUK** (3M+) — Casual UK football culture
- **NonLeagueMatters** — Long-running National League forum
- **TheFans.io** — Independent fan forums
- **Football Fanbase Forum** — Community discussion board

### Key Publications

- **The Non-League Football Paper** — Daily fan culture features
- **Football Ground Guide** — Away day recommendations, Best Away Days 2026
- **When Saturday Comes** — Senior football journalism
- **Lower Block** — Terrace culture and match day features
- **Verve Magazine** — Fan experience analysis

### Notable Recognition

- 🏆 **FSA Away Day Experience Award 2025** — Falmouth Town AFC
- **FGG Best Away Days 2026** — Falmouth, FC Halifax, Torquay, Farnham Town, Lewes FC
- **LiveScore NL Fan Survey 2026** — 2,000+ respondents; 55% of PL fans open to non-league
- **Non-League Day 2026** — 15th anniversary

### Top 5 Recommended 2026 Away Days

1. 🏆 **Falmouth Town AFC** — FSA Award winner; hillside ground; Cornish pasties; holiday atmosphere
2. **FC Halifax Town** — 14,000-capacity; Football League feel; walkable town centre
3. **Torquay United** — English Riviera; beach + football; lively terrace culture
4. **Farnham Town** — Rare town-centre location; innovative ticket pricing; quality food
5. **Lewes FC** — South Downs setting; community-run; equality initiatives; craft beer

### Perfect Match Day Sequence

| Time | Activity |
|------|----------|
| 11:00 AM | Wake up, check results |
| 11:30 AM | Head to the pub — the "Pub Signal" |
| 12:00 PM | Buy the programme (20p–£2) |
| 12:30 PM | Pint and a meat pie at the clubhouse |
| 2:00 PM | Walk to the ground |
| 2:15 PM | Turnstile ritual |
| 2:30 PM | Match kicks off |
| 3:15 PM | Half-time — manager chats to the crowd |
| 4:30 PM | Full-time — linger and discuss |
| 5:00 PM | The Pub Finish — debate the result |
| 6:00 PM | Head home, planning next Saturday |

*See the full research document: [NON-LEAGUE-MATCHDAY-CULTURE.md](./NON-LEAGUE-MATCHDAY-CULTURE.md)*

---

## Meta

- [View on GitHub](https://github.com/openfootball/awesome-football)
- [Planet Open Data](https://github.com/planetopendata)
- Contribute via Pull Request
