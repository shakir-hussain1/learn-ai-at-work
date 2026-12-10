# Payments received 26 to 30 October 2026: summary for Rosa

Prepared by Claude from `payments-week-44.csv`, `invoices.csv` and `customers.csv`. Nothing has been applied, sent or changed. Please check this before using it (policy 10.4). Amounts are as they appear in the files, with no currency given.

## The numbers

| | Payments | Amount |
| --- | --- | --- |
| Received last week | 42 | 31,367.91 |
| Matched exactly (done) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment counts as matched only when the payer is the invoice's customer, the reference is the invoice number, and the amount equals what is still open on that invoice. Anything else is left for a person and nothing is applied by guesswork (policy section 8.1). The full list, one row per payment, is in `payment-matches.csv`.

## Payments that need a person

| Payment | Payer, amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9036 | Station Square Kiosks, 401.05 | Overpayment of 120.00 on INV-4242 (281.05 open). A customer email asks for a refund to a new bank account and a change of email address, sent from a different email domain than the one on file. | Treat as possible fraud and do not act on the email (9.1, 9.4). Record the full payment as unallocated (8.1). The Credit Controller phones the number on file (9.2). Any refund goes only to the bank account on file and needs your approval (8.3). |
| PAY-9039 | Sunny Side Diner, 792.45 | Duplicate of PAY-9001. Both name INV-4215, and PAY-9001 already pays it in full. | Record as unallocated (8.1). The Credit Controller asks the customer (8.2). If it is a duplicate, a refund to the bank account on file needs your approval (8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 | Pays INV-4122, which is already fully paid. Possible duplicate or wrong invoice number. | Record as unallocated (8.1). The Credit Controller asks the customer what it is for (8.2). |
| PAY-9035 | Bluebell Tea House, 50.49 | Part payment of INV-4247, which has 100.99 open. 50.50 is still owed. | Record as unallocated (8.1). The Credit Controller asks whether the rest is coming (8.2). INV-4247 stays open. |
| PAY-9037 | Riverside Deli, 495.46 | Reference is "OCT STATEMENT", not an invoice number. The amount equals the open INV-4220 exactly, so that is likely, but not certain. | Record as unallocated (8.1). Apply to INV-4220 only after the Credit Controller confirms with the customer (8.2). |
| PAY-9038 | Westgate College Catering, 2,838.61 | One payment for two invoices: INV-4256 (1,442.92) plus INV-4197 (1,395.69) adds up exactly. A customer email says the same, but emails are information only (10.3). | Record as unallocated (8.1). Once you are satisfied, approve splitting it across the two invoices. |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 | Not a customer on our list. The reference "KESTREL 2211" is not one of our invoice numbers, and no open invoice is for 640.00. | Record as unallocated (8.1). The Credit Controller finds out who this is and what it is for (8.2). |
| PAY-9042 | Little Fern Café, 212.40 | The reference INV-9999 does not exist, and Little Fern Café has no open invoice for 212.40. Possibly a typing error in the reference. | Record as unallocated (8.1). The Credit Controller asks the customer (8.2). |

Under 8.2 the Credit Controller contacts the customer within 5 working days. A person reads and sends every customer message (5.3).

## How I checked

- Counted 42 rows and added every amount: matched 25,784.54 plus needs a person 5,583.37 equals 31,367.91.
- Each invoice was used for at most one matched payment.
- Invoices were taken as they stood before last week's payments, as instructed.
