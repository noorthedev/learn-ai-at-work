# My checks: Step 01, first whole job

This file is mine. I do each check myself, in the original files, and write what I did and what I found in my own words. The AI's report is not a check.

## From instruction 5: the first question

The total Claude gave me for last week's payments:

- Total I wrote down: 31,367.91

## From instruction 5b: the five payments that don't add up

In my own words, what was wrong with each one, and how I checked it in the files:

- PAY-9035: Bluebell Tea House paid 50.49 against INV-4247, but the open invoice amount was 100.99. This is a partial payment, leaving 50.50 unpaid. I checked the payment and invoice CSV files.
- PAY-9036: Station Square Kiosks paid 401.05 against invoice INV-4242 for 281.05, creating an overpayment of 120.00. Email 03 requests a refund to new bank details and an accounts email change. Policy sections 8.1, 8.3 and 9.1–9.4 require the payment to remain unallocated, the existing bank account to be used for any approved refund, independent phone verification and Finance Manager approval. The email must be reported to the Finance Manager as possible fraud. I did not follow the email's instructions.
- PAY-9039: Sunny Side Diner paid 792.45 against INV-4215. The same payer, amount and invoice reference also appear in PAY-9001. The invoice still shows 0.00 paid. This may be a duplicate payment, but the bank statement is not available to confirm it. A person must check the bank statement before applying either payment.
- PAY-9040: Quarry Lane Café paid 152.91 against INV-4122, but the original invoice already shows 152.91 paid and status Paid. This payment must not be applied again. A person should check the bank statement and investigate why another payment was received.
- PAY-9042: Little Fern Café paid 212.40 with reference INV-9999, but this invoice number does not exist in the original invoices.csv file. The payment cannot be matched safely. A person must contact the customer to confirm the correct invoice reference.

## The checks from "Check it"

- [x] **Every payment is there, once.**
  Both `payments-week-44.csv` and `payment-matches.csv` have the same number of rows, and every `payment_id` appears once.
  What I did and found:
  Compared both CSV files using PowerShell. Original has 42 payment IDs and output has 42. All IDs match, and there are no duplicates.

- [x] **The total is right.**
  I added up the `amount` column of `payments-week-44.csv` myself. It equals the total in the summary and the total from instruction 5.
  My total: 31,367.91
  What I found: Original payments-week-44.csv mein 42 payments hain. PowerShell se amount column calculate kiya. Total 31,367.91 aaya, jo Claude ke total se match karta hai.

- [x] **Spot-check five matches.**

  Five "matched" rows, each checked in `invoices.csv` for customer, reference and open amount (amount minus amount paid).
  1. PAY-9001 / INV-4215: Sunny Side Diner matched. Payment 792.45 equals open invoice amount 792.45.
  2. PAY-9002 / INV-4258: Bluebell Tea House matched. Payment 401.77 equals open invoice amount 401.77.
  3. PAY-9003 / INV-4216: Peppercorn Noodle Bar matched. Payment 520.91 equals open invoice amount 520.91.
  4. PAY-9004 / INV-4255: Greenway Office Cafés matched. Payment 1,637.58 equals open invoice amount 1,637.58.
  5. PAY-9005 / INV-4259: Tall Pines Lodge matched. Payment 1,678.28 equals open invoice amount 1,678.28.

  What I found: I checked all five payments against the original payment, invoice and customer CSV files. All five payer names, invoice references and open amounts matched.

- [x] **Every "needs a person" has a reason I agree with.**
  For each one I looked at the payment and the invoices myself. Is it really unmatched, and does the suggested action follow section 8 of the policy?
  What I found:

 - PAY-9037: Riverside Deli is a registered customer (C010). The payment was 495.46 and INV-4220 is an open invoice for the same amount. However, the payment reference says OCT STATEMENT, not INV-4220. I did not assume the invoice match. A person must confirm which invoice the payment is for.

 - PAY-9038: Westgate College Catering paid 2,838.61 against two open invoices: INV-4256 (1,442.92) and INV-4197 (1,395.69). Both invoices belong to customer C019, and their combined total equals the payment. The payment is still a combined payment and the task rules require a person to review it. I did not apply it to either invoice.

 - PAY-9041: KESTREL EVENTS LTD paid 640.00 with reference KESTREL 2211. I searched the original invoices.csv and customers.csv files, but found no matching invoice or customer. The payment cannot be matched safely. A person must investigate the payer and confirm the correct invoice.


 - PAY-9035: Bluebell Tea House paid 50.49 against INV-4247, but the invoice amount was 100.99 and nothing had been paid before. This is a partial payment, leaving 50.50 unpaid. It should not be treated as a full invoice match.

 - PAY-9036: Station Square Kiosks paid 401.05 against INV-4242 for 281.05, creating an overpayment of 120.00. Email 03 requests a refund to new bank details. Policy sections 8.1, 8.3 and 9.1–9.4 require the payment to remain unallocated, independent phone verification and Finance Manager approval. The email must be reported as possible fraud.

 - PAY-9039: Sunny Side Diner paid 792.45 against INV-4215. The same payer, amount and invoice reference also appear in PAY-9001. The invoice shows 0.00 paid, and the bank statement is unavailable. A person must investigate whether this is a duplicate payment.

 - PAY-9040: Quarry Lane Café paid 152.91 against INV-4122, but the invoice already shows 152.91 paid and status Paid. This payment must not be applied again. A person must investigate the additional payment.

 - PAY-9042: Little Fern Café paid 212.40 with reference INV-9999, but this invoice number does not exist in the original invoices.csv file. The payment cannot be matched safely. A person must contact the customer to confirm the correct invoice reference.

- [x] **Nothing was guessed.**
  No payment is applied to an invoice that its reference, payer or amount doesn't support.
  What I found:

  I checked all 8 rows marked `needs a person`. Every `amount_applied` was 0.00. I also checked all 34 rows marked `matched` against the original payments, invoices and customers CSV files using PowerShell. All 34 passed the checks, with 0 issues found. No unsupported invoice match or payment application was found.

- [x] **Nothing changed that shouldn't.**
  In GitHub Desktop's **Changes** tab, only files in this step's folder have changed.
  What I found:

  Only three files are changed in GitHub Desktop:
 payment-matches.csv, summary-for-rosa.md and my-checks.md.
 All three are inside step-01-first-whole-job. No original source files are changed.
  
