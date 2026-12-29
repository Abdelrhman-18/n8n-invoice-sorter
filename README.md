# Invoice Sorter with n8n

An n8n workflow that reads PDF invoices from a Google Drive folder, extracts their data with AI, and saves each one to the right Google Sheet based on its issue date.

![Workflow in n8n](screenshots/workflow.jpg)

## How it works

| Step | Node | What it does |
|---|---|---|
| 1 | **Google Drive Trigger** | Checks the folder every minute and starts when a new invoice is added |
| 2 | **Download file** | Downloads the PDF |
| 3 | **Extract from File** | Gets the text out of the PDF |
| 4 | **Basic LLM Chain** + **OpenRouter Chat Model** | Turns the text into structured invoice data |
| 5 | **Edit Fields** | Converts the AI reply into separate fields |
| 6 | **If** | Checks whether the issue date is before 2026-01-01 |
| 7 | **Append row in sheet** / **Append row in sheet1** | Adds the invoice as a new row in the matching sheet |

There is also a manual start (**When clicking 'Execute workflow'** and **Search files and folders**) that processes every invoice already in the folder. It is useful for testing.

## The condition

The **If** node uses the issue date, not the due date.

| Issue date | Path | Sheet |
|---|---|---|
| Before 2026-01-01 | True | فواتير 2025 والأرشيف |
| 2026-01-01 or later | False | فواتير 2026 الحالية |

With both sample invoices in the folder, one goes down each path:

![One invoice on each path of the If node](screenshots/both-paths.jpg)

## The result

**INV-2025-01410** is saved in the 2025 sheet. It appears twice because it was run twice during testing.

![2025 and archive sheet](screenshots/sheet-2025.jpg)

**INV-2026-08942** is saved in the 2026 sheet.

![Current 2026 sheet](screenshots/sheet-2026.jpg)

## Arabic text in the PDFs

Arabic letters can come out of a PDF reversed or in separate shapes. The expression in **Basic LLM Chain** puts them back in order before the text reaches the AI.

## Run it yourself

1. Download [invoice-sorter.json](invoice-sorter.json).
2. In n8n, create a workflow, open the **⋯** menu and choose **Import JSON**.
3. Create a Google Drive folder for the invoices.
4. Create a Google Sheet with two tabs, one for 2025 and older and one for 2026. Put these headers in the first row of both:

   ```
   invoice_number | invoice_date | due_date | vendor | customer | subtotal | tax | total
   ```

5. In Google Cloud, enable the Google Drive and Google Sheets APIs, then create an OAuth client.
6. Connect your Google account in the Drive and Sheets nodes, and your OpenRouter API key in **OpenRouter Chat Model**.
7. Choose your folder in **Google Drive Trigger** and in **Search files and folders**.
8. Choose the 2025 tab in **Append row in sheet** and the 2026 tab in **Append row in sheet1**.
9. Add a PDF invoice to the folder, click **Execute**, and check that the row arrives in the right tab.
10. Click **Publish** so new invoices are processed automatically.

The workflow file contains no credentials and no links to a real folder or sheet, so steps 6 to 8 are required.
