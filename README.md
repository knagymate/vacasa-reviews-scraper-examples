# Vacasa Reviews Scraper: Python & JavaScript examples

Download the guest reviews of any Vacasa vacation rental as JSON, CSV or Excel, with separate scores for cleanliness, property condition and service.

These examples use the [Vacasa Reviews Scraper](https://apify.com/knagymate/vacasa-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Vacasa.

## What you get

- Star rating and overall score out of 5, and a recommendation score out of 10
- Separate scores for cleanliness, property condition and service, so you can tell a problem with the home from a problem with its management
- Review title, full review text and date
- The host's reply, where there is one
- Sort by most recent, highest or lowest rating, or keep only reviews since a cutoff date
- Several rentals in one run, each review marked with the `unitId` of its rental

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Property managers:** follow new reviews of all your rentals and react to the bad ones
- **Rental owners:** see whether guests complain about the cleaning, the furniture or the service
- **Vacation rental investors:** read how guests rate similar homes in a resort before you buy
- **NLP and sentiment research:** review texts with several scores as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.vacasa.com/unit/1009696"
        }
    ],
    "maxReviewsPerHotel": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/vacasa-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("date"), item.get("starRating"), item.get("cleanliness"), item.get("review"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.vacasa.com/unit/1009696"
    }
  ],
  maxReviewsPerHotel: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/vacasa-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.date, item.starRating, item.cleanliness, item.review);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.10 |
| 1,000 reviews | $5.00 | $2.00 |
| 10,000 reviews | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/vacasa-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Read the newest reviews of a rental | The 50 newest reviews of an oceanfront house in Lincoln City, Oregon, with their scores and texts. | [latest-reviews.json](examples/latest-reviews.json) | [Run it](https://apify.com/knagymate/vacasa-reviews-scraper) |
| Monitor new reviews of several rentals | Only reviews from the cutoff date or later, for five condos in Gulf Shores and Destin, up to 10 each. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/vacasa-reviews-scraper) |
| Find complaints | The 50 lowest rated reviews of a condo, worst first; reviews with the same rating start with the oldest. Filter by low `cleanliness` or `propertyCondition` to see what went wrong. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/vacasa-reviews-scraper) |
| See what guests love | The 50 highest rated reviews of a chalet in Gatlinburg, Tennessee, useful for writing a listing text. | [what-guests-love.json](examples/what-guests-love.json) | [Run it](https://apify.com/knagymate/vacasa-reviews-scraper) |
| Compare two rentals | Two condos in Gulf Shores, Alabama, 25 newest reviews each. Group the results by `unitId` and compare the average scores. | [compare-rentals.json](examples/compare-rentals.json) | [Run it](https://apify.com/knagymate/vacasa-reviews-scraper) |

## FAQ

**Which links work?** The page of one rental, for example `https://www.vacasa.com/unit/1009696`. Search results and city pages are not split into rentals, so add the link of each rental.

**What are the limits?** `maxReviewsPerHotel` is the number of reviews per rental; it is 100 by default. For all reviews, enter a number above the review count of the rental.

**Can I combine the cutoff date with a rating order?** No. With `cutoffDate` the results are always sorted by most recent and `sortBy` is ignored.

**Why are some scores empty or 0?** Not every review has every score, and some, including many of the newest ones, have no title. Leave out empty values, and zeros in the scores out of 5, before you calculate averages. On some rentals many reviews have no `starRating`; use `overall` there.

**Are the texts cleaned?** No, they come as Vacasa stores them. Some older reviews contain HTML line breaks (`<br />`), so replace those before you analyze the text.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Vacasa and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Airbnb Reviews Scraper](https://apify.com/knagymate/airbnb-reviews-scraper): guest reviews of Airbnb listings, with host responses and category ratings.
- [LekkeSlaap Reviews Scraper](https://apify.com/knagymate/lekkeslaap-reviews-scraper): accommodation reviews with category ratings and host responses.
- [Landal GreenParks Reviews Scraper](https://apify.com/knagymate/landal-reviews-scraper): holiday park reviews with star ratings and sub-ratings.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
