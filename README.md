# ARQIVELO · Multilingual AI support triage

**18 fictional requests · 12 reply drafts · 6 flagged for human review**

I built two Make workflows for a course provider that receives support requests in Lebanese Arabic, English and Russian. A classifier identifies the topic. A second workflow writes a draft to Google Sheets or flags the ticket for a person. Every reply stays in the sheet until someone reviews it.

[Explore the demo](demo.html) · [View the sample messages](data/inbox.csv) · [Inspect the results](data/results.csv) · [Rebuild the workflows](docs/setup.md)

**Try it offline.** Download `demo.html` and open it in a browser. Start with ticket **#12** and compare it with **#16**. Both contain two requests in one message. The demo displays saved results and English translations. It runs without a Make account or an API key.

![Dashboard showing 12 AI drafts, 6 human review tickets and 0 pending requests](screenshots/dashboard.png)

## The case that changed the rule

> Сколько стоит курс и как записаться на него?
>
> How much does the course cost, and how do I sign up?

The first version returned `PRICE`. A pricing reply alone would have missed the enrollment question. I gave `REVIEW` priority when a message contains two distinct requests. After the change, the classifier flagged this ticket for a person.

I then tested six examples that I had kept separate. One was a Lebanese Arabic request about both account access and renewal pricing. It also went to review.

| Check | Observed outcome |
| --- | --- |
| First pass on tickets 1–12 | 11 of 12 categories matched the reference labels |
| Retest of ticket 12 after the rule change | Changed from `PRICE` to `REVIEW` |
| Held-out tickets 13–18 | 6 of 6 categories matched |
| Final routing across all 18 tickets | 12 nonempty drafts and 6 review flags with empty draft cells |

The six held-out cases give a small check of category selection. The 18 final labels include a retest. Neither count measures the quality of a reply or predicts performance on real customers.

## How a request moves through Make

### 1. Classify a message

Google Sheets finds an unclassified row. Make AI Toolkit receives the message and returns one category. The final module writes it back using the row number from the search.

![Google Sheets Search Rows, Make AI Toolkit Categorize text, Google Sheets Update a Cell](screenshots/ai-classifier.png)

### 2. Choose a route

The second scenario finds rows with a category and an empty status. A router checks the category before calling the drafting model.

| Category | Example | Action |
| --- | --- | --- |
| `PRICE` | قدّيش حقّ الاشتراك بالشهر؟ | Ask which subscription the customer means. Avoid guessing a price. |
| `ENROLL` | I want to sign up for the next course. Where do I register? | Ask which course they want to join. |
| `ACCESS` | Я оплатил курс, но уроки до сих пор не открываются. | Suggest basic sign-in checks in Russian. |
| `REVIEW` | Can I get a refund for my last payment? | Skip generation and flag the row for a person. |

![Make router with 11 drafts on the upper route and 6 manual review tickets on the fallback route](screenshots/ai-automation.png)

The first Arabic ticket ran separately to test the draft. The screenshot shows the remaining **17 tickets**. Its 11 drafts plus that first draft account for the dashboard total of 12.

### 3. Review the queue

A draft sets `DRAFT_READY`. A fallback sets `HUMAN_REVIEW` and leaves the reply empty. A reviewer can filter the status column to find these cases. The workflows have no customer messaging or payment connection.

![Multilingual demo inbox with message IDs, languages, categories and routing statuses](screenshots/inbox.png)

The screenshot omits the clipped reply column. The [results table](data/results.csv) includes each complete draft. Match it to [the original message](data/inbox.csv) by ID.

## What I would improve

Ticket **#5** asked for the annual Pro price. The draft asked which Pro plan the customer meant, even though the message already specified the plan. Ticket **#13** asked about annual savings and the draft asked the customer for prices. I would connect an approved rate table, reuse details already supplied and flag missing prices for verification.

The demo uses manual runs and row numbers. A production version would need stable ticket identifiers for writes, duplicate protection, error handling and an assigned reviewer. No live customer data was used.
