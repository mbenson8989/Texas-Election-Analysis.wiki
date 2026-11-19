# Graphs

> **\*2026 figures are unofficial and not certified by the Texas Secretary of State** (SOS results site, election 53815, still marked not official on Nov 19 2026; state canvass pending). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate. **Texas has no party registration:** everywhere these pages say "registration share," Texas uses the same-year Democratic share of Governor-primary voters: Democratic primary votes ÷ (Democratic + Republican primary votes). These pages measure a pattern; they make no claim about intent, fraud or cause.

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each line is one county, G 2022 to G 2026\* (the chart labels G with the older letter "S"). Ceiling counties, the five largest upward shifts: Culberson +28.70\*, Zapata +21.55\*, Hudspeth +21.27\*, Pecos +20.47\*, Crockett +20.32\*. Pecos, Hudspeth and Crockett are orange; Culberson and Zapata are purple because they are also among the most negative-G counties. Navy: the other most negative-G counties (Kenedy, Reeves, La Salle). Teal: the lowest 2022 Democratic vote share counties (Sterling, Motley, Roberts, Borden, King).*

## 2. Stacked bars with Democratic primary loss

![Stacked Democratic share bars with primary-voter loss, population order](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_governor_stacked_share_with_Dem_primary_loss_by_population.png)

*2022 Democratic share (blue) plus 2026 gain\* (amber), all 254 counties in population order. Navy bars below zero (right axis, head count) are the 17 counties that lost Democratic primary voters.*

![17 loss counties, ΔG split into vote-share growth and primary-share loss](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_Loss17_Residual_Minus_Lost_Primary_Share.png)

*The 17 counties that lost Democratic primary voters: ΔG\* split into vote-share growth and primary-share loss.*

## 3. ΔG (population order)

![Delta-G for all 254 counties in population order, floor and ceiling marked](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_deltaG_by_county_population_order_-_floor_Denton_ceiling_Culberson.png)

*All 254 counties in population order. Floor: Denton (-11.65\*). Ceiling: Culberson (+28.70\*). Trend: ΔG falls about 3.8 points per 10× population (R² = 0.23).*

## 4. Vote-share gain bars sorted by 2022 Democratic share

![2022 Democratic share and 2026 gain, sorted by 2022 share](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_governor_2022_Dem_share_vs_gain_bar_chart.png)

*All 254 counties sorted by 2022 Democratic vote share. Blue is the 2022 share; orange is the 2022 to 2026 gain\*. Every county gained (+2.0 to +21.4 points\*).*

![Vote-share gain above the line, primary-voter loss below, sorted by 2022 share](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_governor_stacked_share_with_Dem_primary_loss_by_2022_Dem_share.png)

*Democratic vote-share gain (above the line) and Democratic primary-voter loss (below the line), sorted by 2022 Democratic share.*

## 5. Ceiling counties

![Ceiling counties Delta-G by population](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_Ceiling_Counties_DeltaG_by_Population.png)

*Ceiling counties: Culberson +28.70\*, Zapata +21.55\*, Hudspeth +21.27\*, Pecos +20.47\*, Crockett +20.32\*.*

## 6. Culberson County

![Culberson residual steps](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_Culberson_residual_steps.png)

*Culberson reverse math: G -43.37 (2022) → -14.67\* (2026); ΔG +28.70\* = 13.80-point vote-share gain\* + 14.91-point primary-share loss.*

## 7. Mail-ballot check

Does mail-ballot intensity explain the forward-fit residual better than demographics? **No.**

| Test | 2022 | 2026* |
|---|---|---|
| Pearson r, mail share vs residual | -0.10 (p = 0.11, n = 252) | -0.08 (p = 0.20, n = 242) |
| Adjusted R², mail share only | 0.006 | 0.003 |
| Adjusted R², demographics (Hispanic share, log population, border) | 0.490 | 0.285 |
| Adjusted R², demographics + mail | 0.489 | 0.283 |

The 17 counties that lost Democratic primary voters had higher mail shares in 2022 (median 6.8% vs 4.0%, Mann-Whitney p = 0.018) but not in 2026 (p = 0.20), and their residuals are mostly negative. Mail data come from SOS early-voting turnout rosters (mail ballots *received*); the breakdown is clean in 235 counties for 2022 and 148 for 2026, and 12 counties in 2026 report zero or implausibly low mail. Texas limits mail voting mainly to voters 65+, disabled or out of county.

![Mail ballot share vs forward-fit residual](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_mail_ballot_share_vs_surplus_residual.png)

*Mail ballot share vs forward-fit residual, 2022 and 2026\*, colored by region; loss counties circled, ceiling counties starred.*

![Early in-person plus mail share vs residual](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_early_plus_mail_share_vs_surplus_residual.png)

*Early in-person + mail share vs residual. The 2022 link (r = +0.39) mostly tracks county size.*

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Locked Texas Formula](Locked-Texas-Formula) · [Home](Home)
