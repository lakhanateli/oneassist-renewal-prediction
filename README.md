Customer Renewal Prediction – OneAssist Mobile Protection Plans
What this notebook is about:
I work in analytics at OneAssist and one of the recurring business questions we face is –
which customers are likely to NOT renew their mobile protection plan at the end of the year?

If we can identify them 30-60 days before expiry, the retention team can call them,
offer a discount, or send a targeted campaign. This notebook is my attempt to build
that prediction model using Python.

Data: Since I can't use actual customer data here, I've simulated a dataset based
on the features we typically look at in our day-to-day analysis.

My approach:

Simulate realistic OneAssist customer data
Explore what drives renewal (EDA)
Build a baseline model
Improve it with XGBoost + handle class imbalance
Understand which features matter most
