---
title: Troubleshooting
description: Fix common sign-in errors, missing team invitations, slow data exports, and billing discrepancies.
summary: Step-by-step checks for resolving sign-in failures, expired invitations, delayed ZIP exports, and invoice mismatches before contacting support.
sources:
  - {title: "Getting started", url: /articles/getting-started/}
  - {title: "Account and billing", url: /articles/account/}
  - {title: "Contact support", url: /contact/}
---
# Troubleshooting

Run through the checks below before opening a support ticket. Most issues resolve in a few minutes.

## Cannot sign in or reset password

- Confirm you are using the exact email address registered to your account.
- Check spam and quarantine folders for the password reset email; links expire after one hour.
- Clear cached site data for your browser or try a private window if a session keeps looping back to sign-in.

## Teammate never received an invitation

1. Open **Members** inside the [project](/glossary/#project) and check that the invitation is listed under **Pending**.
2. Verify the spelling of the email address and confirm their mail server allows messages from Example App.
3. Select **Resend invite** if the link is older than seven days.

## Export ZIP file is taking too long

Large [exports](/glossary/#export) run asynchronously. Small workspaces finish within a minute; larger workspaces with attachments can take up to 30 minutes.

- Confirm your workspace owner email address is verified so the download notification can arrive.
- Avoid starting duplicate exports while one is already queued.
- Check available disk space before unzipping archives over 1 GB.

## Invoice does not match expected plan

Plan changes prorate automatically by day. Open **Settings > Billing > Invoices** to inspect line items showing the old plan credit and the new plan charge.

> [!IMPORTANT]
> When [contacting support](/contact/), include your workspace name, the date the issue started, and any error text shown on screen. Never send passwords or full card numbers.
