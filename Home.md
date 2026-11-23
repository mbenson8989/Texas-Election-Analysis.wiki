# Texas 2022 vs 2026 Governor Race: ΔG Method

**Version 1, built Nov 19 2026 11:05 CST; layout fixes Nov 19 2026 12:24 CST**

New here? [Start with the README](README)

> **\*2026 figures are unofficial and not certified by the Texas Secretary of State** (SOS results site, election 53815, still marked not official on Nov 19 2026; state canvass pending). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate. **Texas has no party registration:** everywhere these pages say "registration share," Texas uses the same-year Democratic share of Governor-primary voters: Democratic primary votes ÷ (Democratic + Republican primary votes). These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP) and first worked out in the **[Cedar County audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)** in her Nebraska Election Analysis wiki. This wiki applies the same locked formula to Texas. Data: Texas Secretary of State (SOS) election results: 2022 general and March 2022 primaries (official, results.texas-election.com) and the 2026 general and March 2026 primaries (goelect.txelections.civixapps.com; general unofficial), plus SOS early-voting turnout rosters for mail ballots. County populations are U.S. Census Bureau Vintage 2025 estimates. Compiled Nov 19 2026.

> [!IMPORTANT]
> **📂 Resources: AG letter, all 254 county clerk letters, voting-equipment table, SOS sources**
>
> ## [➡️ Open the Resources page](https://github.com/mbenson8989/Texas-Election-Analysis/wiki/Resources)
>
> Download the letter to the Texas Attorney General (PDF and Word), the 254 county clerk letters grouped by region (ZIP), the county voting-equipment table, and the Texas SOS data sources.

## Contents

Start with the Cedar County audit. That is where the method began. These pages then apply it to Texas: one county (Culberson, the Texas ceiling), then the 17 counties that lost Democratic primary voters, then every county and the statewide formula.

1. [Cedar County Audit (Nebraska wiki)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit): the origin of the method
2. [Bottom-Up Reverse Math](Reverse-Math): Culberson → the 17 counties that lost Democratic primary voters → all 254 counties
3. [Locked Texas Formula](Locked-Texas-Formula): the equation, Texas's primary-share stand-in, a blank fill-in template, and the forward-fit constants
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at the top and bottom of ΔG
5. [Graphs](Graphs): ΔG by population, slope chart, stacked bars, vote-share vs primary-loss bars, mail-ballot check
6. [Texas County PDF Information](Texas-County-PDF-Information): all 254 counties in a 12-page PDF table: Democratic primary voters ("registration"), Democratic governor votes and total ballots, 2022 vs 2026, with changes
7. [254-County Data (CSV)](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_254_County_Governor_DeltaG.csv): every county's votes, ballots, primary counts, G and ΔG, largest to smallest
8. [Resources](Resources): the draft letter to the Texas Attorney General, all 254 county clerk letters by region (ZIP downloads), the county voting-equipment table, SOS data sources, and every law cited

## Statewide at a glance

| Measure | 2022 | 2026* | Change |
|---|---|---|---|
| Democratic Governor-primary voters (registration stand-in) | 1,075,601 | 2,203,671 | +1,128,070 (+104.9%) |
| Republican Governor-primary voters | 1,954,172 | 2,156,879 | +202,707 (+10.4%) |
| Democratic share of primary voters (R) | 35.50% | 50.54% | +15.04 pts |
| Democratic governor votes | 3,553,656 | 5,230,789* | +1,677,133* (+47.2%) |
| Total ballots | 8,102,908 | 9,889,704* | +1,786,796* (+22.1%) |
| Democratic vote share (S) | 43.86% | 52.89%* | +9.03 pts* |
| Registered voters (all parties) | 17,672,143 | 19,041,684 | +1,369,541 |

ΔG rose in 164 of 254 counties (county median +1.49\*, mean +2.30\*). Only **17** counties lost Democratic primary voters; statewide the Democratic primary electorate roughly doubled, so in most of Texas the "registration" stand-in *rose* faster than the Democratic vote share.

> **Hypothesis label.** Turning ΔG into "implied extra votes" is a hypothesis the arithmetic cannot test. In Texas the stand-in is especially weak: primaries are open, so primary share moves with crossover voting and contested local primaries, not with registration. Read every result here as an analytical model with evidence for and against.
