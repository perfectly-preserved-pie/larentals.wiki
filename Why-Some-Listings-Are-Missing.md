WhereToLive.LA is **not** a verbatim copy of the source spreadsheet. Listings may be removed for two main reasons:

1. **Expired or Unavailable Listings**  
   Each week, any listings that have expired or are no longer available are filtered out.

2. **Outlier Cleanup**  
   I run statistical analyses to remove extreme outliers. e.g. a 1 br/1 ba apartment showing 32,000 sqft or a listing with 18 bathrooms. These extremes skew the filtering sliders and make it hard to browse the rest of the inventory.

---

### Example: Bedrooms Distribution

Here’s a look at the current bedroom counts in the database:

![Bedrooms distribution](https://i.imgur.com/6mESxCq.png)  
![Bedrooms boxplot](https://i.imgur.com/xc9cvxM.png)

In the boxplot above, you can clearly see a 14-bedroom outlier. A sensible cutoff is **6 bedrooms**, so I removed any listing with more than 6 bedrooms.
These thresholds change every week, depending on the spreadsheet data.

## Data Correction Strategy
I drop the rows entirely instead of surgically fixing the outliers. There are often dozens if not _hundreds_ of rows with erroneous values, and other MLSes will have the same bad data. Finding the correct # of bedrooms or bathrooms is a very time consuming process and at this scale, just not feasible.
