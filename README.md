# README: Start Here

Welcome. If you've never seen this analysis before, this page explains what you're looking at, where the numbers come from, and how to read them. No background in statistics needed.

## Where the numbers come from

Every number on this wiki was pulled directly from the **Texas Secretary of State's (SOS) official election results**. Nothing came from a news outlet, a campaign, or a third-party dataset. The sources are:

- the 2022 general election and the March 2022 primaries (official results, at results.texas-election.com);
- the 2026 general election and the March 2026 primaries (at goelect.txelections.civixapps.com);
- the SOS early-voting turnout rosters, for the mail-ballot check on the Graphs page.

County populations are U.S. Census Bureau estimates (Vintage 2025). The race studied is the **governor's race**.

**\*2026 figures are unofficial** throughout this wiki. The Secretary of State's site still marks the 2026 general election as not official, and the state canvass is still pending. The 2026 numbers will need to be checked again once they are certified.

## One thing that's different about Texas

**Texas voters don't register by party.** So there is no official count of "registered Democrats" in a Texas county. In place of that, this wiki uses the closest official figure Texas has: **the share of March primary voters who chose the Democratic ballot** in the governor's primary. Everywhere these pages say "registration," that is what they mean.

That stand-in is weaker than real party registration. Texas primaries are open, so people can cross over, and a hot local race can pull voters into one primary or the other. Keep that in mind on every page.

## See the data for yourself

You don't have to take our word for any of it. There is a **PDF with all 254 counties**, so you can open it and check the numbers yourself:

- [Texas County PDF Information](Texas-County-PDF-Information): what each column means
- [Download the PDF](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/Texas_254_County_Democratic_Registration_and_Vote_Change.pdf): all 254 counties, with statewide totals
- [254-County Data (CSV)](https://raw.githubusercontent.com/mbenson8989/Texas-Election-Analysis/main/TX_254_County_Governor_DeltaG.csv): the same county figures as a spreadsheet file

## This is a hypothesis, not a verdict

Please read this part carefully. What you'll find here is a **hypothesis**: a pattern in the official numbers that deserves a closer look. It is not settled fact, and it isn't proof that anything was done wrong. These pages make no claim about anyone's intent, about fraud, or about cause. They lay out evidence for and against, and patterns in the numbers can have ordinary explanations, including turnout, demographics, and the primary stand-in itself.

If election manipulation exists, it would be **multifaceted**: several methods working together, not one single trick. This analysis is **one lens** on that question. It looks at how the vote totals line up against the primary voters, county by county. Other lenses (equipment, software, chain of custody, the voter rolls themselves) would be needed for a full picture.

## The story behind the numbers

Numbers make more sense with context. Morissa's published hypothesis on her Substack tells the story of what she thinks is going on and why she started looking:

- [The Back Room](https://moebenson.substack.com/p/the-back-room), where she lays out her hypothesis in her own words
- [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys), a walk through who controls the systems your vote passes through
- [The Election Equation. And Plan](https://moebenson.substack.com/p/the-election-equation-and-plan), her later write-up of the equation and what to do next
- [All of Morissa's writing on Substack](https://moebenson.substack.com/)

We suggest reading those first, then coming back here to look at the numbers.

## What you're looking at, in plain terms

In each of Texas's 254 counties, for both 2022 and 2026, we compare two official figures:

**1. The Democratic share of primary voters (called D).** Of everyone who voted in the March governor's primary, what share took the Democratic ballot? This is Texas's stand-in for "registration," written as a percent.

**2. The Democratic share of the actual vote.** In the November governor's race, what share of *all ballots cast* went to the Democratic candidate?

**3. The surplus (called S).** Subtract the primary share from the vote share. That difference is the **surplus**: how far the Democratic share of all ballots sits above, or below, the Democratic share of primary voters. A positive surplus means the Democratic candidate's share of ballots was higher than the Democratic primary share; a negative surplus means it was lower.

**4. A single line through all 254 counties.** We fit one line to every Texas county, giving each county the same weight:

S = multiplier × (D/100) + offset

- **2022, proposed to be locked:** S = −40.72 × (D/100) + 10.77, with an R² of 0.652
- **2026, provisional:** S = −31.69 × (D/100) + 13.45, with an R² of 0.629

A negative multiplier means the surplus shrinks as the Democratic primary share rises: counties with a larger Democratic primary share tend to show a smaller surplus. R² is a 0-to-1 score for how closely the counties follow that line; here it is about two-thirds of the way to a perfect fit, so the line describes a real pattern but leaves plenty of room from county to county.

These constants come from the Texas Secretary of State's raw files and were checked by two independent passes. The 2026 figures are unofficial until the state canvass is complete, and the 2026 line will be refit after that. This is still a hypothesis — one lens on the numbers, with evidence for and against.

**5. Working backward where primary voters fell.** In only **17** counties did the number of Democratic primary voters go *down*. For those counties, **reverse math** starts from the official totals and works backward: it takes out the part of the change explained by the lost primary voters and shows what's left over, and how many votes that would amount to. That leftover is a hypothesis to investigate, not a finding. The other 237 counties gained Democratic primary voters, so they are shown as raw numbers only.

**6. Looking at every county.** The [Floor and Ceiling](Floor-and-Ceiling) page shows which counties sit at the extremes, and the [Locked Texas Formula](Locked-Texas-Formula) page shows the statewide line with its fine print.

**The big picture in Texas:** statewide, Democratic primary voters roughly **doubled** (1,075,601 in 2022 to 2,203,671 in 2026), while the Democratic share of the governor vote rose about 9 points (43.86% to 52.89%\*). So in most of Texas the "registration" stand-in rose *faster* than the vote. That is very different from states with real party registration, which is why Texas's numbers should not be compared one-for-one with other states.

*A short note:* the other analysis pages are being updated to this surplus form, pending approval. Until that update is published, those pages may still describe an earlier form of the equation.

## How the numbers were derived

- The method is the same one first used in the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Morissa's Nebraska wiki, applied here to Texas with Texas's own numbers only. Nothing was carried over from another state.
- All 254 Texas counties were used, taken straight from the official Secretary of State files. The surplus-line numbers above were checked by two independent passes.
- Before the county PDF was published, every number in it was recomputed from the raw SOS downloads by a separate script and compared one to one: 0 mismatches. County totals add up to the SOS statewide figures.
- The raw files and data are public in the [repository](https://github.com/mbenson8989/Texas-Election-Analysis).

## Where to go next

1. [Floor and Ceiling Counties](Floor-and-Ceiling): which counties set the limits
2. [Bottom-Up Reverse Math](Reverse-Math): the backward calculation, from one county up to all 254
3. [Locked Texas Formula](Locked-Texas-Formula): the equation itself, with a fill-in template
4. [Graphs](Graphs): the charts
5. [Texas County PDF Information](Texas-County-PDF-Information): the downloadable data
6. [Home](Home): the full write-up

*2026 figures are unofficial until the Texas Secretary of State certifies them.*
