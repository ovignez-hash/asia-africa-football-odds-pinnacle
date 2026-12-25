# ⚽ Asia & Africa Football Opening & Closing Odds — Pinnacle + 4 Books (free sample)

**Free sample: 20 matches out of 17,689, in the same 142 columns as the full file.**

The full file: 17,689 football matches from 7 leagues of Asia and Africa, from the Saudi Pro League to J1 League, August 2016 to November 30, 2026. Opening and closing odds of Pinnacle (from September 2018), Bet365 (the whole period), Unibet (from April 2017), Betsson (from July 2022) and Betfair (from November 2023). One row per match: 1X2, Over/Under goals and Asian handicap, plus the half-time markets of Bet365, each price with the time it was recorded (UTC), next to the score.

⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/asia-africa-football-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=whop_readme_top)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/gxvqou?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=readme_top) — monthly updates available

🎯 **Only need one league?** The [Saudi Pro League](https://whop.com/oliviersportsdata/saudi-pro-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=one_saudi_pro_league_top) is also sold on its own: see [the table below](#one-competition-at-a-time).

---

## What's in this sample

| File | Content |
|---|---|
| `opening_closing_sample/Asia_Africa_Opening_Closing_Odds_Sample.csv` | 20 matches, 142 columns, UTF-8 with BOM |
| `opening_closing_sample/Asia_Africa_Opening_Closing_Odds_Sample.xlsx` | The same rows in Excel, typed |

The same matches as in the other folders of this repository.

```python
import pandas as pd
df = pd.read_csv("opening_closing_sample/Asia_Africa_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
```

## The full file

|  |  |
|---|---|
| Matches | 17,689 |
| Competitions | 7 leagues |
| Prices | 832,079, decimal, each with its time (UTC) |
| Columns | 142 |
| Format | One CSV, one Excel workbook per competition, README, list of the fixtures left out |

- Algeria: Algerian Ligue Professionnelle 1 (2,594)
- China: Chinese Super League (2,373)
- Japan: J1 League (3,411)
- Morocco: Botola Pro (2,455)
- Saudi Arabia: Saudi Pro League (2,586)
- South Korea: K League 1 (2,272)
- Tunisia: Tunisian Ligue Professionnelle 1 (1,998)

## One competition at a time

The Saudi Pro League is also sold on its own: one file for the match odds, another for the corners. Monthly updates are available for each file.

| Competition | Opening & closing odds | Corners odds |
|---|---|---|
| Saudi Pro League | [Whop](https://whop.com/oliviersportsdata/saudi-pro-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=one_saudi_pro_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/mlnumk?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=one_saudi_pro_league_gumroad) | [Whop](https://whop.com/oliviersportsdata/saudi-pro-league-corners-odds-pinnacle-2022-2026/?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=corners_saudi_pro_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/ykihxb?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=corners_saudi_pro_league_gumroad) |

- **Opening & closing odds**: from the 2020/21 season, Pinnacle, Bet365, 1xBet and Unibet at the opening and at the closing, Betfair Exchange at the closing. 1X2, Over/Under goals and Asian handicap, each price with its time (UTC). Free sample: [25 matches, 18 competitions](https://github.com/ovignez-hash/football-opening-closing-odds-by-league).
- **Corners odds**: from the 2022/23 season, Pinnacle's opening and closing odds with their times, next to the count the bets were settled on. Free sample: [25 matches, 21 competitions](https://github.com/ovignez-hash/football-corners-cards-odds-pinnacle).
- This pack goes further back, to August 2016, and its five books are not exactly the same: Betsson and Betfair Sportsbook instead of 1xBet and Betfair Exchange.

## Coverage, book by book (full file)

Matches with a closing price, and median time of the first and last 1X2 price before kickoff.

| Book | From | 1X2 | Over/Under | Handicap | First price | Last price |
|---|---|---:|---:|---:|---:|---:|
| Pinnacle | Sep 2018 | 13,236 | 13,261 | 5,516 | 36 hours | 4 minutes |
| Bet365 | Aug 2016 | 17,052 | 16,985 | 16,972 | 3 days | 22 minutes |
| Unibet | Apr 2017 | 15,419 | 15,518 | – | 24 hours | 1.7 hours |
| Betfair (Sportsbook) | Nov 2023 | 3,627 | – | – | 4 days | 11 minutes |
| Betsson | Jul 2022 | 7,059 | 5,334 | – | 30 hours | 10 minutes |

## Said plainly

Stated up front rather than discovered after paying.

- Not every bookmaker covers the whole period. Bet365: from August 2016. Unibet: from April 15, 2017. Pinnacle: from September 27, 2018, and from June 23, 2023 for the handicap. Betsson: from July 3, 2022. Betfair: from November 3, 2023.
- Known gaps, with no price or almost none: Pinnacle from August 22 to December 7, 2023; Betfair from October 22, 2024 to September 15, 2025. From late June to August 23, 2026, only Bet365 has prices, without its half-time 1X2.
- The opening is the first price recorded, not always the first one published. Median on the 1X2: Bet365 3 days before kickoff, Pinnacle 36 hours, Betfair 4 days, Unibet 24 hours, Betsson 30 hours.
- One opening and one closing price per market, not every move in between. No live odds.
- Betfair is the Sportsbook, not the Exchange: 1X2 only. Until December 17, 2025 the source recorded two Betfair price lists one after the other: only the main one, with the better prices, is used. Unibet and Betsson: 1X2 and Over/Under, no handicap.
- Half-time markets: Bet365 only. Over/Under from December 2016 (none from November 2019 to August 2020), 1X2 from January 2018, handicap from August 2020.
- 218 matches have no price at all: they stay in the file with their score.
- 1 match was interrupted and finished on another day, and the feed has no price from before the first kickoff: its odds are left empty. The README lists it.
- Bet365's Over/Under since October 26, 2025: the source often shifted the line by 0.25 goal. 62 openings and closings were corrected against Pinnacle and Betsson; 69 others could not be checked and are kept as published.
- Odds settle on the 90 minutes: extra time is in separate columns.
- The data starts on August 28, 2016, so the seasons under way on that date are incomplete. It runs through November 30, 2026.
- No corners, cards, player props or match statistics here: corners and cards are in [separate files, one per competition](#one-competition-at-a-time).

## One real match

Al-Nassr Riyadh – Al Hilal Riyadh, May 12, 2026, kickoff 18:00 UTC, 1–1. Price of Al-Nassr Riyadh to win:

| Book | Opening | at (UTC) | Closing | at (UTC) |
|---|---|---|---|---|
| Pinnacle | 2.18 | May 7, 18:14 | 2.24 | May 12, 17:56 |
| Bet365 | 2.20 | May 8, 00:58 | 2.10 | May 12, 17:58 |
| Unibet | 2.18 | May 11, 18:01 | 2.12 | May 12, 17:54 |
| Betfair | 2.30 | May 7, 18:26 | 2.10 | May 12, 17:57 |
| Betsson | 2.22 | May 12, 17:45 | 2.22 | May 12, 17:45 |

## Every price move, live odds, corners, stats: custom files

The other files of this repository show what I hold beyond the opening and the closing: every price move before and during the match, corners, line-ups, events, team and minute-by-minute statistics, bookmaker snapshots, on a few matches. They are not part of the opening & closing file: I deliver them as custom files.

The 5 bookmakers of the file are my own deliberate selection, made to keep it readable: other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the file from the same data, with the same checks.

## In this repository

| Path | What it is |
|---|---|
| `opening_closing_sample/` | The free 20-match sample of the opening & closing file |
| `sample/` | A few matches in the format of my custom files: every price move, live odds, corners, line-ups, events, statistics |
| `AsiaAfrica_Verify_Before_You_Buy.ipynb` | Notebook on the timestamped data the custom files are cut from (October 2026) |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/Asia-Africa-Football-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer.

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, I can also prepare a short tailored sample once we have agreed on the scope and the price: up to 25 matches, either from a list of your choice or picked at random by me within the scope described in your message. Larger or multi-season custom extracts are paid services.**

A question before buying: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/asia-africa-football-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=whop_readme_bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/gxvqou?utm_source=github&utm_medium=repo&utm_campaign=asia_africa_open_close&utm_content=readme_bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
