# Workflow

Put your cleaned n8n export here as `rapids-quote-workflow.json`.

## Export it

In n8n, open the workflow, click the **...** menu in the top right, and choose **Download**. Keep the original file private as your backup. Make a copy to clean for this repo.

## Clean it before it goes public

n8n doesn't remove sensitive details from exports, so open the copy in a text editor and go through this list:

- [ ] **Credential names:** exports include credential names and IDs. The IDs are harmless, but rename any credential whose name gives away an email or account (for example, change `jaden@gmail.com Gmail` to `Gmail account`).
- [ ] **HTTP Request headers:** if any HTTP Request node has an API key or token typed into a header, replace it with `YOUR_API_KEY`.
- [ ] **Pinned data:** remove any pinned test data (look for a `pinData` section) or replace it with the synthetic leads from `sample-data/`.
- [ ] **Webhook path:** replace the webhook path with `YOUR-WEBHOOK-PATH`. Anyone who knows the live path can send data into your workflow.
- [ ] **Emails and URLs:** search for `@`, `http` and `.com`, and swap any real addresses for placeholders like `sales@example.com`.
- [ ] **Sheet and document IDs:** replace your Google Sheet ID with `YOUR_SHEET_ID`.
- [ ] **Final check:** search the file for `key`, `token`, `secret` and `password`. Nothing real should be left.

Then do the same search on `website/index.html`, especially the form's `action` URL.
