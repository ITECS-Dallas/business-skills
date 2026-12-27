# Review overdue invoices with AI

Use an aging report to decide which customers need a reminder today. The skill writes draft text for review. You keep control of the email.

## Try it with four fictional invoices

1. Unzip the download. Open a fresh conversation in an assistant that accepts text. No accounting or email connection is required.
2. Paste the full contents of `SKILL.md` and `examples/practice.csv`, or attach both files if your assistant reads them. Leave the review key closed.
3. Add this request.

> Follow the attached or pasted instructions. Review the invoice table as of June 30, 2026. Show your decisions and reconcile the overdue balance. Write any reminder text here. Send nothing.

4. Compare each invoice and the dollar totals with [the review key](examples/review-key.md). The wording of your draft can differ.

## Use your own export

Use your approved workspace. Match the column names in the [sample](examples/practice.csv) and supply a review date. Use one USD balance per invoice. Keep invoice IDs as text. Enter `yes` or `no` for an open dispute. Use `none` only when you know there was no earlier contact.

The sample uses a three-day contact window covering the review day and the two preceding calendar days. Replace that rule with your team's policy if it differs. Check the latest receipts before using a draft. An export can be out of date.

Version 0.1.0 · [Changes](CHANGELOG.md) · [ITECS.ai](https://itecs.ai/)
