# Ad results vs real sales

A small browser tool that compares the purchases reported by Google Ads and Meta Ads with the orders a web shop actually recorded. It also matches each sale in Google Analytics with the web shop by its ID number.

**Live page:** https://sabina-sirco.github.io/ad-results-vs-sales/

## Why I built it

In my work with paid campaigns for an online shop, the numbers in Google Ads and Meta never matched the sales in the shop's own system. Both platforms often claim the same order, and each uses its own attribution rules. I always check platform reports against real sales before moving budget, and I wanted a quick way to do that without building a new spreadsheet every month.

## What it shows

- Reported purchases next to real orders from the web shop and app, for each channel and campaign
- How much each platform over-reports, in percent
- Real ROAS (real revenue divided by spend) next to the ROAS the platform reports
- Cost per order and cost per new customer
- A week-by-week view of reported vs real purchases
- Budget advice per campaign (raise, keep or cut), based on real ROAS against a target you set
- An editable budget plan that shows expected real orders, revenue and ROAS for the new budgets
- Real sales split by web shop and mobile app, and by new and returning customers, for every source (paid, email, organic, direct)
- Sales matched by ID between Google Analytics and the web shop: found in both, only in the shop, only in Analytics, and sales where the amounts differ. Each list can be downloaded as CSV
- Google Ads totals next to the Analytics sales from Google Ads and the ones found in the web shop
- Email campaigns: purchases the email platform reported (Brevo, Klaviyo, Mailchimp or any other with a CSV export) next to the sales Google Analytics recorded and the web shop confirmed, for each campaign
- Clicks per real order and real conversion rate for each campaign, with a note on campaigns that get many clicks but few orders

## How to use it

1. Open the live page. It loads sample data first.
2. Export your campaign data from Google Ads and Meta Ads Manager as CSV, with one row per day and campaign.
3. Export your orders from the web shop (and mobile app, if you have one) with date, revenue, source (UTM source) and, if you have them, platform (web shop or app), campaign and new customer.
4. Export your sales from Google Analytics with transaction ID and purchase revenue, and if possible date and session source / medium.
5. For email campaigns, export the campaign statistics from your email platform, with one row per campaign. Purchases appear there only if a purchase is set up as a conversion. If the export has no purchases, add a Conversions column with the number from each campaign report.
6. Choose the files, check the ID and amount columns, and click **Compare my files**.
7. Pick the currency label (EUR or BAM) and, if you need it, a from and to date.

To match sales by ID only, you need just the shop orders and the Google Analytics file. The ID can be an order number, a policy number or any other number, as long as it is the same in both places.

All calculations run in the browser. No data is uploaded or stored anywhere.

Column names are matched loosely (for example "Cost", "Spend" or "Amount spent" all work), and both `1,234.56` and `1.234,56` number formats are read. The sample files in `sample-data/` show the expected format.

## Sample data

The sample data is made up. It describes a fictional online outdoor gear shop in November 2026, with three Google Ads campaigns, two Meta campaigns, about 620 orders from the web shop and app, and a Google Analytics list with some missing, extra and different sales. The email file has four made-up email campaigns. It is not based on any real company's data.

## Limits

- Orders are matched to a channel by the source field in the shop's data, so the result is only as good as the UTM tagging.
- The tool compares orders within the days covered by the ad exports. It does not model attribution windows or view-through conversions.
- Amounts can be labelled EUR or BAM, but currencies are not converted. All files should use the same currency.
- **UTM parameters must be active in the email platform.** Email sales are linked to a campaign by the UTM tags in the email links (`utm_medium=email` and the campaign name). Without them, a sale cannot be connected to an email.
- Customer names and email addresses are not needed. Remove them from the files.
- ID matching works only when Google Analytics receives the same ID that the shop saves.

## Built with

Plain HTML, CSS and JavaScript, no frameworks. I wrote it with help from Claude (AI) and checked the totals against the raw sample files. Hosted on GitHub Pages.

---

Sabina Sirćo · [LinkedIn](https://www.linkedin.com/in/sabina-sirco/)
