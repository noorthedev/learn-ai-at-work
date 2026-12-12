# Step 02 — My Checks

## Rosa's decisions

### Apply these three payments

1. PAY-9035 Apply 50.49 to INV-4247 as a part payment. Leave 50.50 open.
2. PAY-9036 Apply 281.05 to INV-4242. Hold the extra 120.00 as unallocated under policy section 8.1.
3. PAY-9038 Apply 1,395.69 to INV-4197 and 1,442.92 to INV-4256, as confirmed by Westgate's remittance in email 04.

### Hold these five payments as unallocated

1. PAY-9037 Keep unallocated until Ben confirms with the customer what the payment is for.
2. PAY-9039 Keep unallocated until the customer is contacted.
3. PAY-9040 Keep unallocated until the customer is contacted.
4. PAY-9041 Keep unallocated until the customer is contacted.
5. PAY-9042 Keep unallocated until the customer is contacted.

These five payments must not be applied until the required confirmation or customer contact has taken place.


## Figures verification

1. The sum of amount_open is 36,878.25. It matches the reported total.
2. Date checks passed:
   - INV-4247: -2 days (not yet due).
   - INV-4206: 29 days overdue.
   - INV-4141: 72 days overdue.
3. INV-4215 and INV-4258 are absent because they were paid last week.

The date checks would catch an incorrect due date or days-overdue calculation.
The absence of already-paid invoices helps catch a payment being applied twice.

All three manual checks passed.


## Workbook verification

1. Both Invoices and Summary sheets are present.
2. Grand total in Summary B11 is 36,878.25.
3. Age-band totals use formulas.
4. Westgate College Catering total is 4,699.53, verified from its three open invoices.

Formulas are used because they calculate totals automatically. If invoice amounts change, the Summary updates automatically. This reduces manual errors and keeps the figures accurate.

All workbook checks passed.


## Memo review

The earlier correction about section 6.3 has been resolved. The updated memo correctly includes Ben's authority to approve credit notes up to 500, Rosa up to 2,500 and Amira above 2,500.

## Round 2 decision

I approve widening the sources to include `copperleaf/customers.csv` and running the over-limit hold test.

Reason: Policy 4.1 has two separate hold triggers. The overdue-days test has been checked, but the over-limit test has not. Checking the customer credit limits will help identify whether any other account also meets the hold rule. I want the memo to give Amira a complete and accurate picture before the independent review.

## Over-limit test (Policy 4.1)

I checked all 19 customers with open invoices against `customers.csv`, matching by customer ID. All IDs and names matched, and no credit limits were missing.

The threshold is 110% of each customer's credit limit. No account exceeded it (0 of 19). The closest was The Lantern Room (C015): limit 7,000.00, threshold 7,700.00, open balance 6,484.91. A balance must be greater than 7,700.00 to trigger; 7,700.01 would trigger.

Harbourline Hotels Group (C001) has a 25,000.00 credit limit and 10,211.79 open, so it does not meet the over-limit trigger. Its INV-4141 still meets the separate more-than-60-days trigger. Because Harbourline's limit is above 10,000, Amira must be informed the same day if the hold is placed (Policy 4.3).

Disputed INV-4199 was included in Brickyard's account balance because the policy's balance definition includes all unpaid amounts. It remains separately shown in the ageing report.

## Memo update — manual check priority

I would check Change 4 first. Harbourline's hold must be supported by the correct policy trigger. INV-4141 is 72 days overdue, which is more than 60 days under Policy 4.1. The over-limit test did not trigger a hold. I want to make sure the memo clearly explains this distinction.


### Manual check — Updated overdue memo

- First check: Change 1 — Decision 2.
- Confirm that the memo first asks to check whether the 45-day final notices for Harbourline INV-4141 and INV-4161 have already gone out.
- Confirm that Rosa signs and sends them only if they have not already been sent.

- Figures, dates and invoice numbers must remain unchanged.

Updated memo checked: Decision 2, Decision 3, age-band labels, over-limit result and Harbourline credit limit verified against the supplied memo text.

Updated memo final check:
- Decision 2 correctly asks for the final-notice history to be checked first.
- Rosa signs and sends the notices only if they have not already gone out.
- The opening paragraph now agrees with Decision 2.
- Figures, dates and invoice numbers remain unchanged.


## Monday slides verification

All 8 slides reviewed.
Slides 2 to 8 checked against the verified figures and memo.
Disputed INV-4199 is shown separately from the ageing bands.
Policy references on slides 5 and 7 checked against the memo.

If I were Amira, I would read Slide 7 first because it shows the decisions required. The current deck puts decisions on Slide 7, so the order does not prioritise the decisions. However, the background information helps explain those decisions.



## Revised Monday slides verification

- Revised presentation contains exactly 5 slides, as required by the README.
- Slide 1: Title and report date checked.
- Slide 2: Total outstanding, overdue and disputed figures checked.
- Slide 3: Ageing bands checked; disputed invoice shown separately.
- Slide 4: Five largest customer balances checked and ranked correctly.
- Slide 5: Decisions and policy references checked.
- Policy 4.4 hold-lifting rule added.
- Ben's credit note authority up to 500 correctly identified.
- All five slides reviewed.