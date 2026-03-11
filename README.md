[README-PC-insurance-claim-analytics.md](https://github.com/user-attachments/files/25919744/README-PC-insurance-claim-analytics.md)
# P&C Insurance Claims Analytics

## Project Overview

The goal is to analyze claims data, calculate key insurance performance metrics, and demonstrate how business intelligence teams monitor operational efficiency and financial risk. Using SQL, this project analyzes a synthetic dataset of 20,000 insurance claims across multiple policy types and states in the United States.

The analysis focuses on standard insurance KPIs such as claim frequency, claim severity, claim cycle time, and loss ratio. These metrics are commonly used by insurance companies to evaluate underwriting performance, operational efficiency, and overall profitability.

---

## Dataset

The dataset contains 20,000 simulated insurance claims designed to resemble operational data used by insurance analytics teams. A data dictionary is presented below:

| Column | Description |
|------|-------------|
| claim_id | Unique claim identifier |
| policy_id | Identifier for the insurance policy |
| policy_type | Type of policy (Auto, Home, Renters) |
| state | U.S. state where the claim occurred |
| adjuster_id | Claims adjuster responsible for handling the claim |
| accident_date | Date the insured event occurred |
| claim_date | Date the claim was filed |
| claim_amount | Estimated cost of the claim |
| payout_amount | Amount paid by the insurer |
| premium_amount | Insurance premium associated with the policy |
| claim_status | Claim status (Open or Closed) |
| close_date | Date the claim was closed |

---

## Global Insurance Metrics

1. Claim Frequency: Number of claims per policy.

**Result:** Average claim frequency was approximately 3 claims per policy.

2. Claim Severity: Average payout amount for closed claims.

**Result:** Average claim severity was approximately $4,866 per claim.

3. Claim Cycle Time: Average number of days required to close a claim.

**Result:** The average claim cycle time was 47 days.

4. Loss Ratio: Total claim payouts divided by total premiums. 

**Result:** The simulated dataset produced a loss ratio of 388%.

## Segmented Insurance Metrics

1. Claims by Policy Type

**Result:** Auto policies generated the highest number of claims, followed by Home and Renters policies.

2. Claim Severity by Policy Type

**Result:** Claim severity was relatively similar across policy types, with an average payout near $4,900 per claim.

3. Claim Cycle Time by State

**Result:** California has the longest average claim cycle time, whereas Illinois has the shortest.

4. Monthly Claim Trends

**Result:** Most claims occurred in June and the least claims occurred in January.

---



