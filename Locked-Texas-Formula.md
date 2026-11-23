# Locked Texas Formula

> **\*2026 figures are unofficial and not certified by the Texas Secretary of State** (SOS results site, election 53815, still marked not official when the raw files were refetched on Nov 22, 2026; state canvass pending). The 2022 general (election 47009, SOS ElectionConstants checked Nov 19, 2026) and both years' March primaries (53813, 53814) are marked official by the SOS. Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. **Texas has no party registration:** everywhere these pages say "registration share," Texas uses the same-year Democratic share of Governor-primary voters as a **stand-in (proxy)**. These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **V** (Democratic vote share) = Democratic governor votes ÷ total ballots cast (SOS county turnout figure) × 100
- **D** (Democratic "registration" share, Texas proxy) = Democratic Governor-primary votes ÷ (Democratic + Republican Governor-primary votes) × 100, same year (March primary). Texas has no party registration, so this primary share is the stand-in.
- **S** (surplus) = V − D, in percentage points
- **Locked line:** S = multiplier × (D/100) + offset, fitted from Texas's own 254 counties
- **Residual** = actual S − fitted S, in percentage points (positive = county sits above the Texas line)

King County had 0 Democratic primary voters in 2022, so its D2022 = 0. Primary counts are the Governor-primary race totals from the SOS county files; their county sums equal the SOS statewide Governor-primary totals in both years (1,075,601 Democratic / 1,954,172 Republican in 2022; 2,203,671 / 2,156,879 in 2026).

## Texas's equation in final form

### Surplus Equation (Texas statewide constant)

**Surplus Equation (2022, locked): S = −40.72 × (D/100) + 10.77**

**Surplus Equation (2026\*, UNOFFICIAL, provisional): S = −31.69 × (D/100) + 13.45**

Where:
- S = Surplus, expressed in percentage points (Democratic governor share of ballots cast minus D)
- D = Democratic primary-share stand-in for registration, as a percent (0–100 scale) of Democratic + Republican Governor-primary voters, same year; not party registration and not a headcount of registered Democrats
- −40.72 (2022) and −31.69 (2026\*) = Multiplier coefficient (−40.7202 and −31.6914 to four decimals)
- 10.77 (2022) and 13.45 (2026\*) = Constant offset, in percentage points (10.7704 and 13.4457 to four decimals)

Each state fits its own multiplier and offset by graphing that state's counties. **These constants come from Texas data only** (Texas SOS county results, all 254 counties); no Nebraska or other-state constant is used or carried over.

**How the Texas constants were fitted.** Ordinary least squares, all 254 counties weighted equally: S (y) against D ÷ 100 (x), separately for 2022 and 2026\*. Computed twice from the raw SOS files (refetched Nov 22, 2026) by two independent programs (pass 1: pandas/statsmodels; pass 2: standard-library Python with hand-written least squares). All county figures, both fits, and all sensitivity fits agree to the decimal (9,450 cells compared, 0 mismatches), and county sums match the SOS statewide Governor totals (8,102,908 in 2022; 9,907,381 in 2026\*). The 2026 line uses UNOFFICIAL figures and must be re-fitted after the state canvass.

| Item | 2022 (locked) | 2026\* (UNOFFICIAL, provisional) |
|---|---|---|
| Multiplier | −40.7202 | −31.6914 |
| Standard error of multiplier | 1.8725 | 1.5335 |
| Offset (points) | 10.7704 | 13.4457 |
| Standard error of offset | 0.5353 | 0.5006 |
| R² | 0.6524 | 0.6289 |
| Residual standard error (points) | 6.6055 | 5.2918 |
| Average absolute residual (points) | 4.5508 | 3.8138 |
| RMS residual (points) | 6.5794 | 5.2709 |
| Counties within ±2 / ±3 points | 90 / 116 | 94 / 127 |
| n (counties) | 254 | 254 |

**Sensitivity fits (comparison only; the locked line is the all-county, equal-weight fit):**

