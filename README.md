# Do token rewards lead to lasting product use?

**Research proposal · study design only**

A product team considering a token incentive needs to know whether it brings people back after the reward ends. A spike in transactions during a campaign can answer a different question: did the incentive attract activity while it was available?

## Proposed study

Choose one protocol and one campaign with public start and end dates. Before collecting data, define the product's core action and the relevant contracts. For example, in a payments product, a completed payment could count as the core action. Claiming a reward on its own would not count.

| Design choice | Proposed definition |
| --- | --- |
| Campaign cohort | Wallets whose first observed core action is during the campaign, using a fixed lookback to check prior activity. |
| Comparison cohort | Wallets first observed in an equally long period before the campaign. Align by time since first use and check calendar and market differences. |
| Main measure | Share of campaign wallets that complete another core action in the 30 days after incentives end. Report the count and denominator. |
| Supporting measures | Weekly active wallets and repeat actions per returning wallet. Check whether a small group drives the pattern. |

## What the numbers could tell us

If activity stays elevated, the next question is which participants returned and what they did. If it falls sharply, the team could revisit what people are rewarded for or how they discover the product's core use. Wallets can belong to the same person, other campaigns can overlap, and the comparison is observational. A retention difference alone cannot establish that rewards caused the change.

## Status

Selecting a protocol, validating the event definitions, and collecting data are future steps. This repository documents the proposed method.
