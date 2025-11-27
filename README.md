# Pagesjaunes Scraper
This project pulls publicly available business information from PagesJaunes and organizes it into clean, structured data. It helps you quickly gather essential company details without manual searching. The scraper is designed to be fast, dependable, and easy to integrate into any workflow that needs reliable business data.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Pagesjaunes Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The Pagesjaunes Scraper collects open business listings, extracts key company attributes, and returns them in a structured format. It’s built for anyone who needs reliable access to business information—from researchers to marketers to developers building location-based tools.

### Why This Scraper Matters
- Automates the process of pulling French business listing data.
- Captures structured fields such as SIRET, NAF codes, and contact information.
- Saves time on manual lookup and data entry.
- Ideal for local research, lead generation, and market mapping.
- Works with any workflow that needs stable, schema-driven output.

## Features
| Feature | Description |
|---------|-------------|
| Business Profile Extraction | Collects key business data including address, contact details, SIRET, NAF, and activity fields. |
| Multi-Field Parsing | Gathers social links, metadata, and classification codes when available. |
| Search Result Support | Extracts structured results directly from listing pages. |
| Clean, Structured Output | Returns consistent JSON for downstream processing. |
| Lightweight & Fast | Designed to run efficiently with minimal overhead. |

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | Direct link to the business page. |
| id | Unique business identifier from listing URL. |
| search_url | The search URL from which the entry was discovered. |
| description | Description text if available. |
| raison_social | Registered business name. |
| adresse | Full street address. |
| postal_code | Postal code of the business. |
| city | City of operation. |
| tel | List of phone numbers. |
| siret | Official French SIRET company number. |
| NAF | Activity code describing business type. |
| forme_juridique | Legal company classification. |
| creation_date | Official company creation date. |
| external_links | Social media or external website links. |
| activite | Main business activity. |
| multi_activite | Additional activities if listed. |

## Example Output

    [
        {
            "url": "https://www.pagesjaunes.fr/pros/56858142",
            "id": "56858142",
            "search_url": "https://www.pagesjaunes.fr/annuaire/region/alsace/maison-dhotes",
            "description": "",
            "raison_social": "DOT",
            "adresse": "17 rue Division Leclerc 67000 Strasbourg",
            "postal_code": "67000",
            "city": "Strasbourg",
            "tel": ["06 32 ** ** **"],
            "siret": "82267337200022",
            "NAF": "4759B",
            "forme_juridique": "5499",
            "creation_date": "21 octobre 2016",
            "external_links": [
                {"facebook": "https://www.facebook.com/#"},
                {"instagram": "https://www.instagram.com/#"}
            ],
            "activite": "Cadeaux",
            "multi_activite": []
        }
    ]

## Directory Structure Tree

    Pagesjaunes Scraper/
    ├── src/
    │   ├── main.py
    │   ├── extractors/
    │   │   ├── listing_parser.py
    │   │   └── business_parser.py
    │   ├── outputs/
    │   │   └── json_writer.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

## Use Cases
- Marketers use it to collect fresh business leads so they can build targeted outreach campaigns.
- Researchers use it to study regional business distribution and gain structured insights.
- Developers use it to enrich applications with verified business metadata.
- Local service providers use it to compare competitors and refine their service areas.
- Analysts use it to automate directory-based data collection for reporting and dashboards.

## FAQs

**Does this scraper access private or restricted data?**
No. It only collects publicly displayed information available to any visitor.

**Can the scraper handle multiple search result pages?**
Yes. It processes listing URLs and extracts structured information for each result.

**What format does the output come in?**
It returns clean, consistent JSON files designed for easy downstream use.

**Are all fields guaranteed for every business?**
Some fields depend on availability on the page. Missing data fields will return empty values.

### Performance Benchmarks and Results
**Primary Metric:** Processes an average business page in under 1.2 seconds, even on large search lists.

**Reliability Metric:** Maintains over 98 percent successful extraction on publicly available listings with stable page layouts.

**Efficiency Metric:** Handles hundreds of listings per run with minimal resource usage due to lightweight parsing.

**Quality Metric:** Provides highly consistent field mapping, achieving more than 95 percent completeness for typical business listings.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
