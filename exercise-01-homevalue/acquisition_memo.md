# HomeValue acquisition memo

For the Director of Acquisitions, Northstar Residential  
Miguel Eugène · Exercise 01

## Use the estimate to prioritize appraisals

Pilot multiple linear regression to rank homes for follow-up and to flag large gaps between model estimates and asking prices. Use independent comparable sales and a licensed appraisal for offers and commitments.

## Evidence on 648 later sales

The models were fit on 2006–2008 sales and evaluated on the same 648 sales from 2009.

| Model | MAE | RMSE | RMSLE |
| --- | ---: | ---: | ---: |
| Median baseline | $58,869 | $84,157 | 0.4144 |
| Living area only | $43,769 | $60,893 | 0.3085 |
| Multiple regression | $22,722 | $31,969 | 0.1796 |

The multiple model reduced MAE by 61.4%, RMSE by 62.0%, and RMSLE by 56.7% versus the baseline. About 52.9% of estimates fell within 10% of the observed sale price. The average estimate was $10,921 above the actual sale price.

## Three valuation relationships

Holding other included inputs fixed, the model estimates about $5,374 more per additional 100 square feet of above-ground living area, $14,996 more per additional overall-quality point, and $11,999 more per additional garage space. These are fitted associations from Ames sales.

## Segment risk and operating guardrails

The high-price segment had the largest dollar error among tested groups. Its 115 homes had a $34,274 MAE versus $20,230 below the historical cutoff. Homes built before 1950 had a 14.0% median absolute percentage error versus 8.5% for newer homes.

1. Route a home with an asking price or estimate of $250,000 or more, or a pre-1950 build date, to manual comparable-sales review before any offer decision.
2. Compare estimates with realized sale prices monthly. Track MAE and signed error by price band and age. Pause screening use if persistent overvaluation appears or recent data fall outside the training market.

Data source · Course-prepared Ames Housing dataset. The instructor retains the 2010 test outcomes.

The Blackboard ZIP contains the PDF version of this memo.
