# __*1. Highlights of Major Changes*__

## **System Behavior Changes**

* **Automated Scraping:** The entirely manual scrape trigger was replaced by a Cron job, a background worker that continually checked, e.g., competitor prices. In the past, merchants could view only raw table data indicating how prices changed over time.

* **Analytics Visualization:** Adding a new interface that gives users access to manage what type of alerts they receive, they can use new data tables to add/remove items from competitor products 

* **Alert Scaffolding:** Began implementing the threshold notification system so users can be alerted when a competitor's price drops below a specific margin.

## **Source Code Structure Changes**

* **Cron/Scheduler Integration:** Implemented a new scheduling module that, within a business capacity, can handle periodic background tasks which is spereate from the Next.js API.

* **Database Schema Revamp:** We changed the SQLite schema so that it can handle the background jobs. The user_scrapes table was created to move the store_id out of scrape_runs so that when cron jobs are executed outside of a specific user session, we still know to whom that data belongs.


# __*2. Unresolved Issues*__

* **Advanced Anti-Bot Protections:** Certain highly secure sites — including some of those belonging to Amazon, one of our closest competitors — intermittently blocked us. In addition, we are looking at headless browser solutions like Puppeteer and at ways to rotate proxies to get around blocks, although the system is still most stable on Shopify/WooCommerce JSON endpoints.


* **Integration Testing Backlog:** Because of major changes we made during this iteration, such as the Cron job integration and the major schema revamp, integration testing was pushed to the end.

