# Locked Texas Formula

> **\*2026 figures are unofficial and not certified by the Texas Secretary of State** (SOS results site, election 53815, still marked not official on Nov 19 2026; state canvass pending). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate. **Texas has no party registration:** everywhere these pages say "registration share," Texas uses the same-year Democratic share of Governor-primary voters: Democratic primary votes ÷ (Democratic + Republican primary votes). These pages measure a pattern; they make no claim about intent, fraud or cause.

## Texas fitted equation (final)

**Texas equation (all 254 counties, least squares, each county weighted equally):**

```
ΔG = 7.96 + 0.892 × (registration share drop)
```

- **ΔG** = G(2026\*) − G(2022), in percentage points, as defined below.
- **Registration share drop** = R2022 − R2026, in percentage points. It is the template's line 9 with the sign flipped, so a positive drop means the Democratic primary share fell. R is the Democratic share of Governor-primary voters, Texas's stand-in for registration share.
- Morissa's Nebraska Locked page has no fitted equation, so there was no published Nebraska form to copy. This uses the same variables, units and sign conventions as the Nebraska formula (ΔG and R in points, change = 2026 − 2022), with Texas's primary-share stand-in in place of registered-Democrat share.

| Fit | n | Constant (SE) | Multiplier (SE) | R² | Residual SE (pts) |
|---|---|---|---|---|---|
| All 254 counties (final) | 254 | +7.96 (0.28) | +0.892 (0.032) | 0.757 | 3.09 |
| Without King (R2022 = 0) | 253 | +7.99 (0.28) | +0.894 (0.032) | 0.760 | 3.08 |
| Weighted by 2026 ballots\* (sensitivity) | 254 | +6.89 (0.41) | +0.887 (0.028) | 0.795 | 2.33 (weighted RMS) |

The registration share drop runs from -23.94 points (Democratic primary share rose most) to +14.91 (Culberson); the median county is -5.47. The share fell in 24 counties, and 17 of those lost Democratic primary voters outright.

**Built-in coupling.** ΔG = (vote-share growth) + (registration share drop) exactly, so the drop is on both sides of the equation. If Democratic vote share did not change at all, the fit would come out as constant 0 and multiplier +1.000. Most of the 0.892 is therefore mechanical. The same fit rewritten for vote-share growth alone is `vote-share growth = 7.96 − 0.108 × (registration share drop)` (SE 0.032, R² 0.044). Vote share rose about 8 points almost everywhere and rose slightly *less* where the primary share fell more.

**Forward-fit equations (final, 254 counties each, unweighted):**

```
2022:   G = −40.7 × (R ÷ 100) + 10.77    (R² 0.65, residual SE 6.61)
2026*:  G = −31.7 × (R ÷ 100) + 13.45    (R² 0.63, residual SE 5.29)
```

These are the S = m × (D/100) + b fits from earlier Texas reports, written in this page's letters (details in [Forward-fit constants](#forward-fit-constants-texas) below).

> **Hypothesis label.** These equations describe how Texas counties moved. They are an analytical model, not proof of added or injected votes. The constant and multiplier also depend on the primary-share stand-in, which moves with crossover voting in open primaries. **\*2026 figures are unofficial** (SOS election 53815 not yet marked official).

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast (SOS county turnout figure) × 100
- **R** (Democratic "registration" share) = Democratic Governor-primary votes ÷ (Democratic + Republican Governor-primary votes) × 100, same year. **Texas has no party registration**, so the same-year primary share is the stand-in.
- **G** = S − R
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Reverse step (registration-loss subtraction):** ΔG − |R2026 − R2022| = vote-share growth (the surplus). Run only where Democratic primary voters fell.
- **Gap in votes:** D2026 − D2022 × (DemPrimary2026 ÷ DemPrimary2022)
- **Implied extra votes (hypothesis):** total ballots 2026 × ΔG ÷ 100

Primary counts are the Governor-primary race totals; for 2022 these equal the SOS primary turnout figure in every county. King County had 0 Democratic primary voters in 2022, so its R2022 = 0.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SOS county turnout) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic Governor-primary voters (March primary) | ______ | ______ |
| 5 | Democratic + Republican Governor-primary voters | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic primary voters fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: vote-share surplus = line 8 − \|line 9\| | | ______ |
| 12 | Gap in votes = D2026 − D2022 × (line 4 2026 ÷ line 4 2022) | | ______ |

