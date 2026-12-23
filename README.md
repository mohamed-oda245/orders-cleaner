# Orders cleaner

A browser-only tool for a small shop's order export. Paste the rows from Excel or Google Sheets and it
shows the total, the months in order, the duplicate orders, the ones that were not paid, and the top
products. Arabic interface. No upload, no signup, no server: the arithmetic runs in the page.

**Live:** https://mohamed-oda245.github.io/orders-cleaner/

**The sample rows are invented.** They exist to show the output shape. They are not a client's numbers
and not a real result.

## What it does not do

- It does not know the currency. The numbers come out exactly as they are in your file, so set the
  currency yourself.
- It does not match a bank statement against the orders. Full reconciliation needs two files and a
  person.
- Odd column names, images or merged cells can leave the result incomplete. The page tells you how many
  rows it dropped rather than quietly counting them.
- Nothing is saved and nothing is sent. Close the page and the data is gone. That one is a fact about the file rather than a promise: checked on 24 December 2026, the page makes no network request, has no form action, and touches neither localStorage nor a cookie.
- There are no automated tests. It is one HTML file, and the only check is opening it and pasting the
  sample rows.

Built by the5vs as a free tool, not a quote and not a service request.
