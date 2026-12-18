# Who should get the win-back voucher?

MINOSE · AI and Machine Learning for Business · Capstone planning record

Reconstructed from the completed project to document its proposed scope. The [capstone repository](https://github.com/Nickk753/churn-winback-capstone) contains the finished system and results.

## Stakeholder and decision

An online gift shop owner needs to select at most approximately 20% of eligible customers for an optional, fixed-value win-back voucher. At a quarterly decision date, rank previously active customers by 90-day inactivity risk and expected spend. The deliverable supports outreach prioritization; it excludes pricing, access to service, credit, and decisions about people without purchase history.

## Data and minimum viable artifact

Use [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), a UK online retailer’s 2009–2011 transactions, licensed CC BY 4.0. Record provenance, verify the download hash, and audit customer IDs, purchase dates, duplicates, returns, and non-merchandise lines. Use one customer per cutoff date, features from up to 365 days before cutoff, and a label of no purchase in the following 90 days. Approximate next-quarter spend as nonnegative net spend over the prior year divided by four. Avoid reidentification and keep raw transactions outside the repository.

Build a reproducible notebook and command-line demo that take a cutoff and budget, rank eligible customers, and produce a score, reason for selection, and an offline value comparison at the same voucher capacity.

## Evidence and decision rule

Use December 2010–March 2011 snapshots for development, June 1, 2011 for selection, and September 1, 2011 as the untouched test. After selection, refit with eligible snapshots through June whose labels mature by September 1. Use only pre-cutoff transactions in features.

Compare random targeting, longest time since purchase, and recency × estimated spend against model-based ranking at the same 20% capacity. Model contribution as 20% assumed save rate × 35% assumed margin × estimated spend of contacted customers labeled as churners, minus £3 per contact. Report total value, churn-value capture, and ranking and calibration diagnostics. These economics are scenario assumptions and require a prospective pilot.

Keep the best simple rule unless the model improves validation value by at least 10%, beats it on the untouched test, and has a positive 95% customer-bootstrap interval for test improvement. If no candidate has positive modeled value, recommend no campaign.

## Planned experiments

1. Compare regularized logistic regression, random forest, and gradient boosting on the same temporal split and predictors.
2. Within each model compare risk-only ranking with risk × expected spend at equal capacity.
3. Stress-test the locked policy by varying voucher capacity, assumed save rate, and contact cost. Inspect drift and results by customer activity and spend.

## Risk and verification plan

One historical shop, incomplete identifiers, and seasonal shopping constrain generalization. Churn scores estimate risk rather than the voucher’s causal effect. Check whether small and new customers are systematically overlooked. Use a randomized no-offer arm before rollout.

Track deadlines and owners, review consequential changes in Git, and keep a runnable baseline available if model work slips. Record material AI prompts, changes, and what the team verified. Require clean reruns, dated-feature and label-boundary checks, and an independent calculation of campaign value before release.
