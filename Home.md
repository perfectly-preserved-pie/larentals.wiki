## Listing ID
This is a unique alphanumerical ID that belongs to the property and is how it's listed on various MLS and realtor websites like Zillow, Redfin, Berkshire Hathaway, Trulia, etc. You can plug the ID into _any_ realtor site and it'll return the exact same property. It's a useful consistency.

For this website, the Listing ID links to the listing on [Berkshire Hathaway Home Services](https://www.bhhscalifornia.com/). Because realtors aren't required to post their property on a specific MLS (or any at all!), sometimes this link will be broken. But if the listing is available, you can get additional details like interior amenities, furniture, etc. along with the realtor-provided [puff piece](https://en.wiktionary.org/wiki/puff_piece).

## Physical Sub Type
Real estate listings often have the property type to describe the type of property for sale or rent. These types include

* "apartment"
* "single family home"
* "townhouse"
* "duplex"
* "triplex"
* "ranch house"
* "condo"

and many more. This is useful for renters because you'll quickly get an idea if the property suits your needs or not. Married with 2 kids and a dog? You probably won't be too keen on living in an _apartment_ because of the lack of space, but a larger _single family home_ or _townhouse_ might be perfect for you. 

Some listings also further discriminate with a suffix that's based on if the property is _attached_ or _detached_ to another building. For example, the subtype CONDO/D means "Condo, (D)etached". The subtype TWNHS/A means "Townhouse, (A)ttached". If you hate noise coming from your shitty neighbors and loud TV/relationship arguments, you might want to filter only by (D)etached properties.

## Rental Terms
This describes the length of the lease for the property.

| Rental Term     | Description |
| ----------- | ----------- |
MO | Monthly
12M | Yearly (12 Months)
24M | 2 years
NG | Negotiable

## Bedrooms/Bathrooms
This syntax is split into 5 parts:  (beds) / (total baths), (full baths) , (half bath), (three quarter bath).


A property that says "2/2,1,1,0" would mean:
* 2 beds
* 2 total bathrooms
* 1 full bathroom
* 1 half bathroom
* 0 three-quarter bathrooms

Wondering what counts as a "full" bathroom? [Check out this article.](https://www.realtor.com/advice/sell/if-i-take-out-the-tub-does-a-bathroom-still-count-as-a-full-bath/)

## Why Some Listings Are Missing

WhereToLive.LA is **not** a verbatim copy of the source spreadsheet. Listings may be removed for two main reasons:

1. **Expired or Unavailable Listings**  
   Each week, any listings that have expired or are no longer available are filtered out.

2. **Outlier Cleanup**  
   I run statistical analyses to remove extreme outliers—e.g. a 1 br/1 ba apartment showing 32,000 sqft or a listing with 18 bathrooms. These extremes skew the filtering sliders and make it hard to browse the rest of the inventory.

---

### Example: Bedrooms Distribution

Here’s a look at the current bedroom counts in the database:

![Bedrooms distribution](https://i.imgur.com/6mESxCq.png)  
![Bedrooms boxplot](https://i.imgur.com/xc9cvxM.png)

In the boxplot above, you can clearly see a 14-bedroom outlier. A sensible cutoff is **6 bedrooms**, so any listing with more than 6 bedrooms is excluded.
