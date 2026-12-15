# Rapid's Lacrosse House: AI Lead-to-Quote Automation

When someone requests a quote on the website, this workflow scores the lead, logs it in a CRM, sends an instant confirmation and drafts a priced quote, with no manual data entry.

> **Rapid's Lacrosse House is a fictional company** I created as a sandbox for marketing automation. It is modeled on how a premium lacrosse equipment brand operates, but every name, product and customer in this repo is made up. No real customer or company data is used.

**Demo video:** [Watch the 3-minute walkthrough](LINK-TO-VIDEO)
**Live demo site:** [rapids-lacrosse-house](LINK-TO-SITE)

![Workflow in n8n](docs/n8n-workflow.png)

---

## What it does

When a coach, player, parent or retailer fills out the **Request a quote** form:

1. **Claude reads and scores the request.** It classifies the sales channel (online, team sales or retail), rates the lead hot, warm or cold, and writes a one-line summary.
2. **The lead lands in the CRM.** It's added to a Google Sheet, or updated if that email already exists.
3. **The customer gets an instant confirmation email.**
4. **A priced quote is drafted in Gmail.** Line items and totals come from the product catalog, and a person reviews the quote before it's sent.
5. **Hot leads trigger an alert** to my phone.
6. **Follow-ups happen on their own.** A daily check drafts a follow-up email for any quote with no reply after 3 days.
7. **Failures don't go unnoticed.** If any step fails, an error alert is sent.

## How it works

```mermaid
flowchart LR
    A[Quote form<br/>on website] --> B[n8n webhook]
    B --> C[Claude scores lead<br/>returns JSON]
    C --> D[Google Sheets CRM<br/>append or update]
    D --> E[Gmail: instant<br/>confirmation]
    E --> F[Gmail: priced<br/>quote draft]
    F --> G{Hot lead?}
    G -- yes --> H[Alert to phone]
    F --> I[Person reviews<br/>and sends quote]
    I --> J[Daily check:<br/>no reply in 3 days?]
    J -- yes --> K[Follow-up draft]
```

## Screenshots

| Website | Quote form |
| --- | --- |
| ![Homepage](docs/website.png) | ![Quote form](docs/quote-form.png) |
| **Confirmation email** | **Quote draft in Gmail** |
| ![Confirmation email](docs/confirmation-email.png) | ![Quote draft](docs/quote-draft.png) |
| **CRM sheet** | **n8n run log** |
| ![CRM sheet](docs/crm-sheet.png) | ![Execution log](docs/execution-log.png) |

**Design choices**

- **AI drafts, a person approves.** The confirmation goes out instantly, but quotes wait for a human, so the business gets speed without sending unchecked prices.
- **Structured output.** Claude returns JSON (channel, score, reason, summary, suggested products), so every downstream step can rely on the fields.
- **One source of truth for prices.** Quotes pull from the Catalog tab, not from the AI, so prices are always correct.
- **Spam protection.** A hidden spam-trap field catches bots before any data reaches the CRM.

## Tech stack

| Part | Tool |
| --- | --- |
| Website and quote form | HTML/CSS, hosted on [Netlify / GitHub Pages] |
| Workflow automation | n8n ([self-hosted on a cloud server / n8n Cloud]) |
| AI lead scoring and email drafting | Claude (Anthropic API) |
| CRM | Google Sheets (Leads and Catalog tabs) |
| Email | Gmail |
| Alerts | [Email / Telegram / Discord] |

## Results

<!-- Replace these with numbers you actually measured. -->

- Quote request to confirmation email: **[X] seconds**
- Quote request to priced quote draft: **[X] minutes**
- Test submissions run end to end without errors: **[X] of [X]**
- Manual data entry per quote: **none**

## Repo contents

| Folder | What's inside |
| --- | --- |
| `workflow/` | The n8n workflow export (credentials removed) and how to clean it |
| `website/` | The one-page site and quote form |
| `prompts/` | The Claude prompt that scores leads |
| `sample-data/` | Product catalog and synthetic test leads |
| `docs/` | Screenshots used in this README |

## Run it yourself

1. Import `workflow/rapids-quote-workflow.json` into n8n (**Workflow menu > Import from File**).
2. Create your own credentials in n8n for Google Sheets, Gmail and the Anthropic API.
3. Create a Google Sheet with a **Leads** tab and a **Catalog** tab, then paste in `sample-data/catalog.csv`.
4. Copy the webhook URL from n8n into the form's `action` in `website/index.html`.
5. Submit a test request and watch the run in n8n's **Executions** tab.

## What's next

- **Customer simulator:** an n8n workflow where Claude invents realistic buyers and submits requests on a schedule
- **Real CRM:** move from Google Sheets to Twenty
- **Dashboards:** Metabase for sales and leads, plus a Streamlit app for advanced stats
- **Email campaigns:** Mautic for nurture sequences and seasonal promotions

---

Built by **Jaden [Last name]**: [LinkedIn](LINK) · [Email](mailto:EMAIL)
