##  Highlights of Major Changes 

**Authentication UI/UX:** Stabilized client-side routing and added client-side visual feedback to the nextAuth login form

**Email Alerts System:** Implemented a Email Alerts System, "email_alerts.tsx", an email alert that lets users know when competitors are updating.

**Universal Scraper (Python RLM):** Implemented a Python-based scraping system that uses LLMS (Gemini/OpenRouter) to gather any information from a multitude of e-commerce sites.

**Data Sanitization Pipeline:**  Added a preprocessing step to our scraper, in which the data ran through a sanitization pipeline that stripped away elements such as <script> and <link> tags and other HTML metadata that would otherwise massively inflate L.L.M. token usage.

## Changes in Source Code Structure

* Created a new folder in the directory src/services/python_rlm/ to house the Python scripts and the testing data.

* Moved the original scheduled scraping into a new, React-aware module — scheduled_scraping.tsx.

* Added to directory, src/app/api/integration_tests/, devoted to testing our API routes.

## Behavioral Changes

**System:** Upgraded the system to accommodate automatic scheduled scraping, and the scraper is now set to assume that items are “in stock” by default. (Using the “in stock” default guards against the possibility of missing inventory tags.) The system also now automatically sends emails to alert us to changes in competitor data.

**User:**  Created a streamlined log-in flow with an error state, a Settings page to manage tracking.

## Unresolved Issues & Backlog

* The email alert system works for scheduled scrapes, but there isn’t the option to get alerts on updates when you hit the manual scrape button

* The universal L.L.M. scraper sometimes saw product variants — like different-size sneakers — as distinct products.

* Still using a lot of tokens for the universal scraper across the heavily nested DOMs. We can trim more HTML (including the hashed class names) to get under that 10k token band, consistently.

* In the Jira Backlog, dynamic pricing system that would calculate and recommend a price that beats the competition.