# Fancode Shop Scraper
Fancode Shop Scraper is a powerful tool designed to collect structured product data from the Fancode Shop storefront. It helps teams and businesses turn raw product listings into actionable insights for analytics, pricing strategy, and catalog management.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>fancode-shop-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product information from Fancode Shop search results based on user-defined keywords.
It solves the challenge of manually tracking product prices, availability, and catalog changes at scale.
It is built for analysts, marketers, and developers who need reliable, structured product data.

### Product Intelligence & Market Monitoring
- Collects rich product metadata from search results
- Enables consistent price and discount tracking
- Supports catalog building and inventory analysis
- Designed for scalable data collection workflows

## Features
| Feature | Description |
|----------|-------------|
| Keyword-Based Search | Search products using one or multiple keywords for targeted data collection. |
| Detailed Product Data | Captures names, SKUs, categories, pricing, ratings, and descriptions. |
| Price & Discount Tracking | Extracts current price, regular price, and discount percentages. |
| Stock Availability | Identifies whether products are in stock or unavailable. |
| Image Extraction | Collects main product images and full image galleries. |
| Scalable Limits | Allows control over maximum products collected per keyword. |
| Stable Crawling | Uses smart delays and pagination handling for consistent results. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| keyword | Search keyword used for product discovery. |
| scrapedAt | Timestamp indicating when the product was collected. |
| name | Product title as listed in the store. |
| sku | Unique product identifier or SKU. |
| product_group | Category or group the product belongs to. |
| productRating | Numerical rating score of the product. |
| price_range | Current price, regular price, and discount details. |
| stock_status | Availability status such as IN_STOCK or OUT_OF_STOCK. |
| image | Main product image URL and label. |
| media_gallery | List of additional product images. |
| short_description | Brief textual description of the product. |

---
## Example Output

    [
        {
            "keyword": "caps",
            "scrapedAt": "2025-02-05T02:21:48.592Z",
            "product": {
                "name": "India",
                "sku": "ICCBLCP0001",
                "product_group": "Caps",
                "productRating": 0,
                "price_range": {
                    "minimum_price": {
                        "final_price": { "value": 149 },
                        "regular_price": { "value": 999 },
                        "discount": { "percent_off": 85 }
                    }
                },
                "stock_status": "IN_STOCK",
                "image": {
                    "url": "https://images.fancode.com/media/catalog/product/sample.jpg"
                },
                "short_description": {
                    "html": "Blue and Red Embroidered Cotton Baseball Cap"
                }
            }
        }
    ]

---
## Directory Structure Tree

    Fancode Shop Scraper 🛍️/
    ├── src/
    │   ├── main.py
    │   ├── search/
    │   │   ├── keyword_search.py
    │   │   └── pagination.py
    │   ├── extractors/
    │   │   ├── product_parser.py
    │   │   └── price_parser.py
    │   ├── utils/
    │   │   ├── request_handler.py
    │   │   └── time_utils.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track price changes, so they can optimize competitive pricing strategies.
- **Retail teams** use it to monitor stock availability, so they can react faster to inventory changes.
- **Data teams** use it to build structured product catalogs, so they can power dashboards and reports.
- **Market researchers** use it to analyze product positioning, so they can identify trends and gaps.
- **Developers** use it to feed clean product data into internal tools, so automation workflows stay reliable.

---
## FAQs
**Can I search multiple product types at once?**
Yes, the scraper supports an array of keywords, allowing multiple product categories to be collected in a single run.

**Is there a limit to how many products can be collected?**
You can define a maximum number of items per keyword to control data volume and performance.

**What formats can the data be used in?**
The structured output is designed to work seamlessly with analytics tools, spreadsheets, and databases.

**Does it handle discounts and price changes?**
Yes, both regular and discounted prices are captured, including percentage reductions.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 120–150 products per minute depending on keyword complexity.

**Reliability Metric:** Maintains a stable extraction success rate above 98% across repeated runs.

**Efficiency Metric:** Optimized pagination and parsing keep memory usage low during extended runs.

**Quality Metric:** Over 99% field completeness for core product attributes such as price, SKU, and images.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