| Fit | n | Multiplier (SE) | Offset (SE) | R² |
|---|---|---|---|---|
| Without King (D2022 = 0) — 2022 | 253 | −40.8351 (1.8734) | 10.8223 (0.5366) | 0.6543 |
| Without King (D2022 = 0) — 2026\* | 253 | −31.8575 (1.5315) | 13.5208 (0.5009) | 0.6329 |
| Without the 11 counties where 2026\* Dem + Rep governor votes exceed ballots cast — 2022 | 243 | −32.6738 (2.1482) | 9.8986 (0.5172) | 0.4898 |
| Without the 11 counties where 2026\* Dem + Rep governor votes exceed ballots cast — 2026\* | 243 | −27.9176 (1.7546) | 12.8387 (0.5134) | 0.5123 |
| Narrowed (high-influence, King and over-ballot counties removed) — 2022 | 224 | −27.9728 (1.9911) | 9.2019 (0.3904) | 0.4706 |
| Narrowed (high-influence, King and over-ballot counties removed) — 2026\* | 224 | −22.5042 (1.5938) | 11.7593 (0.4011) | 0.4731 |
| Weighted by ballots cast — 2022 | 254 | −19.3115 (1.6503) | 13.7677 (0.6983) | 0.3521 |
| Weighted by ballots cast — 2026\* | 254 | −20.1948 (0.6515) | 11.8671 (0.3590) | 0.7922 |

Counties narrowed out (30): Bexar, Culberson, Dallas, Deaf Smith, Dimmit, Duval, El Paso, Fort Bend, Frio, Harris, Hays, Hudspeth, Jeff Davis, Jim Hogg, Kenedy, Kent, King, La Salle, Loving, Maverick, McMullen, Reeves, Starr, Tarrant, Terrell, Travis, Williamson, Yoakum, Zapata, Zavala.

**What it means.** The multiplier is negative and is not stable across weightings (ballot-weighted it is −19.31 in 2022 and −20.19 in 2026\*). Because S already contains −D, a negative multiplier is partly built in: a multiplier of −100 would mean Democratic vote share does not move with primary share at all. Texas's line says Democratic vote share rises much less than one-for-one with the primary share, which fits Texas's open primaries (crossover voting moves D). The offset (10.77 → 13.45\*) is the surplus the line predicts in a county with no Democratic primary voters. This is an analytical model, not proof of added or injected votes.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SOS county turnout) | ______ | ______ |
| 3 | V = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic Governor-primary voters (March primary) | ______ | ______ |
| 5 | Democratic + Republican Governor-primary voters | ______ | ______ |
| 6 | D = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | S (surplus) = line 3 − line 6 | ______ | ______ |
| 8 | Fitted S = multiplier × (line 6 ÷ 100) + offset (use that year's Texas constants) | ______ | ______ |
| 9 | Residual = line 7 − line 8 | ______ | ______ |

## Rules for using this formula

1. **Use the Texas constants for Texas counties only.** The 2022 line is locked (certified data). The 2026\* line is provisional until the SOS canvass, then must be re-fitted from the certified files and re-verified twice against the raw SOS files.
2. **The starting point is different in every state. Don't carry another state's numbers over.** Texas's D is a primary-share stand-in, not registration: in many heavily Hispanic South and West Texas counties more than 80% of primary voters take the Democratic ballot, so S starts far below zero there; in the Panhandle almost nobody does.
3. **Always pull out the ceiling and floor counties.** Ceiling = largest positive residual from the Texas line; floor = most negative residual. 2022 ceiling: Travis (+20.26), Williamson (+17.03), Hays (+16.80), Dallas (+16.70), Bexar (+15.86). 2022 floor: Kenedy (−34.04), Reeves (−21.85), Zapata (−21.74), La Salle (−20.09), Culberson (−18.33). 2026\* ceiling: Deaf Smith (+16.60\*), Jeff Davis (+15.38\*), Hudspeth (+15.22\*), Pecos (+11.17\*), Yoakum (+11.12\*). 2026\* floor: Kenedy (−31.66\*), Loving (−17.99\*), La Salle (−16.94\*), Reeves (−16.75\*), Zapata (−11.60\*). See [Floor and Ceiling Counties](Floor-and-Ceiling#how-to-read-floor-and-ceiling-counties).

## Worked example: Harris

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 595,653 | 879,134\* |
| 2 | Total ballots cast | 1,102,418 | 1,383,480\* |
| 3 | V | 54.03 | 63.55\* |
| 4 | Democratic Governor-primary voters | 165,945 | 351,218 |
| 5 | Dem + Rep Governor-primary voters | 352,144 | 542,443 |
| 6 | D | 47.12 | 64.75 |
| 7 | S = V − D | +6.91 | −1.20\* |
| 8 | Fitted S | −8.42 | −7.07\* |
| 9 | Residual | +15.33 | +5.87\* |

Plugged in (2022): S = −40.72 × (47.12/100) + 10.77 = −8.42; Harris's actual S is +6.91, so it sits 15.33 points above the Texas line. (Computed at full precision.)

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Home](Home)
