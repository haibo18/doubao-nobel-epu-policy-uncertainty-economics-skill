# Measuring Economic Policy Uncertainty (EPU) and Its Macro and Firm-Level Consequences

- Date: 2026-12-07 17:08 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Policy uncertainty (unclear future paths of taxation, government spending, monetary policy, regulation, trade, healthcare, national security and other policies) is widely viewed as having held back the recovery after the 2007–2009 global financial crisis, but earlier there was no quantitative measure comparable across time and countries.

Scott R. Baker (Kellogg School of Management, Northwestern University), Nicholas Bloom (Stanford Graduate School of Business / Stanford Institute for Economic Policy Research, SIEPR) and Steven J. Davis (University of Chicago Booth School of Business / Hoover Institution) developed the Economic Policy Uncertainty (EPU) index.

Milestone paper: Baker, Bloom, Davis (2016), “Measuring Economic Policy Uncertainty”, The Quarterly Journal of Economics 131(4):1593–1636, DOI 10.1093/qje/qjw024; NBER Working Paper 21633 (October 2015).

Method notes:

- The main component is newspaper word-frequency: the share of articles in each month that simultaneously contain economy (E), policy (P) and uncertainty (U) term groups. The US index also incorporates the number of expiring federal tax code provisions and forecaster disagreement about inflation and government purchases.
- Roughly 12,000 news articles were manually audited (an earlier count of 3,500) to validate the index as a proxy for actual policy-related uncertainty.
- The method was extended to 11 other major economies: the United Kingdom, France, Germany, Italy, Spain, Canada, China, Japan, South Korea, India and Russia, with category-specific indices for healthcare, national security and other policy areas; the US series extends back to 1900.

Reported empirical facts:

- The US EPU index spikes around tight presidential elections, Gulf Wars I and II, the 9/11 attacks, the Lehman Brothers failure, the 2011 debt-ceiling dispute and other major policy events.
- At the firm level, policy-sensitive sectors (defense, healthcare, finance, infrastructure construction) show higher stock-price volatility and reduced investment and employment.
- At the macro level, innovations in policy uncertainty foreshadow declines in investment, output and employment in the United States and, in a panel vector autoregressive setting, across 12 major economies.

Public recognition: Bloom was selected as a 2025 Clarivate Citation Laureate in Economics, honored for analyzing the impact of economic and political uncertainty on investment, employment and growth; Bloom received the 2010 Frisch Medal; Davis received the 2013 Fraser Institute Addington Prize in Measurement for the EPU measurement work. As of this repository’s creation, none of the three has received the Sveriges Riksbank Prize in Economic Sciences.

## Proposition

Core open question: after controlling for the aggregate business cycle and established risk factors, to what extent does policy uncertainty measurable through text and survey data causally depress firm investment, hiring and aggregate output, rather than merely co-moving with downward expectations; and to what extent is policy uncertainty itself endogenous to political polarization, institutional design and the credibility of policy commitments.

Formal target (placeholder in this repository): to abstract this causal-identification question into a testable economic proposition. The Lean file here is an open-goal placeholder only and does not represent a completed proof.

## Expected Contribution

- Provide quantifiable evidence on the uncertainty channel relevant to policy communication, fiscal and monetary policy frameworks and regulatory predictability.
- Offer a measurement benchmark for modeling firm investment, hiring and pricing behavior under uncertainty.
- Combining text indicators, forecaster disagreement and micro-level firm data provides a methodological sample at the intersection of empirical macroeconomics and finance.

## Limits and Risks

- Newspaper word frequency is an indirect proxy, affected by media slant, layout and language differences; the manual audit sample is limited, and cross-country extrapolation carries validity concerns.
- Observational VAR and cross-sectional associations cannot fully rule out reverse causality and common shocks; EPU is highly collinear with other uncertainty and risk measures.
- Index construction relies on word lists and standardization assumptions, and category indices are sensitive to term choices; macro quantitative conclusions vary with sample and econometric specification.
- This repository does not claim that the direction has received a Nobel Prize, nor does it constitute any award prediction.

## Honesty Boundary

- “Potentially laureate-worthy” is a topic judgment based on public research prominence, citation influence and existing milestones (including citation laureates and academic medals). It is not an award prediction and does not represent original research output.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build success is not guaranteed. The sorry in Topic.lean marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, token or password.

## References

- Baker, Bloom, Davis (2016), Measuring Economic Policy Uncertainty, NBER Working Paper 21633: https://www.nber.org/papers/w21633
- QJE 131(4):1593–1636 entry (RePEc/IDEAS): https://ideas.repec.org/a/oup/qjecon/v131y2016i4p1593-1636..html
- Stanford H&S: Nicholas Bloom selected as 2025 Citation Laureate in Economics: https://humsci.stanford.edu/news-post/nicholas-bloom-selected-2025-citation-laureate-economics
- Chicago Booth: Steven J. Davis faculty biography (including the 2013 Addington Prize in Measurement): https://www.chicagobooth.edu/faculty/emeriti/steven-j-davis
- Stanford GSB: Nicholas A. Bloom faculty biography: https://www.gsb.stanford.edu/faculty-research/faculty/nicholas-bloom?title=INSEAD
- Official EPU index site (methodology and data download): https://policyuncertainty.com/latam_monthly.html

## Repository Structure

- README.md: Chinese summary.
- README.en.md: English summary, aligned section by section with the Chinese README.
- Topic.lean: Lean 4 open-problem stub, namespace NobelDaily.
- lakefile.toml: Lake configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores .lake, *.olean, *.ilean, lake-manifest.json and other build artifacts.
- CHANGELOG.md: version record (bilingual Chinese and English).

## License

Apache-2.0.
