[Goeshow Exhibitor List Scraper](https://apify.com/skython/goeshow-exhibitor-list-scraper?fpr=data)

## 🤖 Goeshow Exhibitor List Scraper

Simple web scraper for extracting exhibitor data from trade show exhibitor lists provided by **Goeshow**.

Easily scrape company profiles including **company details, websites, social media links, product categories, contact person, and more**.

Ideal for **B2B lead generation, market research, event networking, and competitive analysis**.

Supports multiple **Goeshow** exhibition websites with a consistent HTML structure.

## 🔎 Testing Exhibitor List URLs for FREE

- Since I have multiple exhibitor list scraper actors for different types of trade event websites, it might be hard to find the correct actor for your exhibitor list URL.
- Use [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor to test your exhibitor list URLs **for FREE** and see which scraper can process them.

## 🎯 Supported Website Structure

- This scraper is designed to extract data from exhibitor directories with the same HTML structure as the supported Goeshow exhibitor lists below.
- Take a look at some of the event websites from the below list. Your event website URL might be in that list.
- If you are not sure about if this actor is capable of scraping your event URL, test it with [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor.

## 🌐 Supported Goeshow Events (Exhibitor Lists)

**Note:** *The following partial list includes Goeshow exhibitor directory URLs that have been tested so far. Other Goeshow or different events with the same website structure may also be supported.*

**Full list of supported events:** [**View on GitHub**](https://github.com/selimgokirmak/goeshow-supported-events)

- [maps.goeshow.com/vg/annual/2026](https://maps.goeshow.com/vg/annual/2026/exhibitor_list)
- [maps.goeshow.com/rims/annual/2026](https://maps.goeshow.com/rims/annual/2026/exhibitor_list)
- [maps.goeshow.com/mdna/xpo/2026](https://maps.goeshow.com/mdna/xpo/2026/exhibitor_list)
- [maps.goeshow.com/ausa/annual/2026](https://maps.goeshow.com/ausa/annual/2026/exhibitor_list)
- [maps.goeshow.com/eaa/airventure/2026](https://maps.goeshow.com/eaa/airventure/2026/exhibitor_list)
- [maps.goeshow.com/aam/annual/2026](https://maps.goeshow.com/aam/annual/2026/exhibit_map)
- [maps.goeshow.com/rcma/annual/2026](https://maps.goeshow.com/rcma/annual/2026/exhibit_map1)
- [maps.goeshow.com/afp/annual/2026](https://maps.goeshow.com/afp/annual/2026/exhibitor_list)
- [maps.goeshow.com/maps/global/2026](https://maps.goeshow.com/maps/global/2026/exhibitor_list)
- [maps.goeshow.com/siia/nationalconference/2025](https://maps.goeshow.com/siia/nationalconference/2025/exhibitor_list)
- [maps.goeshow.com/af/holidayshowcase/2026](https://maps.goeshow.com/af/holidayshowcase/2026/exhibitor_list)
- [maps.goeshow.com/apta/tfc/2026](https://maps.goeshow.com/apta/tfc/2026/exhibitor_list)
- [maps.goeshow.com/atec/amfoodbev/2026](https://maps.goeshow.com/atec/amfoodbev/2026/exhibitor_list)
- [maps.goeshow.com/atia/orlando/2026](https://maps.goeshow.com/atia/orlando/2026/exhibitor_list)
- [maps.goeshow.com/ausa/eurosatory/2026](https://maps.goeshow.com/ausa/eurosatory/2026/exhibitor_list)
- [maps.goeshow.com/ausa/globalforce/2026](https://maps.goeshow.com/ausa/globalforce/2026/exhibitor_list)
- [maps.goeshow.com/cite/annual/2026](https://maps.goeshow.com/cite/annual/2026/exhibitor_list)
- [maps.goeshow.com/fpma/sunshineexpo/2026](https://maps.goeshow.com/fpma/sunshineexpo/2026/exhibitor_list)
- [maps.goeshow.com/iaee/annual/2026](https://maps.goeshow.com/iaee/annual/2026/exhibitor_list)
- [maps.goeshow.com/ime/annual/2026](https://maps.goeshow.com/ime/annual/2026/exhibitor_list)

## 📌 Use Cases

- **B2B Lead Generation:** Build targeted contact lists for marketing and sales outreach.
- **Market Research:** Analyze exhibitors by product categories, brands, and sectors.
- **Event Networking:** Familiarize yourself with exhibitors before attending trade fairs.
- **Competitive Analysis:** Track competitor participation and product focus areas.

## 💰 Goeshow Exhibitor List Scraper Pricing Details

### 1. Tiered Pricing

Pricing depends on the total size of the event (not how many exhibitors you choose to scrape):

- Events with up to 2,000 exhibitors → $5 per 1,000 exhibitors
- Events with more than 2,000 exhibitors → $4 per 1,000 exhibitors

💡 The pricing tier is locked at the start of the run and applies to the entire dataset.

### 2. Loyalty Pricing

Frequent users automatically get better pricing:

- $3 per 1,000 exhibitors after you spend $39 within 30-day period

💡 The 30-day period starts with your first run using a paid subscription.

❗ Runs that are aborted immediately will not be saved to loyalty system.

## 🚀 How to Use Goeshow Exhibitor List Scraper?

1. Go to the Actor’s **Input** tab or click **Try for free**.
2. Enter the **Exhibitor List URL** of a Goeshow exhibitor directory page that matches the supported format.

- English version of the URL is expected.
- This actor expects the **Exhibitor Listing Page URL** itself, not the homepage URL of the event website.
- Category or other types of filtering are not supported. Even if the URL contains filter parameters, they will be ignored.
3. Select the preferred **Output Data Format**: **Single-Row format** or **Multi-Row format**.

- Default is the **Single-Row format**.
- Check **Output Data Formats** section to see format details.
4. Click **Save & Start** to launch the scraping process.
5. When Goeshow Exhibitor List Scraper has finished, preview or download your data from the **Output tab**.

## 🔒 Free Plan Limitations

Free plan users can scrape up to 20 exhibitors per run. Upgrade to a paid Apify plan to unlock full access and scrape all exhibitors.

## 📊 Data Fields

| Exhibitor Profile URL | Company Name | Company Address |
| --- | --- | --- |
| Company Country | Company Website | Hall Stands |
| LinkedIn Profile URL | Facebook Profile URL | Instagram Profile URL |
| Twitter Profile URL | Product Categories | Contact Person |

## 📂 Output Data Formats

There are 2 different output data formats, **Single-Row format** and **Multi-Row format**.

### 1. Single-Row format (all product categories in one row)

In this format, product categories will be saved in one row. Check **All Fields view** in the **Output tab** to see product categories.

| Exhibitor Profile URL | Company Name | Company Address | Company Country | Company Website | Hall Stands | LinkedIn Profile URL | Facebook Profile URL | Instagram Profile URL | Twitter Profile URL | Contact Person Name | Contact Person Title | Contact Person Phone |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| https://maps.goeshow.com/aam/annual/2026/exhibitor/35FAAEF0-D8BA-4FB2-B893-42FA9F3B8B0E | Morlights | Evanston, IL, 60201, United States | United States | https://www.morlights.com | 1212 | https:/linkedin.com/company/morlights/ | https:/facebook.com/Morlights/ | https:/instagram.com/morlightsdesign/ | https:/x.com/morlights | Avraham Mor | Founder & CEO |  |

### 2. Multi-Row format (one row per product category)

In this format, each category is returned as a separate row. If an exhibitor has multiple categories, it will appear in multiple rows. This does NOT affect the exhibitor limit.

**This format is for someone who wants to filter exhibitors by product groups in Excel.** Make sure to select the **All Fields view** while exporting the output data if you choose this format.

| Exhibitor Profile URL | Company Name | Company Address | Company Country | Company Website | Hall Stands | LinkedIn Profile URL | Facebook Profile URL | Instagram Profile URL | Twitter Profile URL | Contact Person Name | Contact Person Title | Contact Person Phone | Product Category |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| https://maps.goeshow.com/aam/annual/2026/exhibitor/35FAAEF0-D8BA-4FB2-B893-42FA9F3B8B0E | Morlights | Evanston, IL, 60201, United States | United States | https://www.morlights.com | 1212 | https:/linkedin.com/company/morlights/ | https:/facebook.com/Morlights/ | https:/instagram.com/morlightsdesign/ | https:/x.com/morlights | Avraham Mor | Founder & CEO |  | Architectural Services |
| https://maps.goeshow.com/aam/annual/2026/exhibitor/35FAAEF0-D8BA-4FB2-B893-42FA9F3B8B0E | Morlights | Evanston, IL, 60201, United States | United States | https://www.morlights.com | 1212 | https:/linkedin.com/company/morlights/ | https:/facebook.com/Morlights/ | https:/instagram.com/morlightsdesign/ | https:/x.com/morlights | Avraham Mor | Founder & CEO |  | Exhibition Design & Fabrication |
| https://maps.goeshow.com/aam/annual/2026/exhibitor/35FAAEF0-D8BA-4FB2-B893-42FA9F3B8B0E | Morlights | Evanston, IL, 60201, United States | United States | https://www.morlights.com | 1212 | https:/linkedin.com/company/morlights/ | https:/facebook.com/Morlights/ | https:/instagram.com/morlightsdesign/ | https:/x.com/morlights | Avraham Mor | Founder & CEO |  | Lighting |

## 👇 Check My Other Exhibitor List Scrapers

- [Exhibitor List Scraper - All-In-One](https://apify.com/skython/exhibitor-list-scraper)
- [Koelnmesse Exhibitor List Scraper](https://apify.com/skython/koelnmesse-exhibitor-list-scraper)
- [Messe Frankfurt Exhibitor List Scraper](https://apify.com/skython/messe-frankfurt-exhibitor-list-scraper)
- [Map Your Show Exhibitor List Scraper](https://apify.com/skython/map-your-show-exhibitor-list-scraper)
- [Messe Düsseldorf Exhibitor List Scraper](https://apify.com/skython/messe-duesseldorf-exhibitor-list-scraper)
- [Xporience Exhibitor List Scraper](https://apify.com/skython/xporience-exhibitor-list-scraper)
- [Reed Expo Exhibitor List Scraper](https://apify.com/skython/reed-expo-exhibitor-list-scraper)
- [Messe München Exhibitor List Scraper](https://apify.com/skython/messe-muenchen-exhibitor-list-scraper)
- [Xporience Exhibitor List Scraper V2](https://apify.com/skython/xporience-exhibitor-list-scraper-2)
- [Nürnberg Messe Exhibitor List Scraper](https://apify.com/skython/nuernberg-messe-exhibitor-list-scraper)
- [GSMA MWC Exhibitor List Scraper](https://apify.com/skython/gsma-mwc-exhibitor-list-scraper)
- [Messe Berlin Exhibitor List Scraper](https://apify.com/skython/messe-berlin-exhibitor-list-scraper)
- [AFAG Messe Exhibitor List Scraper](https://apify.com/skython/afag-messe-exhibitor-list-scraper)
- [Messe Stuttgart Exhibitor List Scraper](https://apify.com/skython/messe-stuttgart-exhibitor-list-scraper)
- [Messe Essen Exhibitor List Scraper](https://apify.com/skython/messe-essen-exhibitor-list-scraper)
- [Informa Markets Exhibitor List Scraper](https://apify.com/skython/informa-markets-exhibitor-list-scraper)
- [Informa Markets Exhibitor List Scraper V2](https://apify.com/skython/informa-markets-exhibitor-list-scraper-2)
- [Ungerboeck Exhibitor List Scraper](https://apify.com/skython/ungerboeck-exhibitor-list-scraper)
- [A2Z Events Exhibitor List Scraper](https://apify.com/skython/a2z-events-exhibitor-list-scraper)
- [Deutsche Messe Exhibitor List Scraper](https://apify.com/skython/deutsche-messe-exhibitor-list-scraper)
- [Newfront Exhibitor List Scraper](https://apify.com/skython/newfront-exhibitor-list-scraper)

## 💬 Feedback & Support

Have questions, suggestions, or found a bug? Create an issue in the [**Actor’s Issues tab**](https://console.apify.com/actors/f2bL5fTR7x9swi6fF/issues).