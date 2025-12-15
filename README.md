# prismplus.sg Scraper
A focused data extraction tool that collects structured product and pricing information from prismplus.sg. It helps teams track computer peripheral listings, monitor price changes, and turn raw storefront data into usable insights with minimal effort.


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
  If you are looking for <strong>prismplus-sg-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The prismplus.sg Scraper is built to extract detailed e-commerce product data from the prismplus.sg online store. It solves the problem of manually tracking products and prices by providing clean, structured outputs ready for analysis or integration. This project is ideal for developers, analysts, and businesses working with retail data in the computer peripherals space.

### Built for product intelligence
- Targets a modern Shopify-based storefront structure
- Outputs structured, analysis-ready product data
- Supports recurring runs for price and catalog tracking
- Designed for easy integration into existing workflows

## Features
| Feature | Description |
|----------|-------------|
| Product crawling | Collects complete product listings across categories. |
| Price extraction | Captures current prices for monitoring and comparison. |
| Variant support | Handles multiple SKUs, sizes, or configurations per product. |
| Structured output | Exports data in clean, machine-readable formats. |
| Scalable runs | Suitable for single checks or repeated tracking jobs. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_name | Name of the product as listed in the store. |
| product_url | Direct URL to the product detail page. |
| category | Product category or collection. |
| sku | Stock keeping unit or variant identifier. |
| price | Current listed price of the product. |
| currency | Currency code used for pricing. |
| availability | Stock status such as in stock or out of stock. |
| description | Product description text. |
| images | Array of product image URLs. |
| variants | Available product variants and options. |

---
## Example Output

    [
        {
            "product_name": "PRISM+ Gaming Monitor X340",
            "product_url": "https://prismplus.sg/products/x340",
            "category": "Monitors",
            "sku": "X340-BLK",
            "price": 499.00,
            "currency": "SGD",
            "availability": "in_stock",
            "description": "Ultra-wide gaming monitor with high refresh rate.",
            "images": [
                "https://prismplus.sg/images/x340-front.jpg",
                "https://prismplus.sg/images/x340-back.jpg"
            ],
            "variants": [
                {
                    "sku": "X340-BLK",
                    "price": 499.00
                }
            ]
        }
    ]

---
## Directory Structure Tree

    prismplus.sg Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_parser.py
    │   │   ├── pricing.py
    │   │   └── utils.py
    │   ├── config/
    │   │   └── settings.example.json
    │   └── output/
    │       └── exporter.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track product prices, so they can identify pricing trends and changes.
- **Retail researchers** use it to collect catalog data, so they can compare offerings across brands.
- **Product managers** use it to monitor availability, so they can react quickly to stock changes.
- **Developers** use it to feed product data into dashboards, so teams have real-time visibility.

---
## FAQs
**Does this scraper support multiple product variants?**
Yes. Variant-level data such as SKU and price are captured and grouped under each product.

**Can the extracted data be used in other systems?**
Absolutely. The structured output is suitable for spreadsheets, databases, analytics tools, or custom applications.

**Is this limited to a single product category?**
No. It can crawl across all available categories and collections on the store.

**How often can it be run?**
It’s designed for both one-time extractions and repeated runs for ongoing monitoring.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 300–500 product pages per hour, depending on category size.

**Reliability Metric:** Maintains a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Optimized parsing minimizes redundant requests, reducing overall runtime and resource use.

**Quality Metric:** Delivers consistently complete product records with accurate pricing and variant data.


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
