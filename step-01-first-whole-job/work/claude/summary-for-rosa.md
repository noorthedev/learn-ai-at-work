# Payments week 44: summary for Rosa

Payments received 2026-10-26 to 2026-10-30 (invoices.csv is the ledger before these payments). Prepared with Claude; nothing has been applied, and a person must check it (policy §10.4).

## The week in numbers

| | Payments | Amount |
| --- | ---: | ---: |
| **Received** | 42 | 31,367.91 |
| **Confirmed matched** (one open invoice paid exactly) | 34 | 25,784.54 |
| **Needs a person** | 8 | 5,583.37 |

Matched + needs a person = received (25,784.54 + 5,583.37 = 31,367.91). Each payment is counted once.

## Payments that need a person

| Payment | Payer | Amount | What it is | What Rosa should do |
| --- | --- | ---: | --- | --- |
| PAY-9035 | Bluebell Tea House | 50.49 | Part payment: 50.49 against INV-4247 (100.99 due) | Ben asks the customer why the rest is unpaid. Rosa decides whether the part can be applied (policy §8 does not cover part payments). |
| PAY-9036 | Station Square Kiosks | 401.05 | Pays INV-4242 (281.05 due) but 120.00 too much; email asks refund to new bank (possible fraud, §9.4) | Keep unallocated (§8.1). Ben contacts the customer (§8.2). Any refund only to the bank on file, Rosa approves (§8.3). |
| PAY-9037 | Riverside Deli | 495.46 | No invoice reference; amount equals INV-4220 (proposal only) | Keep unallocated (§8.1). Ben confirms with the customer what it pays (§8.2); Rosa approves applying it. |
| PAY-9038 | Westgate College Catering | 2,838.61 | One payment for INV-4256; INV-4197 (remittance email 04 agrees) | Rosa approves before it is applied to both invoices (§8.1). Evidence is strong but the Step 01 definition needs a person. |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate of PAY-9001 for INV-4215 | Keep unallocated (§8.1). Ben confirms with the customer, and Rosa approves any refund to the bank on file (§8.2, §8.3). |
| PAY-9040 | Quarry Lane Café | 152.91 | Names INV-4122, already Paid in July ledger | Keep unallocated (§8.1). Find the original July payment, then Ben contacts the customer; Rosa approves any refund (§8.2, §8.3). |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Payer is not a Copperleaf customer; reference names no invoice | Keep unallocated (§8.1). Ben asks the payer what it is for (§8.2). Do not treat it as a customer payment until known. |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999 is not an invoice | Keep unallocated (§8.1). Ben asks the customer which invoice it meant (§8.2). |

## One alert

The email about PAY-9036 asks for a refund together with new bank details and a new accounts email, from an address that differs from the one on file. Policy §9.4 treats this as possible fraud: report it to the Finance Manager today, change nothing by email (§9.1), and have Ben call back the number on file (§9.2).

## What I could not check

- No bank statement, so I cannot confirm that both Sunny Side payments really arrived.
- No record of how INV-4122 was paid in July (only week 44 payments were provided).
- No phone numbers or bank details on file in the files provided.
- Policy §8 says nothing about part payments, so PAY-9035 needs your decision.

Every row, with its evidence, is in `payment-matches.csv`.
