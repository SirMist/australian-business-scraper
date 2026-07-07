[Australian Business Scraper](https://apify.com/proscraper/australian-business-scraper?fpr=data)

# Australian Business Scraper - Ultimate Tool for Scraping High Quality and Active Australian Businesses

Australian Business Scraper is a highly efficient tool for generating business leads from Australia. You can scrape business contact data for hundreds of thousands of Australian businesses data with single click at a very affordable and flexible pricing structure.

---

## Features

- Speed: Provides the results in shortest possible time.
- East to setup: Has just two filters, so very easy to get started
- Accuracy: Gets through different sources to get you the most accurate results for Australian businesses
- Adjustable filters: You can specify locations and categories.
- Low cost: Provides you a flexible upfront pricing plan where you pay only for the results you get.
- Comprehensive output: Provides you with all the business details for any business, includoing address, geocoordinates and contact information.

---

## How to Use

- **Setup up Inputs:** Specify locations, i.e. postcodes, city or metro areas, and categories.
- **Run:** That's it!
- **Export:** Get the results

---

## Input Parameters

| Parameter | Type | Description | Examples |
| --- | --- | --- | --- |
| `locations` | Array | List of locations. Can be post codes, city names or even states | `['2009','sydney']` |
| `categories` | Array | List of categories or keywords | `['carpenters','builders']` |

---

## Output Examples

| Field | Description |
| --- | --- |
| `url` | URL from where the business details were acquired |
| `name` | Business name |
| `category` | Category of the business |
| `address` | This will be a nested object containing address details like `address`, `city`, `state`, `postcode`, `latitude` and `longitude` |
| `contact` | A nested object containing `website`, `email` and `phone` |

---

## Sample Output (JSON Format)

```
{
    "url": "sample url",
    "name": "Saple Carpenters",
    "category": "Carpenters & Joiners",
    "address": {
      "address": "Sample Rd",
      "city": "Welshpool",
      "state": "WA",
      "postcode": "6106",
      "latitude": "-31.7564",
      "longitude": "115.7756454"
    },
    "contact": {
      "website": "http://www.samplecarpentry.com",
      "email": "sample@carpenters.com",
      "phone": "sample"
    }
  }
```

---

## How much would this cost?

A very simple flat rate of 8$ per 1000 results. No additional platform fees, proxy charges or any rental. That is all.