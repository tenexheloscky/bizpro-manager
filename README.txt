Invoice Desk — COMPLETE STARTER
================================

WHAT IS INCLUDED
- Offline-first invoice and customer manager
- Business profile and currency selector
- Create invoices with multiple line items
- Mark invoices paid/unpaid
- Print invoices / Save as PDF through the print dialog
- Premium feature screens and licence-entry placeholder
- Electron desktop wrapper and Windows installer build workflow

IMPORTANT LIMITATIONS
- This is a functional starter, not a finished commercial product.
- App data is stored in this browser/app profile on the device. Clearing app/browser data can erase it.
- Premium activation is intentionally NOT connected. The licence form is only a placeholder.
- No payment processing, cloud sync, tax compliance, email sending or automatic recurring billing is connected.
- Do not advertise premium as purchasable until secure payment and server-side licence verification are implemented.
- This app does not guarantee income.

RUN ON ANDROID
1. Extract the ZIP using a file manager.
2. Open index.html in Chrome to test the web app.
3. For best offline testing, keep all project files together.

BUILD WINDOWS EXE WITHOUT OWNING A WINDOWS PC
1. Create a GitHub account (or use an account managed with a parent/guardian).
2. Create a new repository and upload ALL files/folders from this project.
3. Open the repository's Actions tab.
4. Run "Build Windows installer" using Run workflow, or push to main.
5. Wait for the workflow to finish.
6. Open the completed workflow run and download the artifact named Invoice-Desk-Windows-Installer.
7. Extract the artifact to get the Windows .exe installer.

The workflow uses GitHub-hosted Windows runners. GitHub usage limits and account terms apply.
Do not upload secrets, payment card details, passwords or private customer data to the repository.

LOCAL BUILD (WINDOWS PC)
1. Install Node.js 20 or later.
2. Extract the project.
3. Open a terminal in the project folder.
4. Run: npm install
5. Run: npm run dist
6. Find the installer in the dist folder.

NEXT BEFORE COMMERCIAL LAUNCH
- Add secure server-side accounts/licence verification.
- Connect a payment processor that supports Uganda merchant onboarding and payouts.
- Add privacy policy, terms, support contact and proper data protection.
- Test backups, restore, printing and installer on real Windows devices.
- Check tax/invoice requirements in each market.
- Get an adult's help with payment-provider and publishing accounts where required.


Recent appearance and feature updates:
- Three printable invoice styles: Executive Gold, Modern Blue, and Minimal Clean.
- Savings goals with target amounts, saved totals, progress bars, and add-funds actions.
- Optional local app password lock using PBKDF2 password hashing. This is a convenience lock, not full data encryption.
- Backup and Restore controls have been removed from the interface.


INVOICE PDF EXPORT
Open Invoices and tap Download PDF. In the print window, choose Save as PDF (or the PDF destination on your device) to save and share the invoice. The PDF layout includes the business logo, invoice number, billed-to/from details, line items, total, payment method and notes.


Latest update: invoices now wait for the uploaded business logo to load before opening the PDF print dialog. Use the Receipt button on an invoice to record a payment. Receipts are stored locally, include the business logo and payment/balance details, and can be previewed or saved as PDF through the device print dialog.


Latest document features:
- Receipts can be created independently of invoices. Invoice reference is optional.
- Business Documents supports quotations, purchase orders, delivery notes, credit notes, customer statements, proposals, service agreements, payment requests and general letters.
- Preview and print-to-PDF are available for receipts and business documents.
- Use your device sharing menu to share exported PDFs with clients or suppliers.


PAYMENT REQUEST LETTERS
From the Invoices list, choose Create payment request beside an invoice. Invoice Desk prepares a letter using the customer, invoice date/number, business profile and logo, and the remaining balance after recorded receipts. Use Download / Save as PDF in the preview tab and choose Save as PDF in the print dialog. Requests cannot be generated when the invoice has no outstanding balance.


Professional document templates update:
- Structured quotation, purchase order, delivery note, credit note and statement of account line-item tables.
- Service and maintenance agreements with editable benefits, covered services, exclusions, equipment details and terms.
- Business proposals with editable executive summary, objective, solution, benefits, timeline and deliverables sections.
- Custom document numbers, references, recipient addresses, dates, terms and notes.
- Business signature image upload in Settings; the uploaded signature is placed on generated business documents.
- Data remains stored locally in this browser/device. Use the same device/browser profile to access it.
