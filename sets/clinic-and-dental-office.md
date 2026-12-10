# Clinic and dental office

Templates for a text expander. Fields like `{input:Name}` are filled in when you insert the phrase.

## /apptok

```text
Hello {input:patient name}, your appointment at [Company] is confirmed for {input:date} at {input:time}.
Questions: [Phone]
```

## /apptday

```text
Hello {input:patient name}, this is a reminder of your appointment tomorrow, {date+1:EEEE, yyyy-MM-dd}, at {input:time}.
If you need to change or cancel it, please contact us today.
```

## /apptmove

```text
Hello {input:patient name}, your appointment has been changed.
New appointment: {input:new date} at {input:new time}
```

## /newpatient

```text
For your first visit, please bring a photo ID and a list of any medicines you take.
Please arrive {menu:minutes=10;15;20} minutes early to complete the registration form.
```

## /clinichours

```text
[Company] is open {input:opening days}, from {input:opening time} to {input:closing time}.
Address: [Address]
Phone: [Phone]
```

## /records

```text
We can prepare the {menu:document=receipt;itemized bill;medical certificate;copy of your records} you asked for.
Please bring a photo ID to the front desk to collect it.
```

## /results

```text
Hello {input:patient name}, your test results are ready. The doctor will explain them at your next visit. Which day would suit you?
```

## /closedday

```text
[Company] will be closed on {input:date}.
Reason: {menu:reason=a public holiday;staff training;building maintenance}
Thank you for your understanding.
```

## /parking

```text
Parking is available {input:where}. Please tell the front desk when you arrive.
```

---
Use this set in one click: https://pineshortcut.com/en/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