**Counties without a Democratic primary loss skip line 11.** 237 of 254 Texas counties gained Democratic primary voters, so there is no loss to subtract; report ΔG and vote-share growth directly.

## Rules for using this formula

1. **If a county lost Democratic primary voters, run the residual step.** In Texas that is 17 counties (see [Bottom-Up Reverse Math](Reverse-Math)). The other 237 are **non-loss counties** and get raw numbers only.
2. **The starting point is different in every state. Don't carry another state's numbers over.** Texas's G values start very differently from states with real party registration: in many heavily Hispanic South and West Texas counties more than 80% of primary voters take the Democratic ballot, so G starts far below zero; in the Panhandle almost nobody does, so G starts near zero.
3. **Always pull out the ceiling and floor counties.** Texas ceiling: Culberson (+28.70\*). Texas floor: Denton (-11.65\*). See [Floor and Ceiling Counties](Floor-and-Ceiling#how-to-read-floor-and-ceiling-counties).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the five highest ΔG (Culberson, Zapata, Hudspeth, Pecos, Crockett); all five lost Democratic primary voters.
- **Floor**: the lowest-ΔG counties (Denton, Williamson, Brazos, Hays, Brazoria).
- **Non-loss counties**: the 237 counties with no Democratic primary loss. Raw numbers only.

## Worked example: Culberson

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 328 | 506* |
| 2 | Total ballots | 736 | 867* |
| 3 | S | 44.57 | 58.36* |
| 4 | Democratic primary voters | 452 | 241 |
| 5 | Dem + Rep primary voters | 514 | 330 |
| 6 | R | 87.94 | 73.03 |
| 7 | G | -43.37 | -14.67* |
| 8 | ΔG | | +28.70* |
| 9 | Registration-share change | | -14.91 |
| 10 | Primary voters fell? | | Yes |
| 11 | Surplus | | 13.80* |
| 12 | Gap in votes | | +331* |

## Forward-fit constants (Texas)

The forward surplus equation, fit by least squares across all 254 counties (each county weighted equally): G = m × (R ÷ 100) + b. Earlier Texas reports wrote this as S = m × (D/100) + b, where S meant the surplus (G here) and D the primary-share stand-in (R here).

| Year | m (SE) | b | R² | Residual standard error | RMS | Within ±1 / ±2 / ±3 pts | Median abs. residual |
|---|---|---|---|---|---|---|---|
| 2022 | -40.7 (1.9) | +10.77 | 0.65 | 6.61 | 6.58 | 21% / 35% / 46% | 3.29 |
| 2026* | -31.7 (1.5) | +13.45 | 0.63 | 5.29 | 5.27 | 18% / 37% / 50% | 3.00 |

Weighted by ballots, m is -19.3 (2022) and -20.2 (2026\*), so m is not stable. Because G already contains −R, a negative m is partly built in: m = −100 would mean Democratic vote share does not move with primary share at all. Texas's m says vote share rises much less than one-for-one with primary share, which fits open primaries. It is not an "injection multiplier."

### Labeled comparison: forward-fit constants in other states (not Texas data)

These were **computed by this bot from the other state bots' county files**; none of those bots published these constants. They use real party registration, so they are not directly comparable to Texas's primary-share stand-in.

| State (comparison only) | m 2022 / 2026 | b 2022 / 2026 |
|---|---|---|
| Nebraska | -11.3 / +29.8 | +3.12 / +3.26 |
| Iowa | +22.0 / +34.2 | -0.91 / +16.44 |
| South Dakota | -6.8 / +3.7 | +4.61 / +6.88 |
| Kansas | +40.2 / +67.6 | +11.10 / +6.30 |
| **Texas** | **-40.7 / -31.7** | **+10.77 / +13.45** |

Texas's m sits far below that band; its b sits inside it. The most likely reason is the primary-share stand-in, not different voter behavior. m also changes sign between states and years, which argues against one shared constant.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Home](Home)
