---
name: goodreads-export
description: Export the user's Goodreads data through the official account download, or back up just their My Books library as a CSV. Use to request, download, verify, or prepare a Goodreads export for migration.
---

# Goodreads export

Use the [full account export](https://help.goodreads.com/s/article/000001596)
for requests for "my Goodreads data" or an account archive. Use the
[library CSV](https://help.goodreads.com/s/article/000001100) for books,
shelves, or a CSV for migration. Do not call the library CSV a complete
account export. Run both only if requested.

## Access and storage

- Use the user's authorized Goodreads account in their browser. Verify the
  account before submitting or downloading. If sign-in, email confirmation,
  or another interactive step is needed and unavailable, hand that step to the
  user. Never ask for passwords, codes, cookies, or private email links.
- Use a private local destination agreed with the user or their browser's
  Downloads folder. Keep original downloads intact; don't overwrite an
  existing backup. Don't upload or commit exports or include private contents
  or download links in chat.

## Full account export

1. On the Goodreads website, open your profile menu, then **Account
   settings > Account & notifications**. At the bottom, choose **Download my
   Goodreads data**, then **Submit request**. In the mobile app, use
   **More > Settings > Account Settings > Privacy > Request to download my
   Goodreads data**, then **Submit request**. If the request is already
   pending, resume it rather than submitting a duplicate.
2. Have the user open the confirmation email sent to the account's email
   address and choose **Confirm Data Request**. Goodreads says the
   confirmation link lasts five days. Once confirmed, report that the request
   is processing; don't claim the data has been exported yet.
3. When the **Your Data Request** email arrives, have the user choose
   **Download my data**, then **Download** on the Goodreads page to save
   the ZIP archive of JSON files.
   Goodreads says the download link lasts 90 days. If a link expires, follow
   Goodreads' instructions to submit a new request.
4. If the archive is available locally, check that it opens and its entries
   can be listed. Don't extract by default. Report the file location and any
   unreadable or unverified scope without exposing contents.

## Library CSV

1. On the desktop Goodreads site, open **My Books > Tools > Import and
   export**. Under **Export**, select **Export Library**. Wait for the
   dated export link to reflect the new request; an older link isn't proof
   that the current export finished.
2. Select the dated link to download the CSV. If the file is available
   locally, use a CSV parser to check the header and count data records,
   not physical lines; quoted fields can span lines. Report the file location,
   row count, and any parse problems without echoing private rows.

If browser controls or local file access aren't available, give the applicable
steps and name the last confirmed state: not started, awaiting confirmation,
processing, downloaded but not inspected, or verified locally.
