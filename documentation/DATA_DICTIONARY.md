# Data dictionary

All files are synthetic and intentionally imperfect. Monetary amounts are in EUR.

## customers.csv
- Customer_ID: source-system customer identifier; formatting is not guaranteed to be consistent.
- Customer_Name: customer display name.
- Region, Country, Industry, Segment: customer attributes.
- Go_Live_Date: first production date.

## subscriptions.csv
- Subscription_ID: subscription identifier.
- Customer_ID: customer reference.
- Product_Family: subscription product category.
- Start_Date / End_Date: contractual period. Empty End_Date may indicate an active subscription.
- Initial_MRR_EUR: MRR when the subscription started.
- Billing_Frequency: commercial billing frequency.
- Status: source-system status.

## subscription_changes.csv
- Change_ID: change-event identifier.
- Subscription_ID: subscription reference.
- Change_Date: effective date of the event.
- Change_Type: type of recurring-revenue movement.
- MRR_Change_EUR: signed monthly recurring revenue movement.
- Reason: business reason recorded by the source system.

## projects.csv
- Project_ID: project identifier.
- Customer_ID: customer reference.
- Project_Type: type of services work.
- Region: project-reported region.
- Start_Date / End_Date: project period.
- Revenue_EUR: project revenue.
- Hours: recorded delivery hours.
- Status: source-system project status.
