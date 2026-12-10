# Bookkeeping and invoicing

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /sendinvoice

```text
Hi {input:name},
Please find attached invoice {input:invoice number} for {input:service or period}.
Amount due: {input:amount}
Due date: {date+30:yyyy-MM-dd}
Thank you for your business.
```

## /duesoon

```text
Hi {input:name}, a friendly reminder that invoice {input:invoice number} for {input:amount} is due on {input:due date}. If you have already paid, please ignore this message.
```

## /overdue

```text
Hi {input:name},
Our records show that invoice {input:invoice number} for {input:amount} was due on {input:due date} and is still open.
Could you let me know when we can expect payment? If you have already paid, please send the payment details so I can match it.
```

## /paid

```text
Hi {input:name}, thank you, we have received your payment of {input:amount} for invoice {input:invoice number}. Your receipt is attached.
```

## /monthend

```text
Hi {input:name},
To close the books for {input:month}, please send the following by {date+5:EEEE, yyyy-MM-dd}:
{textarea:documents}
Thank you!
```

## /creditnote

```text
Hi {input:name},
We have issued credit note {input:credit note number} for {input:amount} to correct invoice {input:invoice number}. It is attached for your records.
```

## /billinginfo

```text
Hi {input:name},
To set up your account, could you send your billing details?
1) Legal company name
2) Billing address
3) Tax ID, if applicable
4) Email address for invoices
```

## /expense

```text
Hi {input:name},
Your expense claim for {input:amount} ({input:description}) has been {menu:status=approved and will be paid in the next pay run;returned because a receipt is missing}.
```

## /statement

```text
Hi {input:name},
Please find attached your account statement as of {date:yyyy-MM-dd}. The total balance due is {input:balance}.
Please let me know if anything does not match your records.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
