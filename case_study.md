# Finding £667K in at-risk customer revenue before it's gone

## Why I built this

I wanted to work on a problem that's less about "where should you invest" and more about "which of your existing customers are you about to lose, and is it worth trying to keep them." That's a question every retail or e-commerce business actually has to answer, and it's one where the analysis only matters if it ends in a real action, not just a set of labeled customer groups.

RFM segmentation (Recency, Frequency, Monetary) is a genuinely common analysis technique, and I want to be upfront about that rather than oversell it — the value here isn't the novelty of the method, it's whether the segmentation actually produces something a business could act on, not just a set of labeled customer groups sitting in a spreadsheet.

## The data

I used the UCI Online Retail II dataset — real transaction records from a UK-based online gift-ware retailer, covering December 2009 to December 2011, roughly 525,000 line items. I want to flag two things about this choice honestly. First, it's UK data, not GCC data — I'm demonstrating the methodology on a real, well-documented dataset, and the same approach applies directly to a GCC retailer's own POS or e-commerce data. Second, this is a widely used dataset in RFM tutorials, so I made a deliberate choice to lean on real business depth — genuine data cleaning decisions, defensible segment thresholds, and an actual action layer — rather than the dataset itself to make this project stand out.

## Cleaning the data

Real transaction data came with real problems, and I think the cleaning decisions here are worth documenting as carefully as the segmentation itself:

- **20.54% of rows had no Customer ID.** These are guest or anonymous transactions — there's no way to attribute them to a person, so they can't be segmented, and I excluded them entirely rather than guessing.
- **1.94% of rows were returns or cancellations** (invoices flagged with a "C" prefix). These represent value flowing backward, not forward, so I excluded them from the core RFM calculation. A separate return-rate analysis per segment would be a reasonable extension, but wasn't part of this first version.
- **2.35% had negative or zero quantities**, and **0.70% had negative or zero prices** — both linked to returns or data entry errors, both excluded.

After all of this, I retained 77.58% of the original rows — about 407,664 transactions across 4,312 unique customers. I think that retention rate is worth stating plainly in any write-up of this project, because it's a realistic number, not a suspiciously clean one.

## Calculating RFM

For each customer, I calculated:

- **Recency** — days since their most recent purchase, measured against a reference date one day after the last transaction in the dataset
- **Frequency** — number of distinct invoices (purchases)
- **Monetary** — total amount spent

One thing that stood out immediately in the summary statistics: this dataset has a heavy wholesale skew. The median customer made 2 purchases and spent around £706, but the maximum frequency was 205 purchases and the maximum spend was £349,164. That's not noise — it reflects that this retailer sells to both individual gift-buyers and bulk business resellers, and I kept that in mind when interpreting the segments rather than treating every customer as directly comparable.

I scored each customer 1–5 on each RFM dimension using quantile-based buckets, then combined the three scores into eight segments — Champions, Loyal, Potential Loyalist, At-Risk, At-Risk High Spender, New Customers, Lost, and Need Attention. The exact boundary logic is documented in the project's SQL/Python files rather than repeated here, but the short version is: a customer only qualifies as "At-Risk High Spender" if they score highly on frequency and monetary value but poorly on recency — meaning they used to be valuable and have gone quiet, which is a fundamentally different situation from a customer who was never very engaged to begin with.

## What I found

**926 customers are Champions** — recent, frequent, high-spending. That's the healthy core of the customer base.

**216 customers are At-Risk High Spenders, representing £667,010 in historical spend.** These are customers who used to buy often and spend well, and haven't purchased recently. This is the number I'd lead with in any presentation of this project — it's concrete, it's actionable, and it directly answers "where should the retention team focus first." One example from the data: a customer with £23,691 in historical spend across 29 orders hadn't purchased in 212 days at the time of analysis. That's not a marginal customer to lose.

I also built a recommended-action layer alongside the segmentation, rather than stopping at labels — because a list of segment names isn't useful to a CRM team on its own. At-Risk High Spenders get flagged for personalized win-back outreach and loyalty incentives; Champions get flagged for early access or loyalty rewards rather than generic promotions; Lost customers are deprioritized rather than targeted with the same spend as active segments.

## What I'd do differently with more time

- Separate wholesale/bulk buyers from individual retail customers before segmenting, since combining them likely distorts the Frequency and Monetary quantile boundaries
- Build a proper return-rate metric per segment, since returns were excluded from this version entirely rather than analyzed as their own signal
- Test the segment boundaries against actual retention outcomes if this were a live business — right now the thresholds are a reasonable, standard quantile-based split, not validated against real churn behavior
- Apply the same pipeline to a real GCC retailer's data, which was the actual motivation for building this in the first place

## Tools used

Python (pandas) for data cleaning, RFM calculation, quantile-based scoring, and segment assignment. MySQL for storing the cleaned transaction and segment tables. Power BI for the interactive CRM-style dashboard, connected live to the database.
