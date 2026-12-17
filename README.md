# Marketing Conversion Prioritizer

**Goal:** Find which bank customers are most likely to subscribe, so the team contacts them first.

**Data:** UCI Bank Marketing (45,211 customers, 11.7% said yes).

**Model:** Logistic Regression. "duration" was removed because it is only known after the call.

**Results (test data):**
- ROC AUC: 0.772
- All customers conversion: 11.7%
- Top 20% chosen by the model: 33.0% (about 2.8x better)

**Recommendation:** Start the campaign with the highest-scored customers.
